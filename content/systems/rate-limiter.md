+++
title = "Rate Limiter"
description = "How an API decides which requests to let through, and how that works across many servers."
weight = 3

[extra]
subtitle = "How an API decides which requests to let through, and how that works across many servers."
status = "10 stages"
+++

A rate limiter answers one question for every request: should this one go through? GitHub's API is a good example. Each signed-in user can make 5,000 requests an hour, and once they go over, every request is rejected with the time their limit resets. Without that, one integration with a bug, like a CI job that checks a build's status in a tight loop, could use up capacity that millions of other developers depend on. The limiter turns the extra requests away cheaply, before they reach the servers doing the real work.

We'll start with the simplest limiter that could work, a counter in one process, and run some traffic through it. When it breaks we'll fix it, and keep going until it could sit in front of an API serving a million requests per second from many servers. At the end we switch sides and look at the client that got rejected.

We'll follow one developer, Alice, the whole way. Her app calls the API, and her limit is 10 requests per second. The limiter is allowed to be slightly wrong, because if Alice occasionally gets one extra request nobody is hurt. What it can't be is slow, because it runs on every single request.

1. [Counting requests](#stage-1-counting-requests): three ways to count, and the problem all three share.
2. [The token bucket](#stage-2-the-token-bucket): controlling speed and bursts separately.
3. [More than one limit](#stage-3-more-than-one-limit): per user, per endpoint and per IP, and telling the client when to come back.
4. [Many threads](#stage-4-many-threads): two requests at the same moment.
5. [Many servers](#stage-5-many-servers): sharing Alice's count.
6. [A million requests per second](#stage-6-a-million-requests-per-second): splitting the counts across Redis servers.
7. [When things break](#stage-7-when-things-break): a dead server and a client that won't stop.
8. [Changing limits without a deploy](#stage-8-changing-limits-without-a-deploy): getting a new limit to every server.
9. [Retries with backoff](#stage-9-retries-with-backoff): the client that got rejected.
10. [A circuit breaker](#stage-10-a-circuit-breaker): the client that should stop calling.

## Stage 1 · Counting requests

Let's use a limit of 5 requests per minute for now. It's much smaller than Alice's real limit, but small numbers keep the pictures readable and the problems are the same. Here are ten requests from Alice to test with, timed in minutes and seconds from when we start watching: 0:20, then 0:52, 0:54, 0:56 and 0:58, then 1:01, 1:03, 1:05, 1:07 and 1:09.

A correct limiter never allows more than 5 requests in any 60 seconds. So the first five should get through, and the last five should all be rejected, because each of them comes less than a minute after the first five.

The simplest thing we can do is keep a counter. Split time into minutes, count the requests in the current minute, and reject once the count reaches 5. When a new minute starts the count goes back to zero. This is called a fixed window counter:

```python
class FixedWindowLimiter:
    def __init__(self, limit, window, clock=time.monotonic):
        self.limit, self.window, self.clock = limit, window, clock
        self.current, self.count = None, 0

    def allow(self):
        w = int(self.clock() // self.window)
        if w != self.current:
            self.current, self.count = w, 0
        if self.count < self.limit:
            self.count += 1
            return True
        return False
```

`clock() // window` turns the time into a window number: 0 during the first minute, 1 during the second. When the number changes, a new window has started and the count resets. The clock is passed in so a test can control time. Let's run Alice's traffic through it:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 150" role="img" aria-label="Fixed window counter. Window 1 from 0:00 to 1:00 counts five requests and window 2 counts five more. All ten are allowed, and nine of them fall between 0:52 and 1:09.">
<rect x="70" y="36" width="360" height="60" class="node" style="fill:none"/>
<rect x="430" y="36" width="180" height="60" class="node" style="fill:none"/>
<text x="80" y="54" class="nline">window 1 · count 5</text>
<text x="440" y="54" class="nline">window 2 · count 5</text>
<rect x="187.0" y="66" width="6" height="20" rx="1" class="bar ours"/>
<rect x="379.0" y="66" width="6" height="20" rx="1" class="bar ours"/>
<rect x="391.0" y="66" width="6" height="20" rx="1" class="bar ours"/>
<rect x="403.0" y="66" width="6" height="20" rx="1" class="bar ours"/>
<rect x="415.0" y="66" width="6" height="20" rx="1" class="bar ours"/>
<rect x="433.0" y="66" width="6" height="20" rx="1" class="bar ours"/>
<rect x="445.0" y="66" width="6" height="20" rx="1" class="bar ours"/>
<rect x="457.0" y="66" width="6" height="20" rx="1" class="bar ours"/>
<rect x="469.0" y="66" width="6" height="20" rx="1" class="bar ours"/>
<rect x="481.0" y="66" width="6" height="20" rx="1" class="bar ours"/>
<line x1="379" y1="24" x2="487" y2="24" class="dedge"/>
<line x1="379" y1="20" x2="379" y2="28" class="dedge"/>
<line x1="487" y1="20" x2="487" y2="28" class="dedge"/>
<text x="433.0" y="14" class="elab" text-anchor="middle">9 allowed in 17 seconds</text>
<line x1="70" y1="96" x2="610" y2="96" class="grid"/>
<line x1="70" y1="96" x2="70" y2="100" class="grid"/>
<text x="70" y="112" class="tick" text-anchor="middle">0:00</text>
<line x1="250" y1="96" x2="250" y2="100" class="grid"/>
<text x="250" y="112" class="tick" text-anchor="middle">0:30</text>
<line x1="430" y1="96" x2="430" y2="100" class="grid"/>
<text x="430" y="112" class="tick" text-anchor="middle">1:00</text>
<line x1="610" y1="96" x2="610" y2="100" class="grid"/>
<text x="610" y="112" class="tick" text-anchor="middle">1:30</text>
<rect x="70" y="131" width="6" height="11" rx="1" class="bar ours"/><text x="82" y="140" class="tick">allowed</text><rect x="146" y="131" width="6" height="11" rx="1" class="shape"/><text x="158" y="140" class="tick">rejected</text>
</svg>
<figcaption>A fixed window counter with a limit of 5 a minute. Each window starts again from zero, whatever happened a second earlier.</figcaption>
</figure>

All ten get through. The first minute sees five requests and the second minute sees five, so neither count ever goes over the limit. But nine of those requests arrived within 17 seconds. The count resets at 1:00 only because the clock says so, and anyone who sends requests on both sides of the boundary gets twice the limit.

To fix this we need to remember when each request happened. A sliding log keeps the timestamps of allowed requests. When a new request arrives it drops the timestamps older than 60 seconds and counts what's left:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 162" role="img" aria-label="Sliding log at 1:01. The last 60 seconds, from 0:01 to 1:01, already hold five allowed requests, so the five requests between 1:01 and 1:09 are rejected.">
<rect x="76" y="36" width="360" height="60" class="hl" style="fill-opacity:.14;stroke-opacity:.5"/>
<line x1="436" y1="28" x2="436" y2="100" class="dedge dash"/>
<text x="436" y="22" class="dmono" text-anchor="middle">1:01</text>
<text x="86" y="54" class="nline">the last 60 seconds at 1:01</text>
<rect x="187.0" y="66" width="6" height="20" rx="1" class="bar ours"/>
<rect x="379.0" y="66" width="6" height="20" rx="1" class="bar ours"/>
<rect x="391.0" y="66" width="6" height="20" rx="1" class="bar ours"/>
<rect x="403.0" y="66" width="6" height="20" rx="1" class="bar ours"/>
<rect x="415.0" y="66" width="6" height="20" rx="1" class="bar ours"/>
<rect x="433.0" y="66" width="6" height="20" rx="1" class="shape"/>
<rect x="445.0" y="66" width="6" height="20" rx="1" class="shape"/>
<rect x="457.0" y="66" width="6" height="20" rx="1" class="shape"/>
<rect x="469.0" y="66" width="6" height="20" rx="1" class="shape"/>
<rect x="481.0" y="66" width="6" height="20" rx="1" class="shape"/>
<line x1="70" y1="96" x2="610" y2="96" class="grid"/>
<line x1="70" y1="96" x2="70" y2="100" class="grid"/>
<text x="70" y="112" class="tick" text-anchor="middle">0:00</text>
<line x1="250" y1="96" x2="250" y2="100" class="grid"/>
<text x="250" y="112" class="tick" text-anchor="middle">0:30</text>
<line x1="430" y1="96" x2="430" y2="100" class="grid"/>
<text x="430" y="112" class="tick" text-anchor="middle">1:00</text>
<line x1="610" y1="96" x2="610" y2="100" class="grid"/>
<text x="610" y="112" class="tick" text-anchor="middle">1:30</text>
<text x="70" y="136" class="dmono" style="white-space:pre">log at 1:01   0:20  0:52  0:54  0:56  0:58   full, so rejected</text>
<rect x="70" y="149" width="6" height="11" rx="1" class="bar ours"/><text x="82" y="158" class="tick">allowed</text><rect x="146" y="149" width="6" height="11" rx="1" class="shape"/><text x="158" y="158" class="tick">rejected</text>
</svg>
<figcaption>A sliding log. The shaded part is the last 60 seconds at 1:01. The 0:20 entry ages out at 1:20 and only then can another request get in.</figcaption>
</figure>

That's the right answer: five allowed, five rejected. The cost is memory. We store a timestamp for every request, and with a limit of 1,000 requests an hour and a million users, that's up to 8 GB of timestamps.

There's a cheaper middle ground. A sliding window counter keeps just two counts, this minute's and last minute's, and estimates the last 60 seconds from them. At 1:03 we're 3 seconds into the new minute, so the last 60 seconds include the final 57 seconds of the previous minute. If the previous minute's requests were spread evenly, 57/60 of them fall in that range:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 178" role="img" aria-label="Sliding window counter at 1:03. The previous minute counted five and the current one counts one. The last 60 seconds cover 57 of the previous minute's 60 seconds, so the estimate is five times 57 over 60 plus one, 5.75, and the request is rejected. At 1:01 the estimate was 4.92 and the request was allowed.">
<rect x="88" y="36" width="360" height="60" class="hl" style="fill-opacity:.14;stroke-opacity:.5"/>
<rect x="70" y="36" width="360" height="60" class="node" style="fill:none"/>
<rect x="430" y="36" width="180" height="60" class="node" style="fill:none"/>
<text x="98" y="54" class="nline">previous · 5</text>
<text x="460" y="54" class="nline">current · 1</text>
<line x1="448" y1="28" x2="448" y2="100" class="dedge dash"/>
<text x="448" y="22" class="dmono" text-anchor="middle">1:03</text>
<rect x="187.0" y="66" width="6" height="20" rx="1" class="bar ours"/>
<rect x="379.0" y="66" width="6" height="20" rx="1" class="bar ours"/>
<rect x="391.0" y="66" width="6" height="20" rx="1" class="bar ours"/>
<rect x="403.0" y="66" width="6" height="20" rx="1" class="bar ours"/>
<rect x="415.0" y="66" width="6" height="20" rx="1" class="bar ours"/>
<rect x="433.0" y="66" width="6" height="20" rx="1" class="bar ours"/>
<rect x="445.0" y="66" width="6" height="20" rx="1" class="shape"/>
<rect x="457.0" y="66" width="6" height="20" rx="1" class="shape"/>
<rect x="469.0" y="66" width="6" height="20" rx="1" class="shape"/>
<rect x="481.0" y="66" width="6" height="20" rx="1" class="shape"/>
<line x1="70" y1="96" x2="610" y2="96" class="grid"/>
<line x1="70" y1="96" x2="70" y2="100" class="grid"/>
<text x="70" y="112" class="tick" text-anchor="middle">0:00</text>
<line x1="250" y1="96" x2="250" y2="100" class="grid"/>
<text x="250" y="112" class="tick" text-anchor="middle">0:30</text>
<line x1="430" y1="96" x2="430" y2="100" class="grid"/>
<text x="430" y="112" class="tick" text-anchor="middle">1:00</text>
<line x1="610" y1="96" x2="610" y2="100" class="grid"/>
<text x="610" y="112" class="tick" text-anchor="middle">1:30</text>
<text x="70" y="136" class="dmono" style="white-space:pre">1:01   5 × 59/60 + 0 = 4.92   under 5, allowed</text>
<text x="70" y="154" class="dmono" style="white-space:pre">1:03   5 × 57/60 + 1 = 5.75   over 5, rejected</text>
<rect x="70" y="165" width="6" height="11" rx="1" class="bar ours"/><text x="82" y="174" class="tick">allowed</text><rect x="146" y="165" width="6" height="11" rx="1" class="shape"/><text x="158" y="174" class="tick">rejected</text>
</svg>
<figcaption>A sliding window counter at 1:03. The shaded part is the last 60 seconds, and the counter has to guess how many of the previous minute&#39;s requests fall inside it.</figcaption>
</figure>

Here the guess is off, because four of the previous minute's five requests came in its last eight seconds. So the counter underestimates at 1:01 and lets one extra request through. In practice the guess is close. Cloudflare checked it against 400 million requests and found 0.003% wrong decisions.

So the sliding log is exact and the counter is a good approximation. Are we done? Not quite. All three methods enforce one number, requests per minute, and one number can't say what we actually want. Say we want Alice to average 10 requests per second. A limit of 600 per minute does that, but it also lets her send all 600 in the same second, which is enough to overload a database. A limit of 10 per second prevents that, but then her app can't make the dozen requests it needs when it first opens. We want to control two things separately: how fast Alice can go on average, and how big a burst she can send at once.

## Stage 2 · The token bucket

Here's the idea. Give Alice a bucket of tokens. Every request takes one token out, and a request that finds the bucket empty is rejected. Tokens drip back in at a steady rate. The bucket has a maximum size, so once it's full, new tokens overflow and are lost.

Those two settings are exactly the two things we wanted. The drip rate is Alice's average speed. The bucket's size, called its capacity, is the biggest burst she can send, because that's how many tokens she can save up. Alice's real limit becomes a rate of 10 tokens per second and a capacity of 50.

Here's our test traffic again, with a bucket that holds 5 tokens and gains one every 12 seconds, which is 5 per minute:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 200" role="img" aria-label="Tokens in Alice's bucket over 90 seconds. It starts full at 5, drops to 4 at 0:20 and refills, then the first burst and the request at 1:01 drain it below one token. One more request gets through at 1:05 and the rest are rejected until the next whole token at 1:16.">
<line x1="70" y1="40" x2="610" y2="40" class="grid" style="stroke-dasharray:4 3"/>
<line x1="70" y1="112" x2="610" y2="112" class="dthin"/>
<line x1="70" y1="130" x2="610" y2="130" class="grid"/>
<text x="62" y="44" class="tick" text-anchor="end">5</text>
<text x="62" y="116" class="tick" text-anchor="end">1</text>
<text x="62" y="134" class="tick" text-anchor="end">0</text>
<text x="6" y="26" class="tick">tokens</text>
<text x="250" y="107" class="tick" text-anchor="middle">a whole token</text>
<polyline points="70.0,40.0 190.0,40.0 190.0,58.0 262.0,40.0 382.0,40.0 382.0,58.0 394.0,55.0 394.0,73.0 406.0,70.0 406.0,88.0 418.0,85.0 418.0,103.0 436.0,98.5 436.0,116.5 460.0,110.5 460.0,128.5 610.0,91.0" fill="none" style="stroke:var(--accent);stroke-width:2"/>
<text x="226" y="32" class="elab" text-anchor="middle">full</text>
<text x="370" y="83.19999999999999" class="elab" text-anchor="end">burst drains it</text>
<circle cx="526" cy="112" r="3" style="fill:var(--accent)"/>
<text x="532" y="124.6" class="elab">1:16</text>
<rect x="187.0" y="140" width="6" height="18" rx="1" class="bar ours"/>
<rect x="379.0" y="140" width="6" height="18" rx="1" class="bar ours"/>
<rect x="391.0" y="140" width="6" height="18" rx="1" class="bar ours"/>
<rect x="403.0" y="140" width="6" height="18" rx="1" class="bar ours"/>
<rect x="415.0" y="140" width="6" height="18" rx="1" class="bar ours"/>
<rect x="433.0" y="140" width="6" height="18" rx="1" class="bar ours"/>
<rect x="445.0" y="140" width="6" height="18" rx="1" class="shape"/>
<rect x="457.0" y="140" width="6" height="18" rx="1" class="bar ours"/>
<rect x="469.0" y="140" width="6" height="18" rx="1" class="shape"/>
<rect x="481.0" y="140" width="6" height="18" rx="1" class="shape"/>
<line x1="70" y1="162" x2="610" y2="162" class="grid"/>
<line x1="70" y1="162" x2="70" y2="166" class="grid"/>
<text x="70" y="178" class="tick" text-anchor="middle">0:00</text>
<line x1="250" y1="162" x2="250" y2="166" class="grid"/>
<text x="250" y="178" class="tick" text-anchor="middle">0:30</text>
<line x1="430" y1="162" x2="430" y2="166" class="grid"/>
<text x="430" y="178" class="tick" text-anchor="middle">1:00</text>
<line x1="610" y1="162" x2="610" y2="166" class="grid"/>
<text x="610" y="178" class="tick" text-anchor="middle">1:30</text>
<rect x="70" y="187" width="6" height="11" rx="1" class="bar ours"/><text x="82" y="196" class="tick">allowed</text><rect x="146" y="187" width="6" height="11" rx="1" class="shape"/><text x="158" y="196" class="tick">rejected</text>
</svg>
<figcaption>A token bucket with a capacity of 5 that gains a token every 12 seconds. A request needs a whole token, so while the line is under the dotted line requests are turned away.</figcaption>
</figure>

The bucket starts full. The request at 0:20 takes a token, and by 0:32 the bucket is full again. The first burst takes four tokens. By 1:01 the bucket has refilled to 1.75 tokens, enough for one request. After that it stays under one token most of the time, and only one more request gets through, at 1:05.

That's seven allowed, two more than the sliding log, and that's on purpose. The bucket doesn't look at any particular 60 seconds. It lets Alice spend what she saved and then holds her to the drip rate. Over a whole hour she can never send more than 5 + 300 requests: one full bucket, then 5 per minute.

How do we make the tokens drip? A timer for every user would mean millions of timers. The trick is that we don't need to add tokens until someone asks. Each bucket stores two numbers: how many tokens it had, and when it last checked. When a request arrives, the time since the last check multiplied by the rate tells us how many tokens dripped in meanwhile:

```python
class TokenBucket:
    def __init__(self, rate, capacity, clock=time.monotonic):
        self.rate, self.capacity, self.clock = rate, capacity, clock
        self.tokens = capacity
        self.last = clock()

    def refill(self):
        now = self.clock()
        earned = (now - self.last) * self.rate
        self.tokens = min(self.capacity, self.tokens + earned)
        self.last = now

    def allow(self):
        self.refill()
        if self.tokens >= 1:
            self.tokens -= 1
            return True
        return False
```

`refill` does all the dripping, and `min` makes the bucket overflow at its capacity. A user who stops sending requests costs nothing, because nothing runs until their next request. The [KV store](@/systems/kv-store.md#stage-2-keys-that-expire) expired keys the same way: instead of doing the work on a timer, do it when someone looks.

A close relative, the leaky bucket, puts requests in a queue and lets them out at a steady rate instead of rejecting them. That's useful when calling a service that needs an even flow. In front of an API it's worse, because queued requests hold connections open and clients time out while they wait. It's better to say no right away and say when to come back.

Here are all four methods on the same traffic:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 166" role="img" aria-label="The same ten requests through four methods. The fixed window allows all ten, the sliding log five, the sliding window counter six and the token bucket seven.">
<text x="0" y="27" class="dmono">fixed window</text>
<line x1="220" y1="23" x2="515" y2="23" class="grid"/>
<rect x="253.0" y="14" width="6" height="18" rx="1" class="bar ours"/>
<rect x="419.4" y="14" width="6" height="18" rx="1" class="bar ours"/>
<rect x="429.8" y="14" width="6" height="18" rx="1" class="bar ours"/>
<rect x="440.2" y="14" width="6" height="18" rx="1" class="bar ours"/>
<rect x="450.6" y="14" width="6" height="18" rx="1" class="bar ours"/>
<rect x="466.2" y="14" width="6" height="18" rx="1" class="bar ours"/>
<rect x="476.6" y="14" width="6" height="18" rx="1" class="bar ours"/>
<rect x="487.0" y="14" width="6" height="18" rx="1" class="bar ours"/>
<rect x="497.4" y="14" width="6" height="18" rx="1" class="bar ours"/>
<rect x="507.8" y="14" width="6" height="18" rx="1" class="bar ours"/>
<text x="636" y="27" class="tick" text-anchor="end">10 of 10 allowed</text>
<text x="0" y="61" class="dmono">sliding log</text>
<line x1="220" y1="57" x2="515" y2="57" class="grid"/>
<rect x="253.0" y="48" width="6" height="18" rx="1" class="bar ours"/>
<rect x="419.4" y="48" width="6" height="18" rx="1" class="bar ours"/>
<rect x="429.8" y="48" width="6" height="18" rx="1" class="bar ours"/>
<rect x="440.2" y="48" width="6" height="18" rx="1" class="bar ours"/>
<rect x="450.6" y="48" width="6" height="18" rx="1" class="bar ours"/>
<rect x="466.2" y="48" width="6" height="18" rx="1" class="shape"/>
<rect x="476.6" y="48" width="6" height="18" rx="1" class="shape"/>
<rect x="487.0" y="48" width="6" height="18" rx="1" class="shape"/>
<rect x="497.4" y="48" width="6" height="18" rx="1" class="shape"/>
<rect x="507.8" y="48" width="6" height="18" rx="1" class="shape"/>
<text x="636" y="61" class="tick" text-anchor="end">5 of 10 allowed</text>
<text x="0" y="95" class="dmono">sliding window counter</text>
<line x1="220" y1="91" x2="515" y2="91" class="grid"/>
<rect x="253.0" y="82" width="6" height="18" rx="1" class="bar ours"/>
<rect x="419.4" y="82" width="6" height="18" rx="1" class="bar ours"/>
<rect x="429.8" y="82" width="6" height="18" rx="1" class="bar ours"/>
<rect x="440.2" y="82" width="6" height="18" rx="1" class="bar ours"/>
<rect x="450.6" y="82" width="6" height="18" rx="1" class="bar ours"/>
<rect x="466.2" y="82" width="6" height="18" rx="1" class="bar ours"/>
<rect x="476.6" y="82" width="6" height="18" rx="1" class="shape"/>
<rect x="487.0" y="82" width="6" height="18" rx="1" class="shape"/>
<rect x="497.4" y="82" width="6" height="18" rx="1" class="shape"/>
<rect x="507.8" y="82" width="6" height="18" rx="1" class="shape"/>
<text x="636" y="95" class="tick" text-anchor="end">6 of 10 allowed</text>
<text x="0" y="129" class="dmono">token bucket</text>
<line x1="220" y1="125" x2="515" y2="125" class="grid"/>
<rect x="253.0" y="116" width="6" height="18" rx="1" class="bar ours"/>
<rect x="419.4" y="116" width="6" height="18" rx="1" class="bar ours"/>
<rect x="429.8" y="116" width="6" height="18" rx="1" class="bar ours"/>
<rect x="440.2" y="116" width="6" height="18" rx="1" class="bar ours"/>
<rect x="450.6" y="116" width="6" height="18" rx="1" class="bar ours"/>
<rect x="466.2" y="116" width="6" height="18" rx="1" class="bar ours"/>
<rect x="476.6" y="116" width="6" height="18" rx="1" class="shape"/>
<rect x="487.0" y="116" width="6" height="18" rx="1" class="bar ours"/>
<rect x="497.4" y="116" width="6" height="18" rx="1" class="shape"/>
<rect x="507.8" y="116" width="6" height="18" rx="1" class="shape"/>
<text x="636" y="129" class="tick" text-anchor="end">7 of 10 allowed</text>
<text x="256.0" y="160" class="tick" text-anchor="middle">0:20</text>
<text x="464.0" y="160" class="tick" text-anchor="middle">1:00</text>
<rect x="0" y="151" width="6" height="11" rx="1" class="bar ours"/><text x="12" y="160" class="tick">allowed</text><rect x="76" y="151" width="6" height="11" rx="1" class="shape"/><text x="88" y="160" class="tick">rejected</text>
</svg>
<figcaption>The same ten requests through all four methods.</figcaption>
</figure>

From now on, every limit is a token bucket.

## Stage 3 · More than one limit

One bucket per user isn't enough. Creating an issue costs the service far more than reading one, because it writes to a database and sends notifications, so it gets a tighter limit: 1 per second, with bursts of 5. GitHub does something similar with its limits on creating content. And requests from people who aren't signed in can only be limited by their IP address. When Alice's app creates an issue from her office network, that one request should count against three buckets:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 206" role="img" aria-label="One request, POST /issues from Alice at IP 203.0.113.7, needs a token from three buckets: user alice at 10 per second up to 50, create-issue alice at 1 per second up to 5, and the IP at 100 per second up to 500.">
<defs><marker id="rr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="78" width="190" height="50" class="node"/>
<text x="95" y="99" class="ntitle sm" text-anchor="middle">POST /issues</text>
<text x="95" y="116" class="nline sm" text-anchor="middle">Alice from 203.0.113.7</text>
<line x1="192" y1="96" x2="376" y2="36" class="dedge" marker-end="url(#rr)"/>
<line x1="192" y1="103" x2="376" y2="103" class="dedge" marker-end="url(#rr)"/>
<line x1="192" y1="110" x2="376" y2="170" class="dedge" marker-end="url(#rr)"/>
<text x="286" y="96" class="elab" text-anchor="middle">a token from each</text>
<rect x="380" y="12" width="250" height="46" class="node store"/><text x="505" y="32" class="ntitle sm" text-anchor="middle">user · alice</text><text x="505" y="49" class="nline sm" text-anchor="middle">10 per second, up to 50</text>
<rect x="380" y="80" width="250" height="46" class="node store"/><text x="505" y="100" class="ntitle sm" text-anchor="middle">create-issue · alice</text><text x="505" y="117" class="nline sm" text-anchor="middle">1 per second, up to 5</text>
<rect x="380" y="148" width="250" height="46" class="node store"/><text x="505" y="168" class="ntitle sm" text-anchor="middle">ip · 203.0.113.7</text><text x="505" y="185" class="nline sm" text-anchor="middle">100 per second, up to 500</text>
</svg>
<figcaption>One request to create an issue answers to three rules, so it needs a token from three buckets. Each rule keeps a separate bucket for every key it sees.</figcaption>
</figure>

How does the limiter know the request is from Alice? From the request itself. Her app sends an API key with every request, a secret string that identifies her account. A request without one only tells us its IP address.

Each limit is a rule: a rate, a capacity, and a function that picks a key out of the request. The key decides which bucket the request uses. The user rule's key is the user id, so every user gets their own bucket:

```python
@dataclass
class Rule:
    name: str
    rate: float       # tokens per second
    capacity: float   # biggest burst
    key: Callable     # request -> key, or None if it doesn't apply

def creates_issue(r):
    return r.method == "POST" and r.path.endswith("/issues")

rules = [
    Rule("user", 10, 50, lambda r: r.user),
    Rule("create-issue", 1, 5,
         lambda r: r.user if creates_issue(r) else None),
    Rule("ip", 100, 500, lambda r: r.ip),
]
```

The create-issue rule returns `None` for any request that isn't creating an issue, which means the rule doesn't apply to it.

Checking three buckets has a catch. If we take a token from Alice's user bucket and then find her create-issue bucket empty, we've charged her for a request we're about to reject. So we check first and spend second: refill every bucket, check that they all have a token, and only then take one from each:

```python
class RateLimiter:
    def __init__(self, rules, clock=time.monotonic):
        self.rules, self.clock = rules, clock
        self.buckets = {}   # (rule name, key) -> TokenBucket

    def check(self, request):
        buckets = [self.bucket(rule, key) for rule in self.rules
                   if (key := rule.key(request)) is not None]
        for b in buckets:
            b.refill()
        if all(b.tokens >= 1 for b in buckets):
            for b in buckets:
                b.tokens -= 1
            return True, 0.0
        # wait until the emptiest bucket earns a whole token
        return False, max((1 - b.tokens) / b.rate for b in buckets)

    def bucket(self, rule, key):
        if (rule.name, key) not in self.buckets:
            self.buckets[rule.name, key] = TokenBucket(
                rule.rate, rule.capacity, self.clock)
        return self.buckets[rule.name, key]
```

When a request is rejected, `check` also says how long to wait. That goes back to the client. Say Alice's app creates six issues in a row. The first five empty her create-issue bucket, and the sixth gets this response:

```text
HTTP/1.1 429 Too Many Requests
Retry-After: 1
```

429 is the HTTP status for too many requests. `Retry-After` tells Alice's app to try again in 1 second, which is how long her create-issue bucket takes to earn a token back. Many APIs also send headers like `X-RateLimit-Remaining` on every response, so a client can slow down before it's rejected.

One more problem. The `buckets` dict gets an entry for every user and IP we've ever seen, and it only grows. But notice that a bucket left alone long enough fills up, and a full bucket behaves exactly like a brand new one. So a bucket that's been idle for capacity / rate seconds can be deleted without changing any answer. That's 5 seconds for Alice's user bucket. A background thread that sweeps out idle buckets keeps the dict small.

## Stage 4 · Many threads

So far we've assumed one request at a time. A real server handles hundreds at once, on different threads. Say Alice's bucket has one token left and two of her requests arrive at the same moment. Both threads read 1 token, both decide there's enough, and both write back 0. Two requests got through on one token.

The usual fix is a lock, which lets only one thread at a time touch a bucket. One lock for the whole limiter would work, but every request on the server would wait in a single line, even requests for different buckets. Instead we make 64 locks and hash each bucket to one of them. Two requests only wait for each other if their buckets share a lock. This is called lock striping, and the [LRU cache](@/systems/lru-cache.md#stage-3-many-threads) used the same idea. A request touches up to three buckets, so it may need up to three locks:

```python
class ConcurrentRateLimiter(RateLimiter):
    def __init__(self, rules, stripes=64, clock=time.monotonic):
        super().__init__(rules, clock)
        self.locks = [threading.Lock() for _ in range(stripes)]

    def check(self, request):
        ids = sorted({hash((rule.name, key)) % len(self.locks)
                      for rule in self.rules
                      if (key := rule.key(request)) is not None})
        for i in ids:
            self.locks[i].acquire()
        try:
            return super().check(request)
        finally:
            for i in ids:
                self.locks[i].release()
```

Two details matter here. First, the locks are always taken in sorted order. If one thread held lock 3 and waited for lock 7 while another held lock 7 and waited for lock 3, both would wait forever. That's called a deadlock, and taking locks in the same order everywhere makes it impossible. Second, the lock numbers go into a set, because two buckets can hash to the same lock, and a thread that takes the same lock twice waits on itself forever.

Keep this pattern in mind: hash each bucket to one of a fixed set of owners, and take everything a request needs before changing anything. It comes back at a much bigger scale in stage 6.

## Stage 5 · Many servers

One server can't handle a million requests per second, so we run many, with a load balancer spreading requests across them. Now the limiter breaks again. If each server keeps its own buckets, each one only sees some of Alice's requests. With ten servers she gets ten buckets, and her limit is effectively 100 per second instead of 10.

This is the central problem of the whole design. Data a server keeps in its own memory is fast and always there, but it only knows what that server saw. Data kept somewhere every server can reach knows everything, but every read is a trip over the network, and the network can fail. Alice's buckets have to be shared.

First, where does the limiter run? Requests to an API usually pass through an API gateway first, a server that checks the API key and forwards the request to an app server. If the limiter runs in the gateway, rejected requests never reach the app servers at all:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 160" role="img" aria-label="Requests go from clients to the API gateway, where the rate limiter runs. Allowed requests go on to the app servers and rejected ones get a 429 back.">
<defs><marker id="rp" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="60" width="100" height="40" class="node"/><text x="50" y="85" class="dmono" text-anchor="middle">clients</text>
<rect x="180" y="44" width="170" height="72" class="node store"/>
<text x="265" y="74" class="ntitle sm" text-anchor="middle">API gateway</text>
<text x="265" y="94" class="nline sm" text-anchor="middle">rate limiter runs here</text>
<rect x="470" y="20" width="150" height="36" class="node"/><text x="545" y="43" class="dmono" text-anchor="middle">app servers</text>
<line x1="102" y1="80" x2="176" y2="80" class="dedge" marker-end="url(#rp)"/>
<line x1="352" y1="66" x2="466" y2="40" class="dedge" marker-end="url(#rp)"/>
<text x="400" y="40" class="elab" text-anchor="middle">allowed</text>
<line x1="352" y1="100" x2="466" y2="128" class="dedge dash" marker-end="url(#rp)"/>
<text x="474" y="134" class="elab">429 back to the client</text>
</svg>
<figcaption>The limiter runs in the gateway, so a rejected request never reaches an app server.</figcaption>
</figure>

For the shared buckets we'll use Redis, an in-memory database that every gateway can talk to. Redis runs one command at a time, so two commands never overlap, and each one takes well under a millisecond. Each bucket becomes a Redis hash, which is a key holding a few named fields. Ours are `tokens` and `last`.

But the race from stage 4 is back. A gateway reads Alice's bucket, works out the new token count, and writes it back. That's two commands, and another gateway's commands can run in between. Two requests spend one token again, this time from different machines.

Redis's answer is a Lua script. A script runs inside Redis from start to finish, with no other command in between. So we move the whole check into a script, with the same check-then-spend logic as `RateLimiter.check`:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 180" role="img" aria-label="Three gateways each send the token bucket script to one Redis, which runs it atomically.">
<defs><marker id="rl4" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="16" width="130" height="34" class="node"/><text x="65" y="37" class="dmono" text-anchor="middle">gateway 1</text>
<rect x="0" y="72" width="130" height="34" class="node"/><text x="65" y="93" class="dmono" text-anchor="middle">gateway 2</text>
<rect x="0" y="128" width="130" height="34" class="node"/><text x="65" y="149" class="dmono" text-anchor="middle">gateway 3</text>
<path d="M480,50 L480,120 A50,9 0 0 0 580,120 L580,50" class="shape"/><ellipse cx="530" cy="50" rx="50" ry="9" class="shape"/>
<text x="530" y="92" class="dmono" text-anchor="middle">Redis</text>
<line x1="132" y1="33" x2="474" y2="74" class="dedge" marker-end="url(#rl4)"/>
<line x1="132" y1="89" x2="474" y2="89" class="dedge" marker-end="url(#rl4)"/>
<line x1="132" y1="145" x2="474" y2="104" class="dedge" marker-end="url(#rl4)"/>
<text x="300" y="80" class="dmono" text-anchor="middle">EVAL token_bucket.lua</text>
<text x="530" y="150" class="elab" text-anchor="middle">one script at a time</text>
</svg>
<figcaption>Every gateway asks the same Redis. The script reads, refills and spends tokens in one step, so two gateways can never spend the same token.</figcaption>
</figure>

```lua
-- KEYS: bucket keys. ARGV: rate and capacity for each key.
local t = redis.call("TIME")
local now = t[1] + t[2] / 1e6
local tokens, ok, wait = {}, true, 0
for i, key in ipairs(KEYS) do
  local rate, cap = tonumber(ARGV[2*i-1]), tonumber(ARGV[2*i])
  local b = redis.call("HMGET", key, "tokens", "last")
  local n, last = tonumber(b[1]) or cap, tonumber(b[2]) or now
  tokens[i] = math.min(cap, n + (now - last) * rate)
  if tokens[i] < 1 then
    ok, wait = false, math.max(wait, (1 - tokens[i]) / rate)
  end
end
for i, key in ipairs(KEYS) do
  local rate, cap = tonumber(ARGV[2*i-1]), tonumber(ARGV[2*i])
  if ok then tokens[i] = tokens[i] - 1 end
  redis.call("HSET", key, "tokens", tokens[i], "last", now)
  redis.call("PEXPIRE", key, math.ceil(cap / rate * 1000))
end
return {ok and 1 or 0, math.ceil(wait * 1000)}
```

The first loop refills and checks every bucket. The second spends a token from each, but only if all of them had one. Three things are new compared to the Python version. The time comes from Redis's clock (`TIME`) instead of each gateway's, because gateway clocks drift apart and one running fast would hand out extra tokens. `PEXPIRE` tells Redis to delete a bucket after capacity / rate seconds without use, which is the idle-bucket cleanup from stage 3 for free. And the rates and capacities arrive as arguments on every call instead of being stored in Redis, which will matter in stage 8.

The script returns whether the request is allowed and how many milliseconds to wait if not. Each gateway loads the script into Redis once and from then on calls it by its hash with `EVALSHA`, so the script's text isn't sent with every request.

## Stage 6 · A million requests per second

Can one Redis keep up? A million requests per second means at least a million script calls per second, and a single Redis runs somewhere around 50,000 to 100,000 short scripts per second. We're 10 to 20 times short. The buckets need to be split across many Redis servers, each holding a slice. Each slice is called a shard.

Redis Cluster does the splitting. It hashes every key to one of 16,384 slots, and each server owns a range of slots. Gateways know which server owns which slot and send each call straight there.

This is lock striping again, one level up. In stage 4 each bucket hashed to one of 64 locks, and here each bucket hashes to one of 16,384 slots. The second half of the pattern comes back too. In stage 4 a request took every lock it needed before touching anything. Here a script can only touch keys on one server, so Alice's buckets have to live together. Redis Cluster lets us arrange that: if a key contains braces, only the part inside the braces is hashed. So `rl:{alice}:user` and `rl:{alice}:create-issue` always land on the same server, and one script call handles both:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 210" role="img" aria-label="Gateways hash each bucket key to a slot. Each slot belongs to one of three shards, so all of Alice's buckets live on shard 1, Bob's on shard 2 and Carol's on shard 3. Each shard has a replica.">
<defs><marker id="rs" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="14" width="110" height="34" class="node"/><text x="55" y="35" class="dmono" text-anchor="middle">gateway 1</text>
<rect x="0" y="70" width="110" height="34" class="node"/><text x="55" y="91" class="dmono" text-anchor="middle">gateway 2</text>
<rect x="0" y="126" width="110" height="34" class="node"/><text x="55" y="147" class="dmono" text-anchor="middle">gateway 3</text>
<rect x="190" y="70" width="150" height="34" class="node design"/><text x="265" y="91" class="dmono" text-anchor="middle">CRC16(tag) % 16384</text>
<line x1="112" y1="31" x2="186" y2="80" class="dedge"/>
<line x1="112" y1="87" x2="186" y2="87" class="dedge"/>
<line x1="112" y1="143" x2="186" y2="94" class="dedge"/>
<line x1="342" y1="80" x2="416" y2="36" class="dedge" marker-end="url(#rs)"/>
<line x1="342" y1="87" x2="416" y2="106" class="dedge" marker-end="url(#rs)"/>
<line x1="342" y1="94" x2="416" y2="176" class="dedge" marker-end="url(#rs)"/>
<rect x="420" y="14" width="120" height="44" class="node"/><text x="480" y="33" class="ntitle sm" text-anchor="middle">shard 1</text><text x="480" y="49" class="nline sm" text-anchor="middle">rl:{alice}:…</text>
<rect x="560" y="20" width="76" height="32" class="node design"/><text x="598" y="40" class="nline sm" text-anchor="middle">replica</text>
<line x1="542" y1="36" x2="558" y2="36" class="dedge dash"/>
<rect x="420" y="84" width="120" height="44" class="node"/><text x="480" y="103" class="ntitle sm" text-anchor="middle">shard 2</text><text x="480" y="119" class="nline sm" text-anchor="middle">rl:{bob}:…</text>
<rect x="560" y="90" width="76" height="32" class="node design"/><text x="598" y="110" class="nline sm" text-anchor="middle">replica</text>
<line x1="542" y1="106" x2="558" y2="106" class="dedge dash"/>
<rect x="420" y="154" width="120" height="44" class="node"/><text x="480" y="173" class="ntitle sm" text-anchor="middle">shard 3</text><text x="480" y="189" class="nline sm" text-anchor="middle">rl:{carol}:…</text>
<rect x="560" y="160" width="76" height="32" class="node design"/><text x="598" y="180" class="nline sm" text-anchor="middle">replica</text>
<line x1="542" y1="176" x2="558" y2="176" class="dedge dash"/>
<text x="265" y="130" class="elab" text-anchor="middle">same tag, same shard</text>
</svg>
<figcaption>Redis Cluster hashes the part of the key in braces to one of 16,384 slots, and each shard owns a range of slots. Every bucket for Alice lands on the same shard.</figcaption>
</figure>

Her IP bucket, `rl:{203.0.113.7}:ip`, will usually be on a different server, so this request costs two script calls, sent in parallel. The two calls aren't one atomic step, so a request rejected by the IP bucket may still have spent one of Alice's tokens. That's the kind of small error we said we'd accept. At two calls per request we need two million calls per second, which works out to 20 to 40 shards.

Memory isn't a problem. A bucket is about 100 bytes, and idle buckets expire. Even if all 100 million daily users had a live bucket at the same moment, that's 10 GB across the whole cluster.

One kind of limit can't be split. Say we also want a global cap of 800,000 requests per second, to protect the whole API. That's a single bucket that every request touches, so every request goes to the one server that owns it. A key like that is called a hot key, and more shards don't help, because one key can't be split. The fix is to go back to local state. With 50 gateways, each one enforces 16,000 per second in its own memory. The total is only roughly 800,000, which is fine for a safety cap.

What about latency? A Redis call inside one data centre takes a fraction of a millisecond, as long as gateways keep connections open instead of opening a new one for every request. Across the world it's different: Tokyo to Virginia is about 150 milliseconds. So each region gets its own Redis cluster, and Alice's limit is enforced per region. If she somehow uses two regions at once she gets double, which almost never matters.

## Stage 7 · When things break

Now the shard holding `{alice}` dies. The gateway has no bucket to check. It can let the request through, which is called failing open, or reject it, which is called failing closed. Rejecting everyone because the limiter broke is usually worse than the problem the limiter prevents, so most limits fail open. Login attempts are the exception, because a broken limiter there invites password guessing.

Failing open has a catch. Redis is most likely to break during a huge traffic spike, which is exactly when the app servers need protecting. A better option is the trick from the global cap: fall back to local state. Each gateway switches to an in-memory bucket with Alice's limit divided by the number of gateways. Limits become approximate, but floods are still stopped. To make dead shards rare, each shard also has a replica, a copy that takes over when it dies. The copy can be a few writes behind, which only means a few users get a few extra tokens.

The other way things break is a client that won't stop. Say Alice's API key leaks and someone sends 20,000 requests per second with it. Almost all of them are rejected, but every rejection still runs a script on Alice's shard and slows it down for every other user there. So each gateway keeps a deny list in memory. When Redis says a bucket needs 1 second to earn a token, the gateway rejects requests for that bucket by itself for that second, without asking Redis. The flood now costs Redis about one call per gateway per second. The deny list holds buckets, not users, so running out of create-issue tokens doesn't block Alice's reads.

Clients that hit their limits over and over can be blocked for longer. Real attacks from thousands of addresses are handled before any of this, by DDoS protection like Cloudflare in front of the gateways. And someone should get paged when gateways fall back to local limits, because while they do, every limit is approximate.

## Stage 8 · Changing limits without a deploy

Alice upgrades to a paid plan, and her limit should go from 10 to 100 requests per second right now, not at the next deploy. So rules live in a database, and every gateway keeps a copy in memory, because reading the database on every request would be far too slow.

How does a change reach every gateway? Gateways can poll, fetching all the rules every 30 seconds. That's simple, and a gateway that misses an update gets it next time, but a change can take 30 seconds to arrive. Or the rules service can push each change the moment it happens. That's fast, but a gateway that was disconnected at that moment never hears about it. Doing both gives fast updates, with polling as a safety net.

Alice's existing bucket doesn't need to change at all. Redis only stores her token count and a timestamp, and the rate and capacity arrive with every script call. Her next request simply refills at the new rate.

A new rule can also start in shadow mode, where the gateway records what the rule would reject but lets everything through. Once the numbers look right, the rule is switched on.

## The whole design

Here's Alice's request to create an issue going through everything:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 250" role="img" aria-label="The full design. Clients reach the API gateway, which holds a rules cache, a deny list and the token bucket check. Allowed requests go to app servers. The gateway runs the token bucket script on the Redis cluster. A rules service pushes changes to the gateway, with a poll as backup.">
<defs><marker id="rf" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="96" width="90" height="38" class="node"/><text x="45" y="120" class="dmono" text-anchor="middle">clients</text>
<rect x="150" y="60" width="200" height="110" class="node store"/>
<text x="250" y="82" class="ntitle sm" text-anchor="middle">API gateway</text>
<rect x="166" y="94" width="168" height="20" class="node design"/><text x="250" y="108" class="nline sm" text-anchor="middle">rules cache</text>
<rect x="166" y="118" width="168" height="20" class="node design"/><text x="250" y="132" class="nline sm" text-anchor="middle">deny list</text>
<rect x="166" y="142" width="168" height="20" class="node design"/><text x="250" y="156" class="nline sm" text-anchor="middle">token bucket check</text>
<rect x="480" y="20" width="150" height="36" class="node"/><text x="555" y="43" class="dmono" text-anchor="middle">app servers</text>
<path d="M485.0,112 L485.0,168 A70.0,8 0 0 0 625.0,168 L625.0,112" class="shape"/><ellipse cx="555" cy="112" rx="70.0" ry="8" class="shape"/><text x="555" y="150.0" class="dmono" text-anchor="middle">Redis cluster</text>
<rect x="150" y="206" width="200" height="36" class="node"/><text x="250" y="229" class="dmono" text-anchor="middle">rules service</text>
<line x1="92" y1="115" x2="146" y2="115" class="dedge" marker-end="url(#rf)"/>
<line x1="352" y1="76" x2="476" y2="42" class="dedge" marker-end="url(#rf)"/>
<text x="404" y="50" class="elab" text-anchor="middle">allowed</text>
<line x1="352" y1="146" x2="482" y2="146" class="dedge" marker-end="url(#rf)" marker-start="url(#rf)"/>
<text x="417" y="138" class="elab" text-anchor="middle">EVALSHA</text>
<line x1="250" y1="204" x2="250" y2="174" class="dedge" marker-end="url(#rf)"/>
<text x="262" y="194" class="elab">push, with a poll as backup</text>
</svg>
<figcaption>The whole limiter. Rules and the deny list live in each gateway&#39;s memory, and the only network calls on a request are script calls to the shards that own its buckets.</figcaption>
</figure>

The gateway already has the rules in memory, so it knows this request needs Alice's user bucket, her create-issue bucket and her office's IP bucket. None of them is on its deny list, so it sends two scripts in parallel, one to Alice's shard and one to the IP's shard. Both say yes, and the request goes on to an app server. The whole check took well under a millisecond.

Notice the pattern. Only Alice's buckets are shared, because only they need to be close to exact. Everything else, the rules, the deny list, the global cap and the fallback buckets, lives in each gateway's memory and is allowed to be slightly wrong. Most of the design was deciding which side of that line each piece goes on.

## Stage 9 · Retries with backoff

Now let's switch sides and look at Alice's app. Its sixth new issue just got a 429. What should it do? Many errors are temporary: a 429 means wait, a 503 means the server is briefly overloaded, and a timeout might just be a lost packet. Retrying makes sense. Retrying immediately doesn't.

Picture a service that hiccups for a second, and a thousand clients all get an error at the same moment. If they all retry immediately, they hit it again just as it's recovering. If they all wait exactly one second, the same wave arrives one second later. They need to wait longer each time, and they need to not all wait the same amount.

Exponential backoff handles the first part: double the wait after each failure, so 1 second, then 2, then 4. Jitter handles the second: wait a random time between zero and that number, so clients that failed together spread out. Together this is called full jitter:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 190" role="img" aria-label="Retry delays with full jitter. Retry 1 waits a random time between 0 and 1 second, retry 2 between 0 and 2, retry 3 between 0 and 4, retry 4 between 0 and 8. The picks shown are 0.6, 1.3, 0.9 and 5.2 seconds.">
<text x="0" y="40" class="dmono">retry 1</text>
<rect x="100" y="28" width="55" height="16" rx="2" class="bar"/>
<rect x="131.0" y="25" width="4" height="22" class="bar ours"/>
<text x="163" y="40" class="tick">0 to 1 s</text>
<text x="0" y="78" class="dmono">retry 2</text>
<rect x="100" y="66" width="110" height="16" rx="2" class="bar"/>
<rect x="169.5" y="63" width="4" height="22" class="bar ours"/>
<text x="218" y="78" class="tick">0 to 2 s</text>
<text x="0" y="116" class="dmono">retry 3</text>
<rect x="100" y="104" width="220" height="16" rx="2" class="bar"/>
<rect x="147.5" y="101" width="4" height="22" class="bar ours"/>
<text x="328" y="116" class="tick">0 to 4 s</text>
<text x="0" y="154" class="dmono">retry 4</text>
<rect x="100" y="142" width="440" height="16" rx="2" class="bar"/>
<rect x="384.0" y="139" width="4" height="22" class="bar ours"/>
<text x="548" y="154" class="tick">0 to 8 s</text>
<line x1="100" y1="178" x2="540" y2="178" class="grid"/>
<text x="100" y="174" class="tick" text-anchor="middle">0</text>
<text x="540" y="174" class="tick" text-anchor="middle">8 s</text>
</svg>
<figcaption>Full jitter. The range doubles with each retry and the actual wait, the dark mark, is a random point in it.</figcaption>
</figure>

```python
class RetryableError(Exception):
    # raised by the HTTP client on a 429, a 503 or a timeout
    def __init__(self, retry_after=None):
        self.retry_after = retry_after   # from Retry-After, if sent

def call_with_retries(fn, attempts=5, base=1.0, cap=30.0):
    for attempt in range(attempts):
        try:
            return fn()
        except RetryableError as e:
            if attempt == attempts - 1:
                raise
            backoff = min(cap, base * 2 ** attempt)
            time.sleep(e.retry_after or random.uniform(0, backoff))
```

If the server sent `Retry-After`, the client uses it instead of guessing. For Alice that's 1 second, worked out from her real bucket.

Two rules keep retries safe. Only retry errors that can go away: a 400 means the request itself is wrong, and it will fail every time. And only retry requests that are safe to repeat. Retrying a read is fine. Retrying a payment whose response got lost might charge someone twice, unless the API lets the client attach an id that makes repeats harmless, called an idempotency key.

## Stage 10 · A circuit breaker

Retries assume the failure is short. If the service is down for minutes, every request waits for a timeout, retries, and fails anyway, and the retries keep hitting a service that's trying to come back. At some point the client should just stop calling for a while.

A circuit breaker does that. It wraps every call to one service and has three states:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 228" role="img" aria-label="Circuit breaker states. Closed goes to open when failures reach the threshold. Open goes to half-open when the cooldown passes. Half-open goes to closed when the probe succeeds and back to open when it fails.">
<defs><marker id="rl6" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="30" y="40" width="150" height="50" rx="14" class="node store"/>
<text x="105" y="62" class="ntitle sm" text-anchor="middle">closed</text><text x="105" y="79" class="nline sm" text-anchor="middle">calls go through</text>
<rect x="460" y="40" width="150" height="50" rx="14" class="node"/>
<text x="535" y="62" class="ntitle sm" text-anchor="middle">open</text><text x="535" y="79" class="nline sm" text-anchor="middle">calls fail fast</text>
<rect x="245" y="150" width="150" height="50" rx="14" class="node design"/>
<text x="320" y="172" class="ntitle sm" text-anchor="middle">half-open</text><text x="320" y="189" class="nline sm" text-anchor="middle">one probe call</text>
<line x1="182" y1="58" x2="456" y2="58" class="dedge" marker-end="url(#rl6)"/>
<text x="320" y="50" class="elab" text-anchor="middle">failures reach the threshold</text>
<path d="M510,92 C510,150 450,170 399,172" class="dedge" marker-end="url(#rl6)"/>
<text x="492" y="128" class="elab" text-anchor="end">cooldown passes</text>
<path d="M399,190 C500,205 575,160 575,94" class="dedge dash" marker-end="url(#rl6)"/>
<text x="510" y="222" class="elab" text-anchor="middle">probe fails</text>
<path d="M243,175 C150,175 105,140 105,94" class="dedge" marker-end="url(#rl6)"/>
<text x="98" y="142" class="elab" text-anchor="end">probe succeeds</text>
</svg>
<figcaption>The three states of a circuit breaker. Only half-open lets a single test call decide which way to go.</figcaption>
</figure>

Closed is normal: calls go through, and the breaker counts failures in a row. After 5 failures it opens. While it's open, every call fails instantly without touching the network. After a 30-second cooldown it goes half-open and lets one probe call through. If the probe works, the breaker closes. If it fails, the breaker opens for another cooldown.

```python
class CircuitOpen(Exception):
    pass

class CircuitBreaker:
    def __init__(self, threshold=5, cooldown=30.0,
                 clock=time.monotonic):
        self.threshold, self.cooldown = threshold, cooldown
        self.clock = clock
        self.state, self.failures = "closed", 0
        self.opened_at = 0.0

    def call(self, fn):
        if self.state == "open":
            if self.clock() - self.opened_at < self.cooldown:
                raise CircuitOpen()
            self.state = "half_open"    # let one probe through
        try:
            result = fn()
        except Exception:
            self.failures += 1
            probe_failed = self.state == "half_open"
            if probe_failed or self.failures >= self.threshold:
                self.state, self.opened_at = "open", self.clock()
            raise
        self.state, self.failures = "closed", 0
        return result
```

The point is failing fast. Instead of waiting 30 seconds for a timeout, the app gets an error in microseconds and can show cached data or a simpler page, and the service gets room to recover.

The breaker goes inside the retry loop. `CircuitOpen` isn't a `RetryableError`, so once the breaker opens, the loop gives up right away instead of retrying against a service it knows is down. Real breakers usually open on the failure rate over a recent window rather than failures in a row, and with many threads, only one thread should get to send the probe.

The rate limiter was a service protecting itself from its clients. The circuit breaker is the same idea from the other side: a client choosing to back off before it's told to.

## What we left out

Monthly quotas, like 10,000 calls on a free plan, need durable storage instead of buckets that expire, so they're usually part of a separate billing system. Limits on how many requests can run at once protect a service better when some requests are far more expensive than others. And real attacks are handled at the edge, before requests reach any of this.

## Further reading

- [Scaling your API with rate limiters](https://stripe.com/blog/rate-limiters), Stripe. The four limiters Stripe runs in production, with token buckets in Redis.
- [Counting things, a lot of different things](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/), Cloudflare. The sliding window counter at Cloudflare's scale, and where the 0.003% comes from.
- [Rate limits for the REST API](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api), GitHub. A real API's limits and response headers.
- [Redis Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/). Hash slots, hash tags and failover.
- [Exponential backoff and jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/), Marc Brooker. A simulation showing why full jitter works best.
- [CircuitBreaker](https://martinfowler.com/bliki/CircuitBreaker.html), Martin Fowler. The short original description of the pattern.
- [concurrency-limits](https://github.com/Netflix/concurrency-limits), Netflix. Limits on requests in flight that adjust themselves.
