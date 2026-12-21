+++
title = "LRU Cache"
description = "How a cache decides what to keep when it runs out of room."
weight = 2

[extra]
subtitle = "How a cache decides what to keep when it runs out of room."
status = "5 stages"
+++

A service that reads from a database pays for every read. A read from the database takes about 2 milliseconds, because it crosses the network and may touch a disk. A read from the server's own memory takes about a microsecond, 2,000 times less. And most reads ask for the same few items again and again, like the items on a home page or the settings of a user who is active right now. So it pays to keep a copy of those items in memory.

A *cache* is that copy: a store in fast memory that holds some of the data, so that most reads never reach the database. The catch is that memory is small. Say the database holds 10 million items of about 1 KB each, which is 10,000,000 × 1 KB = 10 GB. Each server can spare 100 MB for its cache, so it has room for 100 MB / 1 KB = 100,000 items, one in every 100. When the cache is full and a new item comes in, something has to go. Which one? A good bet is the item used longest ago, because what was used recently will probably be used again soon. That rule is called *least recently used*, LRU, and a cache that follows it is an *LRU cache*.

How much does a cache save? Say each server handles 10,000 reads per second. If the cache answers 9 out of every 10, its *hit rate* is 90%, and the database sees 10,000 × 1/10 = 1,000 reads per second from that server instead of 10,000. A read the cache can answer is a *hit*, and one it can't is a *miss*.

Two facts shape the design. The cache sits on the path of every read, so reading and writing it has to take constant time, whatever its size. And it's allowed to be slightly wrong about which item is oldest. Evicting the second-oldest item instead of the oldest costs at most one extra database read later. What it may never do is hand back a value it shouldn't.

That gives the trade-off this page keeps coming back to: *exact* bookkeeping against *approximate* bookkeeping. Keeping exact track of every item's age, every expiry and every count costs time, memory and locks. An approximation that's nearly as good is often much cheaper. If memory were unlimited, we'd keep everything and need none of this. Since it isn't, each stage decides how exact to be.

This page builds a cache inside one server's memory. Caches shared over the network, like Memcached or a Redis cluster, come up only in passing.

To follow the cache by hand, we'll shrink it to room for 3 items and use keys `a`, `b`, `c` and `d`. Key `a` is the popular one, the item on the home page that everybody reads, and we'll follow it through every stage.

1. [An O(1) LRU cache](#stage-1-an-o-1-lru-cache): finding any key and the oldest key, both in constant time.
2. [Entries that expire](#stage-2-entries-that-expire): a copy that goes stale when the database changes.
3. [Many threads](#stage-3-many-threads): why every read is a write, and shards.
4. [When LRU is the wrong bet](#stage-4-when-lru-is-the-wrong-bet): a job that reads every item once.
5. [In front of a database](#stage-5-in-front-of-a-database): misses, writes, and a hundred requests for the same item.

## Stage 1 · An O(1) LRU cache

Let's start with the simplest cache there is: a dict. We store with `cache[key] = value` and read with `cache[key]`. That works until memory runs out, because a dict never forgets anything. So we give the cache a capacity, 3 items for our example, and when it's full and a new key arrives, we evict the least recently used key to make room.

That means the cache has to know which key was used longest ago. Two things need to be fast. Finding a key, which a dict already does in constant time. And keeping the keys in order of use, so that every time a key is used we can move it to the front, and when we need room we can take the oldest key off the back.

Could a Python list keep that order? Taking from the back is fast, but moving a key from the middle to the front shifts every key in between. With 100,000 keys that's up to 100,000 steps, on every read. That's O(n). A *doubly linked list* does better. Each node points to the node before it and the node after it, so we can take a node out by pointing its two neighbours at each other, and put it back in at the front by changing a few more pointers. That's the same handful of steps however long the list is, so O(1).

There's one problem left. To move a node, we first have to find it, and walking the list to find it is O(n) again. That's where the dict comes back. Instead of mapping each key to its value, it maps each key to its node. The dict finds the node, and the list moves it:

```python
class Node:
    def __init__(self, key=None, value=None):
        self.key = key        # "a"
        self.value = value    # 1
        self.prev = None      # the node used just after this one
        self.next = None      # the node used just before this one

class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity          # 3
        self.nodes: dict[str, Node] = {}  # "a" -> its node
        # two empty nodes that always sit at the ends:
        # head <-> most recent <-> ... <-> least recent <-> tail
        self.head, self.tail = Node(), Node()
        self.head.next, self.tail.prev = self.tail, self.head

    def _unlink(self, node: Node) -> None:
        node.prev.next = node.next
        node.next.prev = node.prev

    def _push_front(self, node: Node) -> None:
        node.prev, node.next = self.head, self.head.next
        self.head.next.prev = node
        self.head.next = node

    def get(self, key: str):
        node = self.nodes[key]        # raises KeyError on a miss
        self._unlink(node)
        self._push_front(node)        # now the most recent
        return node.value

    def put(self, key: str, value) -> None:
        if key in self.nodes:
            self._unlink(self.nodes[key])
        elif len(self.nodes) == self.capacity:
            oldest = self.tail.prev   # least recently used
            self._unlink(oldest)
            del self.nodes[oldest.key]
        node = Node(key, value)
        self.nodes[key] = node
        self._push_front(node)
```

`head` and `tail` are *sentinel* nodes. They hold no key, and they always sit at the two ends of the list. Because of them, every real node always has a node on both sides, so `_unlink` and `_push_front` never need a special case for an empty list or for the first or last node. The front of the list, right after `head`, is the most recently used key. The back, right before `tail`, is the least recently used, and that's where `put` evicts from.

Each node also stores its own key, which looks redundant, since the dict already has it. But eviction needs it. When we take the oldest node off the back, we have to delete its key from the dict too, and only the node can tell us which key that is. And a miss raises `KeyError` instead of returning `None`, because `None` could be a value someone cached.

Let's replay a short sequence on a cache with room for 3:

| Step | Call | List, most recent first | What happened |
|---|---|---|---|
| 1 | `put("a", 1)` | a | |
| 2 | `put("b", 2)` | b, a | |
| 3 | `put("c", 3)` | c, b, a | the cache is full |
| 4 | `get("a")` | a, c, b | `a` moves to the front |
| 5 | `put("d", 4)` | d, a, c | full, so `b` at the back is evicted |

A `get("b")` now raises `KeyError`, a miss. Notice that the read in step 4 is what saved `a`. Without it, `a` would have been at the back in step 5. Here's what the cache holds after step 5:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 198" role="img" aria-label="The cache after step 5. A dict maps keys d, a and c to their nodes. The nodes form a doubly linked list between two empty sentinels: head, d, a, c, tail. d is the most recent and c the least recent, so c is evicted next.">
<defs><marker id="lm" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="0" y="29" class="nline">dict</text>
<rect x="0" y="80" width="70" height="56" class="node"/>
<text x="35" y="105" class="dmono" text-anchor="middle">head</text>
<text x="35" y="121" class="nline sm" text-anchor="middle">empty</text>
<rect x="138" y="10" width="60" height="30" class="node design"/>
<text x="168" y="30" class="dmono" text-anchor="middle">"d"</text>
<line x1="168" y1="42" x2="168" y2="76" class="dedge" marker-end="url(#lm)"/>
<rect x="120" y="80" width="96" height="56" class="node store"/>
<text x="168" y="105" class="dmono" text-anchor="middle">key "d"</text>
<text x="168" y="121" class="dmono" text-anchor="middle">value 4</text>
<rect x="288" y="10" width="60" height="30" class="node design"/>
<text x="318" y="30" class="dmono" text-anchor="middle">"a"</text>
<line x1="318" y1="42" x2="318" y2="76" class="dedge" marker-end="url(#lm)"/>
<rect x="270" y="80" width="96" height="56" class="node store"/>
<text x="318" y="105" class="dmono" text-anchor="middle">key "a"</text>
<text x="318" y="121" class="dmono" text-anchor="middle">value 1</text>
<rect x="438" y="10" width="60" height="30" class="node design"/>
<text x="468" y="30" class="dmono" text-anchor="middle">"c"</text>
<line x1="468" y1="42" x2="468" y2="76" class="dedge" marker-end="url(#lm)"/>
<rect x="420" y="80" width="96" height="56" class="node store"/>
<text x="468" y="105" class="dmono" text-anchor="middle">key "c"</text>
<text x="468" y="121" class="dmono" text-anchor="middle">value 3</text>
<rect x="570" y="80" width="70" height="56" class="node"/>
<text x="605" y="105" class="dmono" text-anchor="middle">tail</text>
<text x="605" y="121" class="nline sm" text-anchor="middle">empty</text>
<line x1="74" y1="108" x2="116" y2="108" class="dedge" marker-end="url(#lm)" marker-start="url(#lm)"/>
<line x1="220" y1="108" x2="266" y2="108" class="dedge" marker-end="url(#lm)" marker-start="url(#lm)"/>
<line x1="370" y1="108" x2="416" y2="108" class="dedge" marker-end="url(#lm)" marker-start="url(#lm)"/>
<line x1="520" y1="108" x2="566" y2="108" class="dedge" marker-end="url(#lm)" marker-start="url(#lm)"/>
<text x="168" y="156" class="elab" text-anchor="middle">most recent</text>
<text x="468" y="156" class="elab" text-anchor="middle">least recent, evicted next</text>
<text x="0" y="186" class="tick">each arrow pair is a prev and a next pointer: 2 × 8 = 16 bytes per entry on top of the item</text>
</svg>
<figcaption>The dict finds a node in one step, and the list keeps the order of use. <code>b</code> was evicted in step 5, so <code>c</code> is the next to go.</figcaption>
</figure>

What does the ordering cost? Two pointers per entry, `prev` and `next`. At 8 bytes each that's 16 bytes per entry, and for 100,000 entries 100,000 × 16 = 1,600,000 bytes, 1.6 MB, next to the 100 MB of items. (Python objects carry more overhead than that, but the structure itself costs two pointers per entry.)

Python's `collections.OrderedDict` is this same structure, a dict plus a doubly linked list. We build it by hand because stages 2 and 4 change what each node holds.

So far a cached value stays good forever. But the database changes.

## Stage 2 · Entries that expire

When `a` changes in the database, the cache still has the old value. How old is acceptable? That depends on the data. Let's say a value up to a minute old is fine for our items. So each entry gets a *time to live*, or TTL, of 60 seconds, and once it's up the entry behaves as if it was never cached.

We'll do it the same way as the [KV store](@/systems/kv-store.md#stage-2-keys-that-expire). Each node stores the time it expires, and `get` checks it. Nothing runs on a timer. An expired entry is only noticed, and deleted, when someone reads it. That's called *lazy expiry*. Like the rate limiter's early stages, we pass the time in as `now`, in seconds, so we can replay it by hand:

```python
class Node:
    def __init__(self, key=None, value=None, expires_at=None):
        self.key = key
        self.value = value
        self.expires_at = expires_at  # e.g. 60, or None for never
        self.prev = None
        self.next = None

class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.nodes: dict[str, Node] = {}
        self.head, self.tail = Node(), Node()
        self.head.next, self.tail.prev = self.tail, self.head

    def _unlink(self, node: Node) -> None:
        node.prev.next = node.next
        node.next.prev = node.prev

    def _push_front(self, node: Node) -> None:
        node.prev, node.next = self.head, self.head.next
        self.head.next.prev = node
        self.head.next = node

    def get(self, key: str, now: float):
        node = self.nodes[key]
        if node.expires_at is not None and node.expires_at <= now:
            # expired: forget it and report a miss
            self._unlink(node)
            del self.nodes[key]
            raise KeyError(key)
        self._unlink(node)
        self._push_front(node)
        return node.value

    def put(self, key: str, value, now: float,
            ttl: float | None = None) -> None:
        if key in self.nodes:
            self._unlink(self.nodes[key])
        elif len(self.nodes) == self.capacity:
            oldest = self.tail.prev
            self._unlink(oldest)
            del self.nodes[oldest.key]
        # put("a", 1, now=0, ttl=60) expires at 0 + 60 = 60
        expires_at = None if ttl is None else now + ttl
        node = Node(key, value, expires_at)
        self.nodes[key] = node
        self._push_front(node)
```

Only three things changed. A node has an `expires_at`. `put` sets it to `now + ttl`, or leaves it `None` for an entry that never expires. And `get` checks it before anything else. The check is `expires_at <= now`, so an entry put at 0 with a TTL of 60 is still there at 59 and gone at 60.

Let's replay. We put `a`, `b` and `c` at time 0 with a TTL of 60. At 30, `get("a")` finds `expires_at` = 60, which is later than 30, so it's a hit and `a` moves to the front. At 60, `get("a")` finds 60 ≤ 60, so it deletes `a` and raises `KeyError`. The next read of `a` will have to go to the database, which is exactly what we want after a minute.

In the KV store, lazy expiry had a hole: a key that nobody reads again stays in memory forever. Here eviction closes it. Say we put `a` and `b` with a TTL of 60 and `c` with a shorter TTL of 30, all at time 0, and then read `a` at 10 and `b` at 20. At 30 `c` expires, but nobody notices. Because it's never read, it never moves to the front, so it drifts to the back. At 40 a new key `d` arrives, the cache is full, and eviction takes the node at the back, which is `c`:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 178" role="img" aria-label="At 30 the list is b, a, c, and c has expired but is still in the cache at the back. At 40 put d arrives, the cache is full, and eviction removes c. The list becomes d, b, a.">
<defs><marker id="lt" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="0" y="40" class="nline">at 30</text>
<rect x="110" y="10" width="110" height="46" class="node store"/>
<text x="165" y="30" class="dmono" text-anchor="middle">"b"</text>
<text x="165" y="46" class="nline sm" text-anchor="middle">expires_at 60</text>
<line x1="224" y1="33" x2="246" y2="33" class="dedge" marker-end="url(#lt)" marker-start="url(#lt)"/>
<rect x="250" y="10" width="110" height="46" class="node store"/>
<text x="305" y="30" class="dmono" text-anchor="middle">"a"</text>
<text x="305" y="46" class="nline sm" text-anchor="middle">expires_at 60</text>
<line x1="364" y1="33" x2="386" y2="33" class="dedge" marker-end="url(#lt)" marker-start="url(#lt)"/>
<rect x="390" y="10" width="110" height="46" class="shape"/>
<text x="445" y="30" class="dmono" text-anchor="middle">"c"</text>
<text x="445" y="46" class="nline sm" text-anchor="middle">expires_at 30</text>
<text x="534" y="38" class="elab">expired</text>
<text x="0" y="120" class="nline">at 40</text>
<rect x="110" y="90" width="110" height="46" class="node store"/>
<text x="165" y="110" class="dmono" text-anchor="middle">"d"</text>
<text x="165" y="126" class="nline sm" text-anchor="middle">expires_at 100</text>
<line x1="224" y1="113" x2="246" y2="113" class="dedge" marker-end="url(#lt)" marker-start="url(#lt)"/>
<rect x="250" y="90" width="110" height="46" class="node store"/>
<text x="305" y="110" class="dmono" text-anchor="middle">"b"</text>
<text x="305" y="126" class="nline sm" text-anchor="middle">expires_at 60</text>
<line x1="364" y1="113" x2="386" y2="113" class="dedge" marker-end="url(#lt)" marker-start="url(#lt)"/>
<rect x="390" y="90" width="110" height="46" class="node store"/>
<text x="445" y="110" class="dmono" text-anchor="middle">"a"</text>
<text x="445" y="126" class="nline sm" text-anchor="middle">expires_at 60</text>
<text x="534" y="118" class="elab">c evicted</text>
<text x="110" y="166" class="tick">most recent on the left; c has expired, but nothing has noticed</text>
</svg>
<figcaption>Nobody reads <code>c</code> after it expires, so it stays at the back, and the next eviction removes it. <code>d</code> was put at 40 with a TTL of 60, so it expires at 40 + 60 = 100.</figcaption>
</figure>

So the only cost of lazy expiry is the slot an expired entry holds until it's evicted. This is our first approximate choice. Exact expiry would delete every entry at the moment it expired, which needs a timer or a background sweep. Instead we let expired entries linger and count on eviction to clean up after them.

## Stage 3 · Many threads

A server reads its cache from many threads at once. Say 16. Since `get` only reads, couldn't the threads share the cache without a lock? No, because `get` doesn't only read. It moves a node to the front, and that rewrites four pointers.

Here's how that goes wrong. The list is head, `d`, `a`, `c`. Thread A reads `a` and thread B reads `c` at the same moment. Both take their node out, which leaves head, `d`, and then both put their node at the front. Both read `head.next`, which is `d`, and both point their node's `next` at `d`. Then A sets `head.next` to `a`, and B sets `head.next` to `c`. The list now runs head, `c`, `d`, and `a` isn't in it at all, even though the dict still has it. It will never be evicted, and the next time `a` is unlinked, the pointers it rewrites belong to nodes that are no longer its neighbours. In an LRU cache, every read is a write.

The simplest fix is one lock around every `get` and `put`. That's correct, but now all 16 threads wait in one line for the busiest object in the service, even when they're reading different keys.

The fix is the same one the [rate limiter](@/systems/rate-limiter.md#stage-4-many-threads) uses. We split the cache into *shards*: many small LRU caches, each with its own lock, and a key always goes to the same one, picked by `hash(key) % 1000`. `hash` turns a string into a large integer, always the same for the same string, and `% 1000` turns that into a number from 0 to 999. Two threads only wait for each other when their keys land in the same shard:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 190" role="img" aria-label="Keys are hashed to one of 1,000 shards. Key a lands on shard 382 and key d on shard 744. Each shard has its own lock and room for 100 entries.">
<defs><marker id="ls" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="40" width="90" height="32" class="node"/>
<text x="45" y="61" class="dmono" text-anchor="middle">"a"</text>
<rect x="0" y="120" width="90" height="32" class="node"/>
<text x="45" y="141" class="dmono" text-anchor="middle">"d"</text>
<rect x="140" y="78" width="160" height="34" class="node design"/>
<text x="220" y="100" class="dmono" text-anchor="middle">hash(key) % 1000</text>
<line x1="92" y1="56" x2="136" y2="88" class="dedge"/><line x1="92" y1="136" x2="136" y2="102" class="dedge"/>
<rect x="380" y="14" width="250" height="34" class="node store"/>
<text x="390" y="36" class="dmono" style="white-space:pre">shard 0   lock · 100 entries</text>
<rect x="380" y="58" width="250" height="34" class="node store"/>
<text x="390" y="80" class="dmono" style="white-space:pre">shard 382 lock · 100 entries "a"</text>
<rect x="380" y="102" width="250" height="34" class="node store"/>
<text x="390" y="124" class="dmono" style="white-space:pre">shard 744 lock · 100 entries "d"</text>
<rect x="380" y="146" width="250" height="34" class="node store"/>
<text x="390" y="168" class="dmono" style="white-space:pre">shard 999 lock · 100 entries</text>
<text x="505" y="56" class="tick" text-anchor="middle">⋮</text>
<text x="505" y="144" class="tick" text-anchor="middle">⋮</text>
<line x1="302" y1="92" x2="376" y2="76" class="dedge" marker-end="url(#ls)"/>
<line x1="302" y1="98" x2="376" y2="119" class="dedge dash" marker-end="url(#ls)"/>
</svg>
<figcaption>1,000 shards, each a stage 2 cache with its own lock. The shard numbers are examples: Python&#39;s <code>hash</code> of a string changes each time the process starts, but stays the same while it runs.</figcaption>
</figure>

Why 1,000 shards? With 16 threads, at most 15 others can hold a lock when a read arrives. A key's shard is one of 1,000, so the chance that one of them holds its lock is at most 15 / 1,000 = 1.5%. The cache's 100,000 entries are divided evenly, 100,000 / 1,000 = 100 per shard:

```python
import threading

class ShardedLRUCache:
    def __init__(self, capacity: int, shards: int = 1000):
        per_shard = capacity // shards   # 100,000 // 1,000 = 100
        self.shards = [LRUCache(per_shard) for _ in range(shards)]
        self.locks = [threading.Lock() for _ in range(shards)]

    def _index(self, key: str) -> int:
        # the same key always lands on the same shard: 0 to 999
        return hash(key) % len(self.shards)

    def get(self, key: str, now: float):
        i = self._index(key)
        with self.locks[i]:
            return self.shards[i].get(key, now)

    def put(self, key: str, value, now: float,
            ttl: float | None = None) -> None:
        i = self._index(key)
        with self.locks[i]:
            self.shards[i].put(key, value, now, ttl)
```

Each shard is the stage 2 cache, untouched. `with self.locks[i]:` takes the shard's lock and releases it when the block ends, even if the block raises `KeyError`. In CPython only one thread runs Python code at a time, so shards cut the waiting but don't make reads run in parallel. In Go or Java they really do run side by side. The locks are needed either way, because a thread can be switched out halfway through `_unlink`.

What did we give up? Each shard evicts its own least recently used entry, which may be newer than the oldest entry in some other shard. So the cache as a whole is only approximately LRU. How approximate? When a new key needs room, eviction picks the oldest of the 100 entries in that key's shard, which is like picking the oldest of 100 random entries. Redis shows that's plenty. It keeps no list at all. Each key stores the time it was last used, in 3 bytes instead of two 8-byte pointers, and when memory is full Redis picks 5 random keys (its default) and evicts the one used longest ago. That comes very close to true LRU, and a shard looks at 100.

## Stage 4 · When LRU is the wrong bet

LRU bets that what was used recently will be used again. Here's where the bet loses. Every night a job reads every one of the 10 million items once, say to rebuild a search index. Each item it reads becomes the most recently used, so the scan pushes out everything else, `a` included. In the morning the cache is full of items nobody wants, and the hit rate starts from zero.

Here's the scan in our 3-item cache. `a` has been put once and read 4 times, so it's been used 5 times. Then the job reads `x`, `y` and `z`, once each. LRU only knows order, so after the scan the list is `z`, `y`, `x`, and `a` is gone.

What we'd rather keep is what gets used often, not what was used last. That rule is called *least frequently used*, LFU. It keeps a count for each key and evicts the key with the smallest count. Finding the smallest count by scanning every key is O(n), and keeping the keys in a heap costs O(log n) on every read. There's a better trick. Group the keys by their count, in a dict from each count to the keys that have exactly that count, and remember the smallest count that has any keys, `min_count`:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 182" role="img" aria-label="LFU after a is used 5 times and x and y once each. The buckets dict maps count 5 to a, and count 1 to x then y. min_count is 1. The counts dict holds a 5, x 1, y 1.">
<defs><marker id="lf" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="0" y="20" class="nline">buckets</text>
<rect x="0" y="32" width="70" height="34" class="node design"/>
<text x="35" y="54" class="dmono" text-anchor="middle">5</text>
<rect x="0" y="92" width="70" height="34" class="node design"/>
<text x="35" y="114" class="dmono" text-anchor="middle">1</text>
<line x1="74" y1="49" x2="116" y2="49" class="dedge" marker-end="url(#lf)"/>
<line x1="74" y1="109" x2="116" y2="109" class="dedge" marker-end="url(#lf)"/>
<rect x="120" y="32" width="70" height="34" class="node store"/>
<text x="155" y="54" class="dmono" text-anchor="middle">"a"</text>
<rect x="120" y="92" width="70" height="34" class="node store"/>
<text x="155" y="114" class="dmono" text-anchor="middle">"x"</text>
<rect x="196" y="92" width="70" height="34" class="node store"/>
<text x="231" y="114" class="dmono" text-anchor="middle">"y"</text>
<text x="120" y="146" class="elab">oldest first: "x" is evicted next</text>
<text x="0" y="170" class="dmono">min_count = 1</text>
<text x="360" y="20" class="nline">counts</text>
<rect x="360" y="32" width="130" height="30" class="node store"/>
<text x="370" y="52" class="dmono" style="white-space:pre">"a"  5</text>
<rect x="360" y="66" width="130" height="30" class="node store"/>
<text x="370" y="86" class="dmono" style="white-space:pre">"x"  1</text>
<rect x="360" y="100" width="130" height="30" class="node store"/>
<text x="370" y="120" class="dmono" style="white-space:pre">"y"  1</text>
</svg>
<figcaption>Keys grouped by how often they were used. Eviction takes the oldest key in bucket <code>min_count</code>, so a scan of one-time keys only ever pushes out other one-time keys.</figcaption>
</figure>

A new key has been used once, so it goes into bucket 1, and `min_count` becomes 1. A read moves a key from bucket `c` to bucket `c + 1`. If that empties bucket `c` and `c` was the smallest count, `min_count` goes up by one. To evict, we take the oldest key in bucket `min_count`. Each bucket keeps its keys in the order they arrived, so among keys used equally often, the one that's been there longest goes first. That's stage 1 again in a new shape: LFU is a stack of small LRU lists, one per count, and eviction takes from the bottom one. Every step touches one or two buckets, so everything is O(1).

Each bucket is an `OrderedDict` used as an ordered set: the keys are the members, the values are all `None`, and `popitem(last=False)` takes the oldest:

```python
from collections import OrderedDict, defaultdict

class LFUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.values: dict[str, object] = {}  # "a" -> 1
        self.counts: dict[str, int] = {}     # "a" -> 5 uses so far
        # count -> keys with exactly that count, oldest first,
        # e.g. {1: {"y", "z"}, 5: {"a"}}
        self.buckets = defaultdict(OrderedDict)
        self.min_count = 0   # the smallest count that has keys

    def _bump(self, key: str) -> None:
        # move key from bucket c to bucket c + 1
        c = self.counts[key]
        del self.buckets[c][key]
        if not self.buckets[c]:
            del self.buckets[c]
            if self.min_count == c:
                self.min_count = c + 1
        self.counts[key] = c + 1
        self.buckets[c + 1][key] = None

    def get(self, key: str):
        value = self.values[key]   # raises KeyError on a miss
        self._bump(key)
        return value

    def put(self, key: str, value) -> None:
        if key in self.values:
            self.values[key] = value
            self._bump(key)
            return
        if len(self.values) == self.capacity:
            # the oldest key among the least used
            bucket = self.buckets[self.min_count]
            victim, _ = bucket.popitem(last=False)
            if not bucket:
                del self.buckets[self.min_count]
            del self.values[victim]
            del self.counts[victim]
        self.values[key] = value
        self.counts[key] = 1
        self.buckets[1][key] = None
        self.min_count = 1
```

`defaultdict(OrderedDict)` makes an empty bucket the first time a count is used. `_bump` is the read step from above, and `put` evicts from bucket `min_count` before adding a new key to bucket 1. TTLs and shards work exactly as before, so they're left out here to keep it short.

Let's replay the scan. After `a` is used 5 times and `x` and `y` arrive, the counts are `a`: 5, `x`: 1, `y`: 1, the buckets are 1: [`x`, `y`] and 5: [`a`], and `min_count` is 1. Then `z` arrives. The cache is full, so we evict the oldest key in bucket 1, which is `x`, and `z` joins bucket 1 behind `y`. `a` survives, and it would survive a scan of all 10 million items, because every scanned item has a count of 1.

LFU has a weakness of its own: counts only go up. An item that was hugely popular last month has a count nothing new can catch up with, so it never leaves. Real caches fix that with *aging*: every so often they halve every count, so old popularity fades. Caffeine, a widely used Java cache, goes further. It estimates counts in a small probabilistic structure instead of storing them exactly, and only lets a new key in if it's been used more often than the key it would replace. Both are approximate bookkeeping again, and here approximate is actually better, because popularity changes and an exact count remembers too much.

## Stage 5 · In front of a database

So far the cache has been the only copy of the data. In a real service it sits in front of the database, which has the real value of `a`. Two things change. A miss should fetch the value from the database instead of raising an error. And a write has to update the database, not just the cache:

```python
import time

class ReadThroughCache:
    def __init__(self, cache, db, ttl: float = 60.0):
        self.cache = cache   # a ShardedLRUCache
        self.db = db         # has get(key) and put(key, value)
        self.ttl = ttl       # 60 seconds

    def get(self, key: str):
        now = time.monotonic()
        try:
            return self.cache.get(key, now)
        except KeyError:
            value = self.db.get(key)          # a miss: about 2 ms
            self.cache.put(key, value, now, self.ttl)
            return value

    def put(self, key: str, value) -> None:
        self.db.put(key, value)               # the database first
        self.cache.put(key, value, time.monotonic(), self.ttl)
```

`db` is anything with a `get` and a `put`, like a thin wrapper around the database's client. Now the time comes from a real clock: `time.monotonic()` counts seconds from an arbitrary point and never jumps backwards, which is all a TTL needs. Fetching from the database on a miss is called *read-through*, and writing to both is called *write-through*. Why the database first? If the database write failed after we'd updated the cache, the cache would hold a value the database never accepted. Writing the database first means a failed write leaves both as they were. The alternative, *write-back*, writes only to the cache and saves to the database later. It's faster, but anything not yet saved is lost if the server dies.

Are we done? Not quite. Watch what happens when `a` expires. Say `a` is read 1,000 times per second on this server. A database read takes 2 ms when the database is quiet, but a busy database is slower, say 100 ms. So in the 100 ms after `a` expires, 1,000 × 0.1 = 100 reads of `a` arrive, all of them miss, and all of them send the same query to the database. That makes the database slower still, which makes the window longer. This is called a *cache stampede*, and it hits the database at exactly the moment the cache was supposed to protect it.

The fix is to let only one read do the load. The first thread to miss on `a` becomes the *leader*. It leaves a placeholder that says "a load of `a` is in progress", and goes to the database. Every thread that misses on `a` while the load runs finds the placeholder and waits on it. When the value comes back, the leader puts it in the cache and hands it to everyone waiting. A hundred misses become one query. This is called *single-flight*. The placeholder is a `Future`, an object one thread can put a result into while other threads wait for it:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 186" role="img" aria-label="Single-flight. Thread 1 misses first, creates a Future in loading under key a, and sends the one query to the database. Threads 2 to 100 miss while the query runs, find the Future and wait on it. When the database answers, the result is set on the Future and every waiting thread gets it.">
<defs><marker id="lg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="14" width="150" height="44" class="node"/>
<text x="75" y="33" class="dmono" text-anchor="middle">thread 1</text>
<text x="75" y="49" class="nline sm" text-anchor="middle">the leader</text>
<rect x="0" y="118" width="150" height="44" class="node"/>
<text x="75" y="137" class="dmono" text-anchor="middle">threads 2 to 100</text>
<text x="75" y="153" class="nline sm" text-anchor="middle">miss while loading</text>
<rect x="490" y="14" width="150" height="44" class="node store"/>
<text x="565" y="33" class="dmono" text-anchor="middle">database</text>
<text x="565" y="49" class="nline sm" text-anchor="middle">about 100 ms</text>
<rect x="240" y="118" width="200" height="44" class="node design"/>
<text x="340" y="137" class="dmono" text-anchor="middle">loading["a"]</text>
<text x="340" y="153" class="nline sm" text-anchor="middle">a Future</text>
<line x1="154" y1="36" x2="486" y2="36" class="dedge" marker-end="url(#lg)"/>
<text x="320" y="28" class="elab" text-anchor="middle">the one query for "a"</text>
<line x1="130" y1="60" x2="250" y2="114" class="dedge dash" marker-end="url(#lg)"/>
<text x="214" y="78" class="elab">creates</text>
<line x1="154" y1="140" x2="236" y2="140" class="dedge" marker-end="url(#lg)"/>
<text x="195" y="176" class="elab" text-anchor="middle">wait</text>
<line x1="530" y1="60" x2="420" y2="114" class="dedge dash" marker-end="url(#lg)"/>
<text x="490" y="98" class="elab">set_result(1)</text>
</svg>
<figcaption>One query for a hundred misses. The <code>loading</code> dict holds an entry only while a load is running.</figcaption>
</figure>

There's a second way to cause a stampede. Items cached at the same moment with the same TTL also expire at the same moment, so their misses all arrive together. So we add a little randomness to each TTL, 60 × 0.9 = 54 to 60 × 1.1 = 66 seconds, the same way [retries add jitter](@/systems/rate-limiter.md#stage-9-retries-with-backoff) to their waits so they don't all arrive together.

And there's one more race, a subtle one. A read and a write of `a` overlap, on a busy database where a read takes 100 ms:

| Time | Thread A reads `a` | Thread B writes `a` = 2 | The cache holds |
|---|---|---|---|
| 0 ms | misses, asks the database | | nothing |
| 1 ms | the database reads the row: 1 | | nothing |
| 50 ms | | writes 2 to the database, then to the cache | 2 |
| 100 ms | gets 1 back, puts it in the cache | | 1 |

The database says 2, but the cache says 1, and it will keep saying 1 until the entry expires, up to 66 seconds later. A's value was correct when A asked. It just arrived after a newer one.

The fix is a version number per key. Every write adds one to the key's version. The leader notes the version before it goes to the database, and only caches its result if the version is still the same when the value comes back. In the table, A notes version 0, B's write makes it 1, and at 100 ms A sees 1 instead of 0, so it returns 1 to its caller without caching it. The next read misses and fetches 2. Here's the read-through cache with single-flight, TTL jitter and the version check:

```python
import random
import threading
import time
from concurrent.futures import Future

class SafeReadThroughCache:
    def __init__(self, cache, db, ttl: float = 60.0):
        self.cache = cache
        self.db = db
        self.ttl = ttl
        self.lock = threading.Lock()  # guards the two dicts below
        self.loading: dict[str, Future] = {}  # "a" -> its load
        self.versions: dict[str, int] = {}    # "a" -> writes so far

    def get(self, key: str):
        try:
            return self.cache.get(key, time.monotonic())
        except KeyError:
            return self._load(key)

    def _load(self, key: str):
        with self.lock:
            future = self.loading.get(key)
            leader = future is None
            if leader:
                # the first miss: start the load and note the version
                future = self.loading[key] = Future()
                version = self.versions.get(key, 0)
        if not leader:
            return future.result()    # wait for the leader's load
        try:
            value = self.db.get(key)  # no lock held while we wait
            # 54 to 66 seconds, so entries don't expire together
            ttl = self.ttl * random.uniform(0.9, 1.1)
            with self.lock:
                if self.versions.get(key, 0) == version:
                    self.cache.put(key, value, time.monotonic(), ttl)
            future.set_result(value)
            return value
        except Exception as error:
            future.set_exception(error)   # waiters get it too
            raise
        finally:
            with self.lock:
                del self.loading[key]

    def put(self, key: str, value) -> None:
        self.db.put(key, value)           # the database first
        with self.lock:
            self.versions[key] = self.versions.get(key, 0) + 1
            self.cache.put(key, value, time.monotonic(), self.ttl)
```

`loading` maps each key that's being loaded to its `Future`, and `versions` counts the writes to each key. `self.lock` guards both, and it's held only for a few dict operations, never while the database query runs, because holding it for 100 ms would stall every other key. In `_load`, the first thread to find no future becomes the leader: it creates the future and notes the version. Everyone else calls `future.result()`, which waits until the leader sets a result. If the query fails, the leader passes the error to the future, so every waiter gets the same error. They all asked at the same moment, so they'd all have failed anyway. The `finally` removes the future, so the next miss after this one starts a fresh load. In `put`, bumping the version and updating the cache happen under the same lock as the leader's check, so a load can't slip in between them.

Two simplifications to know about. `self.lock` is one lock for all keys, which a busy service would split into shards like stage 3. And `versions` grows with every key ever written. A real implementation keeps a version only while a load of that key is in flight.

Remembering what you started from, and refusing to write if it changed in the meantime, is called *optimistic concurrency*. Facebook's memcache handles both of this stage's problems with one idea, called *leases*. A miss hands out a token, only the holder of the token may fill the entry, and a write in the meantime cancels the token, so a stale fill is refused.

## The whole design

Here's a read of `a` going through everything:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 194" role="img" aria-label="A read of a hashes to shard 382, which holds a lock, an LRU list of 100 entries and an expiry time per entry. A hit returns in about a microsecond. A miss goes to single-flight, which sends one query to the database and puts the result back in the shard with a jittered TTL, unless a write came in between.">
<defs><marker id="lw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="60" width="100" height="40" class="node"/>
<text x="50" y="85" class="dmono" text-anchor="middle">get("a")</text>
<rect x="150" y="30" width="190" height="100" class="node store"/>
<text x="245" y="50" class="ntitle sm" text-anchor="middle">shard 382 of 1,000</text>
<rect x="162" y="60" width="166" height="18" class="node design"/>
<text x="245" y="74" class="nline sm" text-anchor="middle">lock</text>
<rect x="162" y="82" width="166" height="18" class="node design"/>
<text x="245" y="96" class="nline sm" text-anchor="middle">LRU list, 100 entries</text>
<rect x="162" y="104" width="166" height="18" class="node design"/>
<text x="245" y="118" class="nline sm" text-anchor="middle">expires_at per entry</text>
<rect x="400" y="50" width="110" height="60" class="node"/>
<text x="455" y="77" class="dmono" text-anchor="middle">single-flight</text>
<text x="455" y="93" class="nline sm" text-anchor="middle">and versions</text>
<rect x="560" y="60" width="80" height="40" class="node"/>
<text x="600" y="85" class="dmono" text-anchor="middle">database</text>
<line x1="102" y1="80" x2="146" y2="80" class="dedge" marker-end="url(#lw)"/>
<line x1="342" y1="80" x2="396" y2="80" class="dedge" marker-end="url(#lw)"/>
<text x="369" y="72" class="elab" text-anchor="middle">miss</text>
<line x1="512" y1="80" x2="556" y2="80" class="dedge" marker-end="url(#lw)"/>
<path d="M150,118 C120,130 80,125 60,104" class="dedge dash" marker-end="url(#lw)"/>
<text x="10" y="150" class="elab">hit: about 1 µs</text>
<path d="M455,112 C440,170 300,170 260,134" class="dedge dash" marker-end="url(#lw)"/>
<text x="360" y="182" class="elab" text-anchor="middle">put with a TTL of 54 to 66 s, if no write came in between</text>
</svg>
<figcaption>The whole cache. Everything inside the shard is approximate bookkeeping. The exact parts are on the miss path, where a wrong value could be cached.</figcaption>
</figure>

The thread hashes `a` to its shard and takes that shard's lock. If `a` is there and hasn't expired, that's a hit: `a` moves to the front of the shard's list and the value comes back in about a microsecond. If it's a miss, the read goes to single-flight. Only the leader queries the database, everyone else waits for its result, and the value is cached with a jittered TTL unless a write changed `a` in the meantime.

Every decision on this page was a choice between exact and approximate bookkeeping:

| Decision | Exact or approximate | What it buys | What it costs |
|---|---|---|---|
| Dict plus doubly linked list | exact LRU order | O(1) get and put | two pointers per entry, every read is a write |
| Lazy expiry, eviction cleans up | approximate | no timer, no sweep | expired entries hold slots for a while |
| 1,000 shards with their own locks | approximate LRU | threads rarely wait | eviction picks the oldest in one shard, not overall |
| LFU with count buckets | exact counts | survives a scan | old favourites never leave |
| Aging or estimated counts | approximate counts | popularity can fade | counts are estimates |
| Single-flight and versions | exact | one query per miss, no stale fill | a racing load isn't cached |

Exactness is spent only where being wrong would hurt: on the value we hand back. Everywhere else the cache settles for approximate, and gets speed and memory in return.

## What we left out

A cache shared by many servers, like Memcached or a Redis cluster, has to be split across machines, which brings consistent hashing and hot keys, the same problems the [rate limiter](@/systems/rate-limiter.md#stage-6-a-million-requests-per-second) meets. Caching misses, so that repeated reads of an item that doesn't exist don't reach the database every time, is called negative caching. When other services write to the database directly, the cache has to be told, often by streaming the database's change log to it. And real caches usually budget bytes rather than entries, because one item can be a thousand times bigger than another.

## Further reading

- [An O(1) algorithm for implementing the LFU cache eviction scheme](http://dhruvbird.com/lfu.pdf), Shah, Mitra and Matani. The count-bucket structure from stage 4, in six pages.
- [TinyLFU: A Highly Efficient Cache Admission Policy](https://arxiv.org/abs/1512.00727), Einziger, Friedman and Manes. The estimated counts and admission idea behind Caffeine.
- [Caffeine: Efficiency](https://github.com/ben-manes/caffeine/wiki/Efficiency). Hit rates for LRU, LFU and W-TinyLFU on real traces, including scans.
- [Key eviction](https://redis.io/docs/latest/develop/reference/eviction/), Redis. Approximate LRU by sampling, and Redis's LFU mode.
- [Scaling Memcache at Facebook](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala), Nishtala et al. Leases for stampedes and stale fills, at enormous scale.
- [singleflight](https://pkg.go.dev/golang.org/x/sync/singleflight), Go. A small, widely used single-flight implementation worth reading.
