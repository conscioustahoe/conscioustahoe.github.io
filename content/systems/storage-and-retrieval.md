+++
title = "Storage and Retrieval"
description = "Putting 100 GB of keys on disk and finding any one of them again."
weight = 5

[extra]
subtitle = "Putting 100 GB of keys on disk and finding any one of them again."
status = "8 stages"
+++

The [KV store](@/systems/kv-store.md) kept all its data in memory: 1,800,000 sessions, 180 MB. It wrote a log to disk only so it could rebuild after a crash. That works until the data is bigger than memory. Then the data itself has to live on disk, and every read has to find its key there.

The part of a database that does this is the *storage engine*: the code that decides how data is laid out on disk and how a key is found again. Let's describe the load. Say we store 100,000,000 keys, and each key's record is about 1,000 bytes, so the data is 100,000,000 × 1,000 = 100 GB. The machine has 16 GB of memory, so the data doesn't fit. Clients write 10,000 records per second and read 10,000 per second.

Two facts about the disk shape the design. Say it's an SSD that reads one small block from a random place in 0.1 ms, and reads or writes one long run of bytes at 1 GB per second. So one random read is cheap, but reading everything is not: 100 GB at 1 GB per second is 100 seconds. And writing at the end of a file is the cheapest write there is.

So this page keeps pulling one lever: work at *write time* against work at *read time*. If we only ever wrote, appending to a file would be perfect. If we only ever read, one sorted file with an index would be. Each stage moves some work from one side to the other and says what that costs.

This page builds a storage engine on one machine. Copies on other machines and splitting data across machines are a different job.

We'll follow one key, `alice`. To keep things small, each record is just the city a user lives in, and Alice moves twice. Here are the six writes we'll replay by hand through every stage:

```text
set alice Paris
set bob Oslo
set alice Rome
set carol Lima
delete bob
set alice Kyiv
```

After all six, Alice lives in Kyiv, Carol lives in Lima, and Bob is gone.

1. [A log file](#stage-1-a-log-file): append every write; read by scanning.
2. [A hash index](#stage-2-a-hash-index): remember where each key's latest line is.
3. [Segments and compaction](#stage-3-segments-and-compaction): stop the file from growing forever.
4. [Sorted files](#stage-4-sorted-files): keep only some keys in memory, and read ranges.
5. [The LSM tree](#stage-5-the-lsm-tree): merge sorted files in levels, and skip files with a Bloom filter.
6. [The B-tree](#stage-6-the-b-tree): the other way, changing pages in place; B-trees and B+ trees.
7. [LSM tree or B-tree](#stage-7-lsm-tree-or-b-tree): the two compared in numbers.
8. [Secondary indexes](#stage-8-secondary-indexes): finding users by city.

## Stage 1 · A log file

Let's start with the simplest thing that works. Every write appends one line to the end of a file, and a read goes through the whole file and keeps the last line for its key. Here's the code:

```python
import json

class LogDB:
    def __init__(self, path: str):
        # "a+b": every write goes to the end; reads can seek
        self.f = open(path, "a+b")

    def set(self, key: str, value: str | None) -> None:
        line = json.dumps([key, value]) + "\n"
        self.f.write(line.encode())
        self.f.flush()

    def delete(self, key: str) -> None:
        self.set(key, None)  # None marks the key as deleted

    def get(self, key: str) -> str | None:
        self.f.seek(0)
        value = None
        for line in self.f:
            k, v = json.loads(line)
            if k == key:
                value = v  # keep going: a later line wins
        return value
```

Each line is a JSON list, `[key, value]`, so a key or value can hold any text, commas and newlines included. A delete is a write too: it appends a line whose value is `None` (`null` in JSON). A line that marks a key as deleted is called a *tombstone*. We never change a line once it's written, and `get` keeps reading after a match because a later line replaces an earlier one.

`flush` hands the line to the operating system, which writes it to disk soon after. To be sure it's on disk before we answer, we'd call `fsync`, and the [KV store's log](@/systems/kv-store.md#stage-8-a-write-ahead-log) showed how to do that without paying for it on every write. We'll leave it out here.

After the six writes, the file holds six lines. Each line's *offset* is the number of bytes before it in the file:

| Offset | Bytes | Line |
|---:|---:|---|
| 0 | 19 | `["alice", "Paris"]` |
| 19 | 16 | `["bob", "Oslo"]` |
| 35 | 18 | `["alice", "Rome"]` |
| 53 | 18 | `["carol", "Lima"]` |
| 71 | 14 | `["bob", null]` |
| 85 | 18 | `["alice", "Kyiv"]` |

Each line's bytes include the newline at its end, so each offset is the one above it plus that line's bytes (19 + 16 = 35). `get("alice")` reads all six lines, matches at offsets 0, 35 and 85, and returns the last value, `"Kyiv"`. `get("bob")` matches at 19 and 71, and the tombstone at 71 wins, so it returns `None`.

Writes are as cheap as they can be: one append at the end of the file. Reads are as expensive as they can be. The file holds at least our 100 GB, so every `get` reads at least 100 GB at 1 GB per second, which is 100 seconds per read. We need 10,000 reads per second.

## Stage 2 · A hash index

The read wasted its time on lines for other keys. What if we remembered where each key's latest line starts? Then a read could jump straight there. An *index* is extra data, kept next to the main data, that helps find things. The simplest one is a dict from each key to the offset of its latest line:

```python
class HashDB(LogDB):
    def __init__(self, path: str):
        super().__init__(path)
        # key -> offset of its latest line, e.g. "alice" -> 85
        self.index: dict[str, int] = {}

    def set(self, key: str, value: str | None) -> None:
        offset = self.f.seek(0, 2)  # the end of the file
        super().set(key, value)
        if value is None:
            self.index.pop(key, None)
        else:
            self.index[key] = offset

    def get(self, key: str) -> str | None:
        offset = self.index.get(key)
        if offset is None:
            return None
        self.f.seek(offset)
        return json.loads(self.f.readline())[1]
```

`HashDB` is the log from stage 1 with an index added. `seek(0, 2)` moves to the end of the file and returns that position, which is where the new line is about to go. A delete removes the key from the index. A `get` looks up the offset, moves there and reads one line. The index lives only in memory, so on start-up we read the whole file once to rebuild it.

Here's the index after the six writes:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 226" role="img" aria-label="The index maps alice to offset 85 and carol to offset 53. The file holds six lines at offsets 0, 19, 35, 53, 71 and 85. Bob has no entry because his latest line is a delete.">
<defs><marker id="sh" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="75" y="16" class="nline" text-anchor="middle">index, in memory</text>
<text x="380" y="16" class="nline" text-anchor="middle">file, on disk</text>
<rect x="230" y="28" width="300" height="26" class="node store"/>
<text x="380" y="46" class="nline" text-anchor="middle">[&quot;alice&quot;, &quot;Paris&quot;]</text>
<text x="542" y="45" class="tick" text-anchor="start">offset 0</text>
<rect x="230" y="60" width="300" height="26" class="node store"/>
<text x="380" y="78" class="nline" text-anchor="middle">[&quot;bob&quot;, &quot;Oslo&quot;]</text>
<text x="542" y="77" class="tick" text-anchor="start">offset 19</text>
<rect x="230" y="92" width="300" height="26" class="node store"/>
<text x="380" y="110" class="nline" text-anchor="middle">[&quot;alice&quot;, &quot;Rome&quot;]</text>
<text x="542" y="109" class="tick" text-anchor="start">offset 35</text>
<rect x="230" y="124" width="300" height="26" class="node store design"/>
<text x="380" y="142" class="dmono" text-anchor="middle">[&quot;carol&quot;, &quot;Lima&quot;]</text>
<text x="542" y="141" class="tick" text-anchor="start">offset 53</text>
<rect x="230" y="156" width="300" height="26" class="node store"/>
<text x="380" y="174" class="nline" text-anchor="middle">[&quot;bob&quot;, null]</text>
<text x="542" y="173" class="tick" text-anchor="start">offset 71</text>
<rect x="230" y="188" width="300" height="26" class="node store design"/>
<text x="380" y="206" class="dmono" text-anchor="middle">[&quot;alice&quot;, &quot;Kyiv&quot;]</text>
<text x="542" y="205" class="tick" text-anchor="start">offset 85</text>
<rect x="0" y="124" width="150" height="26" class="node"/>
<text x="75" y="142" class="dmono" text-anchor="middle">carol → 53</text>
<line x1="152" y1="137" x2="226" y2="137" class="dedge" marker-end="url(#sh)"/>
<rect x="0" y="188" width="150" height="26" class="node"/>
<text x="75" y="206" class="dmono" text-anchor="middle">alice → 85</text>
<line x1="152" y1="201" x2="226" y2="201" class="dedge" marker-end="url(#sh)"/>
<text x="75" y="77" class="tick" text-anchor="middle">bob: no entry</text>
</svg>
<figcaption>The index after the six writes. It points only at each key&#39;s latest line (dashed); the other four lines are dead, but still take up space in the file.</figcaption>
</figure>

`get("alice")` looks up 85, reads one line there and gets `"Kyiv"`. `get("bob")` finds no entry and returns `None` without touching the file. This is how Bitcask, the storage engine of the Riak database, works.

How much memory does the index need? Say an entry costs 50 bytes: a key of about 20 bytes, an 8-byte offset, and the hash table's own overhead. So 100,000,000 keys × 50 bytes = 5 GB. That fits in 16 GB, and every read is one disk read of 0.1 ms. Writes cost one more dict update.

Are we done? Not quite. The file still grows with every write, even when the write replaces an old value. Clients write 10,000 records per second × 1,000 bytes = 10 MB per second, which is 10 MB × 86,400 seconds = 864 GB per day, while the live data stays at 100 GB. And a restart has to read that whole file to rebuild the index.

## Stage 3 · Segments and compaction

Most lines in the file are dead: a later line for the same key replaced them. `alice` has three lines, and only the one at 85 matters. We'd like to throw the dead lines away. But we can't easily rewrite a file that's taking 10,000 writes per second.

So we split the log into *segments*: files of a fixed size. Writes go to the newest segment, and when it's full we start a new one. Older segments never change, so we can read them and write a cleaned-up copy while writes carry on. Writing that copy, keeping only each key's latest line, is *compaction*. In the real store, say a segment closes at 1 GB, which is 100 seconds of writes. In our replay, a segment closes after 2 lines, so the six writes fill three segments.

Compaction is stage 1's rule, a later line wins, applied to whole segments at once:

```python
def compact(segments: list[list[tuple[str, str | None]]]):
    # segments: oldest first; each is a list of (key, value) lines
    latest: dict[str, str | None] = {}
    for segment in segments:
        for key, value in segment:
            latest[key] = value  # a later line replaces it
    return [(k, v) for k, v in latest.items() if v is not None]
```

We merge the segments that are full, `seg-0` and `seg-1`, and leave `seg-2`, which is still taking writes:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 284" role="img" aria-label="Before compaction: seg-0 holds alice Paris and bob Oslo, seg-1 holds alice Rome and carol Lima, seg-2 holds bob's delete and alice Kyiv. Compacting seg-0 and seg-1 gives one segment holding alice Rome, bob Oslo and carol Lima. seg-2 is unchanged.">
<defs><marker id="sg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="100" y="16" class="nline" text-anchor="middle">seg-0.log</text>
<rect x="0" y="26" width="200" height="26" class="node store"/>
<text x="100" y="44" class="nline" text-anchor="middle">[&quot;alice&quot;, &quot;Paris&quot;]</text>
<rect x="0" y="58" width="200" height="26" class="node store"/>
<text x="100" y="76" class="nline" text-anchor="middle">[&quot;bob&quot;, &quot;Oslo&quot;]</text>
<text x="315" y="16" class="nline" text-anchor="middle">seg-1.log</text>
<rect x="215" y="26" width="200" height="26" class="node store"/>
<text x="315" y="44" class="nline" text-anchor="middle">[&quot;alice&quot;, &quot;Rome&quot;]</text>
<rect x="215" y="58" width="200" height="26" class="node store design"/>
<text x="315" y="76" class="dmono" text-anchor="middle">[&quot;carol&quot;, &quot;Lima&quot;]</text>
<text x="530" y="16" class="nline" text-anchor="middle">seg-2.log, still taking writes</text>
<rect x="430" y="26" width="200" height="26" class="node store design"/>
<text x="530" y="44" class="dmono" text-anchor="middle">[&quot;bob&quot;, null]</text>
<rect x="430" y="58" width="200" height="26" class="node store design"/>
<text x="530" y="76" class="dmono" text-anchor="middle">[&quot;alice&quot;, &quot;Kyiv&quot;]</text>
<line x1="207" y1="92" x2="207" y2="150" class="dedge" marker-end="url(#sg)"/>
<text x="222" y="125" class="elab" text-anchor="start">compact(seg-0, seg-1)</text>
<text x="100" y="174" class="nline" text-anchor="middle">seg-1.log, the result</text>
<rect x="0" y="184" width="200" height="26" class="node store"/>
<text x="100" y="202" class="nline" text-anchor="middle">[&quot;alice&quot;, &quot;Rome&quot;]</text>
<rect x="0" y="216" width="200" height="26" class="node store"/>
<text x="100" y="234" class="nline" text-anchor="middle">[&quot;bob&quot;, &quot;Oslo&quot;]</text>
<rect x="0" y="248" width="200" height="26" class="node store design"/>
<text x="100" y="266" class="dmono" text-anchor="middle">[&quot;carol&quot;, &quot;Lima&quot;]</text>
<text x="530" y="174" class="nline" text-anchor="middle">seg-2.log, unchanged</text>
<rect x="430" y="184" width="200" height="26" class="node store design"/>
<text x="530" y="202" class="dmono" text-anchor="middle">[&quot;bob&quot;, null]</text>
<rect x="430" y="216" width="200" height="26" class="node store design"/>
<text x="530" y="234" class="dmono" text-anchor="middle">[&quot;alice&quot;, &quot;Kyiv&quot;]</text>
</svg>
<figcaption>Compaction keeps each key&#39;s latest line among the segments it reads. Dashed lines are each key&#39;s latest line overall; Alice&#39;s Rome and Bob&#39;s Oslo survive this round, but are already out of date.</figcaption>
</figure>

Four lines became three. Alice's Paris line is gone, because Rome replaced it. Her Rome line survives even though she lives in Kyiv now, because the Kyiv line is in `seg-2`, which this compaction didn't read. It goes the next time, when `seg-2` is merged too: merging all three segments leaves just `alice Kyiv` and `carol Lima`.

This is where tombstones earn their place. The merged segment still says Bob lives in Oslo, and only the tombstone in `seg-2` says he doesn't. A restart rebuilds the index by reading the segments oldest first, so it has to meet the tombstone after the Oslo line. And the last line of `compact` drops tombstones, which is safe only because `seg-0` was the oldest segment, so there's nothing older left for a tombstone to hide.

The merged segment goes into a new file, the index is pointed at it, and the old segments are deleted. To survive a crash halfway, we write it under a temporary name and then rename it into place, since a rename happens in one step; the [KV store's snapshots](@/systems/kv-store.md#stage-7-snapshots) used the same trick.

Back to the real numbers. Compaction keeps the files close to the 100 GB of live data instead of growing 864 GB a day. Restarting still means reading 100 GB, which takes 100 seconds; Bitcask avoids that by writing a small *hint file* next to each compacted segment, holding only the keys and offsets, so a restart reads those instead.

Two problems are left. The index still holds every key, 5 GB for us, and with 1,000,000,000 keys it would be 50 GB, more than the machine has. And a hash index can't answer "every key from `alice` to `bob`", because the dict holds the keys in no useful order, so we'd have to check every one.

## Stage 4 · Sorted files

What if each file kept its lines sorted by key? Then we wouldn't need every key in memory. If we know `alice` starts at offset 0 and `carol` at offset 34, then `bob`, if it's there at all, is between them. An index that holds only some of the keys is a *sparse index*. We read from the nearest key before the one we want, and stop as soon as we pass it.

But writes arrive in any order. How do we write a sorted file? We collect writes in memory first, in a table called the *memtable*. When it's full, we sort it and write it out as one sorted file. Google's Bigtable called such a file a *sorted string table*, or *SSTable*, and the name stuck. The file is cut into *blocks*, and the sparse index holds each block's first key. Here's a table, with a Python list standing in for the blocks on disk:

```python
import bisect

MISSING = object()  # "this table knows nothing about the key"

class SSTable:
    def __init__(self, items: list[tuple[str, str | None]],
                 per_block: int = 2):
        # items are sorted by key; on disk, a block is one read
        self.blocks = [items[i:i + per_block]
                       for i in range(0, len(items), per_block)]
        # the sparse index: each block's first key
        self.first_keys = [b[0][0] for b in self.blocks]

    def get(self, key: str):
        # the last block whose first key is not after key
        i = bisect.bisect_right(self.first_keys, key) - 1
        if i < 0:
            return MISSING  # before the table's first key
        for k, v in self.blocks[i]:  # one block read
            if k == key:
                return v  # None means deleted
        return MISSING
```

`bisect_right` finds the last block whose first key is not after the key we want. For `bob`, the first keys are `["alice", "carol"]`, `bisect_right` returns 1, and we read block 0. Then we look through that one block.

`get` now has three answers, not two. A value means "here it is", `None` means "deleted here", and `MISSING` means "this table knows nothing about the key", so we should look in an older one. That gives the read path: the memtable first, then the tables from newest to oldest, stopping at the first one that knows the key:

```python
def get(key: str, memtable: dict, tables: list[SSTable]):
    if key in memtable:
        return memtable[key]  # None means deleted
    for table in reversed(tables):  # newest first
        value = table.get(key)
        if value is not MISSING:
            return value
    return None
```

Writes go only to the memtable. In our replay, it's flushed when it holds 3 keys:

| Write | Memtable after it | Tables |
|---|---|---|
| `set alice Paris` | alice: Paris | |
| `set bob Oslo` | alice: Paris, bob: Oslo | |
| `set alice Rome` | alice: Rome, bob: Oslo | |
| `set carol Lima` | (flushed) | table-0 |
| `delete bob` | bob: deleted | table-0 |
| `set alice Kyiv` | bob: deleted, alice: Kyiv | table-0 |

Notice that `alice Paris` never reached the disk. Rome replaced it while it was still in the memtable, so the memtable already does some of compaction's work. The fourth write made 3 keys, so the memtable was sorted and written:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 176" role="img" aria-label="The memtable holds bob deleted and alice Kyiv. Table-0 on disk holds alice Rome at offset 0, bob Oslo at 18 and carol Lima at 34, in two blocks. The sparse index maps alice to 0 and carol to 34.">
<defs><marker id="ss" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="85" y="16" class="nline" text-anchor="middle">memtable, in memory</text>
<rect x="0" y="28" width="170" height="26" class="node"/>
<text x="85" y="46" class="dmono" text-anchor="middle">bob: deleted</text>
<rect x="0" y="60" width="170" height="26" class="node"/>
<text x="85" y="78" class="dmono" text-anchor="middle">alice: Kyiv</text>
<text x="260" y="16" class="nline" text-anchor="middle">sparse index</text>
<text x="450" y="16" class="nline" text-anchor="middle">table-0, on disk</text>
<rect x="200" y="28" width="120" height="26" class="node"/>
<text x="260" y="46" class="dmono" text-anchor="middle">alice → 0</text>
<rect x="200" y="92" width="120" height="26" class="node"/>
<text x="260" y="110" class="dmono" text-anchor="middle">carol → 34</text>
<line x1="322" y1="41" x2="356" y2="41" class="dedge" marker-end="url(#ss)"/>
<line x1="322" y1="105" x2="356" y2="105" class="dedge" marker-end="url(#ss)"/>
<rect x="360" y="28" width="180" height="26" class="node store"/>
<text x="450" y="46" class="dmono" text-anchor="middle">[&quot;alice&quot;, &quot;Rome&quot;]</text>
<text x="548" y="45" class="tick" text-anchor="start">0</text>
<rect x="360" y="60" width="180" height="26" class="node store"/>
<text x="450" y="78" class="dmono" text-anchor="middle">[&quot;bob&quot;, &quot;Oslo&quot;]</text>
<text x="548" y="77" class="tick" text-anchor="start">18</text>
<rect x="360" y="92" width="180" height="26" class="node store"/>
<text x="450" y="110" class="dmono" text-anchor="middle">[&quot;carol&quot;, &quot;Lima&quot;]</text>
<text x="548" y="109" class="tick" text-anchor="start">34</text>
<text x="600" y="58" class="elab" text-anchor="middle">block 0</text>
<text x="600" y="109" class="elab" text-anchor="middle">block 1</text>
<line x1="572" y1="30" x2="572" y2="84" class="dthin"/>
<line x1="572" y1="94" x2="572" y2="116" class="dthin"/>
<text x="0" y="146" class="elab" text-anchor="start">get(bob): the memtable says deleted, so table-0 is never read</text>
<text x="0" y="164" class="elab" text-anchor="start">get(carol): the memtable misses; carol → 34; read one line</text>
</svg>
<figcaption>After the six writes. The sparse index holds one key per block, not one per line; to find <code>bob</code>, we read block 0 from <code>alice</code> onwards.</figcaption>
</figure>

`get("alice")` finds `"Kyiv"` in the memtable and never touches the disk. `get("bob")` finds the tombstone in the memtable and returns `None`. It must not go on to table-0, where `bob` is still in Oslo; that's why a delete has to be written down rather than simply forgotten. `get("carol")` misses the memtable, goes to table-0, where the sparse index picks block 1, and reads `"Lima"`.

Back to the real numbers. Say the memtable holds 100 MB, which is 100,000 records, and fills in 10 seconds at 10,000 writes per second. Sorting 100,000 keys every 10 seconds is cheap; real memtables keep their keys sorted all the time in a skip list or a balanced tree, so there's nothing to sort. With one key per 100 lines (a block of 100 × 1,000 bytes = 100 KB), the sparse index holds 100,000,000 / 100 = 1,000,000 keys × 50 bytes = 50 MB instead of 5 GB. And keys in a file are neighbours in key order, so "every key from `alice` to `bob`" reads lines that sit next to each other. Stage 8 uses that.

What about a crash? The memtable is only in memory, so a crash loses up to 10 seconds of writes. The fix is the [KV store's write-ahead log](@/systems/kv-store.md#stage-8-a-write-ahead-log): append each write to a log before it goes into the memtable, replay the log on restart, and delete it after the flush.

Are we done? Not quite. A new table appears every 10 seconds, which is 360 an hour. A read for a key that was last written yesterday checks thousands of tables first, and a read for a key that doesn't exist checks every table.

## Stage 5 · The LSM tree

There are two fixes, and real engines use both. Merge tables, so there are fewer of them. And skip a table cheaply when it can't hold the key.

Merging tables is stage 3's compaction again, with one improvement. Every table is sorted, so we don't need a dict of every key. We read the tables side by side, like the merge step of merge sort: always take the smallest key at the front of any of them, and when several tables have the same key, keep the newest copy. The output comes out sorted, ready to be written as one new table, and memory only ever holds one line from each table.

Say the memtable is flushed now, as table-1: `alice Kyiv` and Bob's tombstone. Merging table-1 and table-0:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 172" role="img" aria-label="Table-1 holds alice Kyiv and bob deleted. Table-0 holds alice Rome, bob Oslo and carol Lima. Merging them key by key gives table-2 with alice Kyiv and carol Lima: for alice the newer copy wins, bob's delete removes both his lines, and carol has only one copy.">
<defs><marker id="mg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="82" y="16" class="nline" text-anchor="middle">table-1, newer</text>
<text x="272" y="16" class="nline" text-anchor="middle">table-0, older</text>
<text x="527" y="16" class="nline" text-anchor="middle">table-2, the result</text>
<rect x="0" y="28" width="165" height="28" class="node store"/>
<text x="82" y="47" class="dmono" text-anchor="middle">[&quot;alice&quot;, &quot;Kyiv&quot;]</text>
<rect x="190" y="28" width="165" height="28" class="node store"/>
<text x="272" y="47" class="dmono" text-anchor="middle">[&quot;alice&quot;, &quot;Rome&quot;]</text>
<line x1="362" y1="42" x2="438" y2="42" class="dedge" marker-end="url(#mg)"/>
<text x="400" y="36" class="elab" text-anchor="middle">newest wins</text>
<rect x="445" y="28" width="165" height="28" class="node store design"/>
<text x="528" y="47" class="dmono" text-anchor="middle">[&quot;alice&quot;, &quot;Kyiv&quot;]</text>
<rect x="0" y="68" width="165" height="28" class="node store"/>
<text x="82" y="87" class="dmono" text-anchor="middle">[&quot;bob&quot;, null]</text>
<rect x="190" y="68" width="165" height="28" class="node store"/>
<text x="272" y="87" class="dmono" text-anchor="middle">[&quot;bob&quot;, &quot;Oslo&quot;]</text>
<line x1="362" y1="82" x2="438" y2="82" class="dedge" marker-end="url(#mg)"/>
<text x="400" y="76" class="elab" text-anchor="middle">both go</text>
<text x="527" y="86" class="tick" text-anchor="middle">(dropped)</text>
<rect x="190" y="108" width="165" height="28" class="node store"/>
<text x="272" y="127" class="dmono" text-anchor="middle">[&quot;carol&quot;, &quot;Lima&quot;]</text>
<line x1="362" y1="122" x2="438" y2="122" class="dedge" marker-end="url(#mg)"/>
<text x="400" y="116" class="elab" text-anchor="middle">one copy</text>
<rect x="445" y="108" width="165" height="28" class="node store design"/>
<text x="528" y="127" class="dmono" text-anchor="middle">[&quot;carol&quot;, &quot;Lima&quot;]</text>
<text x="0" y="160" class="elab" text-anchor="start">read side by side in key order: alice, then bob, then carol</text>
</svg>
<figcaption>Merging two sorted tables, one key at a time. The result is sorted too, so it can be written straight out as a new table.</figcaption>
</figure>

Stage 3's tombstone rule still holds: a merge can drop a tombstone only if it includes every table older than the tombstone. This one includes table-0, so Bob's tombstone and his Oslo line go together. Six writes have become two lines.

The second fix is a *Bloom filter*: a bit array and a few hash functions that can say "this key is certainly not in this table" without reading the table. To add a key, we hash it several ways, each giving a position in the array, and set those bits to 1. To check a key, we hash it the same ways: if any of its bits is 0, the key was never added. If all are 1, it was *probably* added, because other keys might have set those same bits:

```python
import hashlib

class BloomFilter:
    def __init__(self, bits: int, hashes: int):
        self.bits = bits  # e.g. 10 per key
        self.hashes = hashes  # e.g. 7
        self.array = bytearray(bits)  # a byte per bit

    def _positions(self, key: str):
        for i in range(self.hashes):
            data = f"{i}:{key}".encode()
            h = hashlib.blake2b(data, digest_size=8).digest()
            yield int.from_bytes(h, "big") % self.bits

    def add(self, key: str) -> None:
        for p in self._positions(key):
            self.array[p] = 1

    def might_contain(self, key: str) -> bool:
        return all(self.array[p] for p in self._positions(key))
```

This is the [count-min sketch](@/systems/streaming-top-k.md#stage-3-the-count-min-sketch)'s trick with bits instead of counters. There, each row hashed the video with a different prefix and we took the smallest of the video's counters; here, each hash uses a different prefix and we need all of the key's bits to be 1.

Here's table-0's filter, sized as we'll size the real ones: 10 bits per key, so 30 bits for its 3 keys, and 7 hashes:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 144" role="img" aria-label="Thirty bits, with 1s at positions 1, 7, 11, 12, 13, 15, 18 to 23, 25, 26 and 29. Dave hashes to bits 2, 5, 6, 19, 20, 23 and 26; bit 2 is 0, so dave is not in the table.">
<defs><marker id="bl" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="10" y="16" class="nline" text-anchor="start">table-0&#39;s filter after adding alice, bob and carol: 30 bits</text>
<rect x="10" y="28" width="20" height="26" class="node"/>
<text x="20" y="46" class="dmono" text-anchor="middle">0</text>
<rect x="30" y="28" width="20" height="26" class="node store"/>
<text x="40" y="46" class="dmono" text-anchor="middle">1</text>
<rect x="50" y="28" width="20" height="26" class="node design"/>
<text x="60" y="46" class="dmono" text-anchor="middle">0</text>
<rect x="70" y="28" width="20" height="26" class="node"/>
<text x="80" y="46" class="dmono" text-anchor="middle">0</text>
<rect x="90" y="28" width="20" height="26" class="node"/>
<text x="100" y="46" class="dmono" text-anchor="middle">0</text>
<rect x="110" y="28" width="20" height="26" class="node"/>
<text x="120" y="46" class="dmono" text-anchor="middle">0</text>
<rect x="130" y="28" width="20" height="26" class="node"/>
<text x="140" y="46" class="dmono" text-anchor="middle">0</text>
<rect x="150" y="28" width="20" height="26" class="node store"/>
<text x="160" y="46" class="dmono" text-anchor="middle">1</text>
<rect x="170" y="28" width="20" height="26" class="node"/>
<text x="180" y="46" class="dmono" text-anchor="middle">0</text>
<rect x="190" y="28" width="20" height="26" class="node"/>
<text x="200" y="46" class="dmono" text-anchor="middle">0</text>
<rect x="210" y="28" width="20" height="26" class="node"/>
<text x="220" y="46" class="dmono" text-anchor="middle">0</text>
<rect x="230" y="28" width="20" height="26" class="node store"/>
<text x="240" y="46" class="dmono" text-anchor="middle">1</text>
<rect x="250" y="28" width="20" height="26" class="node store"/>
<text x="260" y="46" class="dmono" text-anchor="middle">1</text>
<rect x="270" y="28" width="20" height="26" class="node store"/>
<text x="280" y="46" class="dmono" text-anchor="middle">1</text>
<rect x="290" y="28" width="20" height="26" class="node"/>
<text x="300" y="46" class="dmono" text-anchor="middle">0</text>
<rect x="310" y="28" width="20" height="26" class="node store"/>
<text x="320" y="46" class="dmono" text-anchor="middle">1</text>
<rect x="330" y="28" width="20" height="26" class="node"/>
<text x="340" y="46" class="dmono" text-anchor="middle">0</text>
<rect x="350" y="28" width="20" height="26" class="node"/>
<text x="360" y="46" class="dmono" text-anchor="middle">0</text>
<rect x="370" y="28" width="20" height="26" class="node store"/>
<text x="380" y="46" class="dmono" text-anchor="middle">1</text>
<rect x="390" y="28" width="20" height="26" class="node store"/>
<text x="400" y="46" class="dmono" text-anchor="middle">1</text>
<rect x="410" y="28" width="20" height="26" class="node store"/>
<text x="420" y="46" class="dmono" text-anchor="middle">1</text>
<rect x="430" y="28" width="20" height="26" class="node store"/>
<text x="440" y="46" class="dmono" text-anchor="middle">1</text>
<rect x="450" y="28" width="20" height="26" class="node store"/>
<text x="460" y="46" class="dmono" text-anchor="middle">1</text>
<rect x="470" y="28" width="20" height="26" class="node store"/>
<text x="480" y="46" class="dmono" text-anchor="middle">1</text>
<rect x="490" y="28" width="20" height="26" class="node"/>
<text x="500" y="46" class="dmono" text-anchor="middle">0</text>
<rect x="510" y="28" width="20" height="26" class="node store"/>
<text x="520" y="46" class="dmono" text-anchor="middle">1</text>
<rect x="530" y="28" width="20" height="26" class="node store"/>
<text x="540" y="46" class="dmono" text-anchor="middle">1</text>
<rect x="550" y="28" width="20" height="26" class="node"/>
<text x="560" y="46" class="dmono" text-anchor="middle">0</text>
<rect x="570" y="28" width="20" height="26" class="node"/>
<text x="580" y="46" class="dmono" text-anchor="middle">0</text>
<rect x="590" y="28" width="20" height="26" class="node store"/>
<text x="600" y="46" class="dmono" text-anchor="middle">1</text>
<text x="20" y="70" class="tick" text-anchor="middle">0</text>
<text x="120" y="70" class="tick" text-anchor="middle">5</text>
<text x="220" y="70" class="tick" text-anchor="middle">10</text>
<text x="320" y="70" class="tick" text-anchor="middle">15</text>
<text x="420" y="70" class="tick" text-anchor="middle">20</text>
<text x="520" y="70" class="tick" text-anchor="middle">25</text>
<text x="600" y="70" class="tick" text-anchor="middle">29</text>
<text x="60" y="90" class="tick" text-anchor="middle">▲</text>
<text x="120" y="90" class="tick" text-anchor="middle">▲</text>
<text x="140" y="90" class="tick" text-anchor="middle">▲</text>
<text x="400" y="90" class="tick" text-anchor="middle">▲</text>
<text x="420" y="90" class="tick" text-anchor="middle">▲</text>
<text x="480" y="90" class="tick" text-anchor="middle">▲</text>
<text x="540" y="90" class="tick" text-anchor="middle">▲</text>
<text x="10" y="114" class="elab" text-anchor="start">dave hashes to bits 2, 5, 6, 19, 20, 23 and 26 (marked ▲)</text>
<text x="10" y="132" class="elab" text-anchor="start">bit 2 is 0, so dave is certainly not in table-0</text>
</svg>
<figcaption>The filter for table-0. Bits set by the three keys are shaded. One 0 among a key&#39;s bits is enough to skip the table.</figcaption>
</figure>

Alice's 7 hashes land on 6 different bits, because two of them happen to pick bit 29. A read for `dave` hashes to bits 2, 5, 6, 19, 20, 23 and 26. Bit 2 is 0, so `dave` is certainly not in table-0, and we skip it without reading anything.

Each table gets its own filter when it's written, and a read checks a table's filter before reading anything from it.

Back to the real numbers. Merging everything into one 100 GB table every 10 seconds would rewrite the whole store all the time. So real engines merge in *levels*, each 10 times bigger than the one above:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 290" role="img" aria-label="The memtable flushes every 10 seconds into level 0, which holds up to 4 tables that each cover every key. Level 1 holds 1 GB in 4 tables with key ranges a to f, g to l, m to r and s to z. Level 2 holds 10 GB in 8 tables and level 3 holds 100 GB in 16. A read for alice checks all 4 tables in level 0 and the first table in each lower level.">
<defs><marker id="lv" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="160" y="4" width="150" height="30" class="node"/>
<text x="235" y="24" class="dmono" text-anchor="middle">memtable, 100 MB</text>
<text x="320" y="23" class="elab" text-anchor="start">in memory</text>
<line x1="210" y1="36" x2="210" y2="62" class="dedge" marker-end="url(#lv)"/>
<text x="220" y="54" class="elab" text-anchor="start">flush every 10 s</text>
<text x="0" y="78" class="dmono" text-anchor="start">level 0</text>
<text x="0" y="92" class="nline" text-anchor="start">up to 400 MB</text>
<rect x="160" y="66" width="110" height="30" class="node store design"/>
<text x="215" y="86" class="dmono" text-anchor="middle">a–z</text>
<rect x="280" y="66" width="110" height="30" class="node store design"/>
<text x="335" y="86" class="dmono" text-anchor="middle">a–z</text>
<rect x="400" y="66" width="110" height="30" class="node store design"/>
<text x="455" y="86" class="dmono" text-anchor="middle">a–z</text>
<rect x="520" y="66" width="110" height="30" class="node store design"/>
<text x="575" y="86" class="dmono" text-anchor="middle">a–z</text>
<text x="0" y="128" class="dmono" text-anchor="start">level 1</text>
<text x="0" y="142" class="nline" text-anchor="start">1 GB</text>
<rect x="160" y="116" width="110" height="30" class="node store design"/>
<text x="215" y="136" class="dmono" text-anchor="middle">a–f</text>
<rect x="280" y="116" width="110" height="30" class="node store"/>
<text x="335" y="136" class="dmono" text-anchor="middle">g–l</text>
<rect x="400" y="116" width="110" height="30" class="node store"/>
<text x="455" y="136" class="dmono" text-anchor="middle">m–r</text>
<rect x="520" y="116" width="110" height="30" class="node store"/>
<text x="575" y="136" class="dmono" text-anchor="middle">s–z</text>
<text x="0" y="178" class="dmono" text-anchor="start">level 2</text>
<text x="0" y="192" class="nline" text-anchor="start">10 GB</text>
<rect x="160" y="166" width="54" height="30" class="node store design"/>
<rect x="220" y="166" width="54" height="30" class="node store"/>
<rect x="280" y="166" width="54" height="30" class="node store"/>
<rect x="340" y="166" width="54" height="30" class="node store"/>
<rect x="400" y="166" width="54" height="30" class="node store"/>
<rect x="460" y="166" width="54" height="30" class="node store"/>
<rect x="520" y="166" width="54" height="30" class="node store"/>
<rect x="580" y="166" width="54" height="30" class="node store"/>
<text x="0" y="228" class="dmono" text-anchor="start">level 3</text>
<text x="0" y="242" class="nline" text-anchor="start">100 GB</text>
<rect x="160" y="216" width="24" height="30" class="node store design"/>
<rect x="190" y="216" width="24" height="30" class="node store"/>
<rect x="220" y="216" width="24" height="30" class="node store"/>
<rect x="250" y="216" width="24" height="30" class="node store"/>
<rect x="280" y="216" width="24" height="30" class="node store"/>
<rect x="310" y="216" width="24" height="30" class="node store"/>
<rect x="340" y="216" width="24" height="30" class="node store"/>
<rect x="370" y="216" width="24" height="30" class="node store"/>
<rect x="400" y="216" width="24" height="30" class="node store"/>
<rect x="430" y="216" width="24" height="30" class="node store"/>
<rect x="460" y="216" width="24" height="30" class="node store"/>
<rect x="490" y="216" width="24" height="30" class="node store"/>
<rect x="520" y="216" width="24" height="30" class="node store"/>
<rect x="550" y="216" width="24" height="30" class="node store"/>
<rect x="580" y="216" width="24" height="30" class="node store"/>
<rect x="610" y="216" width="24" height="30" class="node store"/>
<text x="160" y="280" class="elab" text-anchor="start">a read for alice checks the dashed tables: 4 + 1 + 1 + 1 = 7 at most</text>
</svg>
<figcaption>Each level is 10 times bigger than the one above. Below level 0, tables in a level don&#39;t overlap, so a key can be in only one of them. (Real levels hold many more tables than drawn.)</figcaption>
</figure>

Fresh tables from the memtable land in level 0, which holds up to 4 of them, or 400 MB. Level 1 holds 1 GB, level 2 holds 10 GB, and level 3 holds 100 GB, which is most of the data. Within levels 1 to 3, each table covers its own range of keys, so a key is in at most one table per level. When a level grows past its size, one of its tables is merged with the tables in the next level whose key ranges overlap it. So a read checks the memtable, up to 4 tables in level 0, and one table in each of levels 1, 2 and 3: at most 7 tables.

These sorted tables, merged level by level, are the *log-structured merge tree*, or *LSM tree*. LevelDB, RocksDB and Cassandra are built this way.

Now the filters. Without them, a read for a key in level 3 wastes a disk read on each of the 6 tables above it, so 10,000 reads per second waste 60,000 disk reads per second. With 10 bits per key and 7 hashes, a filter wrongly says "maybe" for about 0.8% of keys it never saw: (1 − e<sup>−7/10</sup>)<sup>7</sup> ≈ 0.008. Why 7? The best number of hashes for 10 bits per key is 0.69 × 10 ≈ 7: more hashes set more bits and fill the array, and fewer check too few bits. So the wasted reads drop to 10,000 × 6 × 0.008 = 480 per second. The filters cost 100,000,000 keys × 10 bits = 1,000,000,000 bits = 125 MB.

So the memory for the whole engine is about 100 MB of memtable, 50 MB of sparse index and 125 MB of filters: 275 MB, out of 16 GB.

## Stage 6 · The B-tree

The LSM tree never changes a file: it writes new ones and merges them later. The other common design does the opposite. It keeps one sorted structure on disk and changes it in place. That structure is the *B-tree*, and it's older than the LSM tree by about 25 years. It's what PostgreSQL, MySQL and SQLite use.

A B-tree splits the disk into fixed-size *pages*, say 4,000 bytes each, and every page has an address. *Leaf* pages hold records, sorted by key. *Inner* pages hold keys and the addresses of the pages below them: an inner page with keys `[bob]` and two children means "keys before `bob` are in the left child, and `bob` and after are in the right one". A read starts at the root page and follows the right child down to a leaf. Here's the read:

```python
from bisect import bisect_left, bisect_right

MAX_KEYS = 2  # a real 4 KB page holds about 100

class Page:
    def __init__(self, leaf: bool):
        self.leaf = leaf
        self.keys: list[str] = []
        self.values: list[str] = []  # leaves only
        self.children: list["Page"] = []  # inner pages only

class BTree:
    def __init__(self):
        self.root = Page(leaf=True)

    def get(self, key: str) -> str | None:
        page = self.root
        while not page.leaf:
            # keys[i] is the smallest key in children[i + 1]
            page = page.children[bisect_right(page.keys, key)]
        i = bisect_left(page.keys, key)
        if i < len(page.keys) and page.keys[i] == key:
            return page.values[i]
        return None
```

`bisect_right(page.keys, key)` picks the child: for `alice` in a page with keys `[bob]` it's 0, the left child, and for `bob` or `carol` it's 1, the right one. Our pages are Python objects and the children are references; on disk, each page is a 4,000-byte block and a child is the block's address. A real page holds about 100 keys; ours holds at most 2, so that it fills up during our six writes.

A write takes the same walk down to the leaf where the key belongs. If the key is there, it changes the value in place, and that's the whole write. If not, it inserts the key in sorted order. If the page is now too full, it *splits*: the right half moves to a new page, and the key where the halves meet goes up into the parent, so the parent can tell the halves apart. Here's our fourth write, `set carol Lima`, arriving at a leaf that already holds 2 keys:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 168" role="img" aria-label="Before: one leaf holding alice Rome and bob Oslo. Inserting carol Lima makes three keys in a page that holds two, so it splits: alice Rome stays in the left leaf, bob Oslo and carol Lima move to a new right leaf, and a new root holds the key bob.">
<defs><marker id="sp" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="110" y="16" class="nline" text-anchor="middle">before: a full leaf</text>
<rect x="40" y="24" width="140" height="44" class="node store"/>
<text x="110" y="43" class="dmono" text-anchor="middle">alice: Rome</text>
<text x="110" y="59" class="dmono" text-anchor="middle">bob: Oslo</text>
<text x="110" y="84" class="elab" text-anchor="middle">+ carol: Lima</text>
<text x="110" y="100" class="elab" text-anchor="middle">3 keys, but a page holds 2</text>
<line x1="215" y1="60" x2="265" y2="60" class="dedge" marker-end="url(#sp)"/>
<text x="450" y="16" class="nline" text-anchor="middle">after: two leaves and a new root</text>
<rect x="410" y="28" width="80" height="34" class="node store design"/>
<text x="450" y="50" class="dmono" text-anchor="middle">bob</text>
<text x="500" y="50" class="elab" text-anchor="start">root</text>
<rect x="290" y="120" width="150" height="34" class="node store"/>
<text x="365" y="142" class="dmono" text-anchor="middle">alice: Rome</text>
<rect x="480" y="116" width="140" height="44" class="node store"/>
<text x="550" y="135" class="dmono" text-anchor="middle">bob: Oslo</text>
<text x="550" y="151" class="dmono" text-anchor="middle">carol: Lima</text>
<line x1="430" y1="64" x2="370" y2="116" class="dedge" marker-end="url(#sp)"/>
<line x1="470" y1="64" x2="545" y2="116" class="dedge" marker-end="url(#sp)"/>
<text x="393" y="92" class="elab" text-anchor="end">before bob</text>
<text x="518" y="92" class="elab" text-anchor="start">bob and after</text>
</svg>
<figcaption>A leaf split. The right half moves to a new page, and its first key, <code>bob</code>, goes up so the parent can tell the halves apart. Here there was no parent yet, so <code>bob</code> becomes a new root (dashed).</figcaption>
</figure>

The parent can overflow too, and then it splits the same way. When the root itself splits, a new root goes on top. So a B-tree grows at the top, and every leaf stays the same distance from the root.

Here's the replay:

| Write | Tree after it |
|---|---|
| `set alice Paris` | one leaf: alice Paris |
| `set bob Oslo` | one leaf: alice Paris, bob Oslo |
| `set alice Rome` | one leaf: alice Rome, bob Oslo (changed in place) |
| `set carol Lima` | 3 keys: split; root `[bob]`, leaves alice Rome and bob Oslo, carol Lima |
| `delete bob` | root `[bob]`, leaves alice Rome and carol Lima |
| `set alice Kyiv` | root `[bob]`, leaves alice Kyiv and carol Lima |

A delete removes the key from its leaf, and a B-tree needs no tombstones, because there's only one place a key can be. The root keeps `bob` as its separator after Bob is gone, and that's fine: it's still true that every key before `bob` is on the left.

Strictly, what we've built is a *B+ tree*, the kind almost every database uses. In the original B-tree, a split moves the middle record itself up into the parent, so records live in inner pages too. In a B+ tree, inner pages hold only keys: the `bob` in the root is a copy, and every record stays in a leaf. Here's the same split both ways:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 208" role="img" aria-label="Left, a B-tree after the split: the root holds bob's whole record, Oslo, and the leaves hold alice Rome and carol Lima. Right, a B+ tree after the same split: the root holds only the key bob, the leaves hold alice Rome, and bob Oslo with carol Lima, and the left leaf points to the right one.">
<defs><marker id="bp" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="150" y="16" class="ntitle sm" text-anchor="middle">B-tree</text>
<text x="480" y="16" class="ntitle sm" text-anchor="middle">B+ tree</text>
<line x1="320" y1="6" x2="320" y2="190" class="dthin"/>
<rect x="95" y="30" width="110" height="34" class="node store design"/>
<text x="150" y="52" class="dmono" text-anchor="middle">bob: Oslo</text>
<rect x="10" y="120" width="120" height="34" class="node store"/>
<text x="70" y="142" class="dmono" text-anchor="middle">alice: Rome</text>
<rect x="170" y="120" width="120" height="34" class="node store"/>
<text x="230" y="142" class="dmono" text-anchor="middle">carol: Lima</text>
<line x1="130" y1="66" x2="75" y2="116" class="dedge" marker-end="url(#bp)"/>
<line x1="170" y1="66" x2="225" y2="116" class="dedge" marker-end="url(#bp)"/>
<text x="150" y="182" class="elab" text-anchor="middle">bob&#39;s record moved up</text>
<rect x="440" y="30" width="80" height="34" class="node store"/>
<text x="480" y="52" class="dmono" text-anchor="middle">bob</text>
<rect x="340" y="120" width="120" height="34" class="node store"/>
<text x="400" y="142" class="dmono" text-anchor="middle">alice: Rome</text>
<rect x="490" y="116" width="130" height="44" class="node store design"/>
<text x="555" y="135" class="dmono" text-anchor="middle">bob: Oslo</text>
<text x="555" y="151" class="dmono" text-anchor="middle">carol: Lima</text>
<line x1="460" y1="66" x2="405" y2="116" class="dedge" marker-end="url(#bp)"/>
<line x1="500" y1="66" x2="555" y2="116" class="dedge" marker-end="url(#bp)"/>
<line x1="462" y1="137" x2="486" y2="137" class="dedge" marker-end="url(#bp)"/>
<text x="480" y="182" class="elab" text-anchor="middle">only a copy of the key moved up;</text>
<text x="480" y="198" class="elab" text-anchor="middle">leaves point to the next leaf</text>
</svg>
<figcaption>The same split both ways. Bob&#39;s record (dashed) lives in the root of the B-tree but in a leaf of the B+ tree.</figcaption>
</figure>

Two things follow from keeping records out of inner pages. Each inner page fits many more keys, so the tree is shallower. And since every record is in a leaf, each leaf can point to the next one, so reading every key from `alice` to `carol` finds the first leaf and then walks along the chain, without climbing back up the tree.

Back to the real numbers. A leaf of 4,000 bytes holds 4 records of 1,000 bytes, so 100,000,000 records need 25,000,000 leaves. Say an inner entry is a key of up to 32 bytes plus an 8-byte page address, 40 bytes, so an inner page holds 4,000 / 40 = 100 of them. Then the level above the leaves has 25,000,000 / 100 = 250,000 pages, the next 2,500, the next 25, and the root 1. That's 5 levels, and 100 times as many keys would add just one more:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 214" role="img" aria-label="Five levels: the root is 1 page, then 25, 2,500 and 250,000 inner pages, then 25,000,000 leaves. The four inner levels take about 1 GB and stay in memory; a read then needs one disk read, for the leaf.">
<defs><marker id="dp" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="330" y="10" width="60" height="28" class="node store"/>
<text x="360" y="29" class="dmono" text-anchor="middle">1 page</text>
<text x="400" y="28" class="elab" text-anchor="start">root</text>
<rect x="290" y="50" width="140" height="28" class="node store"/>
<text x="360" y="69" class="dmono" text-anchor="middle">25 pages</text>
<text x="440" y="68" class="elab" text-anchor="start">level 2</text>
<rect x="240" y="90" width="240" height="28" class="node store"/>
<text x="360" y="109" class="dmono" text-anchor="middle">2,500 pages</text>
<text x="490" y="108" class="elab" text-anchor="start">level 3</text>
<rect x="190" y="130" width="340" height="28" class="node store"/>
<text x="360" y="149" class="dmono" text-anchor="middle">250,000 pages</text>
<text x="540" y="148" class="elab" text-anchor="start">level 4</text>
<rect x="140" y="170" width="440" height="28" class="node store design"/>
<text x="360" y="189" class="dmono" text-anchor="middle">25,000,000 pages</text>
<text x="590" y="188" class="elab" text-anchor="start">leaves</text>
<line x1="8" y1="12" x2="8" y2="166" class="dedge"/>
<text x="16" y="90" class="elab" text-anchor="start">in memory:</text>
<text x="16" y="106" class="elab" text-anchor="start">about 1 GB</text>
<text x="16" y="186" class="elab" text-anchor="start">on disk:</text>
<text x="16" y="202" class="elab" text-anchor="start">1 read</text>
</svg>
<figcaption>The B+ tree for 100,000,000 records. Each inner page points to 100 pages below it, so five levels are enough, and only the leaf (dashed) has to come from disk.</figcaption>
</figure>

The inner pages add up to 1 + 25 + 2,500 + 250,000 = 252,526 pages × 4,000 bytes, which is about 1 GB. That fits in memory, so a read walks the inner pages in memory and does one disk read, for the leaf.

Changing pages in place has its own danger. A split writes three pages: the two halves and the parent. If the machine crashes after writing some of them, the tree on disk points at a page that was never written. So B-trees keep a write-ahead log too: every change is logged before any page is touched, and a restart replays the log to finish what was cut off. And two threads changing the same page at once need a short lock on that page, called a *latch*.

## Stage 7 · LSM tree or B-tree

Let's take one write, `set alice Kyiv`, through both, with the real numbers.

In the LSM tree, it appends about 1,000 bytes to the log, puts the record in the memtable and returns. It reads nothing from disk. In the B-tree, it walks the inner pages in memory, reads Alice's leaf from disk (0.1 ms, unless the leaf is already in memory), changes it, appends 1,000 bytes to the log, and later writes the whole 4,000-byte leaf back.

Then count the bytes. *Write amplification* is the number of bytes written to disk for each byte a client writes. The B-tree writes 1,000 bytes of log and a 4,000-byte page for a 1,000-byte record, so 5. The LSM tree writes the record once to the log and once in the flush. Then each move down a level merges it with about 10 times as much data from the level below and rewrites all of it, so about 10 writes per level. Three levels below level 0 make about 30. That's about 32 in all.

So for our 1,000-byte records the B-tree writes fewer bytes: 10 MB per second × 5 = 50 MB per second, against 10 MB per second × 32 = 320 MB per second. But the B-tree's bytes are 10,000 separate 4,000-byte pages in random places every second, while the LSM tree's are long files written from start to end, which is what disks and SSDs do fastest. And the B-tree's number depends on record size: with 100-byte records it still rewrites a 4,000-byte page, so it writes 4,000 + 100 bytes per 100 bytes, which is 41, while the LSM tree's stays about 32.

Reads go the other way. A B-tree read is always one disk read. An LSM read is usually one, plus some filter checks in memory, but it shares the disk with compaction, which never stops. If writes come in faster than compaction can merge them, level 0 piles up and reads check more tables.

| | LSM tree | B-tree |
|---|---|---|
| A write | log and memtable, no disk read | one disk read, then rewrite a page |
| Write amplification | about 32, in long files | 5, in random pages; 41 for 100-byte records |
| A read | usually one disk read; up to 7 tables | one disk read |
| Memory for that | 275 MB | about 1 GB of inner pages |
| Every key from `alice` to `bob` | merge the ranges from every level | walk the leaves in order |
| Old data | old copies until compaction reaches them | none; a deleted key's space is freed in place |

So an LSM tree suits many small writes, like events, metrics and messages, which is why RocksDB and Cassandra use one. A B-tree suits reads that must take a steady amount of time, and data that's changed in place more than it's added to, which is why most relational databases use one. Neither wins everywhere, so the honest answer is to try both with your own records and your own mix of reads and writes.

## Stage 8 · Secondary indexes

So far we've only found a user by their key. What about "who lives in Kyiv?" Without help, that reads every record: 100 GB, 100 seconds. A *secondary index* is a second set of keys that finds records by something other than their own key.

We can build one from what we already have. For each user, we write one more key, `city:Kyiv:alice`, with an empty value. Because tables are sorted, all the `city:Kyiv:` keys sit next to each other. Here are the live keys after our six writes, in order:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 152" role="img" aria-label="Four keys in sorted order: alice Kyiv, carol Lima, city:Kyiv:alice and city:Lima:carol. A range read for city:Kyiv: starts at city:Kyiv:alice and stops at city:Lima:carol.">
<defs><marker id="ix" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="120" y="10" width="260" height="28" class="node store"/>
<text x="250" y="29" class="dmono" text-anchor="middle">[&quot;alice&quot;, &quot;Kyiv&quot;]</text>
<rect x="120" y="44" width="260" height="28" class="node store"/>
<text x="250" y="63" class="dmono" text-anchor="middle">[&quot;carol&quot;, &quot;Lima&quot;]</text>
<rect x="120" y="78" width="260" height="28" class="node store design"/>
<text x="250" y="97" class="dmono" text-anchor="middle">[&quot;city:Kyiv:alice&quot;, &quot;&quot;]</text>
<rect x="120" y="112" width="260" height="28" class="node store"/>
<text x="250" y="131" class="dmono" text-anchor="middle">[&quot;city:Lima:carol&quot;, &quot;&quot;]</text>
<text x="110" y="124" class="elab" text-anchor="end">sorted</text>
<text x="110" y="140" class="elab" text-anchor="end">order</text>
<line x1="560" y1="94" x2="386" y2="94" class="dedge" marker-end="url(#ix)"/>
<text x="400" y="86" class="elab" text-anchor="start">start at city:Kyiv:</text>
<text x="400" y="124" class="elab" text-anchor="start">stop: past the prefix</text>
</svg>
<figcaption>The records and the city index share one sorted order. Everyone in Kyiv sits in one run of keys (dashed).</figcaption>
</figure>

Finding everyone in Kyiv is one short range read. The sparse index jumps to the first key at or after `city:Kyiv:`, and we read forward until a key no longer starts with it. With several tables, it's the same side-by-side merge as compaction, starting at that key.

Keeping the index right takes care. When Alice moves from Rome to Kyiv, we read her old city, delete `city:Rome:alice`, write `city:Kyiv:alice`, and write her record. Deleting Bob also deletes `city:Oslo:bob`. So after the six writes, a range read for `city:Rome:` or `city:Oslo:` finds nothing.

That's three writes for one change, and a crash between them leaves the index wrong: Alice could be listed in Rome while her record says Kyiv. So the three have to be committed together, which is what the [KV store's transactions](@/systems/kv-store.md#stage-4-nested-transactions) did. In an LSM tree, it's enough to write all three as one record in the log.

Our index key holds only the user's key, so it works like a pointer: to show the users in Kyiv, we scan the index and then `get` each user. The other choice is to put the whole record in the index entry too, so one scan answers the question with no `get`. That makes reads faster but stores every record twice, and every change writes both copies. Databases offer both: an index that holds the record is called a *covering* index.

## The whole design

Here's the LSM tree with everything in it, and Alice's last write going through it:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 296" role="img" aria-label="A write goes to the log on disk and then the memtable in memory. The memtable flushes every 10 seconds into level 0, and compaction merges data down through levels 1, 2 and 3. A read for alice checks the memtable, then each table's filter; the filters for the tables in levels 0 to 2 say no, and the one in level 3 says maybe, so it reads one block there.">
<defs><marker id="wh" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="20" width="120" height="34" class="node"/>
<text x="60" y="42" class="dmono" text-anchor="middle">set alice Kyiv</text>
<rect x="150" y="20" width="100" height="34" class="node store"/>
<text x="200" y="42" class="dmono" text-anchor="middle">log</text>
<rect x="280" y="20" width="120" height="34" class="node"/>
<text x="340" y="42" class="dmono" text-anchor="middle">memtable</text>
<rect x="520" y="20" width="120" height="34" class="node"/>
<text x="580" y="42" class="dmono" text-anchor="middle">get alice</text>
<line x1="122" y1="37" x2="146" y2="37" class="dedge" marker-end="url(#wh)"/>
<line x1="252" y1="37" x2="276" y2="37" class="dedge" marker-end="url(#wh)"/>
<line x1="518" y1="37" x2="404" y2="37" class="dedge" marker-end="url(#wh)"/>
<text x="461" y="30" class="elab" text-anchor="middle">first</text>
<text x="200" y="12" class="tick" text-anchor="middle">disk</text>
<text x="340" y="12" class="tick" text-anchor="middle">memory</text>
<rect x="280" y="90" width="120" height="34" class="node store"/>
<text x="340" y="112" class="dmono" text-anchor="middle">level 0, 400 MB</text>
<rect x="280" y="142" width="120" height="34" class="node store"/>
<text x="340" y="164" class="dmono" text-anchor="middle">level 1, 1 GB</text>
<line x1="340" y1="126" x2="340" y2="140" class="dedge" marker-end="url(#wh)"/>
<rect x="280" y="194" width="120" height="34" class="node store"/>
<text x="340" y="216" class="dmono" text-anchor="middle">level 2, 10 GB</text>
<line x1="340" y1="178" x2="340" y2="192" class="dedge" marker-end="url(#wh)"/>
<rect x="280" y="246" width="120" height="34" class="node store design"/>
<text x="340" y="268" class="dmono" text-anchor="middle">level 3, 100 GB</text>
<line x1="340" y1="230" x2="340" y2="244" class="dedge" marker-end="url(#wh)"/>
<line x1="340" y1="56" x2="340" y2="86" class="dedge" marker-end="url(#wh)"/>
<text x="348" y="76" class="elab" text-anchor="start">flush, 10 s</text>
<text x="268" y="178" class="elab" text-anchor="end">compaction merges</text>
<text x="268" y="194" class="elab" text-anchor="end">down a level</text>
<line x1="580" y1="56" x2="580" y2="263" class="dedge"/>
<line x1="580" y1="263" x2="404" y2="263" class="dedge" marker-end="url(#wh)"/>
<text x="412" y="111" class="elab" text-anchor="start">filter: no</text>
<text x="412" y="163" class="elab" text-anchor="start">filter: no</text>
<text x="412" y="215" class="elab" text-anchor="start">filter: no</text>
<text x="412" y="252" class="elab" text-anchor="start">filter: maybe;</text>
<text x="412" y="282" class="elab" text-anchor="start">read 1 block</text>
<text x="0" y="252" class="nline" text-anchor="start">each table&#39;s filter and</text>
<text x="0" y="268" class="nline" text-anchor="start">sparse index stay in memory</text>
</svg>
<figcaption>The LSM tree. Writes enter at the top left and sink down the levels; a read for <code>alice</code> checks the memtable, then skips every table whose filter says no.</figcaption>
</figure>

`set alice Kyiv` appends one record to the log, then goes into the memtable. Within 10 seconds, the memtable is full, sorted and written to level 0 as a new table with its sparse index and Bloom filter, and the log is deleted. Over the next minutes, compaction merges Alice's record down to level 1, 2 and then 3, dropping her older Paris and Rome records on the way. A `get("alice")` checks the memtable, then each table's filter, which says "certainly not here" for every table but the one holding her, then reads one 100 KB block from that table.

Every piece moves work between writing and reading:

| Piece | Lives in | What it buys | What it costs |
|---|---|---|---|
| Log | disk | the memtable survives a crash | every write is written one more time |
| Memtable, 100 MB | memory | writes read nothing from disk; tables come out sorted | a crash would lose it without the log |
| Sorted tables | disk | a sparse index; ranges of keys | a read may check several tables |
| Sparse index, 50 MB | memory | one block read per table | one key per 100 records in memory |
| Levels and compaction | disk | at most 7 tables per read; dead records gone | each byte written about 32 times |
| Bloom filters, 125 MB | memory | 480 wasted reads per second instead of 60,000 | 0.8% of checks say "maybe" for nothing |
| City index | disk | who lives in Kyiv, in one range read | three writes per move, committed together |

The B-tree makes the opposite choice at almost every row: it does the work at write time, finding the one right place for each record, so that a read never has to look in more than one.

## What we left out

Tables are usually compressed block by block, and recently read blocks are kept in a cache in memory. Analytics queries, like "the average age of users in every city", read one field from every record, and storing data column by column instead of record by record makes those much faster; that's a page of its own. Full-text search and maps need indexes of their own kinds. And spreading the data over many machines, with copies on each, is a different job from storing it on one.

## Further reading

- [Designing Data-Intensive Applications](https://dataintensive.net/), Kleppmann. Chapter 3 covers the ideas on this page in about this order, and more on column storage.
- [Bitcask](https://riak.com/assets/bitcask-intro.pdf), Sheehy and Smith. Stages 2 and 3: a log on disk, a hash index in memory, and hint files.
- [The Log-Structured Merge-Tree](https://www.cs.umb.edu/~poneil/lsmtree.pdf), O'Neil, Cheng, Gawlick and O'Neil. The paper that named the LSM tree.
- [Bigtable](https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/), Chang and others. Where memtables and SSTables come from.
- [Leveled compaction](https://github.com/facebook/rocksdb/wiki/Leveled-Compaction), the RocksDB wiki. How levels and their sizes work in a real engine.
- [Bloom filter](https://en.wikipedia.org/wiki/Bloom_filter), Wikipedia. Where the false-positive formula and the best number of hashes come from.
- [B-tree](https://en.wikipedia.org/wiki/B-tree), Wikipedia. Deletes, merging half-empty pages, and the variants databases use.
- [The SQLite file format](https://www.sqlite.org/fileformat.html). B-tree pages, laid out byte by byte in a real file.
