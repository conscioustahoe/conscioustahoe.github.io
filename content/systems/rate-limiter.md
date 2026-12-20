+++
title = "Rate Limiter"
description = "A distributed rate limiter for a service handling millions of requests per second."
weight = 3

[extra]
subtitle = "A distributed rate limiter for a service handling millions of requests per second."
status = "10 stages"
+++

A service can only handle so many requests per second before its servers and its database slow down. Its clients don't coordinate. Each one sends whatever its own work needs, and as clients grow, they send more. With millions of clients the total can go past what the service can handle, and then everyone slows down, not just the clients that sent the most.

A *rate limiter* protects the service by giving each client a fixed share. Every client sends an API key with each request, so the service knows who is calling. For every request the limiter answers one question: has this client used up its share? If it has, the request is rejected straight away, before it reaches anything expensive.

Two numbers describe the load: how many clients there are, and how fast each one may send. Say 10 million clients, each allowed 6 requests per minute. That's at most 10,000,000 × 6 / 60 = 1,000,000 requests per second, and that's what we'll design for. Two more facts shape the design. The check runs on every request, so it has to be fast, well under a millisecond. And it's allowed to be slightly wrong. If a client occasionally gets one request too many, nobody is hurt. If the limiter is slow or down, everybody is.

If one server could handle every request, a count in that server's memory would be all we need. A million requests per second won't fit on one server, so a client's requests will land on many servers, and each server sees only some of them. That's the trade-off this page keeps coming back to. State kept *locally*, in a server's own memory, is fast, but it only knows what that server saw. State that's *shared*, in a store every server can reach, knows everything, but every look at it is a trip over the network. We'll start local and move to shared only when we have to.

We'll leave out monthly quotas and billing, and attacks from thousands of machines at once.

To make this concrete, we'll follow one client, Alice. She sends her requests in groups of 3, and she sends a group every 10 seconds. That's 18 requests per minute, three times her share. Times in the examples are minutes and seconds since we started watching. We'll watch from her group at 0:40 to her group at 1:50, which is 8 groups of 3, 24 requests in all.

1. [Counting requests](#stage-1-counting-requests): three ways to count Alice's requests, and what each one stores.
2. [The token bucket](#stage-2-the-token-bucket): limiting her pace and her bursts separately.
3. [A bucket for every client](#stage-3-a-bucket-for-every-client): 10 million buckets, and telling Alice when to come back.
4. [Many threads](#stage-4-many-threads): two of her requests at the same moment.
5. [Many servers](#stage-5-many-servers): one bucket for Alice, shared by every server.
6. [A million requests per second](#stage-6-a-million-requests-per-second): spreading the buckets across Redis servers.
7. [When things break](#stage-7-when-things-break): a dead server, and a flood from a leaked key.
8. [Changing limits without a deploy](#stage-8-changing-limits-without-a-deploy): Alice moves to a bigger plan.
9. [Retries with backoff](#stage-9-retries-with-backoff): what Alice's client should do when it's rejected.
10. [A circuit breaker](#stage-10-a-circuit-breaker): when her client should stop calling.

## Stage 1 · Counting requests

Let's start with the simplest thing that could work. Count Alice's requests in each minute, and reject a request once the count has reached 6. The minutes are fixed by the clock: 0:00 to 1:00 is window 0, 1:00 to 2:00 is window 1, and when a new window starts the count goes back to zero. This is called a *fixed window counter*.

For now the limiter only tracks Alice. Stage 3 gives every client their own. In the code, time is in seconds since we started watching, so 0:40 is 40 and 1:10 is 70:

```python
class FixedWindow:
    def __init__(self, limit: int, window: int):
        self.limit = limit      # 6 requests
        self.window = window    # 60 seconds
        self.current = 0        # which window we're counting: 0, 1, ...
        self.count = 0          # requests allowed in it so far

    def allow(self, now: int) -> bool:
        # now: seconds since we started watching, e.g. 70 for 1:10
        window = now // self.window    # 70 // 60 = 1
        if window != self.current:
            self.current = window
            self.count = 0
        if self.count < self.limit:
            self.count += 1
            return True
        return False
```

`now // self.window` turns a time into a window number. At 0:40 that's 40 // 60 = 0, and at 1:10 it's 70 // 60 = 1. When the number changes, a new minute has started, so we reset the count. Everything else is one comparison. We pass `now` in instead of reading a clock so that we can replay Alice's requests by hand.

So let's replay them. At 0:40 the count goes 1, 2, 3, and at 0:50 it goes 4, 5, 6. All six are allowed. At 1:00 the window number becomes 1, the count resets to 0, and all three requests get in. So do the three at 1:10, which bring the count back to 6. From 1:20 on, every request is rejected until the next window starts at 2:00:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 188" role="img" aria-label="Fixed window counter. Window 0 allows Alice's calls at 0:40 and 0:50, window 1 allows those at 1:00 and 1:10, and everything from 1:20 to 1:50 is rejected. Twelve calls get through between 0:40 and 1:10. Alice's state at 1:10 is current window 1 and count 6.">
<rect x="60" y="24" width="270" height="72" class="node" style="fill:none"/>
<rect x="330" y="24" width="270" height="72" class="node" style="fill:none"/>
<text x="70" y="40" class="nline">window 0 · count 6</text>
<text x="430" y="40" class="nline">window 1 · count 6</text>
<rect x="234" y="80" width="12" height="12" rx="1" class="bar ours"/>
<rect x="234" y="66" width="12" height="12" rx="1" class="bar ours"/>
<rect x="234" y="52" width="12" height="12" rx="1" class="bar ours"/>
<rect x="279" y="80" width="12" height="12" rx="1" class="bar ours"/>
<rect x="279" y="66" width="12" height="12" rx="1" class="bar ours"/>
<rect x="279" y="52" width="12" height="12" rx="1" class="bar ours"/>
<rect x="324" y="80" width="12" height="12" rx="1" class="bar ours"/>
<rect x="324" y="66" width="12" height="12" rx="1" class="bar ours"/>
<rect x="324" y="52" width="12" height="12" rx="1" class="bar ours"/>
<rect x="369" y="80" width="12" height="12" rx="1" class="bar ours"/>
<rect x="369" y="66" width="12" height="12" rx="1" class="bar ours"/>
<rect x="369" y="52" width="12" height="12" rx="1" class="bar ours"/>
<rect x="414" y="80" width="12" height="12" rx="1" class="shape"/>
<rect x="414" y="66" width="12" height="12" rx="1" class="shape"/>
<rect x="414" y="52" width="12" height="12" rx="1" class="shape"/>
<rect x="459" y="80" width="12" height="12" rx="1" class="shape"/>
<rect x="459" y="66" width="12" height="12" rx="1" class="shape"/>
<rect x="459" y="52" width="12" height="12" rx="1" class="shape"/>
<rect x="504" y="80" width="12" height="12" rx="1" class="shape"/>
<rect x="504" y="66" width="12" height="12" rx="1" class="shape"/>
<rect x="504" y="52" width="12" height="12" rx="1" class="shape"/>
<rect x="549" y="80" width="12" height="12" rx="1" class="shape"/>
<rect x="549" y="66" width="12" height="12" rx="1" class="shape"/>
<rect x="549" y="52" width="12" height="12" rx="1" class="shape"/>
<line x1="234" y1="19" x2="381" y2="19" class="dedge"/><line x1="234" y1="16" x2="234" y2="22" class="dedge"/><line x1="381" y1="16" x2="381" y2="22" class="dedge"/>
<text x="307" y="12" class="elab" text-anchor="middle">12 allowed between 0:40 and 1:10</text>
<line x1="60" y1="96" x2="600" y2="96" class="grid"/>
<line x1="60" y1="96" x2="60" y2="100" class="grid"/>
<text x="60" y="112" class="tick" text-anchor="middle">0:00</text>
<line x1="240" y1="96" x2="240" y2="100" class="grid"/>
<text x="240" y="112" class="tick" text-anchor="middle">0:40</text>
<line x1="285" y1="96" x2="285" y2="100" class="grid"/>
<text x="285" y="112" class="tick" text-anchor="middle">0:50</text>
<line x1="330" y1="96" x2="330" y2="100" class="grid"/>
<text x="330" y="112" class="tick" text-anchor="middle">1:00</text>
<line x1="375" y1="96" x2="375" y2="100" class="grid"/>
<text x="375" y="112" class="tick" text-anchor="middle">1:10</text>
<line x1="420" y1="96" x2="420" y2="100" class="grid"/>
<text x="420" y="112" class="tick" text-anchor="middle">1:20</text>
<line x1="465" y1="96" x2="465" y2="100" class="grid"/>
<text x="465" y="112" class="tick" text-anchor="middle">1:30</text>
<line x1="510" y1="96" x2="510" y2="100" class="grid"/>
<text x="510" y="112" class="tick" text-anchor="middle">1:40</text>
<line x1="555" y1="96" x2="555" y2="100" class="grid"/>
<text x="555" y="112" class="tick" text-anchor="middle">1:50</text>
<line x1="600" y1="96" x2="600" y2="100" class="grid"/>
<text x="600" y="112" class="tick" text-anchor="middle">2:00</text>
<rect x="60" y="128" width="540" height="28" class="node store"/>
<text x="72" y="146" class="dmono" style="white-space:pre">stored for alice at 1:10:   current = 1   count = 6     16 bytes</text>
<rect x="60" y="170" width="11" height="11" rx="1" class="bar ours"/><text x="77" y="180" class="tick">allowed</text><rect x="146" y="170" width="11" height="11" rx="1" class="shape"/><text x="163" y="180" class="tick">rejected</text>
</svg>
<figcaption>A fixed window counter with a limit of 6 per minute. The count resets at 1:00, so Alice gets six calls on each side of it.</figcaption>
</figure>

That's 12 requests allowed between 0:40 and 1:10, twice Alice's share in 30 seconds. The limiter did exactly what we told it to, since neither window holds more than 6. The trouble is what we told it. The count went back to zero at 1:00 because the clock said so, not because Alice had slowed down. Any client that sends just before and just after a boundary gets double.

The state is tiny, though. For Alice we store two numbers, the window number and the count. As 8-byte integers that's 16 bytes, whatever the limit is.

What we meant was "never more than 6 in any 60 seconds", not "in each minute on the clock". To check that, we need to know when each request happened. A *sliding log* keeps the time of every allowed request in a list, oldest first. When a request arrives, we drop the entries that are 60 or more seconds old, count what's left, and allow the request if there are fewer than 6:

```python
from collections import deque

class SlidingLog:
    def __init__(self, limit: int, window: int):
        self.limit = limit      # 6
        self.window = window    # 60
        # times of allowed requests, oldest first,
        # e.g. deque([40, 40, 40, 50, 50, 50])
        self.log = deque()

    def allow(self, now: int) -> bool:
        # forget requests that are 60 or more seconds old
        while self.log and self.log[0] <= now - self.window:
            self.log.popleft()
        if len(self.log) < self.limit:
            self.log.append(now)
            return True
        return False
```

A `deque` is a list that's cheap to remove from at the front, which is where the oldest entries are. The `while` loop compares the oldest entry with `now - self.window`. At 1:40 that's 100 − 60 = 40, so the entries at 40 are exactly 60 seconds old and get dropped.

A few questions come up straight away. Do we store something for every request? Only for allowed ones. Rejected requests don't go in the log, so they don't count against Alice. If they did, her 18 requests a minute would keep the log full forever, and she'd never get through until she slowed down. What about a second when no request arrives? Nothing is stored for it. The log isn't a slot per second. It only grows when a request is allowed. And what if two requests arrive at the same moment? Each gets its own entry, with the same time. Alice's three requests at 0:40 become three entries of 40, and they age out together at 1:40.

Let's replay. After 0:40 and 0:50 the log holds `[40, 40, 40, 50, 50, 50]`, six entries, so it's full. At 1:00 the cutoff is 60 − 60 = 0, nothing is that old, and all three requests are rejected. The same happens at 1:10, 1:20 and 1:30. At 1:40 the cutoff is 40, so the three 40s drop out, three entries are left, and all three requests get in. At 1:50 the cutoff is 50, the 50s drop out, and three more get in:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 232" role="img" aria-label="Sliding log. Alice's calls at 0:40 and 0:50 are allowed and fill the log with six times. Calls from 1:00 to 1:30 are rejected. At 1:40 the three 0:40 entries are 60 seconds old and drop out, so the three calls at 1:40 are allowed, and the same happens at 1:50.">
<rect x="195" y="24" width="270" height="72" class="hl" style="fill-opacity:.12;stroke-opacity:.5"/>
<text x="203" y="40" class="nline">the last 60 seconds at 1:30</text>
<rect x="234" y="80" width="12" height="12" rx="1" class="bar ours"/>
<rect x="234" y="66" width="12" height="12" rx="1" class="bar ours"/>
<rect x="234" y="52" width="12" height="12" rx="1" class="bar ours"/>
<rect x="279" y="80" width="12" height="12" rx="1" class="bar ours"/>
<rect x="279" y="66" width="12" height="12" rx="1" class="bar ours"/>
<rect x="279" y="52" width="12" height="12" rx="1" class="bar ours"/>
<rect x="324" y="80" width="12" height="12" rx="1" class="shape"/>
<rect x="324" y="66" width="12" height="12" rx="1" class="shape"/>
<rect x="324" y="52" width="12" height="12" rx="1" class="shape"/>
<rect x="369" y="80" width="12" height="12" rx="1" class="shape"/>
<rect x="369" y="66" width="12" height="12" rx="1" class="shape"/>
<rect x="369" y="52" width="12" height="12" rx="1" class="shape"/>
<rect x="414" y="80" width="12" height="12" rx="1" class="shape"/>
<rect x="414" y="66" width="12" height="12" rx="1" class="shape"/>
<rect x="414" y="52" width="12" height="12" rx="1" class="shape"/>
<rect x="459" y="80" width="12" height="12" rx="1" class="shape"/>
<rect x="459" y="66" width="12" height="12" rx="1" class="shape"/>
<rect x="459" y="52" width="12" height="12" rx="1" class="shape"/>
<rect x="504" y="80" width="12" height="12" rx="1" class="bar ours"/>
<rect x="504" y="66" width="12" height="12" rx="1" class="bar ours"/>
<rect x="504" y="52" width="12" height="12" rx="1" class="bar ours"/>
<rect x="549" y="80" width="12" height="12" rx="1" class="bar ours"/>
<rect x="549" y="66" width="12" height="12" rx="1" class="bar ours"/>
<rect x="549" y="52" width="12" height="12" rx="1" class="bar ours"/>
<line x1="60" y1="96" x2="600" y2="96" class="grid"/>
<line x1="60" y1="96" x2="60" y2="100" class="grid"/>
<text x="60" y="112" class="tick" text-anchor="middle">0:00</text>
<line x1="240" y1="96" x2="240" y2="100" class="grid"/>
<text x="240" y="112" class="tick" text-anchor="middle">0:40</text>
<line x1="285" y1="96" x2="285" y2="100" class="grid"/>
<text x="285" y="112" class="tick" text-anchor="middle">0:50</text>
<line x1="330" y1="96" x2="330" y2="100" class="grid"/>
<text x="330" y="112" class="tick" text-anchor="middle">1:00</text>
<line x1="375" y1="96" x2="375" y2="100" class="grid"/>
<text x="375" y="112" class="tick" text-anchor="middle">1:10</text>
<line x1="420" y1="96" x2="420" y2="100" class="grid"/>
<text x="420" y="112" class="tick" text-anchor="middle">1:20</text>
<line x1="465" y1="96" x2="465" y2="100" class="grid"/>
<text x="465" y="112" class="tick" text-anchor="middle">1:30</text>
<line x1="510" y1="96" x2="510" y2="100" class="grid"/>
<text x="510" y="112" class="tick" text-anchor="middle">1:40</text>
<line x1="555" y1="96" x2="555" y2="100" class="grid"/>
<text x="555" y="112" class="tick" text-anchor="middle">1:50</text>
<line x1="600" y1="96" x2="600" y2="100" class="grid"/>
<text x="600" y="112" class="tick" text-anchor="middle">2:00</text>
<text x="60" y="145" class="dmono">log at 1:30</text>
<rect x="160" y="130" width="46" height="22" class="node store"/><text x="183" y="145" class="dmono" text-anchor="middle">0:40</text>
<rect x="206" y="130" width="46" height="22" class="node store"/><text x="229" y="145" class="dmono" text-anchor="middle">0:40</text>
<rect x="252" y="130" width="46" height="22" class="node store"/><text x="275" y="145" class="dmono" text-anchor="middle">0:40</text>
<rect x="298" y="130" width="46" height="22" class="node store"/><text x="321" y="145" class="dmono" text-anchor="middle">0:50</text>
<rect x="344" y="130" width="46" height="22" class="node store"/><text x="367" y="145" class="dmono" text-anchor="middle">0:50</text>
<rect x="390" y="130" width="46" height="22" class="node store"/><text x="413" y="145" class="dmono" text-anchor="middle">0:50</text>
<text x="448" y="145" class="elab">full: reject</text>
<text x="60" y="177" class="dmono">log at 1:40</text>
<rect x="160" y="162" width="46" height="22" class="node store"/><text x="183" y="177" class="dmono" text-anchor="middle">0:50</text>
<rect x="206" y="162" width="46" height="22" class="node store"/><text x="229" y="177" class="dmono" text-anchor="middle">0:50</text>
<rect x="252" y="162" width="46" height="22" class="node store"/><text x="275" y="177" class="dmono" text-anchor="middle">0:50</text>
<rect x="298" y="162" width="46" height="22" class="node store"/><text x="321" y="177" class="dmono" text-anchor="middle">1:40</text>
<rect x="344" y="162" width="46" height="22" class="node store"/><text x="367" y="177" class="dmono" text-anchor="middle">1:40</text>
<rect x="390" y="162" width="46" height="22" class="node store"/><text x="413" y="177" class="dmono" text-anchor="middle">1:40</text>
<text x="448" y="177" class="elab">0:40s dropped, 3 allowed</text>
<text x="160" y="202" class="tick">one 8-byte time per allowed request: 6 × 8 = 48 bytes</text>
<rect x="60" y="214" width="11" height="11" rx="1" class="bar ours"/><text x="77" y="224" class="tick">allowed</text><rect x="146" y="214" width="11" height="11" rx="1" class="shape"/><text x="163" y="224" class="tick">rejected</text>
</svg>
<figcaption>A sliding log. At 1:30 every entry is less than 60 seconds old, so the log is full. At 1:40 the three entries from 0:40 age out together, making room for three new ones.</figcaption>
</figure>

Now there are never more than 6 allowed requests in any 60 seconds. That's exactly the rule. The cost is memory, because we store one number for every allowed request. Alice's log never holds more than 6 timestamps, and at 8 bytes each that's 48 bytes. For 10 million clients that's 48 × 10,000,000 = 480,000,000 bytes, 480 MB. And unlike the fixed window, the log grows with the limit. If we raised the limit 100 times, to 600 per minute, each log could hold 600 timestamps, and the logs would take 100 times as much, 48 GB. The fixed window stores 16 bytes per client for any limit.

Can we get close to the log's answer with just a few numbers? A *sliding window counter* keeps the fixed window's count for the current minute, and also the count for the minute before it. To estimate how many requests fall in the last 60 seconds, it assumes the previous minute's requests were spread evenly across that minute.

Take 1:10. We're 10 seconds into window 1, so the last 60 seconds run from 0:10 to 1:10. That's the last 50 seconds of window 0 plus the first 10 seconds of window 1. Window 0 allowed 6 requests. If they were spread evenly, then 50 of its 60 seconds means 6 × 50 / 60 = 5 of them fall in our 60 seconds. Window 1 has allowed 0 so far, so the estimate is 5 + 0 = 5. That's under 6, so the request is allowed. Here it is in code:

```python
class SlidingWindowCounter:
    def __init__(self, limit: int, window: int):
        self.limit = limit      # 6
        self.window = window    # 60
        self.current = 0        # which window we're in
        self.count = 0          # allowed in the current window
        self.previous = 0       # allowed in the window before it

    def allow(self, now: int) -> bool:
        window = now // self.window
        if window != self.current:
            # the old count becomes the previous one, unless a
            # whole window went by with no requests at all
            if window == self.current + 1:
                self.previous = self.count
            else:
                self.previous = 0
            self.current = window
            self.count = 0
        # at 1:10 (now = 70): 10 seconds into window 1, so the
        # last 60 seconds still hold 50 seconds of window 0
        into = now - window * self.window            # 10
        left = self.window - into                    # 50
        estimate = self.previous * left / self.window + self.count
        # 6 * 50 / 60 + 0 = 5.0
        if estimate < self.limit:
            self.count += 1
            return True
        return False
```

The first half is the fixed window again, with one addition. When a new window starts, the count we were keeping becomes `previous`. If Alice sent nothing for a whole window, say nothing between 1:00 and 2:00 and then a request at 2:30, then the window before 2:30's window had no requests, so `previous` is 0, not the count from window 0. The second half is the estimate. `into` is how far we are into the current window, and `left` is how much of the previous window is still inside the last 60 seconds. We multiply before dividing so that 6 × 50 / 60 comes out as exactly 5.

Let's replay. At 0:40 and 0:50 we're in window 0, and the window before it had no requests, so the estimate is just the count: all six requests are allowed. From 1:00 on we're in window 1, where `previous` is 6. Here's the first request of each group. Each group's other two requests are rejected, because the first one raises the count by 1 and the estimate becomes 6:

| Time | Into window 1 | Seconds of window 0 still counted | 6 × that / 60 | Count so far | Estimate | First request |
|---|---|---|---|---|---|---|
| 1:00 | 0 | 60 | 6 | 0 | 6 | rejected |
| 1:10 | 10 | 50 | 5 | 0 | 5 | allowed |
| 1:20 | 20 | 40 | 4 | 1 | 5 | allowed |
| 1:30 | 30 | 30 | 3 | 2 | 5 | allowed |
| 1:40 | 40 | 20 | 2 | 3 | 5 | allowed |
| 1:50 | 50 | 10 | 1 | 4 | 5 | allowed |

The count goes up by one each group because one request got in the group before. And each group, the share of window 0 that still counts goes down by one request, so the estimate stays at 5 and one request gets in every 10 seconds.

<figure class="wide">
<svg class="fig" viewBox="0 0 640 232" role="img" aria-label="Sliding window counter. The shaded last 60 seconds at 1:10 cover 50 seconds of window 0 and 10 seconds of window 1. The estimate is 6 times 50 over 60 plus 0, which is 5, so the first call at 1:10 is allowed. From 1:10 to 1:50 one call in each round gets in.">
<rect x="105" y="24" width="270" height="72" class="hl" style="fill-opacity:.12;stroke-opacity:.5"/>
<rect x="60" y="24" width="270" height="72" class="node" style="fill:none"/>
<rect x="330" y="24" width="270" height="72" class="node" style="fill:none"/>
<text x="120" y="40" class="nline">window 0 · previous = 6</text>
<text x="430" y="40" class="nline">window 1 · count</text>
<rect x="234" y="80" width="12" height="12" rx="1" class="bar ours"/>
<rect x="234" y="66" width="12" height="12" rx="1" class="bar ours"/>
<rect x="234" y="52" width="12" height="12" rx="1" class="bar ours"/>
<rect x="279" y="80" width="12" height="12" rx="1" class="bar ours"/>
<rect x="279" y="66" width="12" height="12" rx="1" class="bar ours"/>
<rect x="279" y="52" width="12" height="12" rx="1" class="bar ours"/>
<rect x="324" y="80" width="12" height="12" rx="1" class="shape"/>
<rect x="324" y="66" width="12" height="12" rx="1" class="shape"/>
<rect x="324" y="52" width="12" height="12" rx="1" class="shape"/>
<rect x="369" y="80" width="12" height="12" rx="1" class="bar ours"/>
<rect x="369" y="66" width="12" height="12" rx="1" class="shape"/>
<rect x="369" y="52" width="12" height="12" rx="1" class="shape"/>
<rect x="414" y="80" width="12" height="12" rx="1" class="bar ours"/>
<rect x="414" y="66" width="12" height="12" rx="1" class="shape"/>
<rect x="414" y="52" width="12" height="12" rx="1" class="shape"/>
<rect x="459" y="80" width="12" height="12" rx="1" class="bar ours"/>
<rect x="459" y="66" width="12" height="12" rx="1" class="shape"/>
<rect x="459" y="52" width="12" height="12" rx="1" class="shape"/>
<rect x="504" y="80" width="12" height="12" rx="1" class="bar ours"/>
<rect x="504" y="66" width="12" height="12" rx="1" class="shape"/>
<rect x="504" y="52" width="12" height="12" rx="1" class="shape"/>
<rect x="549" y="80" width="12" height="12" rx="1" class="bar ours"/>
<rect x="549" y="66" width="12" height="12" rx="1" class="shape"/>
<rect x="549" y="52" width="12" height="12" rx="1" class="shape"/>
<line x1="60" y1="96" x2="600" y2="96" class="grid"/>
<line x1="60" y1="96" x2="60" y2="100" class="grid"/>
<text x="60" y="112" class="tick" text-anchor="middle">0:00</text>
<line x1="240" y1="96" x2="240" y2="100" class="grid"/>
<text x="240" y="112" class="tick" text-anchor="middle">0:40</text>
<line x1="285" y1="96" x2="285" y2="100" class="grid"/>
<text x="285" y="112" class="tick" text-anchor="middle">0:50</text>
<line x1="330" y1="96" x2="330" y2="100" class="grid"/>
<text x="330" y="112" class="tick" text-anchor="middle">1:00</text>
<line x1="375" y1="96" x2="375" y2="100" class="grid"/>
<text x="375" y="112" class="tick" text-anchor="middle">1:10</text>
<line x1="420" y1="96" x2="420" y2="100" class="grid"/>
<text x="420" y="112" class="tick" text-anchor="middle">1:20</text>
<line x1="465" y1="96" x2="465" y2="100" class="grid"/>
<text x="465" y="112" class="tick" text-anchor="middle">1:30</text>
<line x1="510" y1="96" x2="510" y2="100" class="grid"/>
<text x="510" y="112" class="tick" text-anchor="middle">1:40</text>
<line x1="555" y1="96" x2="555" y2="100" class="grid"/>
<text x="555" y="112" class="tick" text-anchor="middle">1:50</text>
<line x1="600" y1="96" x2="600" y2="100" class="grid"/>
<text x="600" y="112" class="tick" text-anchor="middle">2:00</text>
<line x1="107" y1="128" x2="328" y2="128" class="dedge"/><line x1="107" y1="124" x2="107" y2="132" class="dedge"/><line x1="328" y1="124" x2="328" y2="132" class="dedge"/>
<text x="218" y="144" class="elab" text-anchor="middle">50 s of window 0</text>
<line x1="332" y1="128" x2="373" y2="128" class="dedge"/><line x1="332" y1="124" x2="332" y2="132" class="dedge"/><line x1="373" y1="124" x2="373" y2="132" class="dedge"/>
<text x="352" y="144" class="elab" text-anchor="middle">10 s</text>
<rect x="60" y="156" width="540" height="28" class="node store"/>
<text x="72" y="174" class="dmono" style="white-space:pre">alice at 1:10:  current = 1  previous = 6  count = 0     24 bytes</text>
<text x="72" y="200" class="dmono" style="white-space:pre">estimate = 6 × 50 / 60 + 0 = 5, under 6, so allowed</text>
<rect x="60" y="214" width="11" height="11" rx="1" class="bar ours"/><text x="77" y="224" class="tick">allowed</text><rect x="146" y="214" width="11" height="11" rx="1" class="shape"/><text x="163" y="224" class="tick">rejected</text>
</svg>
<figcaption>A sliding window counter at 1:10. It keeps three numbers and assumes window 0&#39;s six requests were spread evenly, so it counts 5 of them in the shaded part. In fact all six are there.</figcaption>
</figure>

The counter stores three numbers for Alice, 24 bytes, whatever the limit. For 10 million clients that's 240 MB, at any limit.

But the estimate is a guess, and here it guesses wrong. At 1:10 it assumed window 0's six requests were spread across the minute, so only 5 were in the last 60 seconds. In fact all six came in the last 20 seconds of window 0, at 0:40 and 0:50, so all six were in the last 60 seconds and the log rejected the request at 1:10. By 1:30 the counter had let 9 requests through in the last 60 seconds: the six from 0:40 and 0:50, plus 1:10, 1:20 and 1:30. When requests are spread out more than Alice's, the guess is usually close, and Cloudflare runs this counter at a very large scale (see further reading).

So the log is exact but grows with the limit, and the counter is small but guesses. Are we done? Not quite. Look at what all three did at 0:40 and 0:50. They let Alice send six requests in 10 seconds. "6 per minute" says nothing about how the six are spaced, so Alice can spend her whole minute at once. The log's answers come in clumps: six in 10 seconds, then nothing for 50 seconds, then six again. The service feels those clumps.

## Stage 2 · The token bucket

Let's go back to what the limit is for. Over a long time, we care about Alice's pace. 6 requests per minute is one every 10 seconds on average, and that decides how much work she costs the service. At any single moment, we care how many requests she can send at once, because that decides the size of the spike she can cause. She sends in groups of 3, so we'll allow bursts of 3, but no more. "6 per minute" tries to say both of these with one number.

A *token bucket* says them with two. Alice gets a bucket that holds at most 3 tokens. Every request takes one token out, and a request that finds less than one whole token is rejected. A new token goes in every 10 seconds, but once the bucket holds 3, new tokens are thrown away. The 10 seconds sets her pace, since 60 seconds / 6 requests = 10 seconds per request. The 3 is the most she can send at once, and it's called the bucket's *capacity*.

How do we add a token every 10 seconds? A timer for every client would mean 10 million timers. We don't need any, because the bucket only has to be right when a request looks at it. So the bucket stores two numbers: `tokens`, and `last`, the time `tokens` was last updated. When a request arrives at time `now`, Alice has earned (now − last) / 10 tokens since then. The bucket then holds its old tokens plus what she earned, or 3, whichever is smaller:

```python
class TokenBucket:
    def __init__(self, capacity: int, refill_every: float, now: float):
        self.capacity = capacity          # 3 tokens at most
        self.refill_every = refill_every  # a new token every 10 seconds
        self.tokens = capacity            # starts full: 3
        self.last = now                   # when tokens was last updated

    def allow(self, now: float) -> bool:
        # tokens earned since last time, but never more than capacity
        earned = (now - self.last) / self.refill_every   # 10 / 10 = 1
        self.tokens = min(self.capacity, self.tokens + earned)
        self.last = now
        if self.tokens >= 1:
            self.tokens -= 1
            return True
        return False

    def wait(self) -> float:
        # seconds until the next whole token: 0 tokens -> 10 seconds
        return (1 - self.tokens) * self.refill_every
```

`earned` can be a fraction. 5 seconds after `last`, Alice has earned half a token, and half a token isn't enough for a request. `min` is the cap. After an hour of silence, Alice's bucket holds 3 tokens, not 363. `wait` is for rejected requests. It says how long until the bucket holds a whole token again, and stage 3 sends that number back to Alice. Doing the work only when a request looks is the same trick the [KV store](@/systems/kv-store.md#stage-2-keys-that-expire) used to expire keys.

Let's replay. Alice's bucket is created full when her first request arrives at 0:40. Her three requests take all 3 tokens, leaving 0. At 0:50, 10 seconds have passed, so she has earned 10 / 10 = 1 token. The bucket holds min(3, 0 + 1) = 1. The first request takes it, and the other two find 0 tokens and are rejected. Every group after that is the same: 1 token earned, one request allowed, two rejected.

<figure class="wide">
<svg class="fig" viewBox="0 0 640 238" role="img" aria-label="Tokens in Alice's bucket. It starts full with 3 at 0:40 and her three calls empty it. Every 10 seconds after that it earns one token, which the first call of the round takes, and the other two calls are rejected.">
<line x1="60" y1="90" x2="600" y2="90" class="grid"/>
<text x="52" y="94" class="tick" text-anchor="end">0</text>
<line x1="60" y1="70" x2="600" y2="70" class="dthin"/>
<text x="52" y="74" class="tick" text-anchor="end">1</text>
<line x1="60" y1="30" x2="600" y2="30" class="dthin"/>
<text x="52" y="34" class="tick" text-anchor="end">3</text>
<text x="4" y="14" class="tick">tokens</text>
<polyline points="240,30 240,90 285,70 285,90 330,70 330,90 375,70 375,90 420,70 420,90 465,70 465,90 510,70 510,90 555,70 555,90 600,70" fill="none" style="stroke:var(--accent);stroke-width:2"/>
<text x="248" y="24" class="elab">full at 0:40, three calls empty it</text>
<text x="442" y="62" class="elab" text-anchor="middle">one token every 10 seconds, one call allowed</text>
<rect x="234" y="130" width="12" height="12" rx="1" class="bar ours"/>
<rect x="234" y="116" width="12" height="12" rx="1" class="bar ours"/>
<rect x="234" y="102" width="12" height="12" rx="1" class="bar ours"/>
<rect x="279" y="130" width="12" height="12" rx="1" class="bar ours"/>
<rect x="279" y="116" width="12" height="12" rx="1" class="shape"/>
<rect x="279" y="102" width="12" height="12" rx="1" class="shape"/>
<rect x="324" y="130" width="12" height="12" rx="1" class="bar ours"/>
<rect x="324" y="116" width="12" height="12" rx="1" class="shape"/>
<rect x="324" y="102" width="12" height="12" rx="1" class="shape"/>
<rect x="369" y="130" width="12" height="12" rx="1" class="bar ours"/>
<rect x="369" y="116" width="12" height="12" rx="1" class="shape"/>
<rect x="369" y="102" width="12" height="12" rx="1" class="shape"/>
<rect x="414" y="130" width="12" height="12" rx="1" class="bar ours"/>
<rect x="414" y="116" width="12" height="12" rx="1" class="shape"/>
<rect x="414" y="102" width="12" height="12" rx="1" class="shape"/>
<rect x="459" y="130" width="12" height="12" rx="1" class="bar ours"/>
<rect x="459" y="116" width="12" height="12" rx="1" class="shape"/>
<rect x="459" y="102" width="12" height="12" rx="1" class="shape"/>
<rect x="504" y="130" width="12" height="12" rx="1" class="bar ours"/>
<rect x="504" y="116" width="12" height="12" rx="1" class="shape"/>
<rect x="504" y="102" width="12" height="12" rx="1" class="shape"/>
<rect x="549" y="130" width="12" height="12" rx="1" class="bar ours"/>
<rect x="549" y="116" width="12" height="12" rx="1" class="shape"/>
<rect x="549" y="102" width="12" height="12" rx="1" class="shape"/>
<line x1="60" y1="146" x2="600" y2="146" class="grid"/>
<line x1="60" y1="146" x2="60" y2="150" class="grid"/>
<text x="60" y="162" class="tick" text-anchor="middle">0:00</text>
<line x1="240" y1="146" x2="240" y2="150" class="grid"/>
<text x="240" y="162" class="tick" text-anchor="middle">0:40</text>
<line x1="285" y1="146" x2="285" y2="150" class="grid"/>
<text x="285" y="162" class="tick" text-anchor="middle">0:50</text>
<line x1="330" y1="146" x2="330" y2="150" class="grid"/>
<text x="330" y="162" class="tick" text-anchor="middle">1:00</text>
<line x1="375" y1="146" x2="375" y2="150" class="grid"/>
<text x="375" y="162" class="tick" text-anchor="middle">1:10</text>
<line x1="420" y1="146" x2="420" y2="150" class="grid"/>
<text x="420" y="162" class="tick" text-anchor="middle">1:20</text>
<line x1="465" y1="146" x2="465" y2="150" class="grid"/>
<text x="465" y="162" class="tick" text-anchor="middle">1:30</text>
<line x1="510" y1="146" x2="510" y2="150" class="grid"/>
<text x="510" y="162" class="tick" text-anchor="middle">1:40</text>
<line x1="555" y1="146" x2="555" y2="150" class="grid"/>
<text x="555" y="162" class="tick" text-anchor="middle">1:50</text>
<line x1="600" y1="146" x2="600" y2="150" class="grid"/>
<text x="600" y="162" class="tick" text-anchor="middle">2:00</text>
<rect x="60" y="178" width="540" height="28" class="node store"/>
<text x="72" y="196" class="dmono" style="white-space:pre">alice at 1:10:   tokens = 1, then 0   last = 1:10     16 bytes</text>
<rect x="60" y="220" width="11" height="11" rx="1" class="bar ours"/><text x="77" y="230" class="tick">allowed</text><rect x="146" y="220" width="11" height="11" rx="1" class="shape"/><text x="163" y="230" class="tick">rejected</text>
</svg>
<figcaption>Alice&#39;s token bucket. After the first burst the line never gets above one token, so exactly one call gets through every 10 seconds.</figcaption>
</figure>

Compare this with the log's clumps. After the first burst of 3, Alice is held to one request every 10 seconds, steadily, and she can never send more than 3 at the same moment. Her state is two numbers, 16 bytes, and nothing is guessed.

The price is that the bucket doesn't enforce "6 in any 60 seconds". It enforces its own rule, a pace plus a burst. In the 60 seconds up to 1:30 it allowed 8 requests: the 3 at 0:40, and then one each at 0:50, 1:00, 1:10, 1:20 and 1:30. The most it can ever allow in one minute is 3 + 6 = 9: a full bucket, plus the 6 tokens a minute earns. But the burst can only be spent once. Over an hour of sending as fast as she likes, Alice gets at most 3 + 3,600 / 10 = 363 requests: the 3 she started with, plus one for every 10 seconds in an hour. The window rule allows 6 × 60 = 360 an hour, so it's the same pace.

A close relative, the *leaky bucket*, solves a different problem. Instead of rejecting requests, it puts them in a queue and lets them out at a fixed pace. That's what we want when we are the client of someone else's limit. Say our service calls another service, B, and B accepts at most 5 requests per second from us. If 12 of our requests need B at the same moment, rejecting 7 of them would be wrong, because they're our own clients' requests. So we queue them and send one every 1,000 / 5 = 200 milliseconds:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 142" role="img" aria-label="A leaky bucket. Twelve calls wait in a queue and leave one every 200 milliseconds for service B, which accepts at most 5 per second. The first leaves at 0 ms and the twelfth at 2,200 ms.">
<defs><marker id="rk" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="40" y="26" class="dlabel strong">queue: 12 calls that arrived together</text>
<rect x="40" y="38" width="24" height="30" class="node store"/><text x="52" y="58" class="dmono" text-anchor="middle">12</text>
<rect x="66" y="38" width="24" height="30" class="node store"/><text x="78" y="58" class="dmono" text-anchor="middle">11</text>
<rect x="92" y="38" width="24" height="30" class="node store"/><text x="104" y="58" class="dmono" text-anchor="middle">10</text>
<rect x="118" y="38" width="24" height="30" class="node store"/><text x="130" y="58" class="dmono" text-anchor="middle">9</text>
<rect x="144" y="38" width="24" height="30" class="node store"/><text x="156" y="58" class="dmono" text-anchor="middle">8</text>
<rect x="170" y="38" width="24" height="30" class="node store"/><text x="182" y="58" class="dmono" text-anchor="middle">7</text>
<rect x="196" y="38" width="24" height="30" class="node store"/><text x="208" y="58" class="dmono" text-anchor="middle">6</text>
<rect x="222" y="38" width="24" height="30" class="node store"/><text x="234" y="58" class="dmono" text-anchor="middle">5</text>
<rect x="248" y="38" width="24" height="30" class="node store"/><text x="260" y="58" class="dmono" text-anchor="middle">4</text>
<rect x="274" y="38" width="24" height="30" class="node store"/><text x="286" y="58" class="dmono" text-anchor="middle">3</text>
<rect x="300" y="38" width="24" height="30" class="node store"/><text x="312" y="58" class="dmono" text-anchor="middle">2</text>
<rect x="326" y="38" width="24" height="30" class="node store"/><text x="338" y="58" class="dmono" text-anchor="middle">1</text>
<line x1="358" y1="53" x2="468" y2="53" class="dedge" marker-end="url(#rk)"/>
<text x="413" y="44" class="elab" text-anchor="middle">one every 200 ms</text>
<rect x="472" y="30" width="160" height="46" class="node"/><text x="552" y="50" class="ntitle sm" text-anchor="middle">service B</text><text x="552" y="67" class="nline sm" text-anchor="middle">at most 5 per second</text>
<line x1="60" y1="110" x2="500" y2="110" class="grid"/>
<line x1="60" y1="104" x2="60" y2="116" class="dedge"/>
<line x1="100" y1="104" x2="100" y2="116" class="dedge"/>
<line x1="140" y1="104" x2="140" y2="116" class="dedge"/>
<line x1="180" y1="104" x2="180" y2="116" class="dedge"/>
<line x1="220" y1="104" x2="220" y2="116" class="dedge"/>
<line x1="260" y1="104" x2="260" y2="116" class="dedge"/>
<line x1="300" y1="104" x2="300" y2="116" class="dedge"/>
<line x1="340" y1="104" x2="340" y2="116" class="dedge"/>
<line x1="380" y1="104" x2="380" y2="116" class="dedge"/>
<line x1="420" y1="104" x2="420" y2="116" class="dedge"/>
<line x1="460" y1="104" x2="460" y2="116" class="dedge"/>
<line x1="500" y1="104" x2="500" y2="116" class="dedge"/>
<text x="60" y="132" class="tick" text-anchor="middle">0 ms</text>
<text x="260" y="132" class="tick" text-anchor="middle">1,000 ms</text>
<text x="500" y="132" class="tick" text-anchor="middle">2,200 ms</text>
<text x="60" y="96" class="tick">when each request leaves</text>
</svg>
<figcaption>A leaky bucket in front of service B. Nothing is rejected while the queue has room. Calls wait instead, and leave at service B&#39;s pace.</figcaption>
</figure>

The first call leaves at once, and the twelfth leaves 11 × 200 = 2,200 milliseconds later. The queue has a maximum length, and when it's full, new calls are rejected. In front of our own service this is the wrong tool. Alice's extra requests would sit in the queue holding connections open, and her client would time out waiting for them. It's better to say no straight away and tell her when to come back.

Here are the five side by side:

| Method | Keeps for each client | Size for Alice | Rule it enforces | Most at one moment |
|---|---|---|---|---|
| Fixed window | window number, count | 16 bytes | 6 per clock minute; up to 12 across a boundary | 6 |
| Sliding log | time of each allowed request | up to 48 bytes, grows with the limit | 6 in any 60 seconds, exactly | 6 |
| Sliding window counter | window number, two counts | 24 bytes | about 6 in any 60 seconds | 6 |
| Token bucket | tokens, time of last update | 16 bytes | one per 10 seconds, bursts of 3 | 3 |
| Leaky bucket | a queue of waiting requests | grows with the queue | sends at a fixed pace | 1, the rest wait |

From here on, every limit is a token bucket. Alice's holds 3 tokens and gains one every 10 seconds.

## Stage 3 · A bucket for every client

So far there's one bucket, Alice's. We have 10 million clients, and each one needs a bucket of their own.

The limiter knows a request is Alice's from her API key. The service already looks the key up to check that it's valid, and the lookup gives us her client id, `"alice"`. So the limiter keeps a dict from client id to bucket, and it makes a full bucket the first time it sees a client:

```python
import time

class RateLimiter:
    def __init__(self, capacity: int, refill_every: float):
        self.capacity = capacity          # 3
        self.refill_every = refill_every  # 10.0
        # one bucket per client, made on their first request,
        # e.g. {"alice": TokenBucket(...), "bob": TokenBucket(...)}
        self.buckets: dict[str, TokenBucket] = {}

    def check(self, client: str) -> tuple[bool, float]:
        # returns (allowed, seconds to wait), e.g. (False, 10.0)
        now = time.monotonic()
        bucket = self.buckets.get(client)
        if bucket is None:
            bucket = TokenBucket(self.capacity, self.refill_every, now)
            self.buckets[client] = bucket
        if bucket.allow(now):
            return True, 0.0
        return False, bucket.wait()

    def sweep(self) -> None:
        # a bucket left alone for 3 * 10 = 30 seconds is full again,
        # and a full bucket acts exactly like a new one, so drop it
        now = time.monotonic()
        full_after = self.capacity * self.refill_every
        for client in list(self.buckets):
            if now - self.buckets[client].last >= full_after:
                del self.buckets[client]
```

Now the time comes from a real clock. `time.monotonic()` counts seconds from an arbitrary starting point and never jumps backwards, even when the server's wall clock is adjusted. Only differences between two readings matter, which is all the bucket uses. `check` returns two things: whether the request is allowed, and if not, how long the client should wait. Here's what the limiter keeps in memory:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 194" role="img" aria-label="The limiter's memory: a dict from client id to a TokenBucket. Alice's bucket has 0 tokens, last updated at 70 seconds. Bob's has 2 and Carol's 3.">
<defs><marker id="rd" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="20" y="18" class="dlabel strong">self.buckets</text><text x="240" y="18" class="dlabel strong">TokenBucket objects</text>
<rect x="20" y="30" width="110" height="34" class="node"/><text x="75" y="51" class="dmono" text-anchor="middle">"alice"</text>
<line x1="132" y1="47" x2="236" y2="47" class="dedge" marker-end="url(#rd)"/>
<rect x="240" y="30" width="380" height="34" class="node store"/><text x="252" y="51" class="dmono" style="white-space:pre">capacity 3   refill_every 10   tokens 0     last 70.0</text>
<rect x="20" y="76" width="110" height="34" class="node"/><text x="75" y="97" class="dmono" text-anchor="middle">"bob"</text>
<line x1="132" y1="93" x2="236" y2="93" class="dedge" marker-end="url(#rd)"/>
<rect x="240" y="76" width="380" height="34" class="node store"/><text x="252" y="97" class="dmono" style="white-space:pre">capacity 3   refill_every 10   tokens 2     last 65.0</text>
<rect x="20" y="122" width="110" height="34" class="node"/><text x="75" y="143" class="dmono" text-anchor="middle">"carol"</text>
<line x1="132" y1="139" x2="236" y2="139" class="dedge" marker-end="url(#rd)"/>
<rect x="240" y="122" width="380" height="34" class="node store"/><text x="252" y="143" class="dmono" style="white-space:pre">capacity 3   refill_every 10   tokens 3     last 41.0</text>
<text x="20" y="184" class="tick">one entry per client seen in the last 30 seconds or so; sweep removes the rest</text>
</svg>
<figcaption>Where the buckets live. One dict in the limiter, keyed by client id. Only <code>tokens</code> and <code>last</code> change, and the times are readings of <code>time.monotonic()</code>.</figcaption>
</figure>

The wait goes back to Alice. Her second request at 0:50 found 0 tokens, because the first one took the only token, and `wait` gave (1 − 0) × 10 = 10 seconds. So the service answers:

```text
HTTP/1.1 429 Too Many Requests
Retry-After: 10
```

429 is the HTTP status for too many requests, and `Retry-After` says how many seconds to wait before trying again. What Alice's client does with it is stage 9.

Some services also have public endpoints that anyone can call without an API key. For those, the only thing we know is the IP address, so the dict key becomes the IP, like `"203.0.113.7"`. It's a weaker key. A whole office can share one IP and get one bucket between them, and one client can spread requests across many IPs. So limits by IP are usually looser than limits by key.

There's one more problem. The dict gets an entry for every client who ever sends a request, and it only grows. But a bucket that's been left alone long enough is full, and a full bucket behaves exactly like a brand new one. How long is long enough? A bucket can't hold fewer than 0 tokens, and it earns one every 10 seconds, so after 3 × 10 = 30 seconds of silence it holds 3, whatever it held before. Deleting it then changes no answer, because Alice's next request will create a new full bucket. That's what `sweep` does, and we run it once a minute on a background thread. So the dict only holds clients who sent a request in the last 30 seconds or so.

But a background thread means a second thread touching the dict while requests are using it. That's the next problem.

## Stage 4 · Many threads

A real server handles many requests at once, each on its own thread. Say it runs 16. Now suppose Alice's bucket holds 1 token, and two of her requests arrive at the same moment on two threads. Thread A runs `allow`, sees 1 token, and passes the `if self.tokens >= 1` check. Before it subtracts, the operating system switches to thread B. B also sees 1 token and passes the check. Then both subtract. Two requests got through on one token.

The same thing can happen when a bucket is created. Two threads both find no bucket for Alice, both create one, and the second replaces the first, along with the token that was taken from it. And `sweep` can delete Alice's bucket while a request is in the middle of using it.

The fix is a *lock*. A thread takes the lock before it touches a bucket and releases it afterwards, and while one thread holds it, any other thread that wants it waits. The simplest version is one lock around all of `check` and `sweep`. That's correct, but every request on the server now waits in a single line, even when Alice and Bob have nothing to do with each other. With 16 threads, most of them spend their time waiting for that one lock.

The other extreme is a lock inside every bucket, so Alice's requests never wait for Bob's. But a bucket's lock doesn't exist until the bucket does, and creating Alice's bucket from two threads at once is the very race we're trying to fix. So the dict still needs a lock of its own, and we're back to one lock that everyone waits for.

The middle ground is to split the clients into a fixed number of groups, called *shards*. Each shard is a stage 3 limiter, with its own dict and its own lock. A client's shard is picked by arithmetic: `hash(client) % 1000`. `hash` turns a string into a large integer, always the same integer for the same string, and `% 1000` turns that into a number from 0 to 999. All 1,000 shards and locks are made when the limiter starts, so there's nothing left to create while requests are running. Alice always lands on the same shard, so her two requests wait for each other, which is exactly what we need. Bob almost always lands on a different shard, so he doesn't wait for her:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 190" role="img" aria-label="Clients are hashed to one of 1,000 shards. Alice lands on shard 417 and Bob on shard 82. Each shard has its own lock and its own dict of buckets.">
<defs><marker id="rh" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="40" width="100" height="32" class="node"/><text x="50" y="60" class="dmono" text-anchor="middle">"alice"</text>
<rect x="0" y="120" width="100" height="32" class="node"/><text x="50" y="140" class="dmono" text-anchor="middle">"bob"</text>
<rect x="150" y="78" width="150" height="34" class="node design"/><text x="225" y="99" class="dmono" text-anchor="middle">hash(client) % 1000</text>
<line x1="102" y1="56" x2="146" y2="88" class="dedge"/><line x1="102" y1="136" x2="146" y2="102" class="dedge"/>
<rect x="390" y="14" width="240" height="34" class="node store"/><text x="400" y="35" class="dmono" style="white-space:pre">shard 0   lock · {}</text>
<rect x="390" y="58" width="240" height="34" class="node store"/><text x="400" y="79" class="dmono" style="white-space:pre">shard 82  lock · {"bob": bucket}</text>
<rect x="390" y="102" width="240" height="34" class="node store"/><text x="400" y="123" class="dmono" style="white-space:pre">shard 417 lock · {"alice": bucket}</text>
<rect x="390" y="146" width="240" height="34" class="node store"/><text x="400" y="167" class="dmono" style="white-space:pre">shard 999 lock · {}</text>
<text x="510" y="56" class="tick" text-anchor="middle">⋮</text><text x="510" y="100" class="tick" text-anchor="middle">⋮</text><text x="510" y="144" class="tick" text-anchor="middle">⋮</text>
<line x1="302" y1="92" x2="386" y2="119" class="dedge" marker-end="url(#rh)"/>
<line x1="302" y1="98" x2="386" y2="76" class="dedge dash" marker-end="url(#rh)"/>
</svg>
<figcaption>1,000 shards, each a stage 3 limiter with its own lock. The shard numbers are examples: Python&#39;s <code>hash</code> of a string changes each time the process starts, but it stays the same while the process runs.</figcaption>
</figure>

Why 1,000? With 16 threads, at most 15 other threads can be holding a lock when Alice's request arrives. Her shard is one of 1,000, so the chance that one of them holds her shard's lock is at most 15 / 1,000 = 1.5%. More shards means fewer collisions. A Python lock is about 60 bytes, so 1,000 of them take about 60 KB, which is nothing. Here's the code:

```python
import threading

class ThreadSafeRateLimiter:
    def __init__(self, capacity: int, refill_every: float,
                 shards: int = 1000):
        # 1,000 small stage 3 limiters, each with its own lock
        self.shards = [RateLimiter(capacity, refill_every)
                       for _ in range(shards)]
        self.locks = [threading.Lock() for _ in range(shards)]

    def check(self, client: str) -> tuple[bool, float]:
        # the same client always lands on the same shard: 0 to 999
        i = hash(client) % len(self.shards)
        with self.locks[i]:
            return self.shards[i].check(client)

    def sweep(self) -> None:
        for shard, lock in zip(self.shards, self.locks):
            with lock:
                shard.sweep()
```

`with self.locks[i]:` takes the lock and releases it when the block ends, even if the block raises an error. `check` reads the clock inside the lock, so two requests for the same bucket see times in the order they run. `sweep` holds one shard's lock at a time, so while it cleans up, only a thousandth of the clients wait. One caveat for Python: the interpreter runs only one thread's Python code at a time, so the race above is real (threads switch between lines), but most of the speed benefit of 1,000 locks shows up in languages where threads truly run in parallel, like Go or Java. The idea is the same.

The [LRU cache](@/systems/lru-cache.md#stage-3-many-threads) split itself into shards in the same way. Keep the pattern in mind, because it comes back in stage 6: hash each key to one of a fixed set of owners.

## Stage 5 · Many servers

One server can't handle a million requests per second, so the service runs on many. Let's lay out the pieces in the order a request meets them.

Requests to a service usually pass through an *API gateway* first. A gateway is a server that checks the API key and forwards the request to the app servers, which do the real work. That's where the limiter belongs, because a request rejected at the gateway never reaches an app server or the database. Say one gateway can check 50,000 requests per second. Then we need 1,000,000 / 50,000 = 20 gateways. They're identical copies, running the same code with the same settings, and each one runs the stage 4 limiter.

In front of them sits a *load balancer*. The service has one public address, and the load balancer answers it and hands each request to one of the 20 gateways. It doesn't look at who is calling. It picks a gateway by a simple rule, like taking turns or choosing the one with the fewest open requests, so that the work is spread evenly. Since every gateway can handle every request, any choice is fine. The load balancer is usually two or more machines sharing that one address, so that one of them dying doesn't take the service down, but to the clients and the gateways it looks like a single box:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 226" role="img" aria-label="A request goes from the clients to the load balancer, which hands it to any one of 20 identical API gateways. Each gateway checks the API key and runs the rate limiter, then forwards allowed requests to the app servers, which use the database.">
<defs><marker id="rs5" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="74" width="90" height="72" class="node"/><text x="45" y="94" class="ntitle sm" text-anchor="middle">clients</text><text x="45" y="112" class="dmono" text-anchor="middle">alice</text><text x="45" y="128" class="dmono" text-anchor="middle">bob …</text>
<line x1="92" y1="110" x2="126" y2="110" class="dedge" marker-end="url(#rs5)"/>
<rect x="130" y="86" width="112" height="48" class="node store"/><text x="186" y="106" class="ntitle sm" text-anchor="middle">load</text><text x="186" y="123" class="ntitle sm" text-anchor="middle">balancer</text>
<text x="186" y="160" class="elab" text-anchor="middle">picks any gateway</text>
<text x="365" y="14" class="elab" text-anchor="middle">20 identical copies</text>
<rect x="290" y="24" width="150" height="40" class="node"/><text x="365" y="41" class="ntitle sm" text-anchor="middle">gateway 1</text><text x="365" y="57" class="nline sm" text-anchor="middle">key check, limiter</text>
<line x1="244" y1="110" x2="286" y2="44" class="dedge" marker-end="url(#rs5)"/>
<line x1="442" y1="44" x2="496" y2="110" class="dedge" marker-end="url(#rs5)"/>
<rect x="290" y="84" width="150" height="40" class="node"/><text x="365" y="101" class="ntitle sm" text-anchor="middle">gateway 2</text><text x="365" y="117" class="nline sm" text-anchor="middle">key check, limiter</text>
<line x1="244" y1="110" x2="286" y2="104" class="dedge" marker-end="url(#rs5)"/>
<line x1="442" y1="104" x2="496" y2="110" class="dedge" marker-end="url(#rs5)"/>
<rect x="290" y="176" width="150" height="40" class="node"/><text x="365" y="193" class="ntitle sm" text-anchor="middle">gateway 20</text><text x="365" y="209" class="nline sm" text-anchor="middle">key check, limiter</text>
<line x1="244" y1="110" x2="286" y2="196" class="dedge" marker-end="url(#rs5)"/>
<line x1="442" y1="196" x2="496" y2="118" class="dedge" marker-end="url(#rs5)"/>
<text x="365" y="150" class="tick" text-anchor="middle">⋮</text>
<rect x="500" y="86" width="130" height="40" class="node"/><text x="565" y="111" class="ntitle sm" text-anchor="middle">app servers</text>
<line x1="565" y1="128" x2="565" y2="168" class="dedge" marker-end="url(#rs5)"/>
<rect x="500" y="172" width="130" height="40" class="node"/><text x="565" y="197" class="ntitle sm" text-anchor="middle">database</text>
</svg>
<figcaption>The order a request takes. The load balancer spreads requests over 20 identical gateways without looking at who sent them, so Alice&#39;s three requests in a group usually go to three different gateways.</figcaption>
</figure>

And now the limiter is broken again. Each gateway keeps its buckets in its own memory, and the load balancer spreads Alice's requests across all 20 gateways. So she has 20 buckets, each holding 3 tokens and earning one every 10 seconds. She sends 3 requests every 10 seconds. Each one most likely lands on a different gateway whose bucket still has tokens, so nearly all of them get through. Her limit is effectively 20 times what we set. This is the local side of our trade-off failing: each gateway only knows what it saw.

Couldn't the load balancer send all of Alice's requests to the same gateway? It could hash her API key to pick one, the way stage 4 hashed clients to shards, and then the bucket in that gateway's memory would be her only one. But then the load balancer has to read every request to find the key, which makes it slower. A client much busier than Alice would overload its one gateway while the others sat idle. And whenever a gateway dies or a new one is added, the clients that move to another gateway start again with full buckets. So we keep the load balancer simple, let it pick any gateway, and share the buckets instead.

So Alice's bucket has to be shared. We'll keep the buckets in Redis, an in-memory database that every gateway can reach over the network. Redis has a type called a *hash*: one key holding a few named fields. Alice's bucket becomes the key `bucket:alice`, with the fields `tokens` and `last`.

But the race from stage 4 comes back. A gateway reads Alice's bucket, works out the new token count, and writes it back. Those are separate commands, and another gateway's commands can run in between them. Two gateways can both read 1 token and both spend it.

The obvious fix is the one from stage 4: a lock. Redis has no lock command, but the usual way to build one is `SET lock:alice <gateway id> NX PX 1000`. `NX` means "only if the key doesn't exist yet", so only one gateway can create it, and `PX 1000` deletes it after 1,000 milliseconds in case its holder never lets go. A gateway would take the lock, read Alice's bucket, write the new count and delete the lock. That works, but it costs four round trips to Redis per request instead of one, and the expiry brings trouble of its own. If a gateway crashes while holding the lock, every request for Alice waits until the lock expires. And if a gateway pauses for longer than the lock lasts, for example during a long garbage collection, the lock expires underneath it. A second gateway takes the lock and writes, and then the first one wakes up and writes too. That's two writers again, the race the lock was meant to stop.

*Redlock* is a version of this lock spread over five independent Redis servers. A gateway holds the lock once it has taken it on at least three of them. That protects against one Redis server dying, but not against the pause. The lock still expires by the clock, and a paused gateway can't know that it no longer holds it. Martin Kleppmann wrote this up in detail (see further reading). The fix he describes is a fencing token: a number that goes up every time the lock is taken, which the storage checks on every write so that it can refuse a write from an old holder. But that means the storage has to take part in every update anyway. If Redis is going to take part, it can do the whole update itself.

And it can. Redis runs commands one at a time, and it can also run a small program, written in a language called Lua, that a client sends with the `EVAL` command. Redis runs the whole program as a single step: no other command runs until it has finished. So we move the bucket logic into a script that Redis runs. It does what `TokenBucket.allow` does: read `tokens` and `last`, add what Alice earned since `last` up to her capacity, take a token if there's a whole one, write both fields back, and return whether the request is allowed and how long to wait if not. Two gateways can no longer both spend Alice's last token, because one script finishes before the other starts:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 196" role="img" aria-label="All 20 gateways send the token bucket script for bucket:alice to one Redis. Redis stores the bucket as a hash with fields tokens and last, which expires after 30 seconds without use.">
<defs><marker id="rr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="20" width="120" height="34" class="node"/><text x="60" y="41" class="dmono" text-anchor="middle">gateway 1</text>
<rect x="0" y="76" width="120" height="34" class="node"/><text x="60" y="97" class="dmono" text-anchor="middle">gateway 2</text>
<rect x="0" y="150" width="120" height="34" class="node"/><text x="60" y="171" class="dmono" text-anchor="middle">gateway 20</text>
<text x="60" y="134" class="tick" text-anchor="middle">⋮</text>
<line x1="122" y1="37" x2="356" y2="80" class="dedge" marker-end="url(#rr)"/>
<line x1="122" y1="93" x2="356" y2="94" class="dedge" marker-end="url(#rr)"/>
<line x1="122" y1="167" x2="356" y2="112" class="dedge" marker-end="url(#rr)"/>
<text x="240" y="20" class="dmono" text-anchor="middle">EVALSHA … bucket:alice 3 10</text>
<rect x="360" y="30" width="270" height="140" class="node store"/>
<text x="374" y="52" class="ntitle sm">Redis</text>
<text x="374" y="74" class="nline">runs one script at a time</text>
<rect x="374" y="88" width="242" height="66" class="node"/>
<text x="386" y="108" class="dmono">bucket:alice</text>
<text x="398" y="126" class="dmono" style="white-space:pre">tokens  0</text>
<text x="386" y="166" class="tick">deleted after 30 seconds unused</text>
<text x="398" y="144" class="dmono" style="white-space:pre">last    1767225670.0</text>
</svg>
<figcaption>One bucket for Alice, shared by every gateway. <code>last</code> is now a reading of Redis&#39;s clock, in seconds since 1970.</figcaption>
</figure>

Three details change on the way into Redis. First, the time comes from Redis's clock, not from the gateway's. Every gateway has its own clock, and they drift apart. A gateway whose clock ran a few seconds ahead would see more time passing and hand out tokens early. With one clock, every gateway agrees. Second, the script tells Redis to delete the key after 30 seconds without use, so Redis does the stage 3 sweep for us. Third, the capacity and the refill time arrive with every call instead of being stored in Redis, which will matter in stage 8.

What did this cost? Every request is now a round trip over the network to Redis. Inside one data centre that's a fraction of a millisecond, as long as each gateway keeps its connections to Redis open instead of opening a new one for every request.

## Stage 6 · A million requests per second

Can one Redis keep up? One Redis server runs a short script like ours on the order of 100,000 times per second. We need a million, so one server is 10 times too slow. The buckets have to be split across 1,000,000 / 100,000 = 10 Redis servers, each holding a share of them.

*Redis Cluster* does the splitting. It hashes every key with a fast hash called CRC16, and takes the result modulo 16,384. The answer, a number from 0 to 16,383, is the key's *slot*. Each server owns a range of slots. `bucket:alice` hashes to slot 10,770, so Alice's bucket lives on whichever server owns slot 10,770. Gateways keep a copy of the slot map and send each script call straight to the right server:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 190" role="img" aria-label="The gateway hashes bucket:alice with CRC16 and takes it modulo 16,384, which gives slot 10,770. Server 7 owns that slot, so the script call goes to server 7.">
<defs><marker id="rc" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="76" width="110" height="34" class="node"/><text x="55" y="97" class="dmono" text-anchor="middle">gateway</text>
<rect x="150" y="68" width="200" height="50" class="node design"/><text x="250" y="89" class="dmono" text-anchor="middle">CRC16("bucket:alice")</text><text x="250" y="106" class="dmono" text-anchor="middle">% 16384 = 10770</text>
<line x1="112" y1="93" x2="146" y2="93" class="dedge"/>
<rect x="400" y="14" width="230" height="40" class="node"/><text x="412" y="31" class="ntitle sm">server 1</text>
<rect x="400" y="68" width="230" height="40" class="node store"/><text x="412" y="85" class="ntitle sm">server 7</text>
<text x="412" y="101" class="nline sm">slot 10,770: bucket:alice</text>
<rect x="400" y="140" width="230" height="40" class="node"/><text x="412" y="157" class="ntitle sm">server 10</text>
<text x="515" y="64" class="tick" text-anchor="middle">⋮</text><text x="515" y="130" class="tick" text-anchor="middle">⋮</text>
<line x1="352" y1="93" x2="396" y2="88" class="dedge" marker-end="url(#rc)"/>
<text x="250" y="150" class="elab" text-anchor="middle">each server owns a range of the 16,384 slots</text>
</svg>
<figcaption>Redis Cluster picks the server from the key. Alice&#39;s bucket is always in slot 10,770, and only the server that owns that slot is asked about her.</figcaption>
</figure>

Why not just compute the hash modulo 10 and skip the slots? Because the number of servers changes. If we add an 11th server, the hash modulo 11 is different for almost every key, and almost every bucket would have to move at once. With slots, a key's slot never changes. Adding an 11th server means moving about 1/11 of the slots to it, and only the keys in those slots move. And why 16,384 slots? It's a fixed number Redis chose. It's much larger than the number of servers a cluster is meant to have, so the slots divide evenly between them. And it's small enough that the map of who owns which slot stays small. Each server sends that map to the others as one bit per slot, which is 16,384 bits, 2 KB.

This is stage 4's pattern again, one level up. Inside a gateway, `hash(client) % 1000` picks one of 1,000 locks. Across the cluster, `CRC16(key) % 16384` picks one of 16,384 slots. Both hash a key to a fixed set of owners, and both mean that two different clients rarely get in each other's way.

How much memory? A bucket is two small numbers, plus Redis's own bookkeeping for the key and its expiry, which comes to roughly 150 bytes. Even if all 10 million clients had a live bucket at once, that's 10,000,000 × 150 = 1,500,000,000 bytes, 1.5 GB across the cluster, or 150 MB per server. In practice it's less, because Redis deletes the bucket of any client that's been quiet for 30 seconds.

Each Redis server also gets a *replica*, a second server that keeps a copy of its data and can take over if it dies. Stage 7 needs that.

One more thing about distance. A round trip from a gateway in Tokyo to Redis in Virginia takes about 150 milliseconds, far more than our budget. So each region of the world gets its own gateways and its own Redis cluster, and Alice's limit is enforced in each region separately. If she used two regions at once she'd get double, which almost never matters.

## Stage 7 · When things break

Say the Redis server that owns Alice's slot dies. A gateway asks for her bucket and gets an error. What should it do with her request? It can let the request through, which is called *failing open*, or reject it, which is called *failing closed*. Rejecting every request because the limiter broke is usually worse than anything the limiter protects against, so most limits fail open. Login attempts are the usual exception. A limit there stops password guessing, and turning it off is exactly what an attacker wants.

Failing open has a catch, though. Redis is most likely to struggle during a huge spike in traffic, which is exactly when the app servers most need protecting. So instead of turning the limit off, each gateway falls back to local state: the stage 4 limiter in its own memory, with Alice's pace divided by the number of gateways. With 20 gateways, each one gives her a token every 20 × 10 = 200 seconds. The load balancer spreads her requests evenly, so together the 20 gateways give her 20 tokens per 200 seconds, which is one per 10 seconds, her real pace. The burst can't be divided, though: 3 / 20 is less than a whole token. So each gateway gets a capacity of 1, and her largest burst becomes 20, one per gateway. The pace stays right and bursts get looser. Meanwhile, the dead server's replica takes over its slots, usually within seconds. The replica may be a few writes behind, which means a few clients briefly get a few extra tokens.

The other way things break is a key that won't stop. Say Alice's API key leaks, and someone sends 10,000 requests per second with it. Almost all of them are rejected, but every rejection is still a script call on the Redis server that holds `bucket:alice`. One key gets all the traffic, and more servers don't help, because one key lives on one server. A key like that is called a *hot key*. It slows down every other client whose bucket lives on that server.

So each gateway keeps a *deny list*: a dict in its own memory from client to the time they may try again. When Redis rejects Alice and says to wait 10 seconds, the gateway notes "alice, until now + 10 seconds", and until then it rejects her requests itself, without asking Redis. The flood now costs Redis about one call per gateway every 10 seconds. With 20 gateways that's 2 calls per second instead of 10,000. The deny list is local state, and it's allowed to be a little stale, which is fine because the wait came from Redis in the first place.

None of this helps if nobody notices. Each gateway should count how often it falls back to local buckets and how many 429s it sends per client, and someone should be paged when fallback goes on, because while it's on, every limit is approximate.

## Stage 8 · Changing limits without a deploy

Alice moves to a bigger plan: 60 requests per minute, with bursts of 10. 60 per minute is one token every 60 / 60 = 1 second, and the capacity is 10. She expects the new limit right away, not at our next deploy.

So the limits can't be constants in the code. They live in a database, one row per plan, and every gateway keeps a copy in memory, because reading the database on every request would be far too slow. How does a change reach 20 gateways? They can poll, fetching all the limits every 30 seconds. That's simple, and a gateway that misses an update gets it next time, but a change can take 30 seconds to arrive. Or a small rules service can push each change to every gateway the moment it happens. That's fast, but a gateway that was restarting at that moment never hears about it. Doing both gives fast updates, with the poll as a safety net.

Alice's bucket in Redis doesn't need to change at all. It only stores `tokens` and `last`. The capacity and refill time arrive with every script call, so her next call simply passes 10 and 1 instead of 3 and 10. From then on she earns a token every second, and her bucket fills up to 10.

A new limit can also start in *shadow mode*, where the gateway logs what the limit would have rejected but lets everything through. Once the numbers look right, the limit is switched on.

## The whole design

Here's Alice's group of requests at 1:10, going through everything:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 256" role="img" aria-label="The whole design. Alice's client calls the API gateway, which holds the limits, a deny list and fallback buckets in memory. The gateway runs the token bucket script on the Redis cluster, sends allowed calls to the app servers and returns 429 with Retry-After for rejected ones. A rules service pushes limit changes to the gateway.">
<defs><marker id="rw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="98" width="100" height="38" class="node"/><text x="50" y="122" class="dmono" text-anchor="middle">Alice's client</text>
<rect x="150" y="60" width="200" height="118" class="node store"/>
<text x="250" y="80" class="ntitle sm" text-anchor="middle">API gateway</text>
<rect x="164" y="92" width="172" height="20" class="node design"/><text x="250" y="106" class="nline sm" text-anchor="middle">limits for each plan</text>
<rect x="164" y="118" width="172" height="20" class="node design"/><text x="250" y="132" class="nline sm" text-anchor="middle">deny list</text>
<rect x="164" y="144" width="172" height="20" class="node design"/><text x="250" y="158" class="nline sm" text-anchor="middle">fallback buckets</text>
<rect x="460" y="10" width="170" height="36" class="node"/><text x="545" y="33" class="dmono" text-anchor="middle">app servers</text>
<rect x="460" y="90" width="170" height="60" class="node"/><text x="545" y="112" class="dmono" text-anchor="middle">Redis cluster</text><text x="545" y="130" class="nline sm" text-anchor="middle">10 servers, replicas</text>
<rect x="150" y="214" width="200" height="34" class="node"/><text x="250" y="236" class="dmono" text-anchor="middle">rules service</text>
<line x1="102" y1="117" x2="146" y2="117" class="dedge" marker-end="url(#rw)"/>
<line x1="352" y1="72" x2="456" y2="34" class="dedge" marker-end="url(#rw)"/>
<text x="392" y="44" class="elab" text-anchor="middle">allowed</text>
<line x1="352" y1="120" x2="456" y2="120" class="dedge" marker-end="url(#rw)" marker-start="url(#rw)"/>
<text x="404" y="112" class="elab" text-anchor="middle">script</text>
<path d="M150,160 C120,175 100,170 80,140" class="dedge dash" marker-end="url(#rw)"/>
<text x="20" y="198" class="elab">429, Retry-After</text>
<line x1="250" y1="212" x2="250" y2="182" class="dedge" marker-end="url(#rw)"/>
<text x="262" y="202" class="elab">push, with a poll as backup</text>
</svg>
<figcaption>The whole limiter. Everything inside the gateway is local state. The only shared state is the buckets in Redis, and the only network call on a request is one script call.</figcaption>
</figure>

The gateway already has the limits in memory, so it knows Alice gets 3 tokens and one every 10 seconds. She isn't on its deny list. For her first request it runs the script on the Redis server that owns slot 10,770. The script finds 1 token, takes it, and returns "allowed", and the request goes on to an app server. Her second request finds 0 tokens and gets back a 429 with `Retry-After: 10`, and that gateway puts Alice on its deny list for those 10 seconds. If her third request lands on the same gateway, the gateway rejects it itself, without asking Redis. If it lands on another gateway, that gateway asks Redis and gets the same answer.

Most of the design was deciding which side of the local or shared line each piece belongs on:

| Piece | Local or shared | What it buys | What it costs |
|---|---|---|---|
| Token buckets | shared, in Redis | one true bucket per client | a network round trip per request |
| Slots and servers | shared, split across 10 servers | a million checks per second | one hot key can't be split |
| Locks inside a gateway | local, 1,000 shards | threads rarely wait | about 60 KB of locks |
| Deny list | local | a flood costs Redis almost nothing | a few seconds stale |
| Fallback buckets | local | limits survive a dead Redis server | bursts get looser |
| Limits | local copy of a shared table | no database read per request | a change takes a moment to arrive |

Only the buckets are shared, because only they need to be close to exact. Everything else lives in each gateway's memory and is allowed to be slightly wrong.

## Stage 9 · Retries with backoff

Now let's switch sides and look at Alice's client. Its request just got a 429 with `Retry-After: 10`. What should it do? Many errors are temporary. A 429 means "wait", a 503 means the service is briefly overloaded, and a timeout might be one lost packet. So a second try often works, and the client should retry. The question is when.

Say the service has a short hiccup and returns errors for a second. Thousands of clients get an error at the same moment. If they all retry straight away, or all wait exactly the same time, they all come back at the same moment too, and hit the service just as it's trying to recover. Then they fail again, wait again, and arrive again together. Two changes break this up.

The first is *exponential backoff*: double the wait after each failure, 1 second, then 2, then 4, then 8. A short glitch costs only a short wait, and a long outage gets fewer and fewer retries. The second is *jitter*: instead of waiting exactly that long, wait a random time between zero and that long. Clients that failed together then come back spread out. Waiting a random time between zero and the doubled ceiling is called *full jitter*:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 194" role="img" aria-label="Full jitter. The ceiling for each retry doubles: 1, 2, 4 and 8 seconds. The actual wait, marked in each bar, is a random point between zero and the ceiling.">
<text x="0" y="38" class="dmono">retry 1</text>
<rect x="90" y="26" width="55" height="16" rx="2" class="bar"/>
<rect x="104" y="23" width="4" height="22" class="bar ours"/>
<text x="153" y="38" class="tick">0 to 1 s</text>
<text x="0" y="74" class="dmono">retry 2</text>
<rect x="90" y="62" width="110" height="16" rx="2" class="bar"/>
<rect x="165" y="59" width="4" height="22" class="bar ours"/>
<text x="208" y="74" class="tick">0 to 2 s</text>
<text x="0" y="110" class="dmono">retry 3</text>
<rect x="90" y="98" width="220" height="16" rx="2" class="bar"/>
<rect x="138" y="95" width="4" height="22" class="bar ours"/>
<text x="318" y="110" class="tick">0 to 4 s</text>
<text x="0" y="146" class="dmono">retry 4</text>
<rect x="90" y="134" width="440" height="16" rx="2" class="bar"/>
<rect x="374" y="131" width="4" height="22" class="bar ours"/>
<text x="538" y="146" class="tick">0 to 8 s</text>
<line x1="90" y1="168" x2="530" y2="168" class="grid"/>
<line x1="90" y1="168" x2="90" y2="172" class="grid"/><text x="90" y="186" class="tick" text-anchor="middle">0 s</text>
<line x1="200" y1="168" x2="200" y2="172" class="grid"/><text x="200" y="186" class="tick" text-anchor="middle">2 s</text>
<line x1="310" y1="168" x2="310" y2="172" class="grid"/><text x="310" y="186" class="tick" text-anchor="middle">4 s</text>
<line x1="420" y1="168" x2="420" y2="172" class="grid"/><text x="420" y="186" class="tick" text-anchor="middle">6 s</text>
<line x1="530" y1="168" x2="530" y2="172" class="grid"/><text x="530" y="186" class="tick" text-anchor="middle">8 s</text>
</svg>
<figcaption>Full jitter, without a <code>Retry-After</code>. The grey bar is the range, which doubles each time, and the dark mark is one random pick from it. Two clients that failed together almost never pick the same point.</figcaption>
</figure>

```python
import random
import time

class RetryableError(Exception):
    # raised by the HTTP library on a 429, a 503 or a timeout
    def __init__(self, retry_after: float = 0.0):
        # seconds from the Retry-After header, 0 if there wasn't one
        self.retry_after = retry_after

def call_with_retries(call, tries: int = 5, base: float = 1.0):
    for attempt in range(tries):              # 0, 1, 2, 3, 4
        try:
            return call()
        except RetryableError as e:
            if attempt == tries - 1:
                raise                         # out of tries
            ceiling = base * 2 ** attempt     # 1, 2, 4, 8 seconds
            # never sooner than the server asked, plus a random
            # share of the backoff so clients spread out
            time.sleep(e.retry_after + random.uniform(0, ceiling))
```

`call` is any function that makes one request to the service. `attempt` counts from 0, so the ceiling is 1, 2, 4 and then 8 seconds, and after the fifth failure the error goes up to the caller. When the service sends `Retry-After`, the client waits at least that long, plus its random share. For Alice's first rejected request that's 10 seconds plus up to 1 more, so her client comes back just after her next token arrives.

Two rules keep retries safe. Only retry errors that can go away. A 400 means the request itself is wrong, and it will fail every time. And only retry requests that are safe to repeat. Reading something twice is harmless. Creating something twice is not, unless the service lets the client attach a unique id to the request, called an *idempotency key*, so that the service can recognise a repeat and return the first result.

## Stage 10 · A circuit breaker

Retries assume the failure is short. If the service is down for ten minutes, every request Alice's client makes still waits for a timeout, retries five times and fails anyway, and all those retries keep hitting a service that's trying to come back. At some point her client should stop calling for a while.

A *circuit breaker* does that. It wraps every call to one service and has three states:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 230" role="img" aria-label="Circuit breaker states. Closed goes to open after 5 failures in a row. Open goes to half-open after 60 seconds. Half-open goes back to closed if the probe succeeds and back to open if it fails.">
<defs><marker id="rb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="30" y="40" width="150" height="50" rx="14" class="node store"/><text x="105" y="62" class="ntitle sm" text-anchor="middle">closed</text><text x="105" y="79" class="nline sm" text-anchor="middle">calls go through</text>
<rect x="460" y="40" width="150" height="50" rx="14" class="node"/><text x="535" y="62" class="ntitle sm" text-anchor="middle">open</text><text x="535" y="79" class="nline sm" text-anchor="middle">calls fail at once</text>
<rect x="245" y="150" width="150" height="50" rx="14" class="node design"/><text x="320" y="172" class="ntitle sm" text-anchor="middle">half-open</text><text x="320" y="189" class="nline sm" text-anchor="middle">next call is a probe</text>
<line x1="182" y1="58" x2="456" y2="58" class="dedge" marker-end="url(#rb)"/>
<text x="320" y="50" class="elab" text-anchor="middle">5 failures in a row</text>
<path d="M510,92 C510,150 450,170 399,172" class="dedge" marker-end="url(#rb)"/>
<text x="500" y="128" class="elab" text-anchor="end">60 seconds pass</text>
<path d="M399,190 C500,205 575,160 575,94" class="dedge dash" marker-end="url(#rb)"/>
<text x="520" y="222" class="elab" text-anchor="middle">probe fails</text>
<path d="M243,175 C150,175 105,140 105,94" class="dedge" marker-end="url(#rb)"/>
<text x="98" y="142" class="elab" text-anchor="end">probe succeeds</text>
</svg>
<figcaption>The three states of a circuit breaker. Half-open is the only state that sends one call to find out whether the service is back.</figcaption>
</figure>

Closed is normal: calls go through, and the breaker counts failures in a row. After 5 failures in a row it opens. While it's open, every call fails immediately, without touching the network. After a cooldown of 60 seconds it's half-open, and the next call goes through as a probe. If the probe succeeds, the breaker closes again. If it fails, the breaker opens for another 60 seconds:

```python
class CircuitOpen(Exception):
    pass

class CircuitBreaker:
    def __init__(self, threshold: int = 5,
                 cooldown: float = 60.0):
        self.threshold = threshold  # opens after 5 failures
        self.cooldown = cooldown    # stays open for 60 seconds
        self.failures = 0           # failures in a row so far
        self.opened_at = None       # None while closed

    def call(self, fn):
        if self.opened_at is not None:
            if time.monotonic() - self.opened_at < self.cooldown:
                raise CircuitOpen()   # open: fail without calling
            # cooldown is over: half-open, this call is the probe
        try:
            result = fn()
        except Exception:
            self.failures += 1
            probe = self.opened_at is not None
            if probe or self.failures >= self.threshold:
                self.opened_at = time.monotonic()
            raise
        self.failures = 0
        self.opened_at = None         # closed again
        return result
```

The three states are two fields. `opened_at` is `None` while the breaker is closed. Otherwise it's the time the breaker opened, and the breaker is open until the cooldown has passed and half-open after that. A failed probe sets `opened_at` to now, which starts a new cooldown. A success resets everything to closed.

The point is failing fast. Instead of waiting for a timeout, Alice's client gets an error in microseconds, can show a cached result or a message, and leaves the service room to recover. The breaker goes inside the retry loop. `CircuitOpen` isn't a `RetryableError`, so once the breaker opens, the loop gives up right away instead of retrying against a service it knows is down. Real breakers usually open on the share of calls that failed over the last minute rather than failures in a row, and with many threads, only one thread should get to send the probe.

The rate limiter was the service protecting itself from its clients. The circuit breaker is the same idea from the other side: a client holding itself back before it's told to.

## What we left out

Monthly quotas, like 10,000 requests a month on a free plan, need durable storage and accurate counts instead of buckets that expire, so they usually belong to the billing system. Some services also limit how many requests a client can have in flight at once, which protects a service better than a rate when some requests are far more expensive than others. And floods from thousands of machines are stopped before they reach the gateways, by DDoS protection at the edge of the network.

## Further reading

- [Designing Data-Intensive Applications](https://dataintensive.net/), Martin Kleppmann. Chapter 1's way of describing load and performance is the frame for this page.
- [Scaling your API with rate limiters](https://stripe.com/blog/rate-limiters), Stripe. The kinds of limiter Stripe runs in production, built on token buckets in Redis.
- [How we built rate limiting capable of scaling to millions of domains](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/), Cloudflare. The sliding window counter at Cloudflare's scale, and how often its guess is wrong.
- [Redis Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/). Hash slots, CRC16 and how replicas take over.
- [How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html), Martin Kleppmann. Why a lock that expires by the clock, Redlock included, can't stop two writers on its own, and how fencing tokens fix it.
- [Exponential backoff and jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/), Marc Brooker. Simulations of competing clients that show why full jitter works.
- [CircuitBreaker](https://martinfowler.com/bliki/CircuitBreaker.html), Martin Fowler. The short original description of the pattern.
