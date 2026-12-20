+++
title = "KV Store"
description = "A thread safe in-memory key-value store with TTL, transactions, history and durability, built one stage at a time."
weight = 1

[extra]
subtitle = "A thread safe in-memory key-value store with TTL, transactions, history and durability."
status = "9 stages"
+++

A key-value store maps string keys to string values. The one we build lives inside a single process, the kind of store a service keeps for sessions, feature flags or counters.

The store we end with expires keys, handles many threads, runs nested transactions, scans by prefix, reads values from the past, survives crashes with snapshots and a write-ahead log, and compacts itself so nothing grows forever. Think of a million keys, many request threads reading and writing at once, reads that take about a microsecond, and, with the strictest setting, a promise that no acknowledged write is lost in a crash, even though each trip to the disk costs around a millisecond. It isn't trying to be a database. It holds everything in memory, it serves one process, and when two transactions write the same key, the last one to commit wins.

Two facts shape everything that follows. Memory is fast but forgets everything when the process dies, and the disk remembers but is thousands of times slower. And many threads share one dict, so any work done while holding the lock is work everyone else waits for. If memory survived a crash and only one thread ever touched the store, a dict would be the whole design. Neither is true, so every stage ends up choosing when to do its work. Doing it **now**, on the call that caused it, is simple and keeps everything up to date, but the caller waits. Doing it **later**, on a future read or in the background, keeps calls fast, but something is out of date for a while and someone has to catch up. Lazy expiry, the sweeper, transactions, snapshots, the log and compaction all turn out to be this same choice.

We'll follow one key, `session:alice`, the whole way through. Alice logs in, her session expires after 30 minutes, logging in on a new device runs as a transaction, and we scan all sessions, ask what hers was at noon and make sure it survives a crash. We won't cover replication, data bigger than memory or a network protocol. The end of the page says a word about each.

1. [A basic store](#stage-1-a-basic-store): a dict, three methods and what a miss means.
2. [Keys that expire](#stage-2-keys-that-expire): TTLs, lazy expiry and a heap for cleanup.
3. [Thread safety](#stage-3-thread-safety): one lock, and a background sweeper that never holds it long.
4. [Nested transactions](#stage-4-nested-transactions): diff layers, tombstones and per-thread state.
5. [Prefix and filtered scans](#stage-5-prefix-and-filtered-scans): keeping keys sorted so scans don't have to sort.
6. [Point-in-time reads](#stage-6-point-in-time-reads): version lists instead of overwrites.
7. [Snapshot and restore](#stage-7-snapshot-and-restore): getting the store to disk without freezing it.
8. [Write-ahead log and crash recovery](#stage-8-write-ahead-log-and-crash-recovery): losing nothing between snapshots.
9. [Compaction](#stage-9-compaction): keeping the log and the history from growing forever.

## Stage 1 · A basic store

Alice logs in and we store her session with `set("session:alice", "token-8f2c")`. Later requests read it with `get`, and logging out deletes it. We start with the simplest thing that works: a dict and three methods.

```python
class KVStore:
    def __init__(self) -> None: ...
    def set(self, key: str, value: str) -> None: ...
    def get(self, key: str) -> str: ...       # KeyError if missing
    def delete(self, key: str) -> None: ...   # KeyError if missing
```

`set` overwrites whatever was there, and keys and values have to be strings or we raise `TypeError`. The only question worth thinking about is what `get` should do when the key isn't there. We could return `None`, or a sentinel string like `"NOT_FOUND"`. But what if someone stores that exact string? Then a missing key and a stored one look the same. So we raise `KeyError`, which is what a dict does anyway. `delete` raises it too.

That makes `delete` trivial. `del self._state[key]` already raises `KeyError` for a missing key, so there's nothing to check first. If `delete` returned `True` or `False` instead, we'd wrap the `del` in `try`/`except` rather than checking `key in self._state` first, because the check looks the key up twice.

That's the whole store, and it does the job until alice walks away without logging out. Her session should go away on its own.

## Stage 2 · Keys that expire

Now we want keys that expire. Alice's session should disappear 30 minutes after it was created, whether or not she logs out. The caller passes a `ttl` in seconds to `set`, and once that time passes the key should behave exactly like it was never set.

How do we know when a key has expired? We could store the TTL, but then we'd also need to know when the countdown started. It's simpler to store the deadline itself. So each key now maps to an `Entry` that holds the value and `expires_at = now + ttl`, and checking a key is a single comparison: it's expired once `now >= expires_at`.

```python
@dataclass
class Entry:
    value: str
    expires_at: float | None   # None means it never expires

class KVStore:
    def __init__(self, clock=time.monotonic) -> None: ...
    def set(self, key: str, value: str,
            ttl: float | None = None) -> None: ...
    def get(self, key: str) -> str: ...
        # if the entry is past its deadline
        # delete it and raise KeyError
    def delete(self, key: str) -> None: ...
        # KeyError if missing or expired
    def cleanup(self) -> int: ...
        # removes expired keys and returns how many
```

Where does `now` come from? We pass a clock into the constructor and default it to `time.monotonic`. We don't use `time.time` because the wall clock can jump backwards when the system corrects its time, and a key would live longer than it should. Passing the clock in also makes testing pleasant. A test hands in a fake clock and moves it forward by hand instead of sleeping.

A few rules fall out from here. Setting a key again replaces both its value and its deadline. `ttl` must be a number above zero, and we reject bools explicitly because `True` is an `int` in Python. An expired key raises `KeyError` from both `get` and `delete`, because to the caller it simply doesn't exist.

The interesting part is when an expired key actually leaves memory. The laziest answer is to do nothing until someone asks for it. When `get` finds a key past its deadline, it deletes the entry right there and raises `KeyError`. That's **lazy expiry**. It's our first answer to now or later: removing the key happens later, on the read that notices it, and until then the key just sits in memory.

<figure class="wide">
<svg class="fig" viewBox="0 0 640 195" role="img" aria-label="Timeline of one key. It is set at t=0 with a TTL of 5. get("a") at t=3 returns "1". At t=5 it expires but stays in memory. get("a") at t=6 deletes it and raises KeyError.">
<defs><marker id="kvA" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="60" y="40" class="dmono">t=0  set("a", "1", ttl=5)</text>
<line x1="60" y1="48" x2="60" y2="97" class="dedge" marker-end="url(#kvA)"/>
<text x="360" y="40" class="dmono" text-anchor="middle">t=5  expires_at</text>
<line x1="360" y1="48" x2="360" y2="124" class="dedge dash"/>
<rect x="60" y="100" width="300" height="24" class="node store"/>
<text x="210" y="116" class="dlabel" text-anchor="middle">live</text>
<rect x="360" y="100" width="220" height="24" class="node design"/>
<text x="470" y="116" class="dlabel" text-anchor="middle">expired but still in memory</text>
<text x="590" y="116" class="tick">time</text>
<line x1="240" y1="150" x2="240" y2="127" class="dedge" marker-end="url(#kvA)"/>
<text x="240" y="168" class="dmono" text-anchor="middle">t=3  get("a") → "1"</text>
<line x1="420" y1="150" x2="420" y2="127" class="dedge" marker-end="url(#kvA)"/>
<text x="440" y="168" class="dmono" text-anchor="middle">t=6  get("a") → KeyError</text>
<text x="440" y="184" class="elab" text-anchor="middle">the entry is deleted now</text>
</svg>
<figcaption>Lazy expiry. Nothing happens when the deadline passes at t=5. The entry is only removed when get("a") runs at t=6.</figcaption>
</figure>

But what about a key nobody ever reads again? With lazy expiry alone it stays in memory forever, and a store full of abandoned sessions just keeps growing. So we also need **active expiry**: a `cleanup` method that walks every entry and removes the expired ones. In stage 3 a background thread calls it on a timer.

Walking every entry is O(n), and we pay that on every call even when nothing has expired. Can we look only at the keys that are actually due? A min-heap gives us exactly that. If we keep `(expires_at, key)` pairs in a heap, the earliest deadline is always at index 0, so cleanup can pop until it reaches a deadline that hasn't passed yet and stop there. `set` pushes a pair whenever a key gets a TTL, and cleanup becomes:

```python
def cleanup(self) -> int:
    now, removed = self._clock(), 0
    while self._heap and self._heap[0][0] <= now:
        expires_at, key = heapq.heappop(self._heap)
        entry = self._state.get(key)
        if entry is not None and entry.expires_at == expires_at:
            del self._state[key]
            removed += 1
    return removed
```

Now cleanup costs O(k log n) for k expired keys and almost nothing when nothing is due. There's one catch, and that's what the `if` is for. A heap can't remove an arbitrary item, so when a key is overwritten its old pair stays behind, and the same happens when a key is deleted. When one of those stale pairs comes off the heap, the dict either doesn't have the key anymore or has it with a different deadline, so we skip it.

Look at what we did with those stale pairs. We didn't remove them from the heap when the key changed, we skipped them later when they came off. That's lazy expiry again, applied to the heap itself, and it shows up whenever a structure can't cheaply delete from the middle. It shows up in the next two systems as well: the [LRU cache](@/systems/lru-cache.md#stage-2-entries-that-expire) expires entries the same way, and the [rate limiter](@/systems/rate-limiter.md#stage-2-the-token-bucket) adds tokens lazily instead of on a timer.

So far one thread does everything. A real service has many.

## Stage 3 · Thread safety

Now lots of threads use the store at the same time, some reading `session:alice` while others write sessions of their own. Two threads changing the dict at once can corrupt it, and we also want a background thread running `cleanup` on a timer without making everyone else wait. When we're done with the store, `close` should stop that thread promptly.

The simplest correct design is one lock around everything. Each method takes the lock, does its work and releases it, so only one thread touches the dict at a time. We put this in a subclass that wraps each method, which means the logic from the first two stages doesn't change at all:

```python
class ThreadSafeKVStore(KVStore):
    def __init__(self, clock=time.monotonic, interval=1.0, sample=20):
        super().__init__(clock)
        self._lock = threading.RLock()  # guards all state
        self._sample = sample          # keys per sweep round
        self._interval = interval      # seconds between sweeps
        self._stop = threading.Event() # set by close()
        # the background thread that runs _run()
        self._sweeper = threading.Thread(target=self._run, daemon=True)
        self._sweeper.start()          # _run() starts running now

    def set(self, key, value, ttl=None):
        with self._lock:
            super().set(key, value, ttl)

    def get(self, key):
        with self._lock:
            return super().get(key)

    def delete(self, key):
        with self._lock:
            super().delete(key)
```

Let's walk through the constructor. `_lock` guards every read and write of `_state`. `_interval` is how many seconds the sweeper waits between sweeps, and `_sample` is how many random keys each sweep round checks. We'll get to that in a moment. `_stop` is a `threading.Event`, which is just a flag that one thread can set and other threads can wait on. `close` sets it to tell the sweeper to quit. `_sweeper` is the background thread itself. Creating the `Thread` doesn't run anything; `start()` is what launches `_run` on the new thread. `daemon=True` means the thread won't keep the program alive if someone forgets to call `close`.

Why an `RLock` and not a plain `Lock`? An `RLock` is a **reentrant lock**, which means the thread that already holds it can take it again. A plain `Lock` would deadlock there, because the thread ends up waiting for a lock it holds itself. With our subclass design that happens whenever a parent method calls `self.delete` or `self.set`. Python sends the call to our locked override while we're already holding the lock.

What about a read-write lock, so many `get`s can run in parallel? It sounds right, but `get` isn't really a read here. It deletes expired keys.

Now the sweeper. It waits on the event instead of calling `time.sleep`:

```python
    def _run(self):
        while not self._stop.wait(self._interval):
            self._sweep()

    def close(self):
        self._stop.set()
        self._sweeper.join()
```

`wait(interval)` sleeps for the interval and returns `False`, so the loop runs a sweep. When `close` sets the event, `wait` returns `True` immediately and the loop ends. With `time.sleep`, `close` would have to wait out whatever was left of the interval.

Now the sweep itself. The sweeper could call `cleanup` under the lock, but if many keys expire around the same time that one call holds the lock for a long while, and every `get` and `set` waits. Redis has a neat answer that keeps every hold short. Instead of finding every expired key, it samples:

1. Take the lock and pick 20 random keys that have a TTL.
2. Delete the ones that have expired and release the lock.
3. If more than a quarter of the sample was expired, there are probably many more, so go again right away. Otherwise wait for the next interval.

Each round holds the lock for just 20 keys, so callers barely notice it. The sweep doesn't remove every expired key, but it doesn't need to. Lazy expiry already hides expired keys from readers, and the quarter rule keeps the share of expired keys sitting in memory roughly bounded. The stop event is checked between rounds, so `close` never waits long either.

This is now or later in its most useful form: do a little now, often, instead of a lot at once. Sampling also gives us an approximate answer instead of an exact one, which turns out to be one of the best trades in systems. The [LRU cache](@/systems/lru-cache.md#stage-3-many-threads) meets it again when Redis evicts by sampling five keys.

Picking a random key needs a little support in Python, because a dict can't hand out a random key without walking it. So we keep the keys that have a TTL in a list, plus a dict from each key to its position in that list. A random pick is `random.choice` on the list. Removing a key swaps it with the last element and pops, so both are O(1).

Each call is now safe on its own. But some changes span several calls.

## Stage 4 · Nested transactions

When alice logs in on a new device, we want to write her new session and delete her old one together. If something fails halfway, she shouldn't end up logged in twice or not at all. A transaction groups writes so they all happen or none of them do. `begin` starts one, `commit` keeps its writes and `rollback` throws them away. Transactions can nest, so you can call `begin` again inside one, and while a transaction is open `get` sees its writes even though they aren't committed yet. Here's a trace that shows all of it:

```
set("a", "1")
begin()          # outer
set("a", "2")
  begin()        # inner
  delete("a")
  get("a")       -> KeyError
  rollback()     # undoes only the delete
get("a")         -> "2"
commit()         # a = "2" is now permanent
get("a")         -> "2"
```

The store starts with `a = "1"`. The outer transaction sets it to `"2"`. The inner one deletes it, so inside the inner transaction `a` is gone. Rolling back the inner transaction undoes only the delete, so `a` is `"2"` again, and committing the outer one makes that permanent. `commit` or `rollback` with no transaction open raises `NoTransaction`, because silently doing nothing would hide a bug in the caller.

So where do uncommitted writes live? Everything else depends on this, and there are three standard answers.

The simplest is a **full copy**. `begin` copies the whole store and writes go to the copy. `commit` keeps it and `rollback` throws it away. That's easy to get right, but `begin` is O(n). A store with a million keys copies a million entries just to start a transaction.

An **undo log** makes `begin` free. Writes go straight into the store, and before each one we note the value it replaced. `rollback` walks those notes backwards and puts the old values back. The trouble is that uncommitted values sit in the shared store the whole time, so other threads can read writes that might still be rolled back.

**Diff layers** avoid both problems. Each transaction keeps its changes in its own small dict, and the store isn't touched until the very end. In now-or-later terms, the undo log applies writes now and pays later if there's a rollback, while diff layers hold writes back and apply them later, all at once, on commit.

<figure class="wide">
<svg class="fig" viewBox="0 0 640 225" role="img" aria-label="Three ways to represent nested transactions, each shown right after the inner delete in the example. Full copy keeps a full copy of the state per transaction. Undo log keeps one state plus the old value of each key per transaction. Diff layers keep the base plus one dict of changes per transaction.">
<text x="107" y="24" class="colhead" text-anchor="middle">FULL COPY</text>
<rect x="17" y="44" width="180" height="36" class="node store"/>
<text x="29" y="67" class="dmono">{}</text>
<text x="187" y="67" class="nline" text-anchor="end">copy 2</text>
<rect x="17" y="88" width="180" height="36" class="node"/>
<text x="29" y="111" class="dmono">{a: 2}</text>
<text x="187" y="111" class="nline" text-anchor="end">copy 1</text>
<rect x="17" y="132" width="180" height="36" class="node"/>
<text x="29" y="155" class="dmono">{a: 1}</text>
<text x="187" y="155" class="nline" text-anchor="end">base</text>
<text x="107" y="196" class="elab" text-anchor="middle">begin copies everything</text>
<text x="107" y="212" class="elab" text-anchor="middle">rollback drops the top copy</text>
<text x="320" y="24" class="colhead" text-anchor="middle">UNDO LOG</text>
<rect x="230" y="44" width="180" height="36" class="node design"/>
<text x="242" y="67" class="dmono">a was 2</text>
<text x="400" y="67" class="nline" text-anchor="end">txn 2</text>
<rect x="230" y="88" width="180" height="36" class="node design"/>
<text x="242" y="111" class="dmono">a was 1</text>
<text x="400" y="111" class="nline" text-anchor="end">txn 1</text>
<rect x="230" y="132" width="180" height="36" class="node store"/>
<text x="242" y="155" class="dmono">{}</text>
<text x="400" y="155" class="nline" text-anchor="end">state</text>
<text x="320" y="196" class="elab" text-anchor="middle">writes go straight to the state</text>
<text x="320" y="212" class="elab" text-anchor="middle">rollback replays the log</text>
<text x="533" y="24" class="colhead" text-anchor="middle">DIFF LAYERS</text>
<rect x="443" y="44" width="180" height="36" class="node store"/>
<text x="455" y="67" class="dmono">{a: ✕}</text>
<text x="613" y="67" class="nline" text-anchor="end">layer 2</text>
<rect x="443" y="88" width="180" height="36" class="node"/>
<text x="455" y="111" class="dmono">{a: 2}</text>
<text x="613" y="111" class="nline" text-anchor="end">layer 1</text>
<rect x="443" y="132" width="180" height="36" class="node"/>
<text x="455" y="155" class="dmono">{a: 1}</text>
<text x="613" y="155" class="nline" text-anchor="end">base</text>
<text x="533" y="196" class="elab" text-anchor="middle">reads walk down the layers</text>
<text x="533" y="212" class="elab" text-anchor="middle">rollback drops the top layer</text>
</svg>
<figcaption>The three options right after delete("a") in the inner transaction of the example. The highlighted box is where get("a") looks first. ✕ is a tombstone which is explained below.</figcaption>
</figure>

We'll use diff layers. So how do they actually work?

Each thread keeps a stack of dicts, separate from the store. We call each dict a **layer**, and every open transaction owns one. A layer holds only the keys its transaction wrote, mapped to their new `Entry`. Keys the transaction never touched aren't in it at all. Committed data lives only in the store, and it's easiest to think of the store as the base layer at the bottom of the stack.

When the outer transaction calls `begin`, we push an empty layer: layer 1. When the inner transaction calls `begin`, we push layer 2 on top of it. Writes always go into the top layer, because the top layer belongs to the innermost transaction.

How does a read see uncommitted changes? It starts at the top layer and walks down. The first layer that has the key answers, and if none of them do, we read the base layer. That's how the inner transaction sees its own writes and its parent's too.

Rollback pops the top layer, and its writes are simply gone. Commit merges the top layer into the one below it. Committing layer 2 merges it into layer 1. Committing layer 1 merges it into the base layer, and only at that moment can other threads see the writes. An inner commit can't write to the store directly, because the outer transaction might still roll back.

Here's the trace again, one step at a time:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 234" role="img" aria-label="Four steps of the trace. After begin and set a=2 the stack is the store with a=1 and layer 1 with a=2, and get a returns 2. After the inner begin and delete a there is also layer 2 with a tombstone, and get a raises KeyError. After rollback layer 2 is gone and get a returns 2 again. After commit layer 1 has been merged into the store, which now holds a=2.">
<text x="70" y="20" class="dmono" text-anchor="middle">1. begin()</text>
<text x="70" y="36" class="dmono" text-anchor="middle">set("a", "2")</text>
<text x="230" y="20" class="dmono" text-anchor="middle">2. begin()</text>
<text x="230" y="36" class="dmono" text-anchor="middle">delete("a")</text>
<text x="390" y="20" class="dmono" text-anchor="middle">3. rollback()</text>
<text x="550" y="20" class="dmono" text-anchor="middle">4. commit()</text>
<g transform="translate(0,-56)">
<rect x="0" y="156" width="140" height="34" class="node design"/><text x="10" y="177" class="dmono">{a: 2}</text><text x="130" y="177" class="nline" text-anchor="end">layer 1</text>
<rect x="0" y="200" width="140" height="34" class="node store"/><text x="10" y="221" class="dmono">{a: 1}</text><text x="130" y="221" class="nline" text-anchor="end">store</text>
<rect x="160" y="112" width="140" height="34" class="node design"/><text x="170" y="133" class="dmono">{a: ✕}</text><text x="290" y="133" class="nline" text-anchor="end">layer 2</text>
<rect x="160" y="156" width="140" height="34" class="node design"/><text x="170" y="177" class="dmono">{a: 2}</text><text x="290" y="177" class="nline" text-anchor="end">layer 1</text>
<rect x="160" y="200" width="140" height="34" class="node store"/><text x="170" y="221" class="dmono">{a: 1}</text><text x="290" y="221" class="nline" text-anchor="end">store</text>
<rect x="320" y="156" width="140" height="34" class="node design"/><text x="330" y="177" class="dmono">{a: 2}</text><text x="450" y="177" class="nline" text-anchor="end">layer 1</text>
<rect x="320" y="200" width="140" height="34" class="node store"/><text x="330" y="221" class="dmono">{a: 1}</text><text x="450" y="221" class="nline" text-anchor="end">store</text>
<rect x="480" y="200" width="140" height="34" class="node store"/><text x="490" y="221" class="dmono">{a: 2}</text><text x="610" y="221" class="nline" text-anchor="end">store</text>
<text x="70" y="258" class="dmono" text-anchor="middle">get("a") → "2"</text>
<text x="70" y="274" class="elab" text-anchor="middle">found in layer 1</text>
<text x="230" y="258" class="dmono" text-anchor="middle">get("a") → KeyError</text>
<text x="230" y="274" class="elab" text-anchor="middle">tombstone in layer 2</text>
<text x="390" y="258" class="dmono" text-anchor="middle">get("a") → "2"</text>
<text x="390" y="274" class="elab" text-anchor="middle">layer 2 is gone</text>
<text x="550" y="258" class="dmono" text-anchor="middle">get("a") → "2"</text>
<text x="550" y="274" class="elab" text-anchor="middle">merged into the store</text>
</g>
</svg>
<figcaption>One thread's stack after each step. Dashed boxes are uncommitted layers and the solid box is the base layer, the store itself. Layer 1 belongs to the outer transaction and layer 2 to the inner one. A read starts at the top box and goes down until a box has the key.</figcaption>
</figure>

What about deletes? Say the base layer has `a = "1"` and a transaction deletes `a`. We can't remove it from the base layer, because the transaction might roll back. But if we do nothing, a read walks down, doesn't find `a` in the transaction's layer and returns `"1"` from the base layer. So the delete writes a marker called a **tombstone** into the top layer. A read that finds a tombstone stops right there and raises `KeyError`. When the outermost commit merges a tombstone into the base layer, it deletes the key.

What happens with threads? If all threads shared one stack, thread A's `begin` would sweep thread B's writes into A's transaction. So the stack lives in a `threading.local`, which gives each thread its own. That has a nice side effect: writes into a layer don't need the lock, because no other thread can see that layer. Only the outermost commit takes the lock, and it merges the whole layer at once, so other threads see all of the transaction or none of it.

And TTL? Layer entries carry their own `expires_at`, just like entries in the base layer. A key that expires during a transaction reads as missing. If the transaction rolls back, the base layer still has the original entry with its original deadline. The sweeper only cleans the base layer, since the other layers belong to other threads.

```python
TOMBSTONE = object()

class NoTransaction(Exception): ...

class TxnKVStore(ThreadSafeKVStore):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self._local = threading.local()

    def _layers(self) -> list[dict]:
        # every thread sees its own .layers, created on first use
        if not hasattr(self._local, "layers"):
            self._local.layers = []
        return self._local.layers

    def begin(self):
        self._layers().append({})

    def rollback(self):
        layers = self._layers()
        if not layers:
            raise NoTransaction()
        layers.pop()

    def get(self, key):
        for layer in reversed(self._layers()):
            if key in layer:
                entry = layer[key]
                if entry is TOMBSTONE or self._expired(entry):
                    raise KeyError(key)
                return entry.value
        return super().get(key)        # the base layer, under the lock

    def set(self, key, value, ttl=None):
        layers = self._layers()
        if not layers:
            return super().set(key, value, ttl)
        layers[-1][key] = Entry(value, self._deadline(ttl))

    def delete(self, key):
        layers = self._layers()
        if not layers:
            return super().delete(key)
        self.get(key)                  # KeyError if it isn't visible
        layers[-1][key] = TOMBSTONE

    def commit(self):
        layers = self._layers()
        if not layers:
            raise NoTransaction()
        top = layers.pop()
        if layers:                     # inner: merge into the parent
            layers[-1].update(top)
            return
        with self._lock:               # outer: apply to the base layer
            for key, entry in top.items():
                if entry is TOMBSTONE:
                    self._state.pop(key, None)
                else:
                    self._state[key] = entry
```

`_layers` is where `.layers` comes from. A `threading.local` object looks like an ordinary object, but every thread that touches it sees its own set of attributes. When thread A sets `self._local.layers`, thread B still finds no `layers` attribute there at all. That's also why we can't create the list in `__init__`: only the thread that built the store would ever see it. So `_layers` creates an empty list the first time each thread asks for one.

`get` is the walk from the diagram, written out. It goes through the layers from the top, and the first layer that has the key decides. A tombstone or an expired entry means `KeyError`, and anything else is the answer. If no layer has the key, it falls back to the parent's `get`, which reads the base layer under the lock.

`set` and `delete` only differ from the earlier stages when a transaction is open. `set` writes a fresh `Entry` into the top layer, where `_deadline(ttl)` is the `now + ttl` from stage 2 after the same validation. `delete` calls `get` first, so deleting a key the transaction can't see raises `KeyError` just like it does outside a transaction. Then it writes the tombstone.

`commit` is where the two kinds of commit split. An inner commit merges with `dict.update`, which has exactly the semantics we want: anything the inner transaction wrote, tombstones included, replaces whatever the parent had for that key. The outer commit is the only place that takes the lock. It applies the whole layer in one go and turns tombstones into real deletes.

`begin`, `rollback` and writes are O(1). A read is O(d), where d is the number of open transactions, and a commit is proportional to the size of the layer it merges.

One thing is still open. If two threads commit writes to the same key, the last commit wins. Catching that conflict takes optimistic concurrency control: a transaction remembers the version of every key it read and refuses to commit if any of them changed in the meantime. We'll leave that out here.

Tombstones will keep coming back. Whenever a delete has to be remembered rather than done, because something might still need the old value, we write a marker instead. Stage 6 writes tombstones into version lists, stage 8 writes deletes into the log, and stage 9 is where we finally get to throw them away.

Next, reading many keys at once.

## Stage 5 · Prefix and filtered scans

Say keys are named like `session:alice` and `session:bob`, and we want every session. A scan returns the keys that start with a prefix, in sorted order. It can filter on the value with `where`, cap the results with `limit` and resume from the previous page with `start_after`. Expired keys are skipped, and inside a transaction a scan sees the transaction's writes like any other read.

```python
def scan(self, prefix: str = "", where=None, limit: int | None = None,
         start_after: str | None = None) -> list[tuple[str, str]]: ...
```

The problem is that a dict has no order. The first version can just sort every key on each scan. That's O(n log n) per call, which is fine while the store is small.

Can we avoid sorting every time? If we keep a sorted list of keys next to the dict, yes. `set` inserts a new key in its place with `bisect.insort`, and `delete` finds and removes it with `bisect`. In sorted order every key with the same prefix sits in one contiguous run, so a scan only has to find where the run starts and walk until it ends:

```python
def scan(self, prefix="", where=None, limit=None, start_after=None):
    out = []
    with self._lock:
        keys = self._keys
        if start_after is not None and start_after >= prefix:
            i = bisect.bisect_right(keys, start_after)
        else:
            i = bisect.bisect_left(keys, prefix)
        while i < len(keys) and keys[i].startswith(prefix):
            key, entry = keys[i], self._state[keys[i]]
            i += 1
            if self._expired(entry):
                continue
            if where is None or where(entry.value):
                out.append((key, entry.value))
                if len(out) == limit:
                    break
    return out
```

`bisect_left` finds the first key that isn't smaller than the prefix, and the loop stops at the first key that doesn't start with it. That's O(log n + k) for k keys walked. When a page passes `start_after`, we use `bisect_right` instead, which lands just past that key, so the next page starts with the key after it. The `where` filter runs during the walk and `limit` stops it early.

Expired keys are skipped but not deleted during the walk, because deleting from `keys` while we walk it would shift every index after it. The flip side is that every other path that removes a key has to remove it from `_keys` too: `delete`, lazy expiry in `get` and the sweeper. Otherwise a scan would trip over a key that's no longer in the dict.

Isn't inserting into a list O(n)? It is, because everything after the new key shifts over by one. In practice that shift is a single fast memory move, and it stays quick well into millions of keys. If it ever became a problem, a skip list or a B-tree would make inserts O(log n), at the cost of a lot more code.

This is now or later pointing the other way. Expiry moved work out of the write path, and here we move work into it, paying a little on every `set` so every scan is cheap. Which side wins depends on which operation happens more often and which one somebody is waiting on.

Inside a transaction the scan also has to include keys from the layers. Layers are small, so we sort their keys and walk them alongside the base layer's sorted list, the way the merge step of merge sort walks two sorted lists. When both have a key the layer wins, and a tombstone hides it.

While the walk runs we hold the lock, so a scan sees the store at a single moment. That's a problem for a scan over millions of keys, because writers wait the whole time. Paging fixes it: each page takes the lock separately. The trade-off is that a later page can include writes made after an earlier page was returned.

A scan answers what's in the store now. Sometimes we want to know what was in it before.

## Stage 6 · Point-in-time reads

So far, overwriting a key destroys its old value. Now we want to ask what a key held at some earlier moment, like what `session:alice` was at 12:00:

```python
def get(self, key: str, at: float | None = None) -> str: ...
```

If we want old values, we can't overwrite anymore. Instead each key keeps a list of versions, and every write appends to it. A `set` appends the new entry with the time of the write, and a `delete` appends a tombstone:

```python
@dataclass
class Version:
    ts: float
    entry: Entry | object   # Entry or TOMBSTONE

self._state: dict[str, list[Version]]
```

Since time only moves forward, new versions always land at the end, so each list stays sorted by timestamp and an append is O(1). To read at time `t`, we binary search for the last version written at or before `t`. If that version is a tombstone, or it had already expired at `t`, the key didn't exist then and we raise `KeyError`. A plain `get` just reads the last version.

```python
def get(self, key, at=None):
    versions = self._state[key]     # KeyError if never written
    if at is None:
        v, t = versions[-1], self._clock()
    else:
        i = bisect.bisect_right(versions, at, key=lambda v: v.ts)
        if i == 0:
            raise KeyError(key)     # first written after `at`
        v, t = versions[i - 1], at
    e = v.entry
    expired = e is not TOMBSTONE and e.expires_at is not None \
        and t >= e.expires_at
    if e is TOMBSTONE or expired:
        raise KeyError(key)
    return e.value
```

`bisect_right` with `key=` (Python 3.10 and later) returns the position just after the last version with `ts <= at`, so the version we want sits one step before it. If that position is 0, every version was written after `at` and the key didn't exist yet. The expiry check uses `t`, which is the time we're reading at, so a key that was live at 12:00 still reads fine at 12:00 even if it has expired since.

Notice that `get` no longer deletes anything. Lazy expiry used to throw an expired key away, but now its history still matters to reads in the past. Removing old versions becomes compaction's job in stage 9.

A version list is a log of every write to one key. Keep that picture in mind, because stage 8 builds the same thing for the whole store.

<figure class="wide">
<svg class="fig" viewBox="0 0 640 160" role="img" aria-label="Version list of key a with versions at t=1, 4, 7 and 9. The version at t=7 is a tombstone. A read at t=5 bisects to the version at t=4 and returns 2.">
<defs><marker id="kvD" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="0" y="75" class="dlabel strong">versions of a</text>
<line x1="120" y1="70" x2="620" y2="70" class="dedge" marker-end="url(#kvD)"/>
<rect x="148" y="56" width="44" height="28" class="node"/>
<text x="170" y="74" class="dmono" text-anchor="middle">1</text>
<text x="170" y="104" class="tick" text-anchor="middle">t=1</text>
<rect x="298" y="56" width="44" height="28" class="node store"/>
<text x="320" y="74" class="dmono" text-anchor="middle">2</text>
<text x="320" y="104" class="tick" text-anchor="middle">t=4</text>
<rect x="448" y="56" width="44" height="28" class="node design"/>
<text x="470" y="74" class="dmono" text-anchor="middle">✕</text>
<text x="470" y="104" class="tick" text-anchor="middle">t=7</text>
<rect x="548" y="56" width="44" height="28" class="node"/>
<text x="570" y="74" class="dmono" text-anchor="middle">3</text>
<text x="570" y="104" class="tick" text-anchor="middle">t=9</text>
<line x1="380" y1="38" x2="380" y2="116" class="dedge dash"/>
<text x="380" y="30" class="dmono" text-anchor="middle">get("a", at=5)</text>
<text x="380" y="140" class="elab" text-anchor="middle">bisect finds the last version at or before t=5 and returns "2"</text>
</svg>
<figcaption>The version list of key a. A read at t=8 would land on the tombstone and raise KeyError.</figcaption>
</figure>

History changes the clock. Up to now we used `time.monotonic`, but timestamps are now values callers pass in, and in stage 8 they have to mean the same thing after a restart. A monotonic clock starts over from an arbitrary point every time the machine boots, so we switch to `time.time`. The wall clock can move backwards, though, so each write uses the larger of the current time and the previous timestamp. That keeps every version list sorted:

```python
def _now(self) -> float:
    self._last_ts = max(self._clock(), self._last_ts)
    return self._last_ts
```

What about transactions? Every write in a commit gets the same timestamp. That way a read at any time sees all of a transaction or none of it, never half.

And we can't keep every version forever, or memory grows without limit. So we keep history for a fixed window, say an hour, and a read further back than that raises an error. Stage 9 cleans up the old versions.

Everything so far still lives only in memory. If the process dies, alice's session dies with it.

## Stage 7 · Snapshot and restore

Everything so far disappears when the process exits, alice's session included. A snapshot writes the store to a file, and restore reads it back:

```python
def snapshot(self, path: str) -> None: ...
def restore(self, path: str) -> None: ...
```

What goes in a snapshot? The latest committed value and deadline of every live key, plus the sequence number of the last write it includes. That number matters in stage 8. We leave out history and open transactions. The format is JSON lines, with a header that holds a format version and that sequence number. A production format would also add a checksum so restore can reject a damaged file. Pickle would be less code, but loading a pickle can run arbitrary code, so a corrupted or tampered snapshot would become a security hole.

How do we take a snapshot without freezing the store? Writing a million entries to disk takes a while, and we can't hold the lock that long. So we hold it just long enough to make a shallow copy of the dict, which only copies references and is fast. Then we release the lock and write the copy at our own pace. Redis goes a step further and forks the process. The child writes out a frozen view of memory while the parent keeps serving, and the operating system copies a memory page only when the parent changes it.

It's the sweeper's move again: hold the lock only for the cheap part. Copying references is the work that has to happen now, and writing to disk is the work that can happen later.

What if we crash halfway through writing? If we were writing over the old snapshot, we'd be left with a file that's half old and half new, and no good snapshot at all. So we never write over it:

1. Write everything to `snapshot.tmp`.
2. `fsync` the file so its bytes are really on disk.
3. `os.replace` it over the old snapshot. A rename is atomic, so the path always points to a complete file, old or new.
4. `fsync` the directory so the rename itself survives a crash.

Here's all of it, starting with the quick copy under the lock:

```python
def snapshot(self, path):
    with self._lock:
        items = list(self._live_items())   # (key, Entry) pairs
        seq = self._seq
    tmp = path + ".tmp"
    with open(tmp, "w") as f:
        f.write(json.dumps({"version": 1, "seq": seq}) + "\n")
        for key, e in items:
            f.write(json.dumps([key, e.value, e.expires_at]) + "\n")
        f.flush()
        os.fsync(f.fileno())
    os.replace(tmp, path)
    dir_fd = os.open(os.path.dirname(path) or ".", os.O_RDONLY)
    try:
        os.fsync(dir_fd)
    finally:
        os.close(dir_fd)
```

`f.flush()` comes before `os.fsync` because Python keeps its own buffer in front of the operating system's. `flush` hands our bytes to the OS, and `fsync` makes the OS write them to the disk. Skip the flush and `fsync` can return with part of the snapshot still sitting in Python's buffer.

Restore reads the file into a fresh dict, drops keys whose deadline passed while the process was down, and swaps the dict in under the lock:

```python
def restore(self, path):
    with open(path) as f:
        header = json.loads(f.readline())
        now, state = time.time(), {}
        for line in f:
            key, value, expires_at = json.loads(line)
            if expires_at is None or expires_at > now:
                state[key] = Entry(value, expires_at)
    with self._lock:
        self._state, self._seq = state, header["seq"]
```

All the slow reading and parsing happens before we take the lock, so the store keeps serving the old state until the single swap at the end. With stage 6 in place each restored key simply starts with a history of one version. Deadlines are stored as wall clock times, which is the other reason we switched to `time.time`. A session with ten seconds left that spends a minute on disk comes back already expired, which is exactly right.

A snapshot is only as fresh as the last time we took one.

## Stage 8 · Write-ahead log and crash recovery

Say we snapshot every five minutes. A crash can still lose up to five minutes of writes, so if alice logged in four minutes after the last snapshot, a crash logs her out. A **write-ahead log** closes that gap. Before a write changes anything in memory, we append a record of it to a log file. After a crash we load the last snapshot and replay the log on top of it, and every write that made it into the log comes back.

```python
class DurableKVStore(TxnKVStore):
    def __init__(self, dir: str, fsync: str = "always", ...): ...
    def _append(self, record: dict) -> None: ...
        # write the record then fsync depending on the policy
    def _recover(self) -> None: ...
```

How do we know where in the log to start replaying? Every record gets a sequence number that goes up by one with each write, and the snapshot remembers the last sequence number it contains. So recovery goes like this:

1. Load the newest snapshot and note its last sequence number.
2. Replay every log record with a higher number, in order.
3. Cut off a torn record at the end, if there is one.
4. Open the log for new appends.

<figure class="wide">
<svg class="fig" viewBox="0 0 640 130" role="img" aria-label="Recovery. Load the snapshot taken at seq 120. In the WAL skip records 118 to 120 because the snapshot has them. Replay 121 to 125 in order. The last record is torn and gets truncated.">
<text x="75" y="40" class="dlabel strong" text-anchor="middle">snapshot</text>
<rect x="0" y="56" width="150" height="36" class="node store"/>
<text x="75" y="78" class="dmono" text-anchor="middle">up to seq 120</text>
<text x="75" y="112" class="elab" text-anchor="middle">load first</text>
<text x="190" y="40" class="dlabel strong">WAL</text>
<g style="opacity:.45">
<rect x="190" y="56" width="40" height="36" class="node"/><text x="210" y="78" class="dmono" text-anchor="middle">118</text>
<rect x="234" y="56" width="40" height="36" class="node"/><text x="254" y="78" class="dmono" text-anchor="middle">119</text>
<rect x="278" y="56" width="40" height="36" class="node"/><text x="298" y="78" class="dmono" text-anchor="middle">120</text>
</g>
<rect x="322" y="56" width="40" height="36" class="node store"/><text x="342" y="78" class="dmono" text-anchor="middle">121</text>
<rect x="366" y="56" width="40" height="36" class="node store"/><text x="386" y="78" class="dmono" text-anchor="middle">122</text>
<rect x="410" y="56" width="40" height="36" class="node store"/><text x="430" y="78" class="dmono" text-anchor="middle">123</text>
<rect x="454" y="56" width="40" height="36" class="node store"/><text x="474" y="78" class="dmono" text-anchor="middle">124</text>
<rect x="498" y="56" width="40" height="36" class="node store"/><text x="518" y="78" class="dmono" text-anchor="middle">125</text>
<rect x="542" y="56" width="40" height="36" class="node design"/><text x="562" y="78" class="dmono" text-anchor="middle">✕</text>
<text x="254" y="112" class="elab" text-anchor="middle">skip, in snapshot</text>
<text x="430" y="112" class="elab" text-anchor="middle">replay in order</text>
<text x="580" y="112" class="elab" text-anchor="middle">torn, truncate</text>
</svg>
<figcaption>Recovery loads the snapshot and then replays every log record after its sequence number.</figcaption>
</figure>

What's a torn record? The crash can happen in the middle of appending one, which leaves half a record at the end of the file. To spot it, we write each record as its length, then a CRC32 checksum, then the data. A record whose length runs past the end of the file, or whose checksum doesn't match, must be the one we were writing when we died. Only the last record can be torn, since everything before it was fully written, so recovery cuts the log there and carries on. Here's how a record goes in and how recovery reads them back:

```python
HEADER = struct.Struct(">II")    # payload length, CRC32

def _append(self, record: dict) -> None:
    payload = json.dumps(record).encode()
    self._log.write(HEADER.pack(len(payload), zlib.crc32(payload)))
    self._log.write(payload)
    if self._fsync == "always":
        self._log.flush()
        os.fsync(self._log.fileno())

def read_log(f):
    records, good_end = [], 0
    while True:
        header = f.read(HEADER.size)
        if len(header) < HEADER.size:
            break                        # end of file or a torn header
        length, crc = HEADER.unpack(header)
        payload = f.read(length)
        if len(payload) < length or zlib.crc32(payload) != crc:
            break                        # torn record
        records.append(json.loads(payload))
        good_end = f.tell()
    return records, good_end
```

The header is two 4-byte unsigned integers in big-endian order, which is what `">II"` means to `struct`. `read_log` stops at the first record it can't fully trust and returns `good_end`, the byte offset just after the last good record. Recovery calls `f.truncate(good_end)` so the next append starts on a clean boundary, then replays every record whose `seq` is above the snapshot's.

Transactions get logged as one record when the outermost commit happens, something like `{"seq": 42, "ops": [["set", "a", "2", null], ["delete", "b"]]}`. That way recovery replays a whole transaction or none of it, and a rolled back transaction never reaches the log at all. The log is stage 6's version list turned sideways: instead of one list per key, it's one list for the whole store, in the order the writes happened. Expiry doesn't need logging either. A replayed `set` brings back the same absolute deadline, so the key expires at the same moment it would have anyway.

When does a record actually reach the disk? Writing to a file only hands the bytes to the operating system, which keeps them in memory for a while. `fsync` forces them onto the disk, and it's slow, so we let the user choose how often it happens. `always` fsyncs before acknowledging each write and never loses an acknowledged write. `batch` fsyncs every few milliseconds and can lose that window. `never` leaves it to the operating system and can lose several seconds.

`always` sounds expensive with many threads writing, but it doesn't have to be. With **group commit**, threads append their records and then one of them runs a single fsync that covers every record appended since the last one, while the others wait for it. One fsync acknowledges many writes. It's the sweeper's idea seen from the other side. There we split one long job into many short ones so nobody waits long. Here we merge many short fsyncs into one so the disk isn't asked a thousand times.

Finally, the log can't grow forever. After each snapshot we start a new log file. The older files only contain records the snapshot already has, so we delete them.

Snapshots and the log make the store durable, but they leave two things growing.

## Stage 9 · Compaction

Two things still grow without limit: the log, which gets longer with every write, and the version history from stage 6, which grows with every change. Compaction keeps both in check:

```python
def compact(self) -> None: ...
    # snapshot if the log is too big, then prune old versions
```

Stage 8 already did most of the work for the log, because a snapshot followed by deleting old log files is compaction. The only question left is when to do it. A simple rule is to snapshot once the log is twice the size of the last snapshot, so the log never costs much more space than the data itself.

History is trickier. We want to drop versions older than the retention window, but not all of them. Say the window starts at 12:00 and `session:alice` was last set at 11:50. A read at 12:00 needs that 11:50 version, because it's still the current value at 12:00. So we keep the newest version at or before the start of the window and drop everything older:

```python
def prune(versions: list[Version], horizon: float) -> list[Version]:
    i = bisect.bisect_right(versions, horizon, key=lambda v: v.ts)
    if i == 0:
        return versions          # nothing is old enough to drop
    kept = versions[i - 1:]
    if kept[0].entry is TOMBSTONE:
        kept = kept[1:]          # a read there finds nothing anyway
    return kept                  # empty means drop the key
```

The same `bisect_right` from stage 6 finds the boundary, and `versions[i - 1:]` keeps the version that was current at the horizon plus everything newer. The tombstone line is a small trick. A tombstone at the boundary can go too, because a read that finds no version at all raises `KeyError`, exactly like a read that lands on a tombstone. If that leaves the list empty, the key goes away entirely.

Compaction runs in the background and works in small batches, so it never holds the lock for long.

Redis compacts its log differently, with what it calls an **AOF rewrite**. It writes a brand new log holding the shortest list of commands that rebuilds the current data. Writes that arrive while it works go to the old log and to a buffer in memory. When the new log is ready, the buffer is appended to it and the new log replaces the old one in a single atomic rename. That buffer is the diff layer from stage 4 in a new role. Writes go to the side while the base is rebuilt, and get merged in at the end in one atomic step. Stores that keep their data on disk as logs, like Bitcask and LSM trees, compact on the same idea: merge old files and keep only the latest version of each key. Merging sorted files is the same walk as stage 5's merge of a transaction's layers with the base.

## The whole design

Put together, each thread keeps its own transaction layers, the store holds version lists and a sorted key list under one lock, and work in the background keeps it healthy:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 236" role="img" aria-label="Threads, each with their own transaction layers, commit into the store. The store holds version lists, sorted keys and the keys with a TTL under one lock. A sweeper thread samples keys, writes are appended to the write-ahead log, and snapshots copy the store and write it to disk.">
<defs><marker id="kw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="96" width="120" height="50" class="node"/><text x="60" y="116" class="dmono" text-anchor="middle">threads</text><text x="60" y="134" class="nline sm" text-anchor="middle">own txn layers</text>
<rect x="190" y="60" width="220" height="122" class="node store"/>
<text x="300" y="84" class="ntitle sm" text-anchor="middle">store · one RLock</text>
<rect x="206" y="98" width="188" height="20" class="node design"/><text x="300" y="112" class="nline sm" text-anchor="middle">key → version list</text>
<rect x="206" y="124" width="188" height="20" class="node design"/><text x="300" y="138" class="nline sm" text-anchor="middle">sorted keys</text>
<rect x="206" y="150" width="188" height="20" class="node design"/><text x="300" y="164" class="nline sm" text-anchor="middle">keys with a TTL</text>
<line x1="122" y1="121" x2="186" y2="121" class="dedge" marker-end="url(#kw)"/>
<text x="154" y="113" class="elab" text-anchor="middle">commit</text>
<rect x="476" y="14" width="156" height="36" class="node design"/><text x="554" y="37" class="dmono" text-anchor="middle">sweeper thread</text>
<line x1="474" y1="40" x2="414" y2="72" class="dedge dash" marker-end="url(#kw)"/>
<text x="436" y="44" class="elab" text-anchor="end">samples 20 keys</text>
<rect x="476" y="104" width="156" height="36" class="node"/><text x="554" y="127" class="dmono" text-anchor="middle">write-ahead log</text>
<line x1="412" y1="122" x2="472" y2="122" class="dedge" marker-end="url(#kw)"/>
<text x="442" y="114" class="elab" text-anchor="middle">append</text>
<rect x="476" y="188" width="156" height="36" class="node"/><text x="554" y="211" class="dmono" text-anchor="middle">snapshot</text>
<line x1="412" y1="170" x2="472" y2="200" class="dedge" marker-end="url(#kw)"/>
<text x="424" y="212" class="elab" text-anchor="end">copy, then write</text>
</svg>
<figcaption>The whole store. Uncommitted writes stay in each thread&#39;s layers, committed ones go to the store and the log, and the sweeper, snapshots and compaction run in the background with short lock holds.</figcaption>
</figure>

Almost every decision along the way was about when to do the work:

| Work | When | What it buys | What it costs |
|---|---|---|---|
| Removing expired keys | on read, plus a sampled sweep | no timer per key, short lock holds | expired keys sit in memory a while |
| Transaction writes | held in a layer until commit | free rollback, nobody sees uncommitted data | reads walk the layers |
| Keeping keys sorted | at every write | scans in O(log n + k) | each new key shifts the list |
| Old values | kept at write, pruned later | reads in the past | memory until compaction |
| Snapshot | copy now, write later | the lock is held only for the copy | writes after the copy wait for the next one |
| Durability | log append now, fsync by policy | no acknowledged write lost | writes wait for the disk, eased by group commit |
| Log and history cleanup | later, in batches | both stay bounded | background work and disk I/O |

Each row keeps the caller's path short and pushes the rest to a moment when nobody is waiting, with one exception. Sorted keys move work onto writes, because scans are what someone is waiting on. Which side to pick always comes down to who is waiting, and for how long.

## What we left out

When two transactions write the same key, the last commit wins. Catching that conflict takes optimistic concurrency, as stage 4 sketched. Keeping a second copy of the store on another machine is replication, and the log from stage 8 gets us most of the way there, since a replica can replay the same records in the same order. Data bigger than memory needs the data itself to live on disk, which is what Bitcask and LSM trees do. And a store other processes can talk to needs a network protocol, like Redis's RESP.

## Further reading

- [EXPIRE](https://redis.io/docs/latest/commands/expire/), Redis docs. How Redis expires keys, including the sampling sweep from stage 3.
- [Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/), Redis docs. Snapshots by forking, the append-only file and its rewrite.
- [Files are hard](https://danluu.com/file-consistency/), Dan Luu. Why fsync and rename are much harder to get right than they look.
- [Write-Ahead Logging](https://www.postgresql.org/docs/current/wal-intro.html), PostgreSQL docs. The idea from stage 8 in a real database, in one page.
- [Bitcask](https://riak.com/assets/bitcask-intro.pdf), Sheehy and Smith. A key-value store that is just a log on disk with a hash table in memory, compacted by merging.
- [How Postgres makes transactions atomic](https://brandur.org/postgres-atomicity), Brandur. Versions and visibility in a real database.
- [Designing Data-Intensive Applications](https://dataintensive.net/), Kleppmann. Chapter 3 covers logs, LSM trees and B-trees.
