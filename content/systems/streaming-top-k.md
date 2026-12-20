+++
title = "Streaming Top-K"
description = "Finding the most-viewed videos in a stream of a million views per second."
weight = 4

[extra]
subtitle = "Finding the most-viewed videos in a stream of a million views per second."
status = "6 stages"
+++

A video service wants to show a "trending" list: the 10 most-viewed videos of the last hour. Every time someone watches a video, the service records a *view*, a small event that says which video was watched and when. So the question is: out of all the views in the last hour, which 10 videos have the most?

That's the *top-K* problem, with K = 10, and it's *streaming* because the views never stop arriving. We can't store them all and sort them later. Let's describe the load. Say the service records 1,000,000 views per second. An hour is 3,600 seconds, so the last hour holds 1,000,000 × 3,600 = 3,600,000,000 views. They're spread over a huge number of videos: a few get millions of views, and most get a handful. Say that in any one minute, 25,000,000 different videos get at least one view.

Two facts shape the design. The answer doesn't have to be exact. If the 10th most-viewed video has about 1,000,000 views in the hour (an assumption we'll keep using), a count that's off by a few thousand doesn't change what a viewer sees. But the counting has to keep up with 1,000,000 views per second, in a fixed amount of memory.

So this page keeps pulling one lever: *exact* counts against *approximate* counts. Exact counting is simple but needs memory for every video. Approximate counting keeps a fixed number of counters and accepts a known, bounded error. If every video fit in memory and one machine could see every view, we'd count exactly and be done. Since neither is true, each stage decides how exact to be.

This page builds the counting and the trending list. Storing view counts for every video forever, for the number under each video, is a different job.

We'll follow one video, video 42, which is having a good hour. To follow the algorithms by hand, we'll use a tiny stream of 9 views:

```text
42, 7, 42, 13, 42, 99, 7, 42, 5
```

Video 42 has 4 views, video 7 has 2, and videos 13, 99 and 5 have 1 each.

1. [Counting exactly](#stage-1-counting-exactly): a dict of counts and a heap that picks the top 10.
2. [A fixed number of counters](#stage-2-a-fixed-number-of-counters): the Space-Saving algorithm, and why it can't miss a popular video.
3. [The count-min sketch](#stage-3-the-count-min-sketch): the other common answer, and how it compares.
4. [The last hour](#stage-4-the-last-hour): one summary per minute, added up when asked.
5. [Many machines](#stage-5-many-machines): why adding up local top 10s can be wrong, and splitting by video.
6. [Serving the list](#stage-6-serving-the-list): computing it once a minute and caching it.

## Stage 1 · Counting exactly

Let's start with the simplest thing that works: a dict from video to its number of views. Every view adds one. When someone asks for the top 10, we find the 10 largest counts:

```python
import heapq
from collections import Counter

class ExactTopK:
    def __init__(self):
        # video -> views, e.g. 42 -> 4
        self.views: Counter[int] = Counter()

    def add(self, video: int, n: int = 1) -> None:
        self.views[video] += n

    def top(self, k: int) -> list[tuple[int, int]]:
        # the k largest counts, e.g. top(2) -> [(42, 3), (7, 2)]
        return heapq.nlargest(k, self.views.items(),
                              key=lambda item: item[1])
```

`Counter` is a dict whose missing keys count as 0, so `self.views[video] += n` works for a video we've never seen. The `n` lets one call add several views at once, which stage 5 will need. Run the tiny stream through it and `views` ends up as `{42: 4, 7: 2, 13: 1, 99: 1, 5: 1}`.

How does `heapq.nlargest(k, ...)` find the k largest without sorting everything? This is the step most explanations skip, so let's go slowly. It keeps a *min-heap* of the best k seen so far. A min-heap is a list kept in an order where the smallest item is always at the front, and adding or removing an item takes about log₂ k steps. The smallest of the best k is the bar a new count has to clear. For each count, there are only two cases. If the heap has fewer than k items, the count goes in. Otherwise, if the count is bigger than the front of the heap, the front is thrown out and the count goes in. If it isn't bigger, it's ignored. Here's `top(2)` on our counts:

| Count | Heap of the best 2, smallest first | What happened |
|---|---|---|
| 42: 4 | 42: 4 | fewer than 2, so it goes in |
| 7: 2 | 7: 2, 42: 4 | fewer than 2, so it goes in |
| 13: 1 | 7: 2, 42: 4 | 1 is not bigger than 2, ignored |
| 99: 1 | 7: 2, 42: 4 | ignored |
| 5: 1 | 7: 2, 42: 4 | ignored |

At the end the heap holds the top 2, and `nlargest` returns them biggest first: `[(42, 4), (7, 2)]`. Why a *min*-heap, when we want the largest? Because the question we ask at every step is "is this bigger than the smallest of my best k?", and a min-heap keeps exactly that item at the front. Each count costs at most about log₂ 10, so 3 or 4 steps, for k = 10. For n videos that's about n × 4 steps, much less than sorting all of them.

Are we done? Not quite. Look at the memory. The dict needs an entry for every video that got a view. In a compact layout, an 8-byte video id and an 8-byte count make 16 bytes per entry, and Python needs several times that. For one minute that's 25,000,000 × 16 = 400,000,000 bytes, 400 MB. Stage 4 will need a dict like that for each of the last 60 minutes, so 60 × 400 MB = 24,000 MB, 24 GB, just for the counts. Nearly all of it is spent on videos with a handful of views, which will never be in the top 10.

## Stage 2 · A fixed number of counters

What if we kept only a fixed number of counters, say m of them, and let unpopular videos fall out? The trick is in what happens when a new video arrives and every counter is taken. That's the *Space-Saving* algorithm, by Metwally, Agrawal and El Abbadi. The rule is short. If the video already has a counter, add to it. If there's a free counter, the video takes it. If every counter is taken, the video with the *smallest* counter leaves, and the new video takes over that counter, keeping its value and adding one:

```python
import heapq

class SpaceSaving:
    def __init__(self, capacity: int):
        self.capacity = capacity         # m counters, e.g. 100,000
        self.views: dict[int, int] = {}  # video -> estimated views
        self.extra: dict[int, int] = {}  # video -> most it may be over

    def add(self, video: int, n: int = 1) -> None:
        if video in self.views:
            self.views[video] += n
        elif len(self.views) < self.capacity:
            self.views[video] = n        # a free counter
            self.extra[video] = 0
        else:
            # full: the video with the smallest counter leaves,
            # and the newcomer takes over its counter
            smallest = min(self.views, key=self.views.get)
            low = self.views.pop(smallest)
            del self.extra[smallest]
            self.views[video] = low + n
            self.extra[video] = low

    def top(self, k: int) -> list[tuple[int, int]]:
        return heapq.nlargest(k, self.views.items(),
                              key=lambda item: item[1])
```

`views` holds the m counters. `extra` records, for each video, the value of the counter it took over. That's the most its count can be too high by, because those views belonged to other videos. A video that got a free counter has an `extra` of 0, so its count is exact.

Let's run the tiny stream with m = 3 counters:

| View | Counters after it | What happened |
|---|---|---|
| 42 | 42: 1 | a free counter |
| 7 | 42: 1, 7: 1 | a free counter |
| 42 | 42: 2, 7: 1 | add to its counter |
| 13 | 42: 2, 7: 1, 13: 1 | the last free counter |
| 42 | 42: 3, 7: 1, 13: 1 | add to its counter |
| 99 | 42: 3, 13: 1, 99: 2 | full: 7 had the smallest, 1, so 99 takes it over: 1 + 1 = 2 |
| 7 | 42: 3, 99: 2, 7: 2 | full: 13 had the smallest, 1, so 7 takes it over: 1 + 1 = 2 |
| 42 | 42: 4, 99: 2, 7: 2 | add to its counter |
| 5 | 42: 4, 7: 2, 5: 3 | full: 99 and 7 tie at 2, the first one found, 99, leaves: 2 + 1 = 3 |

When two counters tie for the smallest, `min` returns whichever it finds first, which is fine: either one is a correct choice. Here's what's left, next to the truth:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 160" role="img" aria-label="Space-Saving with 3 counters after the 9 views. Video 42 has 4 views and extra 0, so exactly 4. Video 7 has 2 with extra 1, so between 1 and 2; truly 2. Video 5 has 3 with extra 2, so between 1 and 3; truly 1. The counters add up to 9.">
<defs><marker id="ta" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="50" y="16" class="nline" text-anchor="middle">video</text>
<text x="170" y="16" class="nline" text-anchor="middle">views</text>
<text x="290" y="16" class="nline" text-anchor="middle">extra</text>
<text x="410" y="16" class="nline" text-anchor="middle">true views</text>
<rect x="0" y="26" width="110" height="30" class="node design"/>
<text x="55" y="46" class="dmono" text-anchor="middle">42</text>
<rect x="120" y="26" width="110" height="30" class="node store"/>
<text x="175" y="46" class="dmono" text-anchor="middle">4</text>
<rect x="240" y="26" width="110" height="30" class="node store"/>
<text x="295" y="46" class="dmono" text-anchor="middle">0</text>
<text x="360" y="46" class="dmono" text-anchor="start">exactly 4</text>
<rect x="0" y="62" width="110" height="30" class="node design"/>
<text x="55" y="82" class="dmono" text-anchor="middle">7</text>
<rect x="120" y="62" width="110" height="30" class="node store"/>
<text x="175" y="82" class="dmono" text-anchor="middle">2</text>
<rect x="240" y="62" width="110" height="30" class="node store"/>
<text x="295" y="82" class="dmono" text-anchor="middle">1</text>
<text x="360" y="82" class="dmono" text-anchor="start">1 to 2 (truly 2)</text>
<rect x="0" y="98" width="110" height="30" class="node design"/>
<text x="55" y="118" class="dmono" text-anchor="middle">5</text>
<rect x="120" y="98" width="110" height="30" class="node store"/>
<text x="175" y="118" class="dmono" text-anchor="middle">3</text>
<rect x="240" y="98" width="110" height="30" class="node store"/>
<text x="295" y="118" class="dmono" text-anchor="middle">2</text>
<text x="360" y="118" class="dmono" text-anchor="start">1 to 3 (truly 1)</text>
<text x="0" y="150" class="tick" text-anchor="start">the counters add up to 4 + 2 + 3 = 9, the number of views</text>
</svg>
<figcaption>The three counters after the tiny stream. A video&#39;s true views are between its count minus its extra and its count.</figcaption>
</figure>

Video 42's count is exact, because it got a free counter and never left. Video 5's count of 3 is too high, since it only had 1 view, but its `extra` of 2 says exactly how much of the 3 might be borrowed. And `top(1)` returns `[(42, 4)]`, the right answer.

Why can't a popular video be pushed out? Two facts make it work.

The counters always add up to the number of views so far, call it N. Every view adds exactly one to exactly one counter: either its own, a free one, or the one it takes over, which keeps its old value and gains one. In our run, 4 + 2 + 3 = 9 = N. Since m counters add up to N, the smallest of them is at most the average, N / m. Here that's 9 / 3 = 3, and the smallest is 2.

A counter is never lower than its video's true views. While a video holds a counter, every view adds one, so the counter keeps up. When a video is pushed out, it had the smallest counter. If it comes back later, it takes over whatever is the smallest counter then, which is at least as big, because the smallest counter never goes down: counters only grow, and a takeover replaces the smallest with something bigger. So a returning video picks up where it left off, or higher. Now take a video that isn't in the list at the end. When it was last pushed out, its true views were at most its counter, which was the smallest then, and so at most the smallest now. So a video outside the list has at most N / m views.

Turn that around and we get the guarantee: *every video with more than N / m views is in the list*, and every count is too high by at most N / m. In our run, N / m = 3, and video 42, the only one above 3, is in.

Now real numbers. Take m = 100,000 counters and a full hour, N = 3,600,000,000. Then N / m = 3,600,000,000 / 100,000 = 36,000. Every video with more than 36,000 views in the hour is in the list, and no count is more than 36,000 too high. The 10th place has about 1,000,000 views, so that's an error of at most 36,000 / 1,000,000 = 3.6%. The memory is 100,000 counters of three 8-byte numbers each, the video id, the count and the extra, so 100,000 × 24 = 2,400,000 bytes, 2.4 MB, instead of 400 MB per minute.

There's one slow spot in the code. `min(self.views, key=self.views.get)` looks at all 100,000 counters every time a new video arrives. The fix is a structure from the [LRU cache page](@/systems/lru-cache.md#stage-4-when-lru-is-the-wrong-bet): group the videos by count, and remember the smallest count that has any videos. Finding the smallest counter becomes one step, and adding one to a counter moves the video from bucket c to bucket c + 1. The Space-Saving paper uses exactly that, under the name "stream summary". LFU eviction and Space-Saving are the same idea in different clothes: both throw out whoever has the smallest count.

## Stage 3 · The count-min sketch

Many explanations of top-K reach for a different tool, the *count-min sketch*, by Cormode and Muthukrishnan. It's worth understanding, because it answers a different question. Space-Saving keeps a list of likely winners. A count-min sketch can estimate the views of *any* video, but it doesn't know which videos exist.

The sketch is a grid of counters with d rows and w columns. Each row has its own hash function, which maps a video to one column. To add a view, we add one to the video's counter in every row. To estimate a video's views, we read its counter in every row and take the smallest:

```python
import hashlib

class CountMinSketch:
    def __init__(self, width: int, depth: int):
        self.width = width    # counters per row, e.g. 200,000
        self.depth = depth    # rows, e.g. 10
        self.rows = [[0] * width for _ in range(depth)]

    def _column(self, row: int, video: int) -> int:
        # a different hash for each row, so videos that share a
        # counter in one row rarely share one in another
        data = f"{row}:{video}".encode()
        digest = hashlib.blake2b(data, digest_size=8).digest()
        return int.from_bytes(digest, "big") % self.width

    def add(self, video: int, n: int = 1) -> None:
        for row in range(self.depth):
            self.rows[row][self._column(row, video)] += n

    def estimate(self, video: int) -> int:
        # every counter is at least the true count, so take the
        # smallest: the one with the least noise from other videos
        return min(self.rows[row][self._column(row, video)]
                   for row in range(self.depth))
```

`_column` hashes the row number together with the video id, so each row spreads the videos differently. `blake2b` is a hash function in Python's standard library; unlike `hash`, it gives the same answer every time the program runs. Let's run the tiny stream through a sketch with 2 rows and 8 columns. With this hash, video 42 lands in column 4 of row 0 and column 1 of row 1, and video 7 in column 4 of row 0 and column 5 of row 1:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 202" role="img" aria-label="A count-min sketch with 2 rows and 8 columns after the 9 views. Video 42 hashes to column 4 in row 0, which it shares with video 7, so it reads 6, and to column 1 in row 1, which reads 4. The estimate is the smaller, 4.">
<defs><marker id="tc" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="0" y="62" class="nline" text-anchor="start">row 0</text>
<rect x="70" y="40" width="56" height="34" class="node store"/>
<text x="98" y="62" class="dmono" text-anchor="middle">0</text>
<rect x="132" y="40" width="56" height="34" class="node store"/>
<text x="160" y="62" class="dmono" text-anchor="middle">0</text>
<rect x="194" y="40" width="56" height="34" class="node store"/>
<text x="222" y="62" class="dmono" text-anchor="middle">1</text>
<rect x="256" y="40" width="56" height="34" class="node store"/>
<text x="284" y="62" class="dmono" text-anchor="middle">0</text>
<rect x="318" y="40" width="56" height="34" class="node design"/>
<text x="346" y="62" class="dmono" text-anchor="middle">6</text>
<rect x="380" y="40" width="56" height="34" class="node store"/>
<text x="408" y="62" class="dmono" text-anchor="middle">1</text>
<rect x="442" y="40" width="56" height="34" class="node store"/>
<text x="470" y="62" class="dmono" text-anchor="middle">0</text>
<rect x="504" y="40" width="56" height="34" class="node store"/>
<text x="532" y="62" class="dmono" text-anchor="middle">1</text>
<text x="0" y="112" class="nline" text-anchor="start">row 1</text>
<rect x="70" y="90" width="56" height="34" class="node store"/>
<text x="98" y="112" class="dmono" text-anchor="middle">1</text>
<rect x="132" y="90" width="56" height="34" class="node design"/>
<text x="160" y="112" class="dmono" text-anchor="middle">4</text>
<rect x="194" y="90" width="56" height="34" class="node store"/>
<text x="222" y="112" class="dmono" text-anchor="middle">0</text>
<rect x="256" y="90" width="56" height="34" class="node store"/>
<text x="284" y="112" class="dmono" text-anchor="middle">0</text>
<rect x="318" y="90" width="56" height="34" class="node store"/>
<text x="346" y="112" class="dmono" text-anchor="middle">0</text>
<rect x="380" y="90" width="56" height="34" class="node store"/>
<text x="408" y="112" class="dmono" text-anchor="middle">2</text>
<rect x="442" y="90" width="56" height="34" class="node store"/>
<text x="470" y="112" class="dmono" text-anchor="middle">1</text>
<rect x="504" y="90" width="56" height="34" class="node store"/>
<text x="532" y="112" class="dmono" text-anchor="middle">1</text>
<text x="98" y="30" class="tick" text-anchor="middle">col 0</text>
<text x="160" y="30" class="tick" text-anchor="middle">col 1</text>
<text x="222" y="30" class="tick" text-anchor="middle">col 2</text>
<text x="284" y="30" class="tick" text-anchor="middle">col 3</text>
<text x="346" y="30" class="tick" text-anchor="middle">col 4</text>
<text x="408" y="30" class="tick" text-anchor="middle">col 5</text>
<text x="470" y="30" class="tick" text-anchor="middle">col 6</text>
<text x="532" y="30" class="tick" text-anchor="middle">col 7</text>
<text x="70" y="152" class="elab" text-anchor="start">row 0, col 4: 42 and 7 share it, 4 + 2 = 6</text>
<text x="70" y="170" class="elab" text-anchor="start">row 1, col 1: 42 alone, 4</text>
<text x="70" y="192" class="dmono" text-anchor="start">estimate(42) = min(6, 4) = 4</text>
</svg>
<figcaption>The sketch after the tiny stream. Video 42&#39;s two counters have dashed borders. Sharing a counter can only push it up, so the smallest is the best guess.</figcaption>
</figure>

Videos 42 and 7 share a counter in row 0, so it reads 4 + 2 = 6. In row 1 they're apart, so 42's counter reads 4. The estimate for 42 is the smaller, min(6, 4) = 4, which is exact. That's the whole idea. A counter is never lower than the true count, because every view of the video went into it. It can only be too high, because of other videos that hash to the same column. So the smallest of the d counters is the one with the least noise.

How big should the grid be? Each row shares out N views over w counters, so the noise in a video's counter, the views of other videos that landed there, is on average at most N / w. A number that's never negative is above twice its average at most half the time. So in one row, the chance that the noise is more than 2N / w is at most 1/2. The rows use different hashes, so the chance that all d rows are that noisy at once is at most (1/2)<sup>d</sup>. With w = 200,000 and d = 10, and an hour of views: 2N / w = 2 × 3,600,000,000 / 200,000 = 36,000, the same error as Space-Saving, and the chance of being worse is at most (1/2)<sup>10</sup> = 1/1,024. The memory is 10 × 200,000 counters of 4 bytes, which is 8,000,000 bytes, 8 MB. A 4-byte counter goes up to about 4,300,000,000, which is more than an hour's 3,600,000,000 views.

To get a top 10 out of a sketch, we add a heap of candidates. Each time a view arrives, we add it to the sketch, read the video's new estimate, and if it beats the smallest of the top 10 so far, the video goes into the top 10. That works, but it's more moving parts, and the estimates in the heap go stale as the window moves. Here's how the two compare for our numbers:

| | Space-Saving | Count-min sketch with a heap |
|---|---|---|
| Memory | 2.4 MB | 8 MB plus the heap |
| Gives the list of top videos | yes | only with the heap of candidates |
| Error, at most | 36,000, always | 36,000, except with chance 1/1,024 |
| Estimate any video's views | only videos in the list | yes |
| Combine two of them | add counts video by video | add the grids cell by cell, exactly |

The last row is the sketch's strength. Two sketches built with the same hashes add up cell by cell into exactly the sketch of both streams, and they can be subtracted the same way. That's why sketches show up where many machines count separately. For a trending list, Space-Saving is simpler and gives the list directly, so it's what we'll build on.

## Stage 4 · The last hour

So far we've counted from the start of time. But "trending" means the last hour, so views older than an hour have to stop counting. A counter can't forget old views on its own, because it doesn't know which of its views are old.

So we cut time into minutes. We keep one Space-Saving summary per minute, and only the last 60 of them. Views go into the current minute's summary. When someone asks for the top 10, we add the 60 summaries together, video by video, and take the 10 largest:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 188" role="img" aria-label="Sixty minute summaries from 12:01 to 13:00. New views go into the 13:00 summary. To answer, the 60 summaries are added together video by video and the top 10 taken. At 13:01 the 12:01 summary is dropped.">
<defs><marker id="tw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="20" width="80" height="40" class="node store"/>
<text x="40" y="37" class="dmono" text-anchor="middle">12:01</text>
<text x="40" y="53" class="nline sm" text-anchor="middle">summary</text>
<rect x="90" y="20" width="80" height="40" class="node store"/>
<text x="130" y="37" class="dmono" text-anchor="middle">12:02</text>
<text x="130" y="53" class="nline sm" text-anchor="middle">summary</text>
<rect x="180" y="20" width="80" height="40" class="node store"/>
<text x="220" y="37" class="dmono" text-anchor="middle">12:03</text>
<text x="220" y="53" class="nline sm" text-anchor="middle">summary</text>
<text x="290" y="44" class="dmono" text-anchor="middle">…</text>
<rect x="330" y="20" width="80" height="40" class="node store"/>
<text x="370" y="37" class="dmono" text-anchor="middle">12:59</text>
<text x="370" y="53" class="nline sm" text-anchor="middle">summary</text>
<rect x="420" y="20" width="80" height="40" class="node design"/>
<text x="460" y="37" class="dmono" text-anchor="middle">13:00</text>
<text x="460" y="53" class="nline sm" text-anchor="middle">summary</text>
<text x="460" y="80" class="elab" text-anchor="middle">views go here</text>
<line x1="0" y1="92" x2="500" y2="92" class="dedge dash"/>
<text x="250" y="110" class="elab" text-anchor="middle">add the 60 summaries, video by video</text>
<line x1="250" y1="116" x2="250" y2="140" class="dedge" marker-end="url(#tw)"/>
<rect x="150" y="144" width="200" height="34" class="node"/>
<text x="250" y="166" class="dmono" text-anchor="middle">top 10 of the hour</text>
<text x="530" y="44" class="elab" text-anchor="start">at 13:01, 12:01</text>
<text x="530" y="60" class="elab" text-anchor="start">is dropped</text>
</svg>
<figcaption>The last hour as 60 one-minute summaries. Only the newest takes views; the oldest is dropped when a new minute starts.</figcaption>
</figure>

```python
import heapq
from collections import Counter, deque

class HourlyTopK:
    def __init__(self, capacity: int):
        self.capacity = capacity
        # one summary per minute, oldest first, at most 60
        self.minutes: deque[SpaceSaving] = deque(maxlen=60)
        self.new_minute()

    def new_minute(self) -> None:
        # called at the start of each minute; once there are 60,
        # appending drops the oldest
        self.minutes.append(SpaceSaving(self.capacity))

    def add(self, video: int, n: int = 1) -> None:
        self.minutes[-1].add(video, n)

    def top(self, k: int) -> list[tuple[int, int]]:
        hour: Counter[int] = Counter()
        for summary in self.minutes:
            hour.update(summary.views)   # add counts video by video
        return heapq.nlargest(k, hour.items(),
                              key=lambda item: item[1])
```

A `deque` with `maxlen=60` is a list that drops its oldest item when a 61st is appended, so `new_minute` both starts the new minute and forgets the one that's now more than an hour old. `hour.update(summary.views)` adds each video's count from one minute into the hour's total. A video missing from a minute's summary adds nothing for that minute.

Each minute has 1,000,000 × 60 = 60,000,000 views, so with m = 100,000 a minute's counts are off by at most 60,000,000 / 100,000 = 600. Added over 60 minutes, the hour's counts are off by at most 60 × 600 = 36,000, the same as before. Does a popular video still show up? If video 42 has more than 36,000 views in the hour, then in at least one minute it had more than 600, because 60 minutes of at most 600 would add up to at most 36,000. And a minute's summary contains every video with more than 600 views that minute. So video 42 is in at least one summary, and it shows up when they're added together.

The memory is 60 summaries of 2.4 MB, which is 144 MB, instead of 24 GB. The query adds up to 60 × 100,000 = 6,000,000 counts, which we'll do once a minute, not once per viewer.

The window moves a minute at a time, so for up to a minute it holds a little more than an hour: the oldest minute leaves only when the next one starts. Finer slices, say one per 10 seconds, make that edge sharper at the cost of more summaries to add.

## Stage 5 · Many machines

1,000,000 views per second is more than one counting machine should take. Say one machine can handle 100,000 views per second. Then we need 1,000,000 / 100,000 = 10 counting machines, each with its own `HourlyTopK`. How do we split the views between them, and how do we combine their answers?

The obvious split is to send each view to any machine, say round robin, and at the end take each machine's top 10 and pick the best 10 among them. That can be wrong. Here's a small case with two machines and a top 1:

| | Video 1 | Video 2 | Video 42 | Its top 1 |
|---|---|---|---|---|
| Machine A | 5 | 0 | 4 | video 1, 5 views |
| Machine B | 0 | 5 | 4 | video 2, 5 views |
| Truth | 5 | 5 | 8 | video 42, 8 views |

Video 42 has the most views overall, but it's second on both machines, so neither machine reports it. The top lists lost exactly the information we needed: that 42's views on A and on B belong together.

The fix is to split by video, not by view. Each view goes to machine `hash(video) % 10`, so every view of video 42 lands on the same machine, and that machine's count for 42 is its full count. Now combining the local top 10s is correct. Take any video in the true top 10. At most 9 videos have more views than it anywhere, so at most 9 have more on its own machine, which puts it in its machine's top 10. So the true top 10 is always among the 10 × 10 = 100 videos the machines report. This is the same split as the [rate limiter's shards](@/systems/rate-limiter.md#stage-4-many-threads): hash the key to a fixed set of owners.

Splitting by video brings back a problem from the [rate limiter](@/systems/rate-limiter.md#stage-6-a-million-requests-per-second): a hot key. Say video 42 goes viral and gets 200,000 views per second. They all go to one machine, which handles 100,000. The fix is to count a little before sending. The views first arrive at the service's front servers, say 100 of them, each seeing 1,000,000 / 100 = 10,000 views per second. Each front server keeps a small dict of counts for 1 second, then sends one `(video, count)` pair per video it saw. Video 42's 200,000 views per second become at most 100 pairs per second, one from each front server, and `add(video, n)` takes the count in one call. That's why `add` has had an `n` since stage 1.

Each counting machine now sees a tenth of the views, 360,000,000 an hour, so with m = 100,000 its counts are off by at most 360,000,000 / 100,000 = 3,600. Each video lives on one machine, so that's also the error in the final list.

## Stage 6 · Serving the list

The trending list is read by everyone who opens the home page, far more often than it changes. So we don't compute it per request. Once a minute, at the start of the new minute, each counting machine adds up its 60 summaries and sends its top 10 to a small merger. The merger takes the 10 largest of the 100 it receives and writes them to a cache. Every home page reads the cache.

The list a viewer sees is up to a minute old, plus the 1 second the front servers hold their counts. For a trending list that's fine. If a machine is late, the merger can use that machine's list from the minute before, so one slow machine makes part of the list a minute older instead of making the whole list late.

## The whole design

Here's a view of video 42 going through everything:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 260" role="img" aria-label="Viewers send 1,000,000 views per second to 100 front servers, which count for 1 second and send video and count pairs to counter machine hash(video) mod 10. Video 42 goes to counter 2, since hash(42) % 10 = 2. Each counter keeps 60 minute summaries and sends its top 10 to the merger every minute, which writes the best 10 to the cache.">
<defs><marker id="tz" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="90" width="110" height="50" class="node"/>
<text x="55" y="112" class="dmono" text-anchor="middle">viewers</text>
<text x="55" y="128" class="nline sm" text-anchor="middle">1,000,000/s</text>
<rect x="150" y="70" width="130" height="90" class="node store"/>
<text x="215" y="104" class="dmono" text-anchor="middle">100 front</text>
<text x="215" y="120" class="dmono" text-anchor="middle">servers</text>
<text x="215" y="136" class="nline sm" text-anchor="middle">count for 1 s</text>
<rect x="330" y="20" width="150" height="40" class="node store"/>
<text x="405" y="45" class="dmono" text-anchor="middle">counter 0</text>
<rect x="330" y="95" width="150" height="40" class="node design"/>
<text x="405" y="120" class="dmono" text-anchor="middle">counter 2: video 42</text>
<rect x="330" y="170" width="150" height="40" class="node store"/>
<text x="405" y="195" class="dmono" text-anchor="middle">counter 9</text>
<text x="405" y="78" class="tick" text-anchor="middle">⋮</text>
<text x="405" y="156" class="tick" text-anchor="middle">⋮</text>
<rect x="530" y="95" width="110" height="40" class="node"/>
<text x="585" y="120" class="dmono" text-anchor="middle">merger</text>
<rect x="530" y="190" width="110" height="40" class="node store"/>
<text x="585" y="215" class="dmono" text-anchor="middle">cache</text>
<line x1="112" y1="115" x2="146" y2="115" class="dedge" marker-end="url(#tz)"/>
<line x1="282" y1="100" x2="326" y2="42" class="dedge" marker-end="url(#tz)"/>
<line x1="282" y1="115" x2="326" y2="115" class="dedge" marker-end="url(#tz)"/>
<line x1="282" y1="130" x2="326" y2="188" class="dedge" marker-end="url(#tz)"/>
<text x="300" y="250" class="elab" text-anchor="middle">(video, count) to hash(video) % 10</text>
<line x1="482" y1="115" x2="526" y2="115" class="dedge" marker-end="url(#tz)"/>
<text x="505" y="88" class="elab" text-anchor="middle">top 10</text>
<line x1="585" y1="137" x2="585" y2="186" class="dedge" marker-end="url(#tz)"/>
<text x="593" y="166" class="elab" text-anchor="start">best 10</text>
<text x="405" y="232" class="tick" text-anchor="middle">each: 60 minute summaries</text>
</svg>
<figcaption>The whole design. Every view of video 42 ends up on counter 2, because <code>hash(42) % 10</code> is 2, after the front servers have turned many views into one count per second.</figcaption>
</figure>

The view reaches a front server, which adds it to its counts for the current second. At the end of the second, the front server sends `(42, count)` to machine `hash(42) % 10`, which adds the count to the current minute's Space-Saving summary. At the start of each minute, every machine adds up its last 60 summaries and sends its top 10 to the merger, which writes the best 10 of the 100 to the cache.

Every decision was a choice between exact and approximate:

| Decision | Exact or approximate | What it buys | What it costs |
|---|---|---|---|
| Space-Saving, 100,000 counters | approximate | 2.4 MB per summary instead of 400 MB | counts too high by at most N / m |
| One summary per minute | approximate window | old views drop out | the window edge moves a minute at a time |
| Split by video | exact combining | local top 10s combine correctly | a viral video lands on one machine |
| Front servers count for 1 second | exact | a viral video becomes 100 pairs per second | the list is 1 second later |
| Compute once a minute, cache it | approximate freshness | one computation for every viewer | the list is up to a minute old |

The only error in the counts is Space-Saving's, and it has a hard limit: at most 3,600 views per video per hour, against a 10th place of about 1,000,000.

## What we left out

Trending lists usually weigh recent views more than old ones, so a video rising now beats one that peaked 50 minutes ago; that's a decayed count rather than a plain window. Real services also filter out fake views before counting. Lists per country or per category multiply the work, but each is the same design keyed by `(country, video)`. And keeping exact view counts for every video, for the number under each video, is a job for a storage system, not this one.

## Further reading

- [Efficient Computation of Frequent and Top-k Elements in Data Streams](https://www.cs.ucsb.edu/sites/default/files/documents/2005-23.pdf), Metwally, Agrawal and El Abbadi. The Space-Saving paper, with the stream-summary structure.
- [An Improved Data Stream Summary: The Count-Min Sketch and its Applications](https://dsf.berkeley.edu/cs286/papers/countmin-latin2004.pdf), Cormode and Muthukrishnan. The count-min sketch and its error bounds.
- [Mergeable Summaries](https://www.cs.utah.edu/~jeffp/papers/merge-summ.pdf), Agarwal et al. How summaries like Space-Saving can be combined across machines and keep their guarantees.
- [Finding Frequent Items in Data Streams](https://www.vldb.org/pvldb/vol1/1454225.pdf), Cormode and Hadjieleftheriou. A comparison of the main algorithms on real data.
- [Designing Data-Intensive Applications](https://dataintensive.net/), Kleppmann. Chapter 11 covers stream processing, windows and partitioning.
