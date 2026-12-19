+++
title = "LRU Cache"
description = "A thread safe LRU cache with TTL, pluggable eviction and a database behind it, built one stage at a time."
weight = 2

[extra]
subtitle = "A thread safe LRU cache with TTL, pluggable eviction and a database behind it."
status = "5 stages"
+++

A cache keeps a small amount of data close at hand so we don't have to fetch it from somewhere slow. It can't keep everything, so when it's full it has to decide what to throw away. The classic answer is to throw away whatever was used least recently, on the bet that what we used recently we'll use again soon. That's an LRU cache.

We'll build one in five stages. It starts as the textbook version with O(1) reads and writes. Then entries get a TTL, many threads share it, the eviction rule becomes pluggable so we can swap in LFU, and finally it sits in front of a slow database and has to stay in sync with it.

1. [An O(1) LRU cache](#stage-1-an-o-1-lru-cache)
2. [Entries that expire](#stage-2-entries-that-expire)
3. [Many threads](#stage-3-many-threads)
4. [Pluggable eviction and LFU](#stage-4-pluggable-eviction-and-lfu)
5. [In front of a database](#stage-5-in-front-of-a-database)

## Stage 1 · An O(1) LRU cache

The cache has a fixed capacity and two operations. `get` returns a value and counts as a use. `put` inserts or updates a value, and if the cache is full it first evicts the least recently used entry. Both should be O(1).

What does each operation need? `get` has to find a key fast, which means a dict. But it also has to mark the key as just used, and `put` has to find the least recently used key fast. So we also need the keys kept in order of use, with a cheap way to move any key to the front and to take one off the back.

A Python list could keep that order, but moving a key from the middle to the front is O(n). A **doubly linked list** does it in O(1): unlink the node by connecting its two neighbours to each other, then link it back in at the front. The catch is finding the node in the first place, since walking the list is O(n) again. That's where the dict comes back in. Instead of mapping keys to values, it maps keys to their nodes in the list. The dict finds the node and the list moves it.

<figure class="wide">
<svg class="fig" viewBox="0 0 640 240" role="img" aria-label="A dict maps keys b, a and c to nodes in a doubly linked list. The list runs head, c, a, b, tail. c is the most recently used and b the least recently used.">
<defs><marker id="lr1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="20" y="14" class="dlabel strong">dict</text>
<rect x="20" y="24" width="60" height="32" class="node"/><text x="50" y="44" class="dmono" text-anchor="middle">"b"</text>
<line x1="82" y1="40" x2="480" y2="166" class="dedge dash" marker-end="url(#lr1)"/>
<rect x="20" y="62" width="60" height="32" class="node"/><text x="50" y="82" class="dmono" text-anchor="middle">"a"</text>
<line x1="82" y1="78" x2="380" y2="166" class="dedge dash" marker-end="url(#lr1)"/>
<rect x="20" y="100" width="60" height="32" class="node"/><text x="50" y="120" class="dmono" text-anchor="middle">"c"</text>
<line x1="82" y1="116" x2="280" y2="166" class="dedge dash" marker-end="url(#lr1)"/>
<rect x="150" y="170" width="60" height="32" class="node design"/><text x="180.0" y="190" class="dmono" text-anchor="middle">head</text>
<rect x="250" y="170" width="60" height="32" class="node"/><text x="280.0" y="190" class="dmono" text-anchor="middle">c</text>
<rect x="350" y="170" width="60" height="32" class="node"/><text x="380.0" y="190" class="dmono" text-anchor="middle">a</text>
<rect x="450" y="170" width="60" height="32" class="node"/><text x="480.0" y="190" class="dmono" text-anchor="middle">b</text>
<rect x="550" y="170" width="60" height="32" class="node design"/><text x="580.0" y="190" class="dmono" text-anchor="middle">tail</text>
<line x1="213" y1="186" x2="247" y2="186" class="dedge" marker-start="url(#lr1)" marker-end="url(#lr1)"/>
<line x1="313" y1="186" x2="347" y2="186" class="dedge" marker-start="url(#lr1)" marker-end="url(#lr1)"/>
<line x1="413" y1="186" x2="447" y2="186" class="dedge" marker-start="url(#lr1)" marker-end="url(#lr1)"/>
<line x1="513" y1="186" x2="547" y2="186" class="dedge" marker-start="url(#lr1)" marker-end="url(#lr1)"/>
<text x="280" y="220" class="elab" text-anchor="middle">most recently used</text>
<text x="480" y="220" class="elab" text-anchor="middle">least recently used</text>
<text x="150" y="236" class="dlabel strong">doubly linked list</text>
</svg>
<figcaption>The dict finds a key's node in O(1) and the list keeps the nodes in order of use. head and tail are empty sentinel nodes.</figcaption>
</figure>

The front of the list is the most recently used entry and the back is the least recently used one. Every `get` and every `put` moves its node to the front, so whatever has gone longest without being touched drifts to the back, which is exactly where eviction looks.

<figure class="wide">
<svg class="fig" viewBox="0 0 640 185" role="img" aria-label="A cache with capacity 3 holds c, a, b from front to back. get b moves b to the front giving b, c, a. put d adds d at the front and evicts a from the back giving d, b, c.">
<text x="228" y="18" class="tick" text-anchor="middle">front</text><text x="388" y="18" class="tick" text-anchor="middle">back</text>
<text x="0" y="50" class="dmono">start</text>
<rect x="200" y="30" width="56" height="32" class="node"/><text x="228.0" y="50" class="dmono" text-anchor="middle">c</text>
<line x1="256" y1="46" x2="280" y2="46" class="dedge"/>
<rect x="280" y="30" width="56" height="32" class="node"/><text x="308.0" y="50" class="dmono" text-anchor="middle">a</text>
<line x1="336" y1="46" x2="360" y2="46" class="dedge"/>
<rect x="360" y="30" width="56" height="32" class="node"/><text x="388.0" y="50" class="dmono" text-anchor="middle">b</text>
<text x="0" y="105" class="dmono">get("b")</text>
<rect x="200" y="85" width="56" height="32" class="node store"/><text x="228.0" y="105" class="dmono" text-anchor="middle">b</text>
<line x1="256" y1="101" x2="280" y2="101" class="dedge"/>
<rect x="280" y="85" width="56" height="32" class="node"/><text x="308.0" y="105" class="dmono" text-anchor="middle">c</text>
<line x1="336" y1="101" x2="360" y2="101" class="dedge"/>
<rect x="360" y="85" width="56" height="32" class="node"/><text x="388.0" y="105" class="dmono" text-anchor="middle">a</text>
<text x="0" y="160" class="dmono">put("d")</text>
<rect x="200" y="140" width="56" height="32" class="node store"/><text x="228.0" y="160" class="dmono" text-anchor="middle">d</text>
<line x1="256" y1="156" x2="280" y2="156" class="dedge"/>
<rect x="280" y="140" width="56" height="32" class="node"/><text x="308.0" y="160" class="dmono" text-anchor="middle">b</text>
<line x1="336" y1="156" x2="360" y2="156" class="dedge"/>
<rect x="360" y="140" width="56" height="32" class="node"/><text x="388.0" y="160" class="dmono" text-anchor="middle">c</text>
<rect x="470" y="140" width="56" height="32" class="node design" style="opacity:.6"/><text x="498" y="160" class="dmono" text-anchor="middle">a</text>
<text x="540" y="160" class="elab">evicted</text>
</svg>
<figcaption>A cache with capacity 3. get("b") moves b to the front. put("d") on a full cache evicts a from the back and puts d at the front.</figcaption>
</figure>

Here's the whole thing:

```python
class Node:
    def __init__(self, key=None, value=None):
        self.key, self.value = key, value
        self.prev = self.next = None

class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.map: dict[str, Node] = {}
        self.head, self.tail = Node(), Node()   # sentinels
        self.head.next, self.tail.prev = self.tail, self.head

    def _unlink(self, node):
        node.prev.next, node.next.prev = node.next, node.prev

    def _push_front(self, node):
        node.prev, node.next = self.head, self.head.next
        self.head.next.prev = node
        self.head.next = node

    def get(self, key):
        node = self.map[key]          # KeyError on a miss
        self._unlink(node)
        self._push_front(node)
        return node.value

    def put(self, key, value):
        if key in self.map:
            self._unlink(self.map[key])
        elif len(self.map) == self.capacity:
            lru = self.tail.prev
            self._unlink(lru)
            del self.map[lru.key]
        node = Node(key, value)
        self.map[key] = node
        self._push_front(node)
```

A few things in there are worth slowing down for. `head` and `tail` are **sentinel nodes**, empty nodes that always sit at the two ends. Without them every insert and unlink would need special cases for an empty list and for the first and last node. With them every real node always has a neighbour on both sides, so `_unlink` and `_push_front` have no branches at all.

Each node also stores its own key, which looks redundant since the dict already has it. Eviction needs it. When we take the node at the back of the list, we have to delete its key from the dict, and the node is the only thing that knows which key that is.

A miss raises `KeyError` for the same reason as in the [KV store](@/systems/kv-store.md): `None` could be a value someone cached. The capacity has to be at least 1.

Python can actually do all of this in a few lines. `collections.OrderedDict` keeps keys in order and has `move_to_end` and `popitem(last=False)`, and under the hood it's the same dict plus doubly linked list. It's worth building the list by hand once though, because the idea is the whole point, and stage 4 reuses it when the eviction rule changes.

## Stage 2 · Entries that expire

Now each entry can have a TTL, like sessions or API responses that go stale after a while. `put` takes an optional `ttl` in seconds, and an expired entry behaves as if it was never cached.

We handle this the same way as in [stage 2 of the KV store](@/systems/kv-store.md#stage-2-keys-that-expire). Each node stores an absolute deadline `expires_at = now + ttl`, the clock is passed in and defaults to `time.monotonic`, and `get` checks the deadline. If the entry has expired, `get` unlinks the node, deletes the key and raises `KeyError`. That's lazy expiry.

```python
class Node:
    def __init__(self, key=None, value=None, expires_at=None):
        ...
        self.expires_at = expires_at   # None means it never expires

class LRUCache:
    def __init__(self, capacity: int, clock=time.monotonic): ...
    def put(self, key, value, ttl: float | None = None): ...
    def get(self, key): ...
        # if the node is past its deadline, unlink it,
        # delete the key and raise KeyError
```

In the KV store lazy expiry had a hole: a key nobody reads again stays in memory forever. Here the cache's own eviction mostly closes that hole for free. Think about what happens to an expired entry. Nobody can successfully read it, because the first `get` deletes it. So it never moves to the front again, and as other entries get used it drifts toward the back of the list, where eviction eventually finds it. An expired entry can't stay in a full cache forever.

It isn't perfect. An entry that was used a moment before it expired starts near the front and takes a while to drift back, and while it does it holds a slot a live entry could have used. If those wasted slots matter, the background sweep from the KV store, which samples random entries that have a TTL and deletes the expired ones, works here unchanged.

## Stage 3 · Many threads

Now many threads share the cache. The first instinct might be that `get` is a read, so maybe readers can share a lock. But `get` moves a node to the front of the list, which rewires four pointers. Two threads doing that at once can tangle the list for good. In an LRU cache every operation is a write.

So the starting point is one lock around everything, with the same wrapper pattern as the [KV store](@/systems/kv-store.md#stage-3-thread-safety). Each method takes the lock, calls the parent and releases it:

```python
class LockedLRUCache(LRUCache):
    def __init__(self, capacity: int, clock=time.monotonic):
        super().__init__(capacity, clock)
        self._lock = threading.Lock()

    def get(self, key):
        with self._lock:
            return super().get(key)

    def put(self, key, value, ttl=None):
        with self._lock:
            super().put(key, value, ttl)
```

A plain `Lock` is enough here. Unlike the KV store, no parent method calls back into a locked method, so nothing ever takes the lock twice.

That's correct, but every thread now waits on the same lock, even threads working on completely different keys. A cache is usually one of the hottest objects in a service, so that one lock becomes the bottleneck.

How do we let threads working on different keys run at the same time? We split the cache into **shards**. Instead of one cache with a capacity of 1,600 we keep 16 independent caches with a capacity of 100 each, and each one has its own lock. A key always goes to the same shard, picked by `hash(key) % 16`, so two threads only wait for each other when their keys land in the same shard.

<figure class="wide">
<svg class="fig" viewBox="0 0 640 200" role="img" aria-label="Keys user:1, user:2 and cart:9 go through hash of key mod 4 and each lands in one of four shards. Each shard has its own lock and its own LRU list.">
<defs><marker id="lr3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="0" y="62" class="dmono">user:1</text>
<line x1="62" y1="58" x2="166" y2="90" class="dedge" marker-end="url(#lr3)"/>
<text x="0" y="102" class="dmono">user:2</text>
<line x1="62" y1="98" x2="166" y2="100" class="dedge" marker-end="url(#lr3)"/>
<text x="0" y="142" class="dmono">cart:9</text>
<line x1="62" y1="138" x2="166" y2="110" class="dedge" marker-end="url(#lr3)"/>
<rect x="170" y="76" width="140" height="48" rx="14" class="shape"/><text x="240" y="105" class="dmono" text-anchor="middle">hash(key) % 4</text>
<rect x="400" y="14" width="220" height="36" class="node"/><text x="412" y="37" class="dmono">shard 0</text><text x="610" y="37" class="nline" text-anchor="end">own lock + LRU</text>
<line x1="312" y1="100" x2="396" y2="32" class="dedge" marker-end="url(#lr3)"/>
<rect x="400" y="60" width="220" height="36" class="node"/><text x="412" y="83" class="dmono">shard 1</text><text x="610" y="83" class="nline" text-anchor="end">own lock + LRU</text>
<line x1="312" y1="100" x2="396" y2="78" class="dedge" marker-end="url(#lr3)"/>
<rect x="400" y="106" width="220" height="36" class="node"/><text x="412" y="129" class="dmono">shard 2</text><text x="610" y="129" class="nline" text-anchor="end">own lock + LRU</text>
<line x1="312" y1="100" x2="396" y2="124" class="dedge" marker-end="url(#lr3)"/>
<rect x="400" y="152" width="220" height="36" class="node"/><text x="412" y="175" class="dmono">shard 3</text><text x="610" y="175" class="nline" text-anchor="end">own lock + LRU</text>
<line x1="312" y1="100" x2="396" y2="170" class="dedge" marker-end="url(#lr3)"/>
</svg>
<figcaption>A key always hashes to the same shard. Threads only wait for each other when their keys land in the same shard.</figcaption>
</figure>

```python
class ShardedLRUCache:
    def __init__(self, capacity: int, shards: int = 16):
        per_shard = max(1, capacity // shards)
        self._shards = [LockedLRUCache(per_shard)
                        for _ in range(shards)]

    def _shard(self, key):
        return self._shards[hash(key) % len(self._shards)]

    def get(self, key):
        return self._shard(key).get(key)

    def put(self, key, value, ttl=None):
        self._shard(key).put(key, value, ttl)
```

What do we give up? Eviction is now per shard. When a shard fills up it evicts its own least recently used entry, which might be far more recent than the oldest entry in some other shard. So the cache as a whole is only approximately LRU. With a hash that spreads keys evenly that's rarely a problem, and it's the trade almost every production cache makes.

One honest note for Python. In CPython the global interpreter lock already lets only one thread run Python code at a time, so sharding cuts the time spent waiting for locks but doesn't make the cache run in parallel. In free-threaded Python, or in Go or Java, the shards really do run side by side. We need the locks either way, because the interpreter can switch threads in the middle of `_unlink`.

Redis takes the approximation even further. It doesn't keep a linked list at all. Each key stores the time it was last used, and when memory is full Redis samples five random keys and evicts the one used longest ago. That costs a few bytes per key instead of two pointers, and in practice it comes very close to true LRU.

## Stage 4 · Pluggable eviction and LFU

LRU isn't always the right bet. Picture a cache in front of a product catalog. A handful of products are viewed all day, and then a nightly job reads every product once. Under LRU that one scan pushes everything out, including the popular products, because each scanned product was just used. What we really want to keep is what gets used often, not what was used last. That's **LFU**, least frequently used.

Rather than hard-coding one rule, we pull eviction out into a policy object. The cache keeps a plain dict of keys to values and tells the policy about everything that happens to a key. When it needs room, it asks the policy which key to evict:

```python
class EvictionPolicy(Protocol):
    def on_insert(self, key) -> None: ...
    def on_access(self, key) -> None: ...
    def on_remove(self, key) -> None: ...
    def victim(self) -> str: ...        # the key to evict next

class Cache:
    def __init__(self, capacity: int, policy: EvictionPolicy): ...
```

The LRU policy is the linked list from stage 1, with the dict of keys to nodes now living inside the policy. `on_access` moves a node to the front and `victim` returns the key at the back. Swapping in a different policy changes nothing else in the cache.

So how do we make LFU O(1)? The obvious version keeps a count per key and evicts the smallest one, but finding the smallest count means scanning every key, or keeping a heap with O(log n) updates. The trick is to group keys by their count. We keep a dict from each count to the keys that have exactly that count, plus the smallest count that has any keys at all, which we call `min_freq`.

<figure class="wide">
<svg class="fig" viewBox="0 0 640 175" role="img" aria-label="LFU buckets. Count 1 holds d then e. Count 2 holds b. Count 5 holds a. min_freq is 1, so d is evicted first.">
<text x="158" y="22" class="elab" text-anchor="middle">evicted first</text>
<text x="110" y="54" class="dmono" text-anchor="end">count 1</text>
<rect x="130" y="34" width="56" height="32" class="node store"/><text x="158.0" y="54" class="dmono" text-anchor="middle">d</text>
<line x1="186" y1="50" x2="206" y2="50" class="dedge"/>
<rect x="206" y="34" width="56" height="32" class="node"/><text x="234.0" y="54" class="dmono" text-anchor="middle">e</text>
<text x="110" y="104" class="dmono" text-anchor="end">count 2</text>
<rect x="130" y="84" width="56" height="32" class="node"/><text x="158.0" y="104" class="dmono" text-anchor="middle">b</text>
<text x="110" y="154" class="dmono" text-anchor="end">count 5</text>
<rect x="130" y="134" width="56" height="32" class="node"/><text x="158.0" y="154" class="dmono" text-anchor="middle">a</text>
<text x="300" y="54" class="elab">← min_freq = 1</text>
</svg>
<figcaption>Keys grouped by how many times they were used, oldest first in each bucket. The victim is the first key in the min_freq bucket. A get("d") would move d to the end of count 2 and leave e alone at count 1.</figcaption>
</figure>

Here's how each event plays out. A new key has been used once, so it goes into bucket 1 and `min_freq` becomes 1. An access moves the key from bucket f to bucket f + 1. If that leaves bucket f empty and f was `min_freq`, then `min_freq` becomes f + 1, because the key we just moved is sitting there. Eviction takes the first key in bucket `min_freq`. Each bucket keeps its keys in the order they arrived, so among keys used equally often we evict the least recently used one.

Every event touches one or two buckets, so all of them are O(1). Each bucket is an `OrderedDict` used as an ordered set, which gives us the arrival order for free:

```python
class LFUPolicy:
    def __init__(self):
        self.count: dict[str, int] = {}
        self.buckets = defaultdict(OrderedDict)  # count -> keys
        self.min_freq = 0

    def on_insert(self, key):
        self.count[key] = 1
        self.buckets[1][key] = None
        self.min_freq = 1

    def on_access(self, key):
        f = self.count[key]
        del self.buckets[f][key]
        if not self.buckets[f] and self.min_freq == f:
            self.min_freq = f + 1
        self.count[key] = f + 1
        self.buckets[f + 1][key] = None

    def victim(self):
        return next(iter(self.buckets[self.min_freq]))
```

There's one edge case. If a key is deleted or expires and that empties the bucket at `min_freq`, `victim` has to walk up to the next bucket that has keys. That's rare and usually short, and the next insert resets `min_freq` to 1 anyway.

LFU has a weakness of its own. Counts only ever go up, so a key that was hugely popular last week can sit in the cache forever with a count nothing new can catch. Real implementations add aging: every so often they halve all the counts so old popularity fades. Caffeine, the Java caching library, goes further with W-TinyLFU. It estimates counts in a small probabilistic sketch instead of keeping exact ones, and a new key only gets into the cache if it has been used more often than the entry it would push out.

## Stage 5 · In front of a database

So far the cache is the only place the data lives. In practice a cache sits in front of something slow like a database, and its job is to answer most reads without going there. Two things change. A miss should fetch the value from the database instead of failing, and a write has to reach the database too.

```python
class ReadThroughCache:
    def __init__(self, cache: ShardedLRUCache, store: Store): ...

    def get(self, key):
        try:
            return self._cache.get(key)
        except KeyError:
            return self._load(key)    # one load per key at a time

    def put(self, key, value, ttl=None):
        self._store.put(key, value)   # the database first
        self._cache.put(key, value, ttl)
```

On a miss `get` loads the value from the database, puts it in the cache and returns it. That makes this a **read-through** cache. `put` writes to the database first and then to the cache, which makes it **write-through**: a write isn't done until the database has it.

Why the database first? Think about what happens if the database write fails. If we had already updated the cache, it would now hold a value the database never accepted, and readers would see that value until it was evicted. Writing the database first means a failure leaves both sides as they were.

The alternative is **write-back**. Writes go only to the cache, and the entry is marked dirty. The database gets the value later, when the entry is evicted or a background flush runs. Writes become as fast as the cache, and many writes to one key collapse into a single database write. The price is that anything dirty is lost if the process dies before it's flushed, which is why most systems that care about their data choose write-through.

What happens when a popular entry expires? Say a thousand requests a second read `product:7`. The moment it expires, every one of those requests misses at once and all of them go to the database for the same row. That's a **cache stampede**, and it can take a database down at exactly the moment the cache was supposed to protect it.

The fix is to let only one of them do the load. We keep a dict of keys being loaded right now, each with a future. The first thread to miss puts a future there and goes to the database. Every thread that misses on the same key while the load is in flight finds the future and waits on it instead. When the load finishes, the first thread puts the value in the cache, completes the future so all the waiters get the value, and removes the key from the in-flight dict. A thousand misses become one query. This is usually called **single-flight**.

<figure class="wide">
<svg class="fig" viewBox="0 0 640 200" role="img" aria-label="Thread A misses on product:7 first and queries the database. Threads B and C miss while the load is in flight and wait on the future for product:7. The database result completes the future and all three get the value.">
<defs><marker id="lr5" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="30" width="96" height="32" class="node"/><text x="48" y="50" class="dmono" text-anchor="middle">thread A</text>
<rect x="0" y="100" width="96" height="32" class="node"/><text x="48" y="120" class="dmono" text-anchor="middle">thread B</text>
<rect x="0" y="150" width="96" height="32" class="node"/><text x="48" y="170" class="dmono" text-anchor="middle">thread C</text>
<path d="M520,26 L520,78 A40,8 0 0 0 600,78 L600,26" class="shape"/><ellipse cx="560" cy="26" rx="40" ry="8" class="shape"/><text x="560" y="104" class="dlabel" text-anchor="middle">database</text>
<line x1="98" y1="46" x2="514" y2="46" class="dedge" marker-end="url(#lr5)"/><text x="300" y="38" class="dlabel" text-anchor="middle">first miss: one query</text>
<rect x="230" y="118" width="190" height="36" class="node store"/><text x="325" y="141" class="dmono" text-anchor="middle">future for product:7</text>
<line x1="98" y1="116" x2="226" y2="130" class="dedge dash" marker-end="url(#lr5)"/><line x1="98" y1="166" x2="226" y2="144" class="dedge dash" marker-end="url(#lr5)"/>
<text x="160" y="190" class="elab" text-anchor="middle">later misses wait</text>
<line x1="540" y1="112" x2="424" y2="132" class="dedge dash" marker-end="url(#lr5)"/><text x="500" y="160" class="elab" text-anchor="middle">result completes it</text>
</svg>
<figcaption>Single-flight. A thousand misses on the same key turn into one database query.</figcaption>
</figure>

Notice that nobody holds the cache's lock while the database query runs. The query can take milliseconds, and holding a shard's lock that long would stall every other key in the shard. The lock is taken only to check the cache and later to insert the result.

There's one more race, and it's a subtle one. Thread A misses on `product:7` and starts loading. It reads the old price from the database, but before it puts it in the cache, thread B calls `put` with a new price, which updates the database and then the cache. Now A finishes and puts the old price it read into the cache, right over B's new one. The cache disagrees with the database until the entry expires.

The fix is a version number per key. `put` bumps the key's version. A load notes the version before it reads from the database and only caches its result if the version is still the same afterwards. If a write happened in the meantime, the load returns its value without caching it, and the next read loads the fresh one.
