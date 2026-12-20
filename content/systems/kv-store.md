+++
title = "KV Store"
description = "How a key-value store can live in memory and still survive a crash."
weight = 1

[extra]
subtitle = "How a key-value store can live in memory and still survive a crash."
status = "9 stages"
+++

A key-value store maps keys to values, like a dict. Web services often keep one for login sessions. When Alice logs in, the service stores `session:alice` with her session token, and every request she makes after that looks the key up to check she's still logged in. That lookup happens on every request, so it has to be fast, which is why the store lives in memory, where a read takes about a microsecond.

Memory has one big problem. When the process dies, everything in it is gone, and every user is logged out at once. The disk survives a crash, but writing to it safely takes around a millisecond, thousands of times slower than memory. Much of this page is about getting both: the speed of memory and the safety of the disk.

We'll start with a plain dict and add one thing at a time until the store expires old sessions, handles many threads, runs transactions, answers questions about the past and survives a crash. We'll follow Alice's session, `session:alice`, the whole way.

1. [A basic store](#stage-1-a-basic-store): a dict, three methods and what a miss means.
2. [Keys that expire](#stage-2-keys-that-expire): sessions that end on their own.
3. [Thread safety](#stage-3-thread-safety): one lock, and cleanup that never holds it long.
4. [Nested transactions](#stage-4-nested-transactions): several writes that happen together or not at all.
5. [Scans](#stage-5-scans): finding every key that starts with `session:`.
6. [Reading the past](#stage-6-reading-the-past): what was Alice's session at noon?
7. [Snapshots](#stage-7-snapshots): getting the store onto disk without freezing it.
8. [A write-ahead log](#stage-8-a-write-ahead-log): losing nothing between snapshots.
9. [Compaction](#stage-9-compaction): stopping the log and the history from growing forever.

## Stage 1 · A basic store

Let's start with the simplest thing that works, a dict behind three methods:

```python
class KVStore:
    def __init__(self):
        self._state = {}

    def set(self, key, value):
        self._state[key] = value

    def get(self, key):
        return self._state[key]      # KeyError if missing

    def delete(self, key):
        del self._state[key]         # KeyError if missing
```

When Alice logs in we call `set("session:alice", "token-8f2c")`, every request calls `get`, and logging out calls `delete`.

The only real decision is what `get` should do when the key isn't there. We could return `None`, or a special string like `"NOT_FOUND"`. But then what if someone stores `None`, or that exact string? A missing key and a stored one would look the same. So a miss raises `KeyError`, which is what a dict does anyway.

That's a working store, until Alice walks away without logging out. Her session should end on its own.

## Stage 2 · Keys that expire

Let's say a session should end 30 minutes after it starts. So `set` takes an optional `ttl`, a time to live in seconds, and once it's up the key behaves exactly as if it was never set.

How do we know when a key has expired? We could store the TTL, but then we'd also need to know when the countdown started. It's simpler to store the deadline itself, `now + ttl`. Then checking a key is one comparison:

```python
@dataclass
class Entry:
    value: str
    expires_at: float | None    # None means never

class KVStore:
    def __init__(self, clock=time.monotonic):
        self._clock = clock
        self._state = {}        # key -> Entry

    def _expired(self, entry):
        return (entry.expires_at is not None
                and entry.expires_at <= self._clock())

    def set(self, key, value, ttl=None):
        expires_at = None if ttl is None else self._clock() + ttl
        self._state[key] = Entry(value, expires_at)

    def get(self, key):
        entry = self._state[key]        # KeyError if missing
        if self._expired(entry):
            del self._state[key]
            raise KeyError(key)
        return entry.value

    def delete(self, key):
        self.get(key)       # KeyError if missing or expired
        del self._state[key]
```

The clock is passed in so a test can move time forward by hand instead of sleeping. It defaults to `time.monotonic` rather than `time.time`, because the wall clock can jump backwards when the computer corrects its time, and a session would then live longer than it should.

Notice when an expired key actually leaves memory. Nothing happens at the deadline. The key is only deleted when somebody tries to read it:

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

This is called lazy expiry, and it's the first time we choose when to do a piece of work. Deleting the key now, at its deadline, would need a timer for every key. Deleting it later, when someone reads it, needs nothing at all. Keep that choice in mind, now or later, because every stage on this page makes it.

Lazy expiry has a hole. A key nobody reads again stays in memory forever, and a store full of abandoned sessions keeps growing. So we also need a `cleanup` method that removes expired keys, which stage 3 will run on a timer.

The obvious `cleanup` checks every key, which is O(n) every time, even when nothing has expired. Can we look only at the keys that are due? A min-heap does exactly that. It's a structure that always keeps its smallest item at the front, and adding or removing an item costs O(log n). We keep `(expires_at, key)` pairs in a heap, so the soonest deadline is always first. The constructor adds `self._heap = []`, `set` pushes a pair whenever a key gets a TTL with `heapq.heappush(self._heap, (expires_at, key))`, and `cleanup` pops pairs until it reaches one that isn't due yet:

```python
    def cleanup(self, limit=None):
        now, removed = self._clock(), 0
        while self._heap and self._heap[0][0] <= now:
            if removed == limit:
                break
            expires_at, key = heapq.heappop(self._heap)
            entry = self._state.get(key)
            if entry is not None and entry.expires_at == expires_at:
                del self._state[key]
                removed += 1
        return removed
```

Now cleanup only touches keys that have actually expired. The `if` handles a catch. A heap can't remove an item from the middle, so when a key is overwritten or deleted, its old pair stays in the heap. When that stale pair comes off, the key is either gone or has a different deadline, so we skip it. That's lazy again: instead of removing stale pairs when they go stale, we ignore them when they come up. The `limit` will matter in the next stage.

The [LRU cache](@/systems/lru-cache.md#stage-2-entries-that-expire) expires entries the same lazy way, and the [rate limiter](@/systems/rate-limiter.md#stage-2-the-token-bucket) adds tokens only when someone asks, instead of on a timer.

## Stage 3 · Thread safety

A real service handles many requests at once, on many threads, and they all share the store. If two threads change the dict at the same moment, they can corrupt it. The simplest fix is one lock: each method takes it, does its work and releases it, so only one thread touches the dict at a time. We'll put that in a subclass, so the code from the first two stages doesn't change:

```python
class ThreadSafeKVStore(KVStore):
    def __init__(self, clock=time.monotonic, interval=1.0, batch=20):
        super().__init__(clock)
        self._lock = threading.RLock()  # guards all state
        self._interval = interval       # seconds between sweeps
        self._batch = batch             # keys removed per lock hold
        self._stop = threading.Event()  # set by close()
        self._sweeper = threading.Thread(target=self._run, daemon=True)
        self._sweeper.start()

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

Why an `RLock` and not a plain `Lock`? Look at `delete` from stage 2: it calls `self.get`. In the subclass, that call goes to the locked `get`, while `delete` is already holding the lock. A plain `Lock` would wait for itself forever, which is called a deadlock. An `RLock`, a reentrant lock, lets the thread that holds it take it again.

Could reads share the lock, so many `get`s run in parallel? It sounds right, but `get` isn't really a read here, because it deletes expired keys.

The constructor also starts a background thread, the sweeper, that calls `cleanup` every `interval` seconds. `daemon=True` means it won't keep the program running on its own. `_stop` is a `threading.Event`, a flag one thread sets and others can wait on, and `close` sets it to stop the sweeper:

```python
    def _run(self):
        while not self._stop.wait(self._interval):
            while not self._stop.is_set():
                with self._lock:
                    removed = self.cleanup(limit=self._batch)
                if removed < self._batch:
                    break       # nothing more is due

    def close(self):
        self._stop.set()
        self._sweeper.join()
```

`wait(interval)` sleeps for the interval and returns `False`, so a sweep runs. When `close` sets the flag, `wait` returns `True` straight away and the loop ends. With `time.sleep` instead, `close` would have to wait out the rest of the interval.

The inner loop is the important part. If a thousand sessions expired at once, one `cleanup` call would hold the lock while it deleted all of them, and every request would wait. So the sweeper deletes at most 20 keys per lock hold, lets other threads in, and goes again. That's now or later in its most useful form: do a little at a time, often, instead of a lot at once.

Redis does it differently. It keeps no heap. Every so often it picks 20 random keys that have a TTL and deletes the expired ones, and if more than a quarter of them were expired, it goes again right away. That doesn't find every expired key, but lazy expiry already hides those from readers, and it saves the memory of a heap. The [LRU cache](@/systems/lru-cache.md#stage-3-many-threads) meets the same trick again when Redis evicts by sampling.

Each call is safe now. But some changes need several calls to happen together.

## Stage 4 · Nested transactions

When Alice logs in on a new device, we want to write her new session and delete her old one as a single change. If something fails halfway, she shouldn't end up with both sessions or with neither. That's what a transaction is for: it groups writes so they all happen or none do. `begin` starts one, `commit` keeps its writes and `rollback` throws them away. Transactions can nest, and inside a transaction `get` sees the transaction's own writes before they're committed. Here's a trace:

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

The inner rollback undoes only the inner delete, so `a` is back to `"2"`, and committing the outer transaction makes that permanent. `commit` or `rollback` with no transaction open raises `NoTransaction`, because silently doing nothing would hide a bug.

So where do writes live before they're committed? There are three standard answers. A full copy: `begin` copies the whole store and writes go to the copy. That's easy, but copying a million keys just to start a transaction is slow. An undo log: writes go straight into the store, and we note each old value so rollback can put it back. That makes `begin` free, but other threads can see writes that might still be rolled back. Diff layers: each transaction keeps its writes in its own small dict and leaves the store alone until the outermost commit:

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

We'll use diff layers. Each thread keeps a stack of dicts, one per open transaction, called layers. A layer holds only the keys its transaction wrote. Committed data lives in the store, which we can think of as the base layer at the bottom. `begin` pushes an empty layer, writes go into the top layer, and a read walks down from the top until a layer has the key, falling back to the store. Rollback pops the top layer. Commit merges the top layer into the one below it, and only the outermost commit merges into the store, which is the moment other threads see the writes. Here's the trace again:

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

Deletes need one trick. If a transaction deletes `a`, we can't remove it from the store, because the transaction might roll back. But if we do nothing, a read walks down and finds `a` in the store. So the delete writes a marker called a tombstone into the top layer. A read that hits a tombstone stops and raises `KeyError`, and when the outermost commit merges a tombstone into the store, it deletes the key.

What about threads? If all threads shared one stack, thread A's `begin` would sweep thread B's writes into A's transaction. So the stack lives in a `threading.local`, an object where every thread sees its own attributes. That has a nice side effect: writing to a layer needs no lock, because no other thread can see it. Only the outermost commit takes the lock, and it applies the whole layer at once, so other threads see all of a transaction or none of it.

```python
TOMBSTONE = object()

class NoTransaction(Exception):
    pass

class TxnKVStore(ThreadSafeKVStore):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self._local = threading.local()

    def _layers(self):
        # each thread gets its own list, created on first use
        if not hasattr(self._local, "layers"):
            self._local.layers = []
        return self._local.layers

    def begin(self):
        self._layers().append({})

    def rollback(self):
        if not self._layers():
            raise NoTransaction()
        self._layers().pop()

    def get(self, key):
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
        expires_at = None if ttl is None else self._clock() + ttl
        self._layers()[-1][key] = Entry(value, expires_at)

    def delete(self, key):
        if not self._layers():
            return super().delete(key)
        self.get(key)                # KeyError if not visible
        self._layers()[-1][key] = TOMBSTONE

    def commit(self):
        layers = self._layers()
        if not layers:
            raise NoTransaction()
        top = layers.pop()
        if layers:                   # inner: merge into the parent
            layers[-1].update(top)
            return
        with self._lock:             # outer: apply to the store
            for key, entry in top.items():
                if entry is TOMBSTONE:
                    self._state.pop(key, None)
                else:
                    self._state[key] = entry
```

The layers list is created in `_layers` rather than in `__init__` because of how `threading.local` works: a list set in `__init__` would only be visible to the thread that built the store. `get` is the walk down the layers, written out. An inner commit uses `dict.update`, which does exactly what we want: anything the inner transaction wrote, tombstones included, replaces what the parent had. Only the outer commit takes the lock.

One thing is left open. If two threads commit writes to the same key, the last commit wins. Catching that conflict takes optimistic concurrency, where a transaction remembers the version of every key it read and refuses to commit if any of them changed. We'll leave that out.

Tombstones will come back. Whenever a delete has to be remembered instead of done, because something might still need the old value, we write a marker instead.

## Stage 5 · Scans

Now say we want every session, every key that starts with `session:`, in sorted order. Let's add `scan(prefix)`, with a `where` function to filter on the value, a `limit`, and `start_after` to fetch the next page.

A dict has no order, so the first version can sort every key on every scan. That's O(n log n) per call, fine while the store is small. To do better, we keep a sorted list of keys, `self._keys`, next to the dict. `set` inserts each new key in its place with `bisect.insort`, and deletes remove it. In sorted order, every key with the same prefix sits in one run, so a scan finds where the run starts and walks until it ends:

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

`bisect_left` finds the first key that isn't smaller than the prefix, by binary search, and the loop stops at the first key that doesn't start with it. So a scan costs O(log n + k) for k keys. For the next page, `bisect_right` lands just past `start_after`. Expired keys are skipped but not deleted, because deleting from the list while walking it would shift the positions. In return, every path that removes a key, including lazy expiry and `cleanup`, now has to remove it from `_keys` too.

Isn't inserting into a list O(n)? It is, since everything after the new key moves over by one. But that move is a single fast memory copy, and it stays quick into the millions of keys.

This is now or later pointing the other way. Expiry moved work off the write path. Here we move work onto it, a little on every `set`, so every scan is cheap. Which side wins depends on which operation someone is waiting on.

Inside a transaction the scan also has to include keys from the layers. Layers are small, so we sort their keys and walk them alongside `_keys`, the way merge sort merges two sorted lists. If both have a key, the layer wins.

A scan holds the lock the whole time, so a scan over a million keys makes writers wait. Paging fixes that, because each page takes the lock separately. The price is that a later page can include writes made after an earlier page was returned.

## Stage 6 · Reading the past

So far, overwriting a key destroys its old value. Now we want to ask what a key held at an earlier moment: what was Alice's session at 12:00? So `get` takes an optional `at`.

We can't overwrite anymore. Instead each key keeps a list of versions, and every write appends to it. A `set` appends an entry with the time of the write, and a `delete` appends a tombstone:

```python
@dataclass
class Version:
    ts: float                  # when it was written
    entry: Entry | object      # an Entry or TOMBSTONE

# self._state is now: key -> list[Version], oldest first
```

Time only moves forward, so new versions always go at the end and each list stays sorted by time. To read at time `at`, we binary search for the last version written at or before `at`:

```python
    def get(self, key, at=None):
        versions = self._state[key]     # KeyError if never written
        if at is None:
            v, t = versions[-1], self._clock()
        else:
            i = bisect.bisect_right(versions, at, key=lambda v: v.ts)
            if i == 0:
                raise KeyError(key)     # written only after `at`
            v, t = versions[i - 1], at
        e = v.entry
        if e is TOMBSTONE:
            raise KeyError(key)
        if e.expires_at is not None and e.expires_at <= t:
            raise KeyError(key)
        return e.value
```

`bisect_right` returns the position just past the last version at or before `at`, so the version we want is one step before it. The expiry check uses `t`, the time we're reading at, so a session that was live at 12:00 still reads fine at 12:00 even if it has expired since.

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

Notice that `get` no longer deletes expired keys. Their history still matters to reads in the past, so removing old versions becomes compaction's job in stage 9.

History changes the clock. Timestamps are now something callers pass in, and in stage 8 they have to mean the same thing after a restart. A monotonic clock starts from an arbitrary point every time the machine boots, so we switch to `time.time`. But the wall clock can move backwards, so each write uses the larger of the current time and the last timestamp. That keeps every version list sorted:

```python
    def _now(self):
        self._last_ts = max(self._clock(), self._last_ts)
        return self._last_ts
```

Every write in a commit gets the same timestamp, so a read at any time sees all of a transaction or none of it. And we keep history only for a fixed window, say an hour, so it can't grow forever.

A version list is a log of every write to one key. Keep that picture in mind, because stage 8 builds the same thing for the whole store.

## Stage 7 · Snapshots

Everything so far lives only in memory. If the process dies, Alice's session dies with it. The first fix is a snapshot: write the store to a file every few minutes, and read it back on startup.

A snapshot holds the latest value and deadline of every key that hasn't been deleted, but not the history or open transactions. We'll write it as JSON lines, one key per line, with a header line first. Pickle would be less code, but loading a pickle can run arbitrary code, so a damaged or tampered file would become a security hole.

How do we take a snapshot without freezing the store? Writing a million keys to disk takes a while, and we can't hold the lock that long. So we hold it just long enough to copy the list of live keys and values, which only copies references and is quick. Then we release the lock and write at our own pace. It's the sweeper's move again: hold the lock only for the cheap part.

What if we crash halfway through writing? If we were writing over the old snapshot, we'd be left with half an old file and half a new one, and no good snapshot at all. So we never write over it. We write to `snapshot.tmp`, force it onto the disk with `fsync`, then rename it over the old snapshot. A rename either happens completely or not at all, so the path always points to a complete file, old or new. Then we `fsync` the directory too, so the rename itself survives a crash:

```python
    def snapshot(self, path):
        with self._lock:
            ts, seq = self._now(), self._seq
            items = [(k, vs[-1].entry) for k, vs in self._state.items()
                     if vs[-1].entry is not TOMBSTONE]
        tmp = path + ".tmp"
        with open(tmp, "w") as f:
            header = {"version": 1, "ts": ts, "seq": seq}
            f.write(json.dumps(header) + "\n")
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

`self._seq` counts writes, one more for every write. We'll need it in stage 8, so the snapshot records it now. `f.flush()` comes before `fsync` because Python keeps its own buffer: `flush` hands our bytes to the operating system, and `fsync` makes the operating system put them on the disk.

Restore reads the file into a fresh dict, drops keys whose deadline passed while the process was down, and swaps the dict in under the lock:

```python
    def restore(self, path):
        with open(path) as f:
            header = json.loads(f.readline())
            state, now = {}, time.time()
            for line in f:
                key, value, expires_at = json.loads(line)
                if expires_at is None or expires_at > now:
                    entry = Entry(value, expires_at)
                    state[key] = [Version(header["ts"], entry)]
        with self._lock:
            self._state, self._seq = state, header["seq"]
```

All the slow reading happens before taking the lock. Each restored key starts with a history of one version. Deadlines are stored as wall clock times, which is the other reason we switched to `time.time`: a session with ten seconds left that spends a minute on disk comes back already expired, which is right.

A snapshot is only as fresh as the last one we took.

## Stage 8 · A write-ahead log

Say we snapshot every five minutes. A crash can still lose up to five minutes of writes. If Alice logged in four minutes after the last snapshot, a crash logs her out. A write-ahead log closes that gap. Before a write changes anything in memory, we append a record of it to a log file. After a crash we load the last snapshot and replay the log on top of it, so every write that reached the log comes back.

Where in the log do we start replaying? Every record carries a sequence number, `seq`, one higher than the last, and the snapshot remembers the last `seq` it includes. So recovery loads the snapshot and replays every record with a higher number, in order:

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

The last record might be torn. The crash can happen halfway through appending a record, leaving half of it at the end of the file. To catch that, each record is written as its length, then a CRC32 checksum of the data, then the data. A checksum is a number computed from the bytes, so if the bytes are cut short or damaged, it won't match. A record that runs past the end of the file or fails its checksum must be the one we were writing when we crashed, so recovery cuts the log off there:

```python
HEADER = struct.Struct(">II")    # payload length, CRC32

def _append(self, record):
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
            break                # end of file, or a torn header
        length, crc = HEADER.unpack(header)
        payload = f.read(length)
        if len(payload) < length or zlib.crc32(payload) != crc:
            break                # a torn record
        records.append(json.loads(payload))
        good_end = f.tell()
    return records, good_end
```

`self._log` is the open log file and `self._fsync` is the durability setting described below. `">II"` tells `struct` to pack two 4-byte unsigned integers. `read_log` stops at the first record it can't trust and returns `good_end`, the position just after the last good one. Recovery truncates the file there, so the next append starts clean.

A transaction is logged as one record when the outermost commit happens, like `{"seq": 42, "ops": [["set", "a", "2", null], ["delete", "b"]]}`. So recovery replays a whole transaction or none of it, and a rolled-back transaction never reaches the log. The log is stage 6's version list turned sideways: one list for the whole store instead of one per key. Expiry needs no records, because a replayed `set` brings back the same deadline.

When does a record actually reach the disk? Writing to a file only hands the bytes to the operating system, which may hold them in memory for a while. `fsync` forces them onto the disk, and it's slow, so the user picks how often. `always` fsyncs before acknowledging each write and never loses an acknowledged write. `batch` fsyncs every few milliseconds and can lose that window. `never` leaves it to the operating system and can lose a few seconds.

`always` sounds expensive with many threads writing, but it doesn't have to be. With group commit, threads append their records, and one of them runs a single fsync that covers everything appended since the last one while the others wait for it. One fsync acknowledges many writes. It's the sweeper's idea turned around. There, one long job became many short ones so nobody waited long. Here, many short fsyncs become one so the disk isn't asked a thousand times.

After each snapshot we start a new log file, and delete the older ones, since the snapshot already contains everything in them.

## Stage 9 · Compaction

Two things still grow forever: the log, with every write, and the version history from stage 6, with every change. Compaction keeps both in check.

Stage 8 already handles the log, because a snapshot followed by deleting old log files is compaction. The only question is when to do it. A simple rule is to snapshot once the log is twice the size of the last snapshot, so the log never takes much more space than the data.

History is trickier. We want to drop versions older than the retention window, but not all of them. Say the window starts at 12:00 and Alice's session was last set at 11:50. A read at 12:00 needs that 11:50 version, because it's still the current value at 12:00. So we keep the newest version at or before the start of the window and drop everything older:

```python
def prune(versions, horizon):
    i = bisect.bisect_right(versions, horizon, key=lambda v: v.ts)
    if i == 0:
        return versions          # nothing old enough to drop
    kept = versions[i - 1:]
    if kept[0].entry is TOMBSTONE:
        kept = kept[1:]          # reads there find nothing anyway
    return kept                  # empty means drop the key
```

The `bisect_right` from stage 6 finds the boundary. A tombstone at the boundary can go too, because a read that finds no version raises `KeyError`, the same as a read that lands on a tombstone. If the list ends up empty, the key goes away entirely. Compaction runs in the background in small batches, so it never holds the lock for long.

Redis compacts its log differently. It writes a brand new log holding the shortest list of commands that rebuilds the current data. Writes that arrive meanwhile go to the old log and to a buffer in memory, and when the new log is ready, the buffer is appended and the new log replaces the old one with a rename. That buffer is stage 4's diff layer in a new job: writes go to the side while the base is rebuilt, then get merged in at the end in one step.

## The whole design

Each thread keeps its own transaction layers, the store holds version lists and sorted keys under one lock, and background work keeps it all bounded:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 236" role="img" aria-label="Threads, each with their own transaction layers, commit into the store. The store holds version lists, sorted keys and a heap of deadlines under one lock. A sweeper thread removes expired keys in small batches, writes are appended to the write-ahead log, and snapshots copy the store and write it to disk.">
<defs><marker id="kw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="96" width="120" height="50" class="node"/><text x="60" y="116" class="dmono" text-anchor="middle">threads</text><text x="60" y="134" class="nline sm" text-anchor="middle">own txn layers</text>
<rect x="190" y="60" width="220" height="122" class="node store"/>
<text x="300" y="84" class="ntitle sm" text-anchor="middle">store · one RLock</text>
<rect x="206" y="98" width="188" height="20" class="node design"/><text x="300" y="112" class="nline sm" text-anchor="middle">key → version list</text>
<rect x="206" y="124" width="188" height="20" class="node design"/><text x="300" y="138" class="nline sm" text-anchor="middle">sorted keys</text>
<rect x="206" y="150" width="188" height="20" class="node design"/><text x="300" y="164" class="nline sm" text-anchor="middle">TTL heap</text>
<line x1="122" y1="121" x2="186" y2="121" class="dedge" marker-end="url(#kw)"/>
<text x="154" y="113" class="elab" text-anchor="middle">commit</text>
<rect x="476" y="14" width="156" height="36" class="node design"/><text x="554" y="37" class="dmono" text-anchor="middle">sweeper thread</text>
<line x1="474" y1="40" x2="414" y2="72" class="dedge dash" marker-end="url(#kw)"/>
<text x="436" y="44" class="elab" text-anchor="end">removes 20 at a time</text>
<rect x="476" y="104" width="156" height="36" class="node"/><text x="554" y="127" class="dmono" text-anchor="middle">write-ahead log</text>
<line x1="412" y1="122" x2="472" y2="122" class="dedge" marker-end="url(#kw)"/>
<text x="442" y="114" class="elab" text-anchor="middle">append</text>
<rect x="476" y="188" width="156" height="36" class="node"/><text x="554" y="211" class="dmono" text-anchor="middle">snapshot</text>
<line x1="412" y1="170" x2="472" y2="200" class="dedge" marker-end="url(#kw)"/>
<text x="424" y="212" class="elab" text-anchor="end">copy, then write</text>
</svg>
<figcaption>The whole store. Uncommitted writes stay in each thread&#39;s layers, committed ones go to the store and the log, and the sweeper, snapshots and compaction run in the background with short lock holds.</figcaption>
</figure>

Looking back, almost every decision was about when to do the work:

| Work | When | What it buys | What it costs |
|---|---|---|---|
| Removing expired keys | on read, plus a batched sweep | no timer per key, short lock holds | expired keys sit in memory a while |
| Transaction writes | held in a layer until commit | free rollback, nobody sees uncommitted data | reads walk the layers |
| Keeping keys sorted | at every write | scans in O(log n + k) | each new key shifts the list |
| Old values | kept at write, pruned later | reads in the past | memory until compaction |
| Snapshot | copy now, write later | the lock is held only for the copy | it's only as fresh as the last one |
| Durability | log append now, fsync by policy | no acknowledged write lost | writes wait for the disk, eased by group commit |
| Log and history cleanup | later, in batches | both stay bounded | background work and disk writes |

Most rows keep the caller fast and push the rest to a moment when nobody is waiting. Sorted keys are the exception, moving work onto writes because scans are what someone is waiting on. The choice always comes down to who is waiting, and for how long.

## What we left out

When two transactions write the same key, the last commit wins, and catching that takes optimistic concurrency. Keeping a copy of the store on another machine is replication, and the log from stage 8 gets us most of the way, since a replica can replay the same records in the same order. Data bigger than memory needs the data itself to live on disk, which is what Bitcask and LSM trees do. And a store other processes can talk to needs a network protocol, like Redis's.

## Further reading

- [EXPIRE](https://redis.io/docs/latest/commands/expire/), Redis docs. How Redis expires keys, including its random sampling.
- [Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/), Redis docs. Snapshots, the append-only file and its rewrite.
- [Files are hard](https://danluu.com/file-consistency/), Dan Luu. Why fsync and rename are much harder to get right than they look.
- [Write-Ahead Logging](https://www.postgresql.org/docs/current/wal-intro.html), PostgreSQL docs. The idea from stage 8 in a real database, in one page.
- [Bitcask](https://riak.com/assets/bitcask-intro.pdf), Sheehy and Smith. A key-value store that is just a log on disk with a hash table in memory.
- [How Postgres makes transactions atomic](https://brandur.org/postgres-atomicity), Brandur. Versions and visibility in a real database.
- [Designing Data-Intensive Applications](https://dataintensive.net/), Kleppmann. Chapter 3 covers logs, LSM trees and B-trees.
