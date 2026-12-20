+++
title = "LRU Cache"
description = "How a cache decides what to keep when it runs out of room."
weight = 2

[extra]
subtitle = "How a cache decides what to keep when it runs out of room."
status = "5 stages"
+++

A cache keeps a copy of slow-to-fetch data somewhere fast. Take an online store. Every product page reads its product from the database, which takes a couple of milliseconds. The products on the home page are read thousands of times a second, so each app server keeps a copy of them in its own memory, where a read takes about a microsecond.

The catch is that memory is small. The store has 10 million products and each server has room for maybe 100,000. So when the cache is full and a new product comes in, something has to go. Which one? A good bet is whatever was used longest ago, because what was used recently will probably be used again soon. That rule is called LRU, for least recently used, and a cache that follows it is an LRU cache.

We'll start with a plain dict, find where it falls short, and fix one problem at a time until the cache can sit in front of the database with many threads sharing it. We'll follow one product, `product:7`, which is on the home page and read thousands of times a second.

1. [An O(1) LRU cache](#stage-1-an-o-1-lru-cache): finding any key and the oldest key, both instantly.
2. [Entries that expire](#stage-2-entries-that-expire): keeping prices from going stale.
3. [Many threads](#stage-3-many-threads): why every read is a write, and shards.
4. [When LRU is the wrong bet](#stage-4-when-lru-is-the-wrong-bet): a nightly job that reads every product once.
5. [In front of a database](#stage-5-in-front-of-a-database): misses, writes and a thousand requests for the same product.

## Stage 1 · An O(1) LRU cache

Let's start with the simplest cache there is: a dict. Store with `cache[key] = value`, read with `cache[key]`. That works until memory runs out, because a dict never forgets anything. So we give the cache a capacity, say 100,000 entries, and when it's full and a new key arrives, we evict the least recently used key to make room.

That means the cache has to know which key was used longest ago. Two things need to be fast. Finding a key, which a dict already does. And keeping the keys in order of use, so we can move a key to the front whenever it's used and take the oldest key off the back when we need room.

Could a Python list keep that order? Taking from the back is fast, but moving a key from the middle to the front shifts everything in between. That's O(n), on every read, with 100,000 keys. A doubly linked list does better. Each node points to the node before it and the node after it, so we can unlink a node by connecting its two neighbours to each other, then link it back in at the front. That's a few pointer changes however long the list is, so O(1).

There's still one problem. To move a node we first have to find it, and walking the list to find it is O(n) again. That's where the dict comes back. Instead of mapping each key to its value, it maps each key to its node. The dict finds the node, and the list moves it:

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

The front of the list is the most recently used entry. Every `get` and `put` moves its node to the front, so whatever hasn't been touched for longest drifts to the back, which is where eviction looks:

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
    def __init__(self, capacity):
        self.capacity = capacity
        self.map = {}                          # key -> Node
        self.head, self.tail = Node(), Node()  # sentinels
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

`head` and `tail` are sentinel nodes, empty nodes that always sit at the two ends. Because of them every real node always has a neighbour on both sides, so `_unlink` and `_push_front` never need a special case for the first or last node. Each node also stores its own key, which looks redundant, but eviction needs it. When we take the node off the back, we have to delete its key from the dict too, and only the node knows which key that is. A miss raises `KeyError` instead of returning `None`, because `None` could be a value someone cached.

Python's `collections.OrderedDict` is this same structure, a dict plus a doubly linked list. We build it by hand because stage 4 needs to change how the order is kept.

So far a cached value stays good forever. Prices change, though.

## Stage 2 · Entries that expire

When the price of `product:7` changes in the database, the cache still has the old one. Let's say a price up to a minute old is fine. Each entry gets a time to live, or TTL, and once that's up the entry behaves as if it was never cached.

We'll do it the same way as the [KV store](@/systems/kv-store.md#stage-2-keys-that-expire). Each node stores the moment it expires, and `get` checks it. Nothing runs on a timer. An expired entry is only noticed, and deleted, when someone reads it. That's called lazy expiry:

```python
class Node:
    def __init__(self, key=None, value=None, expires_at=None):
        self.key, self.value = key, value
        self.expires_at = expires_at       # None means never
        self.prev = self.next = None

class LRUCache:
    def __init__(self, capacity, clock=time.monotonic):
        self.capacity, self.clock = capacity, clock
        self.map = {}
        self.head, self.tail = Node(), Node()
        self.head.next, self.tail.prev = self.tail, self.head

    def _expired(self, node):
        return (node.expires_at is not None
                and node.expires_at <= self.clock())

    def get(self, key):
        node = self.map[key]
        if self._expired(node):
            self._unlink(node)
            del self.map[key]
            raise KeyError(key)
        self._unlink(node)
        self._push_front(node)
        return node.value

    def put(self, key, value, ttl=None):
        if key in self.map:
            self._unlink(self.map[key])
        elif len(self.map) == self.capacity:
            lru = self.tail.prev
            self._unlink(lru)
            del self.map[lru.key]
        expires_at = None if ttl is None else self.clock() + ttl
        node = Node(key, value, expires_at)
        self.map[key] = node
        self._push_front(node)
```

`_unlink` and `_push_front` don't change. The clock is passed in so a test can move time by hand.

In the KV store, lazy expiry had a hole: a key nobody reads again stays in memory forever. Here eviction closes it. An expired entry can't be read, because the first `get` deletes it, so it's never moved to the front again. As other entries get used it drifts to the back, and eviction removes it. The only cost is the slot it holds while it drifts.

Notice what we just did. Exact expiry would delete every entry the moment it expired, which needs a timer or a background sweep. Instead we let expired entries linger a little and count on eviction to clean them up. Keep that trade in mind, exact bookkeeping against approximate bookkeeping that's nearly as good and much cheaper. It comes up in every stage from here.

## Stage 3 · Many threads

Thousands of requests a second read `product:7`, on many threads at once. You might think readers can share a lock, since `get` only reads. But it doesn't only read: `get` moves a node to the front, which rewires four pointers. Two threads doing that at the same moment can leave the list tangled for good. In an LRU cache, every operation is a write.

So the simplest fix is one lock around everything, the same wrapper as the [KV store](@/systems/kv-store.md#stage-3-thread-safety):

```python
class LockedLRUCache(LRUCache):
    def __init__(self, capacity, clock=time.monotonic):
        super().__init__(capacity, clock)
        self._lock = threading.Lock()

    def get(self, key):
        with self._lock:
            return super().get(key)

    def put(self, key, value, ttl=None):
        with self._lock:
            super().put(key, value, ttl)
```

That's correct, but now every thread waits on the same lock, even threads reading completely different products. A cache is one of the busiest objects in a service, so that one lock becomes the bottleneck.

The fix is to split the cache into shards. Instead of one cache of 100,000 entries we keep 16 independent caches of 6,250 entries, each with its own lock. A key always goes to the same shard, picked by `hash(key) % 16`, so two threads only wait for each other when their keys land in the same shard:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 200" role="img" aria-label="Keys product:7, product:42 and product:913 go through hash of key mod 4 and each lands in one of four shards. Each shard has its own lock and its own LRU list.">
<defs><marker id="lr3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="0" y="62" class="dmono">product:7</text>
<line x1="84" y1="58" x2="166" y2="90" class="dedge" marker-end="url(#lr3)"/>
<text x="0" y="102" class="dmono">product:42</text>
<line x1="84" y1="98" x2="166" y2="100" class="dedge" marker-end="url(#lr3)"/>
<text x="0" y="142" class="dmono">product:913</text>
<line x1="84" y1="138" x2="166" y2="110" class="dedge" marker-end="url(#lr3)"/>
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
<figcaption>A key always hashes to the same shard, so threads only wait for each other when their keys land in the same shard. Four shards here to save space, sixteen in the real cache.</figcaption>
</figure>

```python
class ShardedLRUCache:
    def __init__(self, capacity, shards=16):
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

What did we give up? Each shard evicts its own least recently used entry, which might be much newer than the oldest entry in some other shard. So the cache as a whole is only approximately LRU. That's the exact against approximate trade again, and almost every production cache makes it.

In CPython the global interpreter lock already lets only one thread run Python code at a time, so here shards cut down the waiting but don't make anything run in parallel. In free-threaded Python, Go or Java, the shards really do run side by side. The locks are needed either way, because a thread can be switched out halfway through `_unlink`.

Redis goes even further toward approximate. It keeps no linked list at all. Each key stores when it was last used, and when memory is full Redis picks five random keys and evicts the one used longest ago. That's a few bytes per key instead of two pointers, and it comes very close to true LRU. Redis finds expired keys the same way, as the [KV store](@/systems/kv-store.md#stage-3-thread-safety) describes, by checking a few random keys instead of keeping an exact structure. And hashing keys to shards comes back in the [rate limiter](@/systems/rate-limiter.md#stage-4-many-threads), where buckets hash to a fixed set of locks.

## Stage 4 · When LRU is the wrong bet

LRU bets that what was used recently will be used again. Here's where that bet loses. Every night a job reads all 10 million products once to rebuild the search index. Each product it reads becomes the most recently used, so the scan pushes everything else out, `product:7` included. In the morning the cache is full of products nobody wants.

What we'd rather keep is what gets used often, not what was used last. That rule is called LFU, for least frequently used. To try a different rule without rewriting the cache, let's pull the rule out into its own object, called a policy. The cache keeps a plain dict of keys to values, tells the policy whenever a key is inserted, read or removed, and asks it which key to evict:

```python
class Cache:
    def __init__(self, capacity, policy):
        self.capacity, self.policy = capacity, policy
        self.data = {}

    def get(self, key):
        value = self.data[key]        # KeyError on a miss
        self.policy.on_access(key)
        return value

    def put(self, key, value):
        if key in self.data:
            self.policy.on_access(key)
        else:
            if len(self.data) == self.capacity:
                old = self.policy.victim()
                self.policy.on_remove(old)
                del self.data[old]
            self.policy.on_insert(key)
        self.data[key] = value
```

TTLs and locks work exactly as before, so they're left out to keep this short. An LRU policy is stage 1's linked list moved into its own class: `on_access` moves the key to the front and `victim` returns the key at the back. The interesting one is LFU.

The obvious LFU keeps a count per key and evicts the key with the smallest count. But finding the smallest means scanning every key, or keeping a heap, which costs O(log n) on every read. Here's a better trick: group keys by their count. Keep a dict from each count to the keys that have exactly that count, and remember the smallest count that has any keys, called `min_freq`:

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

A new key has been used once, so it goes into bucket 1 and `min_freq` becomes 1. A read moves a key from bucket f to bucket f + 1. If that empties bucket f and f was the smallest count, `min_freq` goes up by one. To evict, take the first key in bucket `min_freq`. Keys join a bucket at the end, so among keys used equally often, the one that's been there longest goes first.

This is stage 1 in a new shape. LFU is a stack of small LRU lists, one per count, and eviction takes from the bottom one. Every step touches one or two buckets, so everything is O(1). Each bucket is an `OrderedDict` used as an ordered set:

```python
class LFUPolicy:
    def __init__(self):
        self.count = {}                          # key -> count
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

    def on_remove(self, key):
        del self.buckets[self.count.pop(key)][key]

    def victim(self):
        while not self.buckets[self.min_freq]:
            self.min_freq += 1
        return next(iter(self.buckets[self.min_freq]))
```

`victim` walks up from `min_freq` because removing a key, for example when it expires, can leave the smallest bucket empty. That's rare and the walk is short.

LFU has a weakness of its own: counts only go up. A product that was hugely popular last month keeps a count nothing new can catch, so it never leaves. Real caches fix that with aging, which halves every count now and then so old popularity fades. Caffeine, a popular Java cache, goes further. It estimates counts in a small probabilistic structure instead of storing them exactly, and only lets a new key in if it's been used more often than the key it would replace. Both are the approximate side of the trade again, and here approximate is actually better, because popularity changes and an exact count remembers too much.

## Stage 5 · In front of a database

So far the cache has been the only copy of the data. In real life it sits in front of the database, which has the real price of `product:7`. Two things change. A miss should fetch the value from the database instead of raising an error, and a write has to update the database too:

```python
class ReadThroughCache:
    def __init__(self, cache, store, ttl=60.0):
        self._cache, self._store, self._ttl = cache, store, ttl

    def get(self, key):
        try:
            return self._cache.get(key)
        except KeyError:
            value = self._store.get(key)   # a miss reads the database
            self._cache.put(key, value, self._ttl)
            return value

    def put(self, key, value):
        self._store.put(key, value)        # the database first
        self._cache.put(key, value, self._ttl)
```

`store` is anything with `get` and `put`, like a thin wrapper around the database. Reading from the database on a miss is called read-through, and writing to both is called write-through. Why the database first? If the database write failed after we'd updated the cache, the cache would hold a price the database never accepted. Writing the database first means a failure leaves both as they were. The alternative, write-back, writes only to the cache and saves to the database later. It's faster, but anything not yet saved is lost if the process dies.

Are we done? Not quite. Watch what happens when `product:7` expires. A thousand requests a second read it, so the moment it expires, all of them miss at once and go to the database for the same row. That's called a cache stampede, and it can take the database down at exactly the moment the cache was supposed to protect it.

The fix is to let only one request do the load. The first thread to miss starts the query and leaves a placeholder, a `Future`, that says the load is in progress. Every thread that misses on the same key while the query runs finds the future and waits on it. When the result comes back, the first thread puts it in the cache and hands it to everyone waiting. A thousand misses become one query. This is called single-flight:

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

Nobody holds a lock while the query runs. It takes milliseconds, and holding a shard's lock that long would stall every other key in the shard.

A stampede is the [rate limiter's](@/systems/rate-limiter.md#stage-6-a-million-requests-per-second) hot key in another form: everyone on one key at the same moment. There's a second way to cause one. Entries cached at the same moment with the same TTL also expire at the same moment. So we add a little randomness to each TTL, the same way [retries add jitter](@/systems/rate-limiter.md#stage-9-retries-with-backoff) to their waits so they don't all arrive together.

There's one more race, and it's subtle. Thread A misses on `product:7` and reads the old price from the database. Before A puts it in the cache, thread B writes a new price, to the database and then to the cache. Then A finishes and puts the old price in the cache, on top of B's new one. The cache is now wrong until the entry expires.

The fix is a version number per key. Every `put` bumps the key's version. A load notes the version before it reads the database and only caches its result if the version hasn't changed. If a write happened in the meantime, the load returns its value without caching it, and the next read fetches the fresh one. Here's the cache with single-flight, TTL jitter and the version check:

```python
class ReadThroughCache:
    def __init__(self, cache, store, ttl=60.0):
        self._cache, self._store, self._ttl = cache, store, ttl
        self._mu = threading.Lock()   # guards the two dicts below
        self._inflight = {}           # key -> Future of its load
        self._versions = {}           # key -> writes so far

    def get(self, key):
        try:
            return self._cache.get(key)
        except KeyError:
            return self._load(key)

    def _load(self, key):
        with self._mu:
            fut = self._inflight.get(key)
            leader = fut is None
            if leader:
                fut = self._inflight[key] = Future()
                version = self._versions.get(key, 0)
        if not leader:
            return fut.result()           # wait for the leader
        try:
            value = self._store.get(key)  # no lock held here
            ttl = self._ttl * random.uniform(0.9, 1.1)
            with self._mu:
                if self._versions.get(key, 0) == version:
                    self._cache.put(key, value, ttl)
            fut.set_result(value)
            return value
        except Exception as e:
            fut.set_exception(e)          # waiters get the error too
            raise
        finally:
            with self._mu:
                del self._inflight[key]

    def put(self, key, value):
        self._store.put(key, value)       # the database first
        with self._mu:
            self._versions[key] = self._versions.get(key, 0) + 1
            self._cache.put(key, value, self._ttl)
```

The first thread to miss becomes the leader: it creates the future and notes the version. Everyone else waits on `fut.result()`. If the load fails, every waiter gets the same error, since they all asked at the same moment. The `finally` removes the in-flight entry so the next miss starts a fresh load. `_mu` is one lock for all keys, which a busy service would split up like the shards, and a real implementation would only keep a version while a load for that key is in flight.

Remembering what you started from and refusing to write if it changed is called optimistic concurrency, and the [KV store](@/systems/kv-store.md#stage-4-nested-transactions) points to it for conflicting transactions. Facebook's memcache handles both of this stage's problems with one idea, called leases. A miss hands out a token, only the holder of the token may fill the entry, and a write in the meantime cancels the token, so a stale fill is rejected.

## The whole design

Every thread hashes its key to a shard, each shard has its own lock and eviction policy, and misses funnel through single-flight to the database:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 214" role="img" aria-label="Threads hash each key to one of the shards. Each shard has its own lock, eviction policy and dict. A miss goes to the in-flight loads, which send one query per key to the database.">
<defs><marker id="lw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="84" width="90" height="46" class="node"/><text x="45" y="111" class="dmono" text-anchor="middle">threads</text>
<rect x="116" y="88" width="104" height="38" class="node design"/><text x="168" y="111" class="dmono" text-anchor="middle">hash % 16</text>
<line x1="92" y1="107" x2="112" y2="107" class="dedge" marker-end="url(#lw)"/>
<line x1="222" y1="100" x2="246" y2="44" class="dedge" marker-end="url(#lw)"/>
<line x1="222" y1="107" x2="246" y2="107" class="dedge" marker-end="url(#lw)"/>
<line x1="222" y1="114" x2="246" y2="170" class="dedge" marker-end="url(#lw)"/>
<rect x="250" y="16" width="150" height="46" class="node store"/><text x="325" y="36" class="ntitle sm" text-anchor="middle">shard 0</text><text x="325" y="53" class="nline sm" text-anchor="middle">lock · policy · dict</text>
<rect x="250" y="84" width="150" height="46" class="node store"/><text x="325" y="104" class="ntitle sm" text-anchor="middle">shard 1</text><text x="325" y="121" class="nline sm" text-anchor="middle">lock · policy · dict</text>
<rect x="250" y="152" width="150" height="46" class="node store"/><text x="325" y="172" class="ntitle sm" text-anchor="middle">shard 2</text><text x="325" y="189" class="nline sm" text-anchor="middle">lock · policy · dict</text>
<rect x="468" y="20" width="160" height="40" class="node design"/><text x="548" y="44" class="dmono" text-anchor="middle">in-flight loads</text>
<line x1="402" y1="102" x2="464" y2="52" class="dedge dash" marker-end="url(#lw)"/>
<text x="436" y="66" class="elab" text-anchor="end">miss</text>
<path d="M488.0,128 L488.0,184 A60.0,8 0 0 0 608.0,184 L608.0,128" class="shape"/><ellipse cx="548" cy="128" rx="60.0" ry="8" class="shape"/><text x="548" y="166.0" class="dmono" text-anchor="middle">database</text>
<line x1="548" y1="62" x2="548" y2="116" class="dedge" marker-end="url(#lw)"/>
<text x="540" y="96" class="elab" text-anchor="end">one query per key</text>
</svg>
<figcaption>The whole cache. A hit stays inside one shard. A miss joins the in-flight load for its key, so the database sees one query however many threads missed. A put writes the database first, then the shard.</figcaption>
</figure>

Looking back, every decision was a choice between exact and approximate bookkeeping:

| Decision | Bookkeeping | What it buys | What it costs |
|---|---|---|---|
| Dict plus doubly linked list | exact LRU | O(1) get and put | two pointers per entry, every get is a write |
| Lazy expiry, eviction cleans up | approximate | no timer or sweep | expired entries hold slots for a while |
| Shards with their own locks | approximate LRU | threads on different keys don't wait | eviction is per shard, not global |
| Sampling instead of a list (Redis) | approximate LRU | a few bytes per key | evicts a nearly oldest key |
| LFU with count buckets | exact counts | survives a full scan | old favourites never leave |
| Aging or estimated counts | approximate counts | popularity can fade | counts are estimates |
| Single-flight and a version check | exact where it matters | one query per burst, no stale overwrite | a racing load isn't cached |

Exactness is spent only where being wrong would hurt, on the value we serve. Everywhere else the cache settles for approximate, and gets speed and memory in return.

## What we left out

A cache shared by many servers, like Memcached or a Redis cluster, has to be split across machines, which brings consistent hashing and hot keys. Caching misses, so repeated requests for a product that doesn't exist don't reach the database every time, is called negative caching. When other services write to the database directly, the cache needs to be told, often by streaming the database's change log to it. And real caches usually budget bytes rather than entries, since one cached page can be a thousand times bigger than another.

## Further reading

- [An O(1) algorithm for implementing the LFU cache eviction scheme](http://dhruvbird.com/lfu.pdf), Shah, Mitra and Matani. The count-bucket structure from stage 4, in six pages.
- [TinyLFU: A Highly Efficient Cache Admission Policy](https://arxiv.org/abs/1512.00727), Einziger, Friedman and Manes. The estimated counts and admission idea behind Caffeine.
- [Caffeine: Efficiency](https://github.com/ben-manes/caffeine/wiki/Efficiency). Hit rates for LRU, LFU and W-TinyLFU on real traces, including scans.
- [Key eviction](https://redis.io/docs/latest/develop/reference/eviction/), Redis docs. Approximate LRU by sampling, and Redis's LFU mode.
- [Scaling Memcache at Facebook](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala), Nishtala et al. Leases for stampedes and stale fills, and a cache at enormous scale.
- [singleflight](https://pkg.go.dev/golang.org/x/sync/singleflight), Go. A small, widely used single-flight implementation worth reading.
