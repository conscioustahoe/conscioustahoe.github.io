+++
title = "KV Store"
description = "How a key-value store can live in memory and still survive a crash."
weight = 1

[extra]
subtitle = "How a key-value store can live in memory and still survive a crash."
status = "9 stages"
+++

A web service has to know who is signed in. When someone signs in, the service hands their browser a random token, and every request after that carries the token. So on every request the service has to look up a key and get a value back, and that lookup sits in front of everything else the request does.

A *key-value store* does exactly that: it maps keys to values, like a dict, behind three operations, `set`, `get` and `delete`. Let's describe the load. Say 1,000 people sign in every second, and a sign-in lasts 30 minutes, which is 1,800 seconds. Each sign-in lives for 1,800 seconds and 1,000 new ones start every second, so at any moment 1,000 × 1,800 = 1,800,000 are live. If each takes about 100 bytes, for the key, the token and some bookkeeping, that's 1,800,000 × 100 = 180,000,000 bytes, 180 MB. The writes are mostly sign-ins, about 1,000 per second. The reads are much busier: say 100,000 per second, one for every request.

Two facts shape the design. 180 MB fits in memory easily, and a read from memory takes about a microsecond, so the store lives in memory. But memory doesn't survive a crash. If the process dies, every user is signed out at once. The disk survives, but making a write safe on disk takes about a millisecond, a thousand times slower than memory.

So almost every stage on this page comes down to one question: *when* do we do a piece of work? Now, while someone is waiting for the answer, or later, when nobody is? If memory survived a crash and work cost nothing, we'd do everything now and need none of this. Since it doesn't, each stage decides what has to happen now and what can wait.

This page builds the store inside one process. Copies on other machines and data bigger than memory come up only at the end.

We'll follow one user, Alice. She signs in on her laptop at time 0, and her session is stored under the key `session:alice:laptop` with the token `t1`. At 600 she signs in on her phone, under `session:alice:phone` with the token `t2`, and asks to be signed out everywhere else. Times are in seconds.

1. [A basic store](#stage-1-a-basic-store): a dict, three methods and what a miss means.
2. [Keys that expire](#stage-2-keys-that-expire): sessions that end on their own.
3. [Thread safety](#stage-3-thread-safety): one lock, and cleanup that never holds it long.
4. [Nested transactions](#stage-4-nested-transactions): several writes that happen together or not at all.
5. [Scans](#stage-5-scans): finding every key that starts with `session:alice:`.
6. [Reading the past](#stage-6-reading-the-past): was `t1` still valid at 500?
7. [Snapshots](#stage-7-snapshots): getting the store onto disk without freezing it.
8. [A write-ahead log](#stage-8-a-write-ahead-log): losing nothing between snapshots.
9. [Compaction](#stage-9-compaction): stopping the log and the history from growing forever.

## Stage 1 · A basic store

Let's start with the simplest thing that works, a dict behind three methods:

```python
class KVStore:
    def __init__(self):
        # "session:alice:laptop" -> "t1"
        self.data: dict[str, str] = {}

    def set(self, key: str, value: str) -> None:
        self.data[key] = value

    def get(self, key: str) -> str:
        return self.data[key]        # KeyError if missing

    def delete(self, key: str) -> None:
        del self.data[key]           # KeyError if missing
```

When Alice signs in on her laptop, the service calls `set("session:alice:laptop", "t1")`. Every request she makes calls `get("session:alice:laptop")` and checks that the answer matches the token the request carries. Signing out calls `delete`.

The only real decision is what `get` should do when the key isn't there. We could return `None`, or a special string like `"NOT_FOUND"`. But then what if someone stores `None`, or that exact string? A missing key and a stored one would look the same. So a miss raises `KeyError`, which is what a dict does anyway.

That's a working store, until Alice walks away without signing out. Her session should end on its own.

## Stage 2 · Keys that expire

A session should end 1,800 seconds after it starts. So `set` takes an optional `ttl`, a *time to live* in seconds, and once it's up the key behaves exactly as if it was never set.

How do we know when a key has expired? We could store the TTL, but then we'd also need to know when the countdown started. It's simpler to store the deadline itself, `now + ttl`. Alice's laptop session is set at 0 with a TTL of 1,800, so its deadline is 0 + 1,800 = 1,800, and checking it is one comparison. Each value now comes with its deadline, in an `Entry`:

```python
import time
from dataclasses import dataclass

@dataclass
class Entry:
    value: str                  # "t1"
    expires_at: float | None    # 1800, or None for never

class KVStore:
    def __init__(self, clock=time.monotonic):
        self.clock = clock      # returns the time in seconds
        self.data: dict[str, Entry] = {}

    def _expired(self, entry: Entry) -> bool:
        return (entry.expires_at is not None
                and entry.expires_at <= self.clock())

    def set(self, key: str, value: str,
            ttl: float | None = None) -> None:
        # set("session:alice:laptop", "t1", ttl=1800) at 0:
        # expires_at = 0 + 1800 = 1800
        expires_at = None if ttl is None else self.clock() + ttl
        self.data[key] = Entry(value, expires_at)

    def get(self, key: str) -> str:
        entry = self.data[key]       # KeyError if missing
        if self._expired(entry):
            del self.data[key]       # found expired: delete it now
            raise KeyError(key)
        return entry.value

    def delete(self, key: str) -> None:
        self.get(key)                # KeyError if missing or expired
        del self.data[key]
```

`clock` is a function that returns the current time in seconds. It's passed in so a test can set the time by hand instead of sleeping, and it defaults to `time.monotonic`, which counts seconds from an arbitrary point and never goes backwards. The wall clock, `time.time`, can jump back when the computer corrects its time, and a session would then live longer than it should.

The check is `expires_at <= now`. So `get` at 1,799 returns `"t1"`, and `get` at 1,800 deletes the key and raises `KeyError`. Notice when the key actually leaves memory. Nothing happens at 1,800. The key is only deleted when somebody reads it:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 152" role="img" aria-label="Alice's laptop session is set at 0 with a deadline of 1,800. A get at 1,000 returns t1. Nothing happens at 1,800, so the expired entry stays in memory until a get at 2,000 finds it expired, deletes it and raises KeyError.">
<defs><marker id="kl" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<line x1="40.0" y1="90" x2="607" y2="90" class="grid"/>
<rect x="526" y="62" width="54" height="28" class="hl" style="fill-opacity:.15;stroke-opacity:.5"/>
<text x="553" y="128" class="elab" text-anchor="middle">expired, still in memory</text>
<line x1="40" y1="90" x2="40" y2="95" class="grid"/><text x="40" y="110" class="tick" text-anchor="middle">0</text>
<line x1="310" y1="90" x2="310" y2="95" class="grid"/><text x="310" y="110" class="tick" text-anchor="middle">1,000</text>
<line x1="526" y1="90" x2="526" y2="95" class="grid"/><text x="526" y="110" class="tick" text-anchor="middle">1,800</text>
<line x1="580" y1="90" x2="580" y2="95" class="grid"/><text x="580" y="110" class="tick" text-anchor="middle">2,000</text>
<rect x="40" y="70" width="486" height="20" class="node store"/>
<text x="283" y="84" class="dmono" text-anchor="middle">"session:alice:laptop": Entry("t1", 1800)</text>
<text x="40" y="30" class="dmono" text-anchor="start">set(..., ttl=1800)</text>
<line x1="40" y1="36" x2="40" y2="66" class="dedge" marker-end="url(#kl)"/>
<text x="310" y="30" class="dmono" text-anchor="middle">get → "t1"</text>
<line x1="310" y1="36" x2="310" y2="66" class="dedge" marker-end="url(#kl)"/>
<text x="600" y="30" class="dmono" text-anchor="end">get → KeyError, deleted</text>
<line x1="580" y1="36" x2="580" y2="66" class="dedge" marker-end="url(#kl)"/>
</svg>
<figcaption>Lazy expiry. The deadline passes at 1,800, but the entry only leaves memory at 2,000, when a read finds it expired.</figcaption>
</figure>

This is called *lazy expiry*, and it's the first time we choose when to do a piece of work. Deleting the key now, at its deadline, would need a timer for every key, 1,800,000 timers. Deleting it later, when someone reads it, needs nothing at all.

Lazy expiry has a hole. A key nobody reads again stays in memory forever. Sessions end at the same rate they start, 1,000 per second, and most of them are never read again after their deadline, because the user has gone. So the store would grow by up to 1,000 dead sessions, 1,000 × 100 = 100,000 bytes, every second, 360 MB an hour. We need a `cleanup` method that removes expired keys, which stage 3 will run in the background.

The obvious `cleanup` checks every key: 1,800,000 checks, every time, even when nothing has expired. Can we look only at the keys that are due? A *min-heap* does exactly that. It's a list kept in an order where the smallest item is always first, and adding or removing an item takes O(log n) steps, about 21 for 1,800,000 items. Python's `heapq` module keeps a plain list in that order. We keep `(expires_at, key)` pairs in a heap, so the soonest deadline is always at the front:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 206" role="img" aria-label="The data dict maps each session key to an Entry with a value and a deadline. The deadlines heap is a list of deadline and key pairs. Index 0 holds 1800 for alice, the soonest, then 2100 for bob and 1950 for carol.">
<defs><marker id="kh" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="0" y="16" class="nline">data</text>
<rect x="0" y="26" width="230" height="26" class="node design"/>
<text x="115" y="44" class="dmono" text-anchor="middle">"session:alice:laptop"</text>
<line x1="234" y1="39" x2="276" y2="39" class="dedge" marker-end="url(#kh)"/>
<rect x="280" y="26" width="190" height="26" class="node store"/>
<text x="375" y="44" class="dmono" text-anchor="middle">Entry("t1", 1800)</text>
<rect x="0" y="56" width="230" height="26" class="node design"/>
<text x="115" y="74" class="dmono" text-anchor="middle">"session:bob:phone"</text>
<line x1="234" y1="69" x2="276" y2="69" class="dedge" marker-end="url(#kh)"/>
<rect x="280" y="56" width="190" height="26" class="node store"/>
<text x="375" y="74" class="dmono" text-anchor="middle">Entry("t9", 2100)</text>
<rect x="0" y="86" width="230" height="26" class="node design"/>
<text x="115" y="104" class="dmono" text-anchor="middle">"session:carol:laptop"</text>
<line x1="234" y1="99" x2="276" y2="99" class="dedge" marker-end="url(#kh)"/>
<rect x="280" y="86" width="190" height="26" class="node store"/>
<text x="375" y="104" class="dmono" text-anchor="middle">Entry("t5", 1950)</text>
<text x="0" y="140" class="nline">deadlines, a heap</text>
<rect x="0" y="150" width="146" height="30" class="node design"/>
<text x="73" y="170" class="dmono" text-anchor="middle">(1800, alice)</text>
<text x="73" y="196" class="tick" text-anchor="middle">index 0</text>
<rect x="150" y="150" width="146" height="30" class="node store"/>
<text x="223" y="170" class="dmono" text-anchor="middle">(2100, bob)</text>
<text x="223" y="196" class="tick" text-anchor="middle">index 1</text>
<rect x="300" y="150" width="146" height="30" class="node store"/>
<text x="373" y="170" class="dmono" text-anchor="middle">(1950, carol)</text>
<text x="373" y="196" class="tick" text-anchor="middle">index 2</text>
<text x="456" y="170" class="elab" text-anchor="start">cleanup reads index 0</text>
</svg>
<figcaption>What the store holds for three sessions. The heap keeps the soonest deadline at index 0; the rest are only partly ordered, which is all a heap promises. Keys are shortened in the heap to fit.</figcaption>
</figure>

Here are the changes to the class. `__init__` adds the heap, `set` pushes a pair whenever a key gets a TTL, and `cleanup` pops pairs until the front one isn't due yet:

```python
import heapq

class KVStore:
    def __init__(self, clock=time.monotonic):
        self.clock = clock      # returns the time in seconds
        self.data: dict[str, Entry] = {}
        # (expires_at, key) pairs, soonest first:
        # [(1800, "session:alice:laptop"), ...]
        self.deadlines: list[tuple[float, str]] = []

    # _expired, get and delete are unchanged

    def set(self, key: str, value: str,
            ttl: float | None = None) -> None:
        expires_at = None
        if ttl is not None:
            expires_at = self.clock() + ttl   # 0 + 1800 = 1800
            heapq.heappush(self.deadlines, (expires_at, key))
        self.data[key] = Entry(value, expires_at)

    def cleanup(self, limit: int | None = None) -> int:
        now, removed = self.clock(), 0
        while self.deadlines and self.deadlines[0][0] <= now:
            if removed == limit:
                break
            expires_at, key = heapq.heappop(self.deadlines)
            entry = self.data.get(key)
            # skip a pair left behind by an overwrite or a delete
            if entry is not None and entry.expires_at == expires_at:
                del self.data[key]
                removed += 1
        return removed
```

Now `cleanup` only touches keys that have actually expired. The `if` handles a catch. A heap can't remove an item from the middle, so when a key is overwritten or deleted, its old pair stays in the heap. Say Alice's laptop session is set again at 100 with a new deadline of 1,900. The heap now holds `(1800, "session:alice:laptop")` and `(1900, "session:alice:laptop")`. At 1,800 the first pair comes off, but the entry's deadline is 1,900, not 1,800, so we skip it. That's lazy again: instead of removing stale pairs when they go stale, we ignore them when they come up. The `limit` will matter in the next stage.

The [LRU cache](@/systems/lru-cache.md#stage-2-entries-that-expire) expires entries the same lazy way, and the [rate limiter](@/systems/rate-limiter.md#stage-2-the-token-bucket) adds tokens only when someone asks, instead of on a timer.

## Stage 3 · Thread safety

A real service handles many requests at once, on many threads, and they all share the store. If two threads change the dict or the heap at the same moment, they can corrupt it. The simplest fix is one lock: each method takes it, does its work and releases it, so only one thread touches the store at a time. We put that in a subclass, so the code from stage 2 doesn't change:

```python
import threading
import time

class ThreadSafeKVStore(KVStore):
    def __init__(self, clock=time.monotonic,
                 interval: float = 0.1, batch: int = 20):
        super().__init__(clock)
        self.lock = threading.RLock()   # guards data and deadlines
        self.interval = interval        # 0.1 s between sweeps
        self.batch = batch              # at most 20 keys per hold
        self.stop = threading.Event()   # set by close()
        self.sweeper = threading.Thread(target=self._sweep,
                                        daemon=True)
        self.sweeper.start()

    def set(self, key, value, ttl=None):
        with self.lock:
            super().set(key, value, ttl)

    def get(self, key):
        with self.lock:
            return super().get(key)

    def delete(self, key):
        with self.lock:
            super().delete(key)
```

Why an `RLock` and not a plain `Lock`? Look at `delete` from stage 2: it calls `self.get`. In the subclass, that call goes to the locked `get`, while `delete` is already holding the lock. A plain `Lock` would wait for itself forever, which is called a *deadlock*. An `RLock`, a reentrant lock, lets the thread that holds it take it again.

Could reads share the lock, so many `get`s run at the same time? It sounds right, but `get` isn't really a read here, because it deletes expired keys.

The constructor also starts a background thread, the *sweeper*, that runs `cleanup` every 0.1 seconds. `daemon=True` means the sweeper won't keep the program running on its own. `stop` is a `threading.Event`, a flag one thread sets and others can wait on, and `close` sets it to stop the sweeper:

```python
    def _sweep(self) -> None:
        # wait() returns False after the interval, True once stopped
        while not self.stop.wait(self.interval):
            while True:
                with self.lock:
                    removed = self.cleanup(limit=self.batch)
                if removed < self.batch:
                    break               # nothing more is due

    def close(self) -> None:
        self.stop.set()
        self.sweeper.join()
```

`stop.wait(0.1)` sleeps for 0.1 seconds and returns `False`, so a sweep runs. When `close` sets the flag, `wait` returns `True` at once and the loop ends. With `time.sleep` instead, `close` would have to wait out the rest of the interval.

The inner loop is the important part. Sessions expire at 1,000 per second, so each sweep finds 1,000 × 0.1 = 100 keys due. Deleting one takes under a microsecond, so even 100 at once would be quick. But sign-ins come in bursts. Say 100,000 people sign in during the same second when an event starts. 1,800 seconds later they all expire together, and one `cleanup`, at up to 1 µs a key, would hold the lock for up to 100,000 × 1 µs = 0.1 seconds. Reads arrive at 100,000 per second, so 100,000 × 0.1 = 10,000 of them would wait. So the sweeper deletes at most 20 keys per lock hold, about 20 µs, lets other threads in, and goes again. A read arrives every 1 / 100,000 seconds, which is 10 µs, so a hold of 20 µs delays at most 2 reads. That's now or later in its most useful form: a little at a time, often, instead of a lot at once.

Redis does it differently. It keeps no heap. Ten times a second it picks 20 random keys that have a TTL and deletes the expired ones, and if more than a quarter of them were expired, it goes again right away. That doesn't find every expired key, but lazy expiry already hides those from readers, and it saves the memory of a heap.

Each call is safe now. But some changes need several calls to happen together.

## Stage 4 · Nested transactions

At 600 Alice signs in on her phone and asks to be signed out everywhere else. That's two writes: set `session:alice:phone` and delete `session:alice:laptop`. They have to happen as one change. If the service fails between them, Alice shouldn't be left signed out on both devices, and no other thread should see the phone session while the laptop one still works.

A *transaction* groups writes so that they all happen or none do. `begin` starts one, `commit` keeps its writes, and `rollback` throws them away. Inside a transaction, `get` sees the transaction's own writes before they're committed.

Why would transactions nest? Because code calls code. "Sign out everywhere else" is its own function with its own `begin` and `commit`, and it's called on its own from the settings page, or from inside the sign-in, which has its own transaction. When it's called inside, its transaction is *nested*: its commit only merges into the sign-in's transaction, and nothing is final until the outermost commit. Here's the sign-in at 600, with TTLs left out:

```text
begin()                              # sign in on the phone
set("session:alice:phone", "t2")
  begin()                            # sign out everywhere else
  delete("session:alice:laptop")
  commit()                           # merges into the outer one
get("session:alice:laptop") -> KeyError
commit()                             # now everyone sees both
```

Until the last line, Alice's other requests, on other threads, still find `t1` for the laptop and nothing for the phone. If the inner function had called `rollback` instead, only its delete would have been undone. `commit` or `rollback` with no transaction open raises `NoTransaction`, because silently doing nothing would hide a bug.

So where do writes live before they're committed? There are three standard answers. A *full copy*: `begin` copies the whole store and writes go to the copy. That's easy, but copying 1,800,000 keys just to start a transaction is slow. An *undo log*: writes go straight into the store, and we note each old value so that `rollback` can put it back. That makes `begin` free, but other threads can see writes that might still be rolled back. *Diff layers*: each transaction keeps its writes in its own small dict and leaves the store alone until the outermost commit.

We'll use diff layers. Each thread keeps a stack of dicts, one per open transaction, called *layers*. A layer holds only the keys its transaction wrote. Committed data lives in the store, which we can think of as the base layer at the bottom. `begin` pushes an empty layer, writes go into the top layer, and a read walks down from the top until a layer has the key, falling back to the store. `rollback` pops the top layer. `commit` merges the top layer into the one below it, and only the outermost commit merges into the store, which is the moment other threads see the writes. Here's the sign-in again, one step at a time:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 216" role="img" aria-label="Four steps of the sign-in. After set phone, the store has laptop t1 and layer 1 has phone t2, so get laptop returns t1. After the inner delete, layer 2 holds a tombstone for laptop and get raises KeyError. After the inner commit, layer 1 holds phone t2 and the laptop tombstone. After the outer commit, the store holds only phone t2.">
<defs><marker id="ky" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="77" y="14" class="nline" text-anchor="middle">after set phone</text>
<rect x="0" y="150" width="154" height="34" class="node store"/>
<text x="77" y="164" class="nline sm" text-anchor="middle">store</text>
<text x="77" y="180" class="dmono" text-anchor="middle">laptop: t1</text>
<rect x="0" y="110" width="154" height="34" class="node design"/>
<text x="77" y="124" class="nline sm" text-anchor="middle">layer 1</text>
<text x="77" y="140" class="dmono" text-anchor="middle">phone: t2</text>
<text x="77" y="206" class="dmono" text-anchor="middle">get(laptop) → "t1"</text>
<text x="239" y="14" class="nline" text-anchor="middle">after inner delete</text>
<rect x="162" y="150" width="154" height="34" class="node store"/>
<text x="239" y="164" class="nline sm" text-anchor="middle">store</text>
<text x="239" y="180" class="dmono" text-anchor="middle">laptop: t1</text>
<rect x="162" y="110" width="154" height="34" class="node design"/>
<text x="239" y="124" class="nline sm" text-anchor="middle">layer 1</text>
<text x="239" y="140" class="dmono" text-anchor="middle">phone: t2</text>
<rect x="162" y="70" width="154" height="34" class="node design"/>
<text x="239" y="84" class="nline sm" text-anchor="middle">layer 2</text>
<text x="239" y="100" class="dmono" text-anchor="middle">laptop: ✕</text>
<text x="239" y="206" class="dmono" text-anchor="middle">get(laptop) → KeyError</text>
<text x="401" y="14" class="nline" text-anchor="middle">after inner commit</text>
<rect x="324" y="150" width="154" height="34" class="node store"/>
<text x="401" y="164" class="nline sm" text-anchor="middle">store</text>
<text x="401" y="180" class="dmono" text-anchor="middle">laptop: t1</text>
<rect x="324" y="110" width="154" height="34" class="node design"/>
<text x="401" y="124" class="nline sm" text-anchor="middle">layer 1</text>
<text x="401" y="140" class="dmono" text-anchor="middle">phone: t2, laptop: ✕</text>
<text x="401" y="206" class="dmono" text-anchor="middle">get(laptop) → KeyError</text>
<text x="563" y="14" class="nline" text-anchor="middle">after outer commit</text>
<rect x="486" y="150" width="154" height="34" class="node store"/>
<text x="563" y="164" class="nline sm" text-anchor="middle">store</text>
<text x="563" y="180" class="dmono" text-anchor="middle">phone: t2</text>
<text x="563" y="206" class="dmono" text-anchor="middle">get(laptop) → KeyError</text>
</svg>
<figcaption>The sign-in&#39;s thread, one step at a time. ✕ is a tombstone. Until the outer commit, other threads see only the store, so they still find <code>t1</code> for the laptop.</figcaption>
</figure>

Deletes need one trick. If a transaction deletes `session:alice:laptop`, we can't remove it from the store, because the transaction might roll back. But if we do nothing, a read walks down and finds it in the store. So the delete writes a marker called a *tombstone* into the top layer. A read that hits a tombstone stops and raises `KeyError`, and when the outermost commit merges a tombstone into the store, it deletes the key.

What about threads? If all threads shared one stack, thread A's `begin` would sweep thread B's writes into A's transaction. So the stack lives in a `threading.local`, an object where every thread sees its own attributes. That has a nice side effect: writing to a layer needs no lock, because no other thread can see it. Only the outermost commit takes the lock, and it applies the whole layer at once, so other threads see all of a transaction or none of it:

```python
import heapq
import threading

TOMBSTONE = object()    # marks a delete inside a layer

class NoTransaction(Exception):
    pass

class TxnKVStore(ThreadSafeKVStore):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.local = threading.local()  # each thread sees its own

    def _layers(self) -> list[dict]:
        # this thread's stack of layers, created on first use:
        # [{"session:alice:phone": Entry("t2", 2400)}, ...]
        if not hasattr(self.local, "layers"):
            self.local.layers = []
        return self.local.layers

    def begin(self) -> None:
        self._layers().append({})

    def rollback(self) -> None:
        if not self._layers():
            raise NoTransaction()
        self._layers().pop()

    def get(self, key):
        # walk down from the newest layer
        for layer in reversed(self._layers()):
            if key in layer:
                entry = layer[key]
                if entry is TOMBSTONE or self._expired(entry):
                    raise KeyError(key)
                return entry.value
        return super().get(key)      # the store, under the lock

    def set(self, key, value, ttl=None):
        if not self._layers():
            return super().set(key, value, ttl)
        expires_at = None if ttl is None else self.clock() + ttl
        self._layers()[-1][key] = Entry(value, expires_at)

    def delete(self, key):
        if not self._layers():
            return super().delete(key)
        self.get(key)                # KeyError if not visible
        self._layers()[-1][key] = TOMBSTONE

    def commit(self) -> None:
        layers = self._layers()
        if not layers:
            raise NoTransaction()
        top = layers.pop()
        if layers:                   # inner: merge into the parent
            layers[-1].update(top)
            return
        with self.lock:              # outer: apply to the store
            for key, entry in top.items():
                if entry is TOMBSTONE:
                    self.data.pop(key, None)
                else:
                    self.data[key] = entry
                    if entry.expires_at is not None:
                        heapq.heappush(self.deadlines,
                                       (entry.expires_at, key))
```

The layers list is created in `_layers` rather than in `__init__` because of how `threading.local` works: a list set in `__init__` would only be visible to the thread that built the store. `get` is the walk down the layers, written out. An inner commit uses `dict.update`, which does exactly what we want: anything the inner transaction wrote, tombstones included, replaces what the parent had. The outer commit takes the lock, writes each entry into the store, and pushes a deadline for each one that has a TTL, the same as `set` does.

One thing is left open. If two threads commit writes to the same key, the last commit wins. Catching that conflict takes *optimistic concurrency*, where a transaction remembers the version of every key it read and refuses to commit if any of them changed. We'll leave that out.

Tombstones will come back. Whenever a delete has to be remembered instead of done, because something might still need the old value, we write a marker instead.

## Stage 5 · Scans

How did "sign out everywhere else" know that Alice's other session was on her laptop? It didn't. It needs every key that starts with `session:alice:`, and then deletes all of them except the phone. Let's add `scan(prefix)`, with a `limit` and a `start_after` for fetching the next page of results.

A dict has no order, so the first version could sort all 1,800,000 keys on every scan. Sorting n keys takes about n log n steps, and log₂ of 1,800,000 is about 21, so that's around 38,000,000 steps to find Alice's two keys. To do better, we keep a sorted list of every key, `self.keys`, next to the dict. In sorted order, every key with the same prefix sits in one run, so a scan finds where the run starts and walks until it ends:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 176" role="img" aria-label="The sorted keys list at 599: session:aaron:phone at index 0, session:alice:laptop at 1, session:bob:phone at 2, session:carol:laptop at 3. bisect_left for the prefix lands on index 1, the loop takes it, and stops at index 2, which doesn't start with the prefix.">
<defs><marker id="ks" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="26" y="30" class="tick" text-anchor="end">0</text>
<rect x="36" y="10" width="230" height="30" class="node store"/>
<text x="151" y="30" class="dmono" text-anchor="middle">session:aaron:phone</text>
<text x="26" y="64" class="tick" text-anchor="end">1</text>
<rect x="36" y="44" width="230" height="30" class="node design"/>
<text x="151" y="64" class="dmono" text-anchor="middle">session:alice:laptop</text>
<text x="26" y="98" class="tick" text-anchor="end">2</text>
<rect x="36" y="78" width="230" height="30" class="node store"/>
<text x="151" y="98" class="dmono" text-anchor="middle">session:bob:phone</text>
<text x="26" y="132" class="tick" text-anchor="end">3</text>
<rect x="36" y="112" width="230" height="30" class="node store"/>
<text x="151" y="132" class="dmono" text-anchor="middle">session:carol:laptop</text>
<line x1="420" y1="59" x2="272" y2="59" class="dedge" marker-end="url(#ks)"/>
<text x="428" y="63" class="dmono" text-anchor="start">bisect_left: index 1</text>
<line x1="420" y1="93" x2="272" y2="93" class="dedge dash" marker-end="url(#ks)"/>
<text x="428" y="97" class="dmono" text-anchor="start">stop: no "session:alice:"</text>
<text x="36" y="166" class="tick" text-anchor="start">... 1,800,000 keys in sorted order</text>
</svg>
<figcaption><code>scan("session:alice:")</code> at 599. Binary search finds the start of the run, and the walk stops at the first key outside it.</figcaption>
</figure>

```python
    def scan(self, prefix: str = "", limit: int | None = None,
             start_after: str | None = None) -> list[tuple[str, str]]:
        # scan("session:alice:") at 599 ->
        #     [("session:alice:laptop", "t1")]
        out = []
        with self.lock:
            keys = self.keys            # every key, sorted
            if start_after is not None and start_after >= prefix:
                i = bisect.bisect_right(keys, start_after)
            else:
                i = bisect.bisect_left(keys, prefix)
            while i < len(keys) and keys[i].startswith(prefix):
                key, entry = keys[i], self.data[keys[i]]
                i += 1
                if self._expired(entry):
                    continue            # skip it, but leave it in place
                out.append((key, entry.value))
                if len(out) == limit:
                    break
        return out
```

`bisect_left` finds, by binary search, the first position whose key isn't smaller than the prefix. That takes about 21 steps for 1,800,000 keys. The loop then walks forward and stops at the first key that doesn't start with the prefix. So a scan that returns k keys costs about 21 + k steps. At 599, `scan("session:alice:")` returns `[("session:alice:laptop", "t1")]`. For the next page, `start_after` is the last key of the page before, and `bisect_right` lands just past it.

Expired keys are skipped but not deleted, because deleting from the list while walking it would shift the positions. In return, every path that removes a key from the dict, including `delete`, lazy expiry, `cleanup` and a commit's tombstones, now has to remove it from `keys` too, and every path that adds one has to insert it. Two helpers do that:

```python
    def _index_add(self, key: str) -> None:
        i = bisect.bisect_left(self.keys, key)
        if i == len(self.keys) or self.keys[i] != key:
            self.keys.insert(i, key)    # a new key: shift the rest

    def _index_remove(self, key: str) -> None:
        i = bisect.bisect_left(self.keys, key)
        if i < len(self.keys) and self.keys[i] == key:
            del self.keys[i]
```

Isn't inserting into a list O(n)? It is, since every key after the new one moves over by one. With 1,800,000 keys that's up to 1,800,000 × 8 bytes of pointers, about 14 MB, moved in one fast memory copy. That takes under a millisecond, but it is a real cost on every new key, and it's why big stores keep their keys in a tree instead.

This is now or later pointing the other way. Expiry moved work off the write path. Here we move work onto it, a little on every `set`, so every scan is cheap. Which side wins depends on which operation someone is waiting on.

Inside a transaction the scan also has to include keys from the layers. In the sign-in at 600, after `set("session:alice:phone", "t2")`, the phone session is only in the top layer. Layers are small, so we sort their keys and walk them alongside `keys`, the way merge sort merges two sorted lists. If both have a key, the layer wins, and a tombstone hides the key. So inside the sign-in, the scan returns both of Alice's sessions, and the function deletes every one except the phone.

A scan holds the lock the whole time, so a scan over a million keys makes writers wait. Paging fixes that, because each page takes the lock separately. The price is that a later page can include writes made after an earlier page was returned.

## Stage 6 · Reading the past

Overwriting or deleting a key destroys its old value. Now say a request came in at 500 carrying the token `t1`, and later, at 1,000, someone looks into it and asks: was `t1` a valid session when that request arrived? The laptop session was deleted at 600, so the store can't say. We'd like `get` to take an optional `at`, a moment in the past.

So we stop overwriting. Each key keeps a list of versions, and every write appends to it. A `set` appends an entry with the time of the write, and a `delete` appends a tombstone, the same marker as stage 4:

```python
@dataclass
class Version:
    ts: float                   # when it was written: 0
    entry: Entry | object       # Entry("t1", 1800) or TOMBSTONE

# self.data is now key -> list[Version], oldest first:
# "session:alice:laptop" -> [Version(0, Entry("t1", 1800)),
#                            Version(600, TOMBSTONE)]
```

<figure class="wide">
<svg class="fig" viewBox="0 0 640 136" role="img" aria-label="The version list of session:alice:laptop on a timeline: version 0 at time 0 holds Entry t1 with deadline 1800, version 1 at 600 is a tombstone. A read at 500 finds version 0 and returns t1. A read at 700 finds the tombstone and raises KeyError.">
<defs><marker id="kv" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<line x1="40.0" y1="70" x2="590" y2="70" class="grid"/>
<line x1="40" y1="70" x2="40" y2="75" class="grid"/><text x="40" y="90" class="tick" text-anchor="middle">0</text>
<line x1="315" y1="70" x2="315" y2="75" class="grid"/><text x="315" y="90" class="tick" text-anchor="middle">500</text>
<line x1="370" y1="70" x2="370" y2="75" class="grid"/><text x="370" y="90" class="tick" text-anchor="middle">600</text>
<line x1="425" y1="70" x2="425" y2="75" class="grid"/><text x="425" y="90" class="tick" text-anchor="middle">700</text>
<line x1="590" y1="70" x2="590" y2="75" class="grid"/><text x="590" y="90" class="tick" text-anchor="middle">1,000</text>
<rect x="40" y="38" width="150" height="28" class="node store"/>
<text x="115" y="57" class="dmono" text-anchor="middle">0: Entry("t1", 1800)</text>
<rect x="370" y="38" width="120" height="28" class="node design"/>
<text x="430" y="57" class="dmono" text-anchor="middle">600: TOMBSTONE</text>
<text x="315" y="126" class="dmono" text-anchor="middle">at=500 → "t1"</text>
<line x1="315" y1="112" x2="315" y2="96" class="dedge" marker-end="url(#kv)"/>
<text x="458" y="126" class="dmono" text-anchor="middle">at=700 → KeyError</text>
<line x1="425" y1="112" x2="425" y2="96" class="dedge" marker-end="url(#kv)"/>
</svg>
<figcaption>The history of <code>session:alice:laptop</code>. A read in the past uses the last version written at or before that time.</figcaption>
</figure>

Time only moves forward, so new versions always go at the end and each list stays sorted by time. To read at time `at`, we binary search for the last version written at or before `at`:

```python
    def get(self, key: str, at: float | None = None) -> str:
        versions = self.data[key]    # KeyError if never written
        if at is None:
            version, t = versions[-1], self.clock()
        else:
            # how many versions were written at or before `at`
            i = bisect.bisect_right(versions, at, key=lambda v: v.ts)
            if i == 0:
                raise KeyError(key)  # first written after `at`
            version, t = versions[i - 1], at
        entry = version.entry
        if entry is TOMBSTONE:
            raise KeyError(key)
        if entry.expires_at is not None and entry.expires_at <= t:
            raise KeyError(key)
        return entry.value
```

`bisect_right` returns how many versions were written at or before `at`, so the one we want is one step before that. For `at=500` it returns 1, so we read version 0, `Entry("t1", 1800)`: yes, `t1` was valid at 500. For `at=700` it returns 2, so we read version 1, the tombstone, and raise `KeyError`. The expiry check uses `t`, the time we're reading at, so a session that was live at 500 still reads as live at 500 even if it has expired since.

Notice that `get` no longer deletes expired keys. Their history still matters to reads in the past, so removing old versions becomes compaction's job in stage 9.

History costs memory. We keep it for a fixed window, say an hour, which is 3,600 seconds. At 1,000 writes per second that's 1,000 × 3,600 = 3,600,000 versions, and at about 100 bytes each, 360 MB on top of the 180 MB of live data. A store that keeps history pays for it like that, in proportion to how many writes it remembers.

History also changes the clock. Timestamps are now something callers pass in, and in stage 8 they have to mean the same thing after a restart. A monotonic clock starts from an arbitrary point every time the machine boots, so we switch to the wall clock, `time.time`, which counts seconds since 1970. We'll keep writing times as seconds since Alice first signed in. But the wall clock can move backwards, so each write uses the larger of the current time and the last timestamp handed out. That keeps every version list sorted:

```python
    def _now(self) -> float:
        # never smaller than the last timestamp we handed out
        self.last_ts = max(self.clock(), self.last_ts)
        return self.last_ts
```

If the clock jumps back from 150 to 100, `_now` keeps returning 150 until the clock catches up. Every write in a commit gets the same timestamp, so a read at any time sees all of a transaction or none of it.

A version list is a log of every write to one key. Keep that picture in mind, because stage 8 builds the same thing for the whole store.

## Stage 7 · Snapshots

Everything so far lives only in memory. If the process dies, all 1,800,000 sessions die with it, and everyone is signed out. The first fix is a *snapshot*: write the store to a file every so often, say every 30 minutes, and read it back on startup.

A snapshot holds the latest value and deadline of every key that hasn't been deleted, but not the history or open transactions. That's the 180 MB of live sessions. We'll write it as JSON lines, one key per line, with a header line first. Pickle would be less code, but loading a pickle can run arbitrary code, so a damaged or tampered file would become a security hole.

How do we take a snapshot without freezing the store? Say the disk writes 180 MB per second, so the file takes about 1 second to write. If we held the lock for that second, 100,000 reads would wait. So we hold it only long enough to copy the list of live keys and entries, which copies references to objects, not the objects themselves, and touches no disk. Then we release the lock and write at our own pace. It's the sweeper's move again: hold the lock only for the cheap part.

What if we crash halfway through writing? If we were writing over the old snapshot, we'd be left with half an old file and half a new one, and no good snapshot at all. So we never write over it. We write to `snapshot.tmp`, force it onto the disk with `fsync`, then rename it over the old snapshot. A rename either happens completely or not at all, so the path always points to a complete file, old or new. Then we `fsync` the folder too, so the rename itself survives a crash:

```python
    def snapshot(self, path: str) -> None:
        with self.lock:                 # only long enough to copy
            ts, seq = self._now(), self.seq
            items = [(key, versions[-1].entry)
                     for key, versions in self.data.items()
                     if versions[-1].entry is not TOMBSTONE]
        tmp = path + ".tmp"
        with open(tmp, "w") as f:
            header = {"version": 1, "ts": ts, "seq": seq}
            f.write(json.dumps(header) + "\n")
            for key, e in items:
                # ["session:alice:phone", "t2", 2400]
                f.write(json.dumps([key, e.value, e.expires_at]) + "\n")
            f.flush()                   # Python's buffer -> the OS
            os.fsync(f.fileno())        # the OS -> the disk
        os.replace(tmp, path)           # all or nothing
        folder = os.open(os.path.dirname(path) or ".", os.O_RDONLY)
        try:
            os.fsync(folder)            # make the rename durable too
        finally:
            os.close(folder)
```

`self.seq` counts writes, one more for every write. We'll need it in stage 8, so the snapshot records it now. `f.flush()` comes before `fsync` because Python keeps its own buffer: `flush` hands our bytes to the operating system, and `fsync` makes the operating system put them on the disk. A snapshot taken any time between 600 and 2,400 holds one line for Alice, `["session:alice:phone", "t2", 2400]`: her phone session, which ends at 600 + 1,800 = 2,400. The laptop session's latest version is a tombstone, so it isn't written.

Restore reads the file into a fresh dict, drops keys whose deadline passed while the process was down, and swaps the dict in under the lock:

```python
    def restore(self, path: str) -> None:
        with open(path) as f:
            header = json.loads(f.readline())
            data, now = {}, time.time()
            for line in f:
                key, value, expires_at = json.loads(line)
                if expires_at is None or expires_at > now:
                    entry = Entry(value, expires_at)
                    data[key] = [Version(header["ts"], entry)]
        with self.lock:                 # only long enough to swap
            self.data, self.seq = data, header["seq"]
```

All the slow reading happens before taking the lock. Each restored key starts with a history of one version. Deadlines are stored as wall-clock times, which is the other reason we switched to `time.time`. If the store comes back up at 2,500, Alice's phone session, which ended at 2,400, is dropped, which is right.

A snapshot is only as fresh as the last one we took.

## Stage 8 · A write-ahead log

We snapshot every 30 minutes, so a crash can lose up to 1,800 seconds of writes. At 1,000 writes per second that's 1,000 × 1,800 = 1,800,000 sign-ins, which is every live session. Say the last snapshot was taken at 590. Alice's sign-in came 10 seconds later, so a crash any time before the next snapshot, at 590 + 1,800 = 2,390, would undo it: her laptop session would come back, and her phone would be signed out.

A *write-ahead log* closes that gap. Before a write changes anything in memory, we append a record of it to a log file. After a crash we load the last snapshot and replay the log on top of it, so every write that reached the log comes back.

Where in the log do we start replaying? Every record carries a sequence number, `seq`, one higher than the last, and the snapshot remembers the last `seq` it includes. So recovery loads the snapshot and replays every record with a higher number, in order. Say the snapshot at 590 was taken at `seq` 120, and Alice's sign-in at 600 was the next write, `seq` 121:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 156" role="img" aria-label="Recovery. Load the snapshot taken at 590, at seq 120, which still has the laptop session t1. Replay log records 121 to 125 in order; 121 is Alice's sign-in, which sets the phone session and deletes the laptop one. Record 126 is torn, so the log is cut there. Each record is a 4-byte length, a 4-byte CRC32 and the JSON payload.">
<defs><marker id="kr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="20" width="170" height="50" class="node store"/>
<text x="85" y="42" class="dmono" text-anchor="middle">snapshot at 590</text>
<text x="85" y="58" class="nline sm" text-anchor="middle">seq 120 · laptop: t1</text>
<rect x="200" y="20" width="62" height="50" class="node design"/>
<text x="231" y="42" class="dmono" text-anchor="middle">121</text>
<text x="231" y="58" class="nline sm" text-anchor="middle">sign-in</text>
<rect x="268" y="20" width="62" height="50" class="node design"/>
<text x="299" y="42" class="dmono" text-anchor="middle">122</text>
<text x="299" y="58" class="nline sm" text-anchor="middle"></text>
<rect x="336" y="20" width="62" height="50" class="node design"/>
<text x="367" y="42" class="dmono" text-anchor="middle">123</text>
<text x="367" y="58" class="nline sm" text-anchor="middle"></text>
<rect x="404" y="20" width="62" height="50" class="node design"/>
<text x="435" y="42" class="dmono" text-anchor="middle">124</text>
<text x="435" y="58" class="nline sm" text-anchor="middle"></text>
<rect x="472" y="20" width="62" height="50" class="node design"/>
<text x="503" y="42" class="dmono" text-anchor="middle">125</text>
<text x="503" y="58" class="nline sm" text-anchor="middle"></text>
<rect x="540" y="20" width="62" height="50" class="shape"/>
<text x="571" y="42" class="dmono" text-anchor="middle">126</text>
<text x="571" y="58" class="nline sm" text-anchor="middle">torn</text>
<line x1="200" y1="84" x2="534" y2="84" class="dedge" marker-end="url(#kr)"/>
<text x="367" y="100" class="elab" text-anchor="middle">replay 121 to 125 in order</text>
<line x1="610" y1="14" x2="610" y2="76" class="dedge dash"/>
<text x="610" y="100" class="elab" text-anchor="middle">cut here</text>
<text x="0" y="132" class="nline">each record</text>
<rect x="90" y="116" width="110" height="30" class="node store"/>
<text x="145" y="136" class="dmono" text-anchor="middle">length · 4 bytes</text>
<rect x="204" y="116" width="110" height="30" class="node store"/>
<text x="259" y="136" class="dmono" text-anchor="middle">CRC32 · 4 bytes</text>
<rect x="318" y="116" width="240" height="30" class="node store"/>
<text x="438" y="136" class="dmono" text-anchor="middle">payload: {"seq": 121, ...}</text>
</svg>
<figcaption>Recovery after a crash. The snapshot still has the laptop session; replaying record 121 brings back Alice&#39;s sign-in. Record 126 was half written, so its checksum fails and the log is cut off before it.</figcaption>
</figure>

The last record might be torn. The crash can happen halfway through appending a record, leaving half of it at the end of the file. To catch that, each record is written as its length, then a checksum of the data, then the data. A *checksum* is a number computed from the bytes, here with CRC32, so if the bytes are cut short or damaged, it won't match. A record that runs past the end of the file or fails its checksum must be the one we were writing when we crashed, so recovery cuts the log off there:

```python
HEADER = struct.Struct(">II")    # two 4-byte numbers: length, CRC32

def append(log, record: dict) -> None:
    # {"seq": 121, "ops": [["set", "session:alice:phone", "t2", 2400],
    #                      ["delete", "session:alice:laptop"]]}
    payload = json.dumps(record).encode()
    log.write(HEADER.pack(len(payload), zlib.crc32(payload)))
    log.write(payload)

def read_log(f) -> tuple[list[dict], int]:
    records, good_end = [], 0
    while True:
        header = f.read(HEADER.size)
        if len(header) < HEADER.size:
            break                # end of file, or a torn header
        length, crc = HEADER.unpack(header)
        payload = f.read(length)
        if len(payload) < length or zlib.crc32(payload) != crc:
            break                # a torn record
        records.append(json.loads(payload))
        good_end = f.tell()      # just after the last good record
    return records, good_end
```

`">II"` tells `struct` to pack two 4-byte unsigned integers, big end first, so every record starts with 8 bytes of header. `read_log` stops at the first record it can't trust and returns `good_end`, the position just after the last good one. Recovery truncates the file there, so the next append starts clean.

A transaction is logged as one record when the outermost commit happens, like the one in the comment: Alice's sign-in sets the phone session and deletes the laptop one, in a single record. So recovery replays a whole transaction or none of it, and a rolled-back transaction never reaches the log. Expiry needs no records, because a replayed `set` brings back the same deadline. The log is stage 6's version list turned sideways: one list for the whole store instead of one per key.

When does a record actually reach the disk? Writing to a file only hands the bytes to the operating system, which may hold them in memory for a while. `fsync` forces them onto the disk, and it takes about a millisecond, so the store lets you pick how often. `always` fsyncs before acknowledging each write and never loses an acknowledged write. `batch` fsyncs every few milliseconds and can lose that window. `never` leaves it to the operating system and can lose a few seconds.

`always` sounds out of reach. One fsync takes 1 ms, so one at a time the disk can do 1 / 0.001 = 1,000 per second, which is exactly our write rate, with nothing left for a burst. The fix is *group commit*. Threads append their records, and one of them runs a single fsync that covers everything appended since the last one, while the others wait for it. During a burst of 10,000 writes per second, each 1 ms fsync covers 10,000 × 0.001 = 10 records. It's the sweeper's idea turned around. There, one long job became many short ones so nobody waited long. Here, many short fsyncs become one, so the disk isn't asked 10,000 times.

After each snapshot we start a new log file and delete the older ones, since the snapshot already contains everything in them.

## Stage 9 · Compaction

Two things still grow: the log, with every write, and the version history from stage 6, with every change. *Compaction* keeps both in check.

Stage 8 already handles the log, because taking a snapshot and then deleting the old log files is compaction. The only question is when to do it. A simple rule is to snapshot once the log is as big as the last snapshot, so the log never takes more space than the data. Each record is about 100 bytes, so at 1,000 writes per second the log grows by 1,000 × 100 = 100,000 bytes a second. It reaches the snapshot's 180 MB after 180,000,000 / 100,000 = 1,800 seconds, which is the 30 minutes we picked.

History is trickier. We want to drop versions older than the one-hour window, but not all of them. At 4,200 the window starts at 4,200 − 3,600 = 600. A read at exactly 600 must still work, and it needs whichever version was current at 600. So we keep the newest version at or before the start of the window, which we call the *horizon*, and drop everything older:

```python
def prune(versions: list[Version], horizon: float) -> list[Version]:
    # versions written at or before the horizon
    i = bisect.bisect_right(versions, horizon, key=lambda v: v.ts)
    if i == 0:
        return versions          # nothing old enough to drop
    kept = versions[i - 1:]      # keep the one current at the horizon
    if kept[0].entry is TOMBSTONE:
        kept = kept[1:]          # reads there find nothing anyway
    return kept                  # empty means drop the key
```

<figure class="wide">
<svg class="fig" viewBox="0 0 640 142" role="img" aria-label="Pruning the laptop session's history. At 4,000 the horizon is 400; the version current at 400 is t1 from time 0, so both versions are kept. At 4,200 the horizon is 600; the version current there is the tombstone, which is dropped too, and the key goes away.">
<defs><marker id="kp" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="0" y="33" class="nline" text-anchor="start">at 4,000</text>
<rect x="120" y="14" width="150" height="28" class="node store"/>
<text x="195" y="33" class="dmono" text-anchor="middle">0: Entry("t1", 1800)</text>
<rect x="480" y="14" width="120" height="28" class="node design"/>
<text x="540" y="33" class="dmono" text-anchor="middle">600: TOMBSTONE</text>
<line x1="360" y1="8" x2="360" y2="48" class="dedge dash"/>
<text x="360" y="62" class="elab" text-anchor="middle">horizon 400</text>
<text x="0" y="103" class="nline" text-anchor="start">at 4,200</text>
<rect x="120" y="84" width="150" height="28" class="node store"/>
<text x="195" y="103" class="dmono" text-anchor="middle">0: Entry("t1", 1800)</text>
<rect x="480" y="84" width="120" height="28" class="node design"/>
<text x="540" y="103" class="dmono" text-anchor="middle">600: TOMBSTONE</text>
<line x1="480" y1="78" x2="480" y2="118" class="dedge dash"/>
<text x="470" y="132" class="elab" text-anchor="end">horizon 600: both dropped</text>
</svg>
<figcaption>Compaction keeps the version that was current at the horizon and everything after it. At 4,000 nothing is dropped; at 4,200 both versions are, and the key goes away.</figcaption>
</figure>

The `bisect_right` from stage 6 finds the boundary. At 4,000 the horizon is 400, and the version current at 400 is `t1`, written at 0, so both versions stay. At 4,200 the horizon is 600, and the version current at 600 is the tombstone. A tombstone at the boundary can go too, because a read that finds no version raises `KeyError`, the same as a read that lands on a tombstone. That leaves the list empty, so the laptop key goes away entirely. Compaction runs in the background in small batches, so it never holds the lock for long.

Redis compacts its log differently. It writes a brand new log holding the shortest list of commands that rebuilds the current data. Writes that arrive meanwhile go to the old log and to a buffer in memory, and when the new log is ready, the buffer is appended and the new log replaces the old one with a rename. That buffer is stage 4's diff layer in a new job: writes go to the side while the base is rebuilt, then get merged in at the end in one step.

## The whole design

Here's everything that happens to Alice's phone session:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 286" role="img" aria-label="A request thread keeps its own transaction layers. On commit it first appends and fsyncs a record to the log file, then applies the writes to the store, which holds version lists, the deadlines heap and the sorted keys under one lock. The store is copied and written to a snapshot file. A sweeper and compaction work on the store in small batches.">
<defs><marker id="kw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="10" width="160" height="36" class="node store"/>
<text x="80" y="33" class="dmono" text-anchor="middle">log file</text>
<rect x="0" y="110" width="160" height="60" class="node"/>
<text x="80" y="137" class="dmono" text-anchor="middle">request thread</text>
<text x="80" y="153" class="nline sm" text-anchor="middle">its own layers</text>
<line x1="80" y1="106" x2="80" y2="50" class="dedge" marker-end="url(#kw)"/>
<text x="88" y="82" class="elab" text-anchor="start">1. append, fsync</text>
<rect x="230" y="70" width="180" height="140" class="node store"/>
<text x="320" y="92" class="ntitle sm" text-anchor="middle">store, one lock</text>
<rect x="244" y="104" width="152" height="24" class="node design"/>
<text x="320" y="121" class="nline sm" text-anchor="middle">versions per key</text>
<rect x="244" y="136" width="152" height="24" class="node design"/>
<text x="320" y="153" class="nline sm" text-anchor="middle">deadlines heap</text>
<rect x="244" y="168" width="152" height="24" class="node design"/>
<text x="320" y="185" class="nline sm" text-anchor="middle">sorted keys</text>
<line x1="164" y1="140" x2="226" y2="140" class="dedge" marker-end="url(#kw)"/>
<text x="195" y="132" class="elab" text-anchor="middle">2. apply</text>
<rect x="510" y="120" width="130" height="40" class="node store"/>
<text x="575" y="145" class="dmono" text-anchor="middle">snapshot file</text>
<line x1="414" y1="140" x2="506" y2="140" class="dedge" marker-end="url(#kw)"/>
<text x="460" y="132" class="elab" text-anchor="middle">copy, write</text>
<rect x="220" y="240" width="200" height="36" class="node"/>
<text x="320" y="263" class="dmono" text-anchor="middle">sweeper, compaction</text>
<line x1="320" y1="236" x2="320" y2="214" class="dedge" marker-end="url(#kw)"/>
<text x="328" y="230" class="elab" text-anchor="start">batches</text>
</svg>
<figcaption>The whole store. Only the log append and the short lock hold happen while a request waits; the snapshot, the sweeper and compaction run in the background.</figcaption>
</figure>

Her sign-in at 600 starts in a layer on her request's thread. The outermost commit appends one record to the log, then takes the lock and applies the layer to the store: a new version for each key, a deadline in the heap, the phone key in the sorted list. Every request after that reads the newest version under the lock. In the background, the sweeper removes expired sessions in batches of 20, a snapshot every 30 minutes copies the live keys and writes them to disk, and compaction drops versions older than an hour.

Looking back, almost every decision was about when to do the work:

| Work | When | What it buys | What it costs |
|---|---|---|---|
| Removing expired keys | on read, plus a batched sweep | no timer per key, short lock holds | expired keys sit in memory a while |
| Transaction writes | held in a layer until commit | free rollback, nobody sees half a change | reads walk the layers |
| Keeping keys sorted | on every new key | scans in about 21 + k steps | each new key shifts the list |
| Old values | kept on write, pruned later | reads in the past | 360 MB for an hour of history |
| Snapshot | copy now, write later | the lock is held only for the copy | only as fresh as the last one |
| Durability | log append now, fsync by policy | no acknowledged write lost | writes wait for the disk, eased by group commit |
| Log and history cleanup | later, in batches | both stay bounded | background work and disk writes |

Most rows keep the caller fast and push the rest to a moment when nobody is waiting. Sorted keys are the exception, moving work onto writes because scans are what someone is waiting on. The choice always comes down to who is waiting, and for how long.

## What we left out

When two transactions write the same key, the last commit wins, and catching that takes optimistic concurrency. Keeping a copy of the store on another machine is replication, and the log from stage 8 gets us most of the way, since a replica can replay the same records in the same order. Data bigger than memory needs the data itself to live on disk, which is what Bitcask and LSM trees do. And a store other processes can talk to needs a network protocol, like Redis's.

## Further reading

- [EXPIRE](https://redis.io/docs/latest/commands/expire/), Redis. How Redis expires keys, including its random sampling.
- [Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/), Redis. Snapshots, the append-only file and its rewrite.
- [Files are hard](https://danluu.com/file-consistency/), Dan Luu. Why fsync and rename are much harder to get right than they look.
- [Write-Ahead Logging](https://www.postgresql.org/docs/current/wal-intro.html), PostgreSQL. The idea from stage 8 in a real database, in one page.
- [Bitcask](https://riak.com/assets/bitcask-intro.pdf), Sheehy and Smith. A key-value store that is just a log on disk with a hash table in memory.
- [How Postgres makes transactions atomic](https://brandur.org/postgres-atomicity), Brandur. Versions and visibility in a real database.
- [Designing Data-Intensive Applications](https://dataintensive.net/), Kleppmann. Chapter 3 covers logs, LSM trees and B-trees.
