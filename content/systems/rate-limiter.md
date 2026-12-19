+++
title = "Rate Limiter"
description = "A distributed rate limiter for an API doing a million requests a second, plus the client that respects it."
weight = 3

[extra]
subtitle = "A distributed rate limiter for an API doing a million requests a second, plus the client that respects it."
status = "9 stages"
+++

A rate limiter decides whether a request is allowed to go ahead. Without one, a single client in a loop can use up a service that thousands of others depend on, by accident just as easily as on purpose. With one, every client gets a fair share and the service stays up when someone misbehaves.

The one we end with sits in the API gateway of a service handling a million requests a second from a hundred million daily users. It limits by user, IP address, API key and endpoint, with rules we can change without a deploy. It adds about a millisecond to each request and keeps working when part of it fails. It doesn't have to be perfectly exact: if a user occasionally squeezes in a request or two over their limit because two servers raced, that's fine. Being fast and staying up matter more.

Two facts shape everything that follows. The check runs on every single request, so it has to cost almost nothing. And one client's requests don't arrive in one place. They land on different threads, different machines and even different regions. If one thread on one machine saw every request, a token bucket in memory would be the whole design. It doesn't, so every stage ends up choosing between two kinds of state. **Local** state lives in the memory of whatever is handling the request. It's fast and it's always there, but it only sees part of the traffic. **Shared** state sees every request, but it costs a round trip and it can go down. We'll keep coming back to this choice, and by the end most of the clever tricks turn out to be the same move: keep state local wherever being a little inexact is fine, and share it only where it has to be exact.

We'll follow one user, alice, the whole way through. She's allowed 10 requests a second with bursts of up to 50, and posting a tweet has a tighter limit of its own. We won't cover DDoS protection, quotas measured in days or months, or limits on how many requests can run at once. The end of the page says a word about each.

1. [The token bucket](#stage-1-the-token-bucket): one client, one process, and which algorithm to use.
2. [Rules, clients and responses](#stage-2-rules-clients-and-responses): many rules per request, and telling the client when to come back.
3. [Many threads](#stage-3-many-threads): two of alice's requests at the same moment.
4. [Many servers](#stage-4-many-servers): where the limiter runs and where the counts live.
5. [A million requests a second](#stage-5-a-million-requests-a-second): sharding, hot keys and latency.
6. [When things go wrong](#stage-6-when-things-go-wrong): failed shards, abusive clients and monitoring.
7. [Changing rules without a deploy](#stage-7-changing-rules-without-a-deploy): getting new limits to every gateway.
8. [Retries with backoff](#stage-8-retries-with-backoff): the client that got told to slow down.
9. [A circuit breaker](#stage-9-a-circuit-breaker): the client that should stop calling for a while.

## Stage 1 · The token bucket

Alice's app sends requests, and we need to decide for each one whether it goes ahead. There are a few classic ways to do that, and it's worth knowing what each one gets wrong before we pick one.

A **fixed window counter** counts requests per calendar minute and resets the count when the next minute starts. It's two numbers and trivially cheap, but it has a blind spot at the edges. 100 requests at 12:00:59 and 100 more at 12:01:00 each fit inside their own minute, so 200 get through in about one second. A **sliding log** fixes that by remembering the timestamp of every request and counting the ones from the last 60 seconds. It's exact, but it stores one timestamp per request, which adds up fast across a hundred million users. A **sliding window counter** gets close to the log's answer with only two numbers. It keeps this minute's count and last minute's, and blends in the part of last minute that still falls inside the last 60 seconds, assuming those requests were spread evenly.

All three answer "how many requests in the last minute?" What we want to say about alice is a little different: 10 requests a second on average, and up to 50 at once if she has been quiet for a while. A **token bucket** says exactly that, it's as cheap as the counters, and it's what most real limiters use, Stripe's among them. So that's the one we'll build.

Picture a bucket that holds up to 50 tokens and gets 10 new tokens every second. Each request takes one token. If the bucket is empty the request is rejected. When alice has been idle her bucket fills up and she can spend it in a burst, but over time she can never go faster than the refill rate.

<figure class="wide">
<svg class="fig" viewBox="0 0 640 200" role="img" aria-label="Tokens over ten seconds with a capacity of 10 and a refill of 1 token per second. The bucket starts full, a burst of 8 at one second drops it to 2, it refills to 6 by five seconds, a burst of 6 empties it, and it refills to 5 by ten seconds.">
<line x1="60" y1="40" x2="600" y2="40" class="grid" style="stroke-dasharray:4 3"/>
<text x="604" y="44" class="tick">10</text>
<line x1="60" y1="160" x2="600" y2="160" class="grid"/>
<text x="52" y="164" class="tick" text-anchor="end">0</text>
<text x="52" y="104" class="tick" text-anchor="end">5</text>
<text x="52" y="44" class="tick" text-anchor="end">10</text>
<text x="0" y="24" class="tick">tokens</text>
<polyline points="60,40 114,40 114,136 330,88 330,160 600,100" fill="none" style="stroke:var(--accent);stroke-width:2"/>
<text x="122" y="152" class="elab">burst of 8</text>
<text x="322" y="154" class="elab" text-anchor="end">burst of 6</text>
<text x="222" y="84" class="elab" text-anchor="middle">refills 1 per second</text>
<text x="60" y="180" class="tick" text-anchor="middle">0 s</text>
<text x="330" y="180" class="tick" text-anchor="middle">5 s</text>
<text x="600" y="180" class="tick" text-anchor="middle">10 s</text>
<text x="64" y="32" class="tick">capacity</text>
</svg>
<figcaption>A smaller bucket than alice&#39;s, so the shape is easy to see: capacity 10, refilling 1 token per second. Bursts drain it, and it refills at a steady rate, never past capacity.</figcaption>
</figure>

Do we need a timer that adds tokens every second? No, and this is the best part. We store the number of tokens and the time we last looked. When a request comes in we work out how many tokens would have been added since then, add them, cap the result at the capacity, and then decide:

```python
class TokenBucket:
    def __init__(self, rate, capacity, clock=time.monotonic):
        self.rate, self.capacity = rate, capacity
        self.clock = clock
        self.tokens, self.updated = capacity, clock()

    def refill(self):
        now = self.clock()
        added = (now - self.updated) * self.rate
        self.tokens = min(self.capacity, self.tokens + added)
        self.updated = now

    def allow(self, cost: float = 1) -> bool:
        self.refill()
        if self.tokens >= cost:
            self.tokens -= cost
            return True
        return False
```

If you've read the [KV store](@/systems/kv-store.md#stage-2-keys-that-expire), this is lazy expiry in different clothes. There we didn't delete keys the moment they expired, we noticed when someone read them. Here we don't add tokens on a schedule, we work out what should have been added when someone asks. Either way the work happens on the read, and nothing runs in the background. The clock is passed in for the same reason as before, so tests can move time by hand.

That's two numbers per client and O(1) per request. The two knobs map straight onto what we wanted to say: `rate` is the sustained speed and `capacity` is the largest burst. `cost` lets some requests count for more than others. An API that charges by work done, like an LLM API counting tokens, can pass the size of each request as its cost. A cost larger than the capacity can never succeed, so we reject that up front.

There's a close cousin called the **leaky bucket**. Requests go into a queue that drains at a fixed rate, so instead of rejecting a burst it smooths the burst out and delays it. That's useful when the thing behind the limiter needs a steady flow, like a payment provider that allows exactly 5 calls a second. For an API it's usually the wrong trade. Queued requests hold memory and connections, clients time out and retry while they wait, and latency becomes unpredictable. Saying no straight away, and saying when to come back, is kinder to everyone.

One bucket for alice is a good start, but a real request has to answer to more than one limit.

## Stage 2 · Rules, clients and responses

Alice opens the app on her office Wi-Fi and posts a tweet. That one request should count against her personal limit, against a tighter limit on posting, and against a limit for the office's IP address. So three questions come up: who is the client, which limits apply, and what do we tell the client when it's over?

Who the client is depends on what the request carries. A logged-in request like alice's has a user id, usually inside the JWT in the `Authorization` header. A developer calling the API has an API key, often in `X-API-Key`. Anonymous traffic only has an IP address, and behind a load balancer that comes from `X-Forwarded-For`. The IP is the weakest of the three. Alice's office, a university or a mobile carrier can put thousands of people behind one address, so IP limits have to be generous and the per-user limit does the real work.

Each limit is a **rule**: a rate, a burst and a way to pull a key out of the request. Alice's tweet matches three of them, the user rule at 10 a second with bursts of 50, the post-tweet rule at 1 a second with bursts of 5, and a generous IP rule:

```python
@dataclass(frozen=True)
class Rule:
    name: str                  # "user", "ip", "post-tweet"
    rate: float                # tokens per second
    burst: float               # bucket capacity
    # pulls the key from a request, None if the rule doesn't apply
    key: Callable[[Request], str | None]

@dataclass
class Decision:
    allowed: bool
    limit: int                 # the tightest rule's burst
    remaining: int             # whole tokens left in it
    reset_in: float            # seconds until it's full again
    retry_after: float         # seconds to wait, 0 if allowed
```

A request passes only if every rule allows it, and there's a trap in the order. If we take a token from alice's user bucket and then the post-tweet bucket says no, we've spent a token on a request we rejected. So we refill every bucket first, check them all, and only take tokens once all of them would allow it:

```python
class RateLimiter:
    def __init__(self, rules, clock=time.monotonic):
        self.rules, self.clock = rules, clock
        self._buckets: dict[tuple[str, str], TokenBucket] = {}

    def check(self, request, cost=1) -> Decision:
        hits = []
        for rule in self.rules:
            key = rule.key(request)
            if key is not None:
                hits.append(self._bucket(rule, key))
        for b in hits:
            b.refill()
        allowed = all(b.tokens >= cost for b in hits)
        if allowed:
            for b in hits:
                b.tokens -= cost
        # report the bucket furthest from allowing another request
        b = max(hits, key=lambda b: (cost - b.tokens) / b.rate)
        wait = (cost - b.tokens) / b.rate
        return Decision(allowed, int(b.capacity), int(b.tokens),
                        (b.capacity - b.tokens) / b.rate,
                        0.0 if allowed else wait)
```

`_bucket` looks up the bucket for a rule and key and creates a full one on first use. It's keyed by both, so alice has separate buckets for separate rules. The decision describes the tightest bucket, the one that needs the longest to afford another request, because that's the limit the client will run into first.

Say alice posts five tweets in a row. Her post-tweet bucket started with 5 tokens and now has none, so the sixth is rejected. What do we send back? HTTP 429 Too Many Requests, plus headers that tell her app where it stands:

```text
HTTP/1.1 429 Too Many Requests
X-RateLimit-Limit: 5
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 5
Retry-After: 1
```

`Retry-After` is the one that matters most, and it's the refill arithmetic from stage 1 run backwards. Instead of asking how many tokens a stretch of time adds, we ask how much time it takes to add the tokens we're missing. Alice needs 1 token, has 0 and gains 1 a second, so she can try again in 1 second, and the bucket is full again in 5. The `X-RateLimit-*` headers go on successful responses too, so a well-behaved client can slow down before it ever hits the limit. They aren't fully standard yet. Some APIs send the reset as a Unix timestamp, while the IETF draft for `RateLimit` headers uses seconds from now. We use seconds from now, because then the answer doesn't depend on the client's clock.

What happens to the buckets of users who stopped calling? The dict keeps every one of them, and with millions of users that's real memory. The token bucket hands us a neat answer here. A bucket that has been idle long enough to refill completely, which is `capacity / rate` seconds, is identical to a brand new bucket. So deleting it loses nothing, because the next request would just create a full bucket again. That's a TTL, the same idea as a key that expires in the KV store, with the TTL set by the bucket's own numbers. A background sweep can drop every bucket that has been idle that long, or we can cap the dict with the [LRU cache](@/systems/lru-cache.md).

All of this assumes one request at a time. Real servers don't work like that.

## Stage 3 · Many threads

Alice's phone and laptop both send a request at the same moment, and two threads pick them up. Look at what `check` does: it reads the token counts, works out new ones and writes them back. If both threads do that at the same time, both can read 1 token, both decide there's enough, and both let their request through. We just allowed two requests with one token.

The fix is a lock around the read and the write. One lock for the whole limiter would work, but then every request in the service waits on the same lock, even for different users. Instead we can do what the [sharded LRU cache](@/systems/lru-cache.md#stage-3-many-threads) did and hash each bucket to one of a fixed set of locks. This is called **lock striping**. There's a twist, though: one request touches several buckets, so it may need several locks.

```python
class ConcurrentRateLimiter(RateLimiter):
    def __init__(self, rules, stripes=64, clock=time.monotonic):
        super().__init__(rules, clock)
        self._locks = [threading.Lock() for _ in range(stripes)]

    def check(self, request, cost=1) -> Decision:
        stripes = sorted({
            hash((rule.name, key)) % len(self._locks)
            for rule in self.rules
            if (key := rule.key(request)) is not None})
        for i in stripes:
            self._locks[i].acquire()
        try:
            return super().check(request, cost)
        finally:
            for i in reversed(stripes):
                self._locks[i].release()
```

Why sorted? Picture thread A holding stripe 3 and waiting for stripe 7, while thread B holds stripe 7 and waits for stripe 3. Neither can move, forever. If every thread takes its locks in ascending order, that cycle can't form, because whoever gets stripe 3 first also gets to stripe 7 first. The set matters too. Two buckets can hash to the same stripe, and a plain `Lock` taken twice by the same thread deadlocks on itself, so we take each stripe only once.

A bucket always maps to the same stripe, so two requests that share a bucket are always serialized, while requests with no buckets in common mostly run side by side. The buckets still live in one shared dict, and that's fine in CPython because a single dict lookup or insert can't be interrupted halfway. The sweep that drops idle buckets has to take a bucket's stripe lock before deleting it, or it could delete a bucket another thread is in the middle of updating.

Keep the shape of this stage in mind: hash each bucket to one of a fixed set of owners, and make sure a request holds every owner it needs before it touches anything. It comes back two stages from now, one level up.

## Stage 4 · Many servers

Now the service runs on a fleet of servers, and alice's phone and laptop land on different ones. If each server keeps its own buckets, alice gets her full limit on every server she touches, so with ten servers she gets ten times her limit. This is the local versus shared choice for the first time. Local buckets are free and always available, but each one sees only part of alice's traffic. That leaves two questions: where does the limiter run, and where do the counts live?

There are three places it could run. It could run **inside each app server** as a library, which costs nothing extra per request but only sees that server's share of the traffic, so it needs shared state anyway. It could be a **separate service** that every app server asks before handling a request. That keeps the logic in one place, but it adds a network hop to every request and another service that can go down. Or it could run in the **API gateway**, the layer every request already passes through on its way in. That's where most production limiters live, and it's what we'll do:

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

The gateway's big advantage is that a rejected request costs almost nothing. It never reaches an app server, never opens a database connection and never runs any business logic. The catch is that the gateway only sees what's in the HTTP request: the path, the headers, the IP and the auth token. A rule like "pro users get more" needs the tier to be in the token as a claim, because the gateway can't look it up in the app's database on every request.

The counts have to be shared, so they live somewhere every gateway can see. Redis is the usual choice, since it's fast, it keeps everything in memory, it can expire keys on its own and it runs commands one at a time.

For a fixed window this is nearly free. `INCR` on a key like `rate:alice:28734012` adds one and returns the new count in a single atomic step, so two gateways can never read the same count. There's one classic bug. The key needs an expiry so old windows don't pile up, and the natural code is `INCR` followed by `EXPIRE` when the count is 1. If the gateway dies between those two commands, the key never expires and that user is limited forever. Setting the key with its expiry first (`SET key 0 EX 60 NX`) and then calling `INCR` avoids the gap.

The token bucket is harder because it reads, does arithmetic and writes. Done as separate commands, `HMGET` then `HSET`, two gateways can both read alice's last token and both allow their request. That's the race from stage 3 again, now between machines instead of threads. Wrapping the `HSET` in `MULTI` doesn't help, because the read happened before the transaction started. Redis's answer is a **Lua script**. Redis runs a script start to finish without running anything else in between, so the whole read, refill and spend becomes one atomic step:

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
-- KEYS[1] = bucket key, ARGV = rate, capacity, cost
local rate, cap = tonumber(ARGV[1]), tonumber(ARGV[2])
local cost = tonumber(ARGV[3])
local t = redis.call("TIME")
local now = t[1] + t[2] / 1e6
local b = redis.call("HMGET", KEYS[1], "tokens", "ts")
local tokens = tonumber(b[1]) or cap
local ts = tonumber(b[2]) or now
tokens = math.min(cap, tokens + (now - ts) * rate)
local ok = tokens >= cost
if ok then tokens = tokens - cost end
redis.call("HSET", KEYS[1], "tokens", tokens, "ts", now)
redis.call("PEXPIRE", KEYS[1], math.ceil(cap / rate * 1000))
return {ok and 1 or 0, math.floor(tokens)}
```

It's the same arithmetic as stage 1, with three details worth noticing. The time comes from Redis itself with `TIME`, not from the gateways. A fleet of gateways has as many slightly different clocks, and one whose clock runs ahead would refill buckets faster than it should. The expiry is `capacity / rate`, the idle-bucket TTL from stage 2, so Redis cleans up after us. And the rate and capacity arrive as arguments on every call instead of being stored in Redis, which pays off when rules change in stage 7.

The gateway loads the script once with `SCRIPT LOAD` and then calls it by its hash with `EVALSHA`, so the script text doesn't travel over the network on every request. The script also returns the tokens left, which is what the gateway needs for its headers.

We bought one true count for alice no matter which gateway she hits. We paid for it with a network round trip on every request, and a Redis that everything now depends on.

## Stage 5 · A million requests a second

Can one Redis keep up? Each request runs the script for every rule that applies, say two or three of them. At a million requests a second that's two or three million script calls a second. A single Redis instance runs one command at a time on one core, and a small script like ours manages somewhere around 50,000 to 100,000 calls a second. We're off by a factor of 20 to 60, so we have to split the data across many Redis instances, called **shards**.

How do we split it? By the bucket key, so each bucket lives on exactly one shard. Redis Cluster does this for us. It hashes each key to one of 16,384 slots, and each shard owns a range of slots. When we add a shard, some slots move to it and only the keys in those slots move with them. The gateways use a cluster-aware client that knows which shard owns which slot and sends each call straight there.

This is stage 3 one level up. There we hashed each bucket to one of 64 locks inside one process. Here we hash it to one of 16,384 slots across machines. Both are the same idea: give every bucket exactly one owner, so the owner can serialize all the updates to it.

<figure class="wide">
<svg class="fig" viewBox="0 0 640 210" role="img" aria-label="Gateways hash each bucket key to a slot. Each slot belongs to one of three shards, so all of alice's buckets live on shard 1, bob's on shard 2 and carol's on shard 3. Each shard has a replica.">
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
<figcaption>Redis Cluster hashes the part of the key in braces to one of 16,384 slots, and each shard owns a range of slots. Every bucket for alice lands on the same shard.</figcaption>
</figure>

The other half of stage 3 comes back too. A request had to hold every lock it needed before touching anything, and here a script can only touch keys on a single shard. So we want all of alice's buckets on the same shard. The braces in `rl:{alice}:user` are a **hash tag**. When a key contains braces, Redis Cluster hashes only the part inside them, so `rl:{alice}:user` and `rl:{alice}:post-tweet` land on the same shard, and one script call can check and spend both atomically.

The IP bucket, `rl:{203.0.113.7}:ip`, has a different tag, so it usually lives on a different shard. The gateway calls both shards in parallel, which costs one round trip of latency instead of two, but now the check is no longer atomic across them. A request rejected by the IP bucket might still have spent one of alice's tokens. That's the kind of small inaccuracy we said we'd accept.

How much memory do we need? Each bucket is a small hash with two fields, around 100 bytes in Redis with its key. Only users active in the last `capacity / rate` seconds have a bucket at all, because idle ones expire. Even if all 100 million daily users had one at the same moment, that's about 10 GB, or half a gigabyte per shard across 20 shards. Memory isn't the constraint here. Throughput is.

There's one key sharding can't help with: the global limit. A rule that caps the whole service at, say, 800,000 requests a second is a single bucket that every request touches, so it all lands on one shard. That's a **hot key**, and it would put a million calls a second on one Redis. The fix is to move it back to local state. If there are 50 gateways and the load balancer spreads traffic evenly, each gateway enforces a fiftieth of the global limit with a bucket in its own memory. If the load is uneven, the total can drift a little above or below the limit. That's fine, because a global limit is a safety net, not a contract with a customer.

What about latency? Our budget is a few milliseconds, and a call to Redis in the same data center takes well under one, as long as we don't open a new connection each time. A fresh TCP connection, plus TLS, costs several round trips before the first byte, so each gateway keeps a pool of open connections to every shard. Across regions the picture changes. A gateway in Tokyo calling Redis in Virginia pays about 150 ms per request, which blows the budget on its own. So each region gets its own Redis cluster, and counts are shared within a region but local to it. If alice sends traffic to two regions at once, she could get up to twice her limit, which for almost every API is fine.

So far everything has worked. Next we break it.

## Stage 6 · When things go wrong

The shard that owns `{alice}` goes down. Every user whose keys live there suddenly has no bucket we can check, and the gateway has to decide what to do with their requests. There are two obvious answers.

**Failing open** lets the requests through unchecked. The limiter being broken doesn't break the API, and most of the time traffic is normal anyway. **Failing closed** rejects them, which is the only safe choice when the limit protects something sensitive, like login attempts or payments. Failing open has a catch that's easy to miss: the limiter tends to fail at the worst possible time. Redis is most likely to fall over during a huge traffic spike, which is exactly when the backends need protecting the most. Turning off the limiter right then can take the whole service down with it. So "fail open" isn't the safe default it sounds like.

There's a middle path, and it's the global-limit trick from stage 5 again: when shared state isn't available, fall back to local state. Each gateway switches to a token bucket in its own memory, with alice's limit divided by the number of gateways. She doesn't notice, a flood still gets cut down, and the cost is that limits are only approximate until the shard comes back. To make that rare, each shard has a replica, and Redis Cluster promotes the replica when the primary dies. Replication is asynchronous, so the last few updates before a failover can be lost. For a rate limiter that means a few users get a few extra tokens, which is fine.

The next problem is a client that hammers us. Say alice's API key leaks and a script somewhere sends 20,000 requests a second with it. Almost all of them get rejected, but every rejection still costs a call to the one shard that owns `{alice}`, so one bad client can overload a shard and slow down every other user on it. The fix is local state once more, a small **deny cache** in each gateway. When a check fails, the gateway remembers that the bucket which said no, here `rl:{alice}:user`, is empty for the next `retry_after` seconds, and rejects requests that need it without asking Redis. It's a cache with a TTL, and the TTL comes straight from the token bucket's own arithmetic. The entry is per bucket rather than per client, so hitting the tweet limit doesn't block alice's reads. The script now costs us one Redis call per gateway per wait, no matter how fast it sends.

Clients that keep hitting the limit, say ten times in a minute, can go on a blocklist for a longer cooldown. Traffic that's a real attack, millions of requests from thousands of addresses, is a different problem. It belongs to DDoS protection in front of the gateway, like Cloudflare or AWS Shield, before it ever reaches us. Not every heavy client is an abuser, though. A partner running a big sync job or a mobile app that refreshes too eagerly needs a higher tier, a batch endpoint or a client that reads our headers and slows down on its own.

How do we know any of this is working? A few numbers tell us most of it: allowed and rejected requests per rule, how long each check takes at the 99th percentile, CPU and memory on each shard, and how often gateways fall back to local limits. That last one gets an alert, since every minute in fallback is a minute of approximate limits.

The limiter now survives its own failures. The last piece on the server side is changing its rules.

## Stage 7 · Changing rules without a deploy

Alice upgrades to the pro plan, and her limit should go from 10 a second to 100. Rules change like this all the time. Sales gives a customer a higher limit, a new endpoint needs one, or an incident calls for tightening a limit right now. None of that should need a deploy, so rules live in a database behind a small rules service, and every gateway keeps a copy in memory. That's the local versus shared choice for configuration: reading rules from memory costs nothing per request, and the price is that a change takes a moment to reach every gateway.

How do changes reach the gateways? The simple way is **polling**: every gateway fetches the rules every 30 seconds. It's easy and robust, because a gateway that missed an update gets it on the next poll. The cost is delay, up to 30 seconds before every gateway agrees. The faster way is **pushing**: the rules service publishes each change, for example over Redis pub/sub, and gateways apply it within a second. Push is fast but fragile, since a gateway that was disconnected at the moment of the change never hears about it. So we use both. Push makes changes fast and the poll is a backup that catches anything a gateway missed.

What happens to alice's existing bucket? This is where passing the rate and capacity into the script on every call pays off. The bucket in Redis only stores tokens and a timestamp, the same two numbers as in stage 1, so the next call simply refills at the new rate and caps at the new capacity. Alice gets her pro limit on her very next request, and nothing has to be migrated or deleted.

A rule that's too tight can reject real customers at scale, so new rules can start in **shadow mode**. The gateway evaluates them and records what they would have rejected, but lets the requests through. Once the numbers look right we switch the rule to enforcing, and if something goes wrong, turning it off is just another rule change.

## The whole design

Put together, the server side is a handful of parts from the stages above:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 250" role="img" aria-label="The full design. Clients reach the API gateway, which holds a rules cache, a local deny cache and the token bucket check. Allowed requests go to app servers. The gateway runs the token bucket script on the Redis cluster. A rules service pushes changes to the gateway, with a poll as backup.">
<defs><marker id="rf" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="96" width="90" height="38" class="node"/><text x="45" y="120" class="dmono" text-anchor="middle">clients</text>
<rect x="150" y="60" width="200" height="110" class="node store"/>
<text x="250" y="82" class="ntitle sm" text-anchor="middle">API gateway</text>
<rect x="166" y="94" width="168" height="20" class="node design"/><text x="250" y="108" class="nline sm" text-anchor="middle">rules cache</text>
<rect x="166" y="118" width="168" height="20" class="node design"/><text x="250" y="132" class="nline sm" text-anchor="middle">local deny cache</text>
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
<figcaption>The whole limiter. Rules and recently blocked clients are cached in each gateway, and the only network hop on the hot path is one script call to the shard that owns the key.</figcaption>
</figure>

Each request reads its rules from the gateway's memory, checks the local deny cache, and then runs one script on the shard that owns the user's hash tag. Almost every decision along the way was the same choice between local and shared state:

| Decision | State | What it buys | What it costs |
|---|---|---|---|
| Token buckets in Redis | shared | one true count per user | a round trip per request |
| Hash tag per user | shared, one shard | all of a user's rules in one atomic call | the IP bucket is checked separately |
| Global limit split per gateway | local | no hot key | approximate when load is uneven |
| Redis cluster per region | local to a region | stays inside the latency budget | up to 2x across regions |
| Fallback when a shard fails | local | still limits during an outage | approximate until it recovers |
| Deny cache | local | an abuser costs one call per wait | a loosened rule waits for entries to expire |
| Rules cached in each gateway | local | no lookup per request | changes take a moment to arrive |

The pattern is the point. Only the per-user count has to be exact, so it's the only thing we pay to share. Everything else stays local, and we accept being slightly off in exchange for speed and staying up.

## Stage 8 · Retries with backoff

Now we switch sides and look at alice's app. Her sixth tweet came back with a 429. A failed request isn't always a real failure. It might have hit a rate limit (429), a server that was briefly overloaded (503) or a network blip. Trying again is often the right thing to do. Trying again immediately usually isn't.

Why not retry right away? Picture a service that hiccups for a second, and a thousand clients that all see an error at the same moment. If they all retry immediately, they hit the service with a second wave exactly when it's trying to recover. If they all wait one second and retry, the wave just arrives a second later. Waiting longer each time helps, but as long as every client follows the same schedule they stay in lockstep.

The fix has two parts. **Exponential backoff** doubles the wait after each failure, so a client that keeps failing backs off quickly. **Jitter** makes each wait random, so clients that failed together spread out instead of retrying together. The simplest version, called full jitter, waits a random time between zero and the backoff:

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
def call_with_retries(fn, attempts=5, base=0.1, cap=10.0):
    for attempt in range(attempts):
        try:
            return fn()
        except RetryableError as e:
            if attempt == attempts - 1:
                raise
            backoff = min(cap, base * 2 ** attempt)
            time.sleep(e.retry_after or random.uniform(0, backoff))
```

Jitter is the hot-key lesson from the client's side. A thousand clients retrying at the same instant is a hot moment the way one bucket that every request touches is a hot key, and the cure is the same: spread the load out. If the server told us when to come back with `Retry-After`, we use that instead of guessing. For alice that's the 1 second her post-tweet bucket worked out in stage 2, and a real answer always beats a random one.

Two rules keep retries from doing harm. Only retry requests that are safe to repeat. A `GET` is fine, but retrying a payment because the response was lost can charge someone twice unless the API supports idempotency keys. And only retry errors that can go away: a 429 or a 503 might succeed next time, but a 400 will fail the same way forever.

Retries assume the failure is brief. Sometimes it isn't.

## Stage 9 · A circuit breaker

What if the service alice's app is calling is really down? Every request now waits for a timeout, retries a few times and fails anyway. Threads pile up waiting, and all those retries keep hammering a service that's trying to come back. At that point it's kinder to everyone to stop calling for a while.

A **circuit breaker** does that. It wraps calls to one dependency and has three states:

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

In the **closed** state calls go through as normal and the breaker counts failures. When failures reach a threshold, it **opens**. While open, every call fails immediately with an error of its own, without touching the network. After a cooldown it moves to **half-open** and lets a single call through as a probe. If the probe succeeds the service is back and the breaker closes. If it fails the breaker opens again for another cooldown.

```python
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

Look at it next to the token bucket and the two are close relatives. A rate limiter protects a service from its clients, and a circuit breaker is a client protecting a service from itself. While the breaker is open, it's a rate limiter whose bucket holds one token and refills once per cooldown: one probe is allowed, and everything else is rejected straight away.

Failing fast is the whole point. Instead of a thread waiting 30 seconds for a timeout, it gets an answer in microseconds and can do something useful with it: return a cached value, show a degraded page or report the error right away. Meanwhile the struggling service gets breathing room to recover.

This version counts consecutive failures, which is easy to follow but jumpy: five unlucky failures in a row open it even if thousands of calls just succeeded. Production breakers usually look at the failure rate over a recent window instead, and only once there's enough traffic to judge, say at least 20 calls. With threads there's one more detail. In half-open, many threads could see the state at once and all send a "single" probe, so the switch to half-open needs a lock and a flag that only one thread gets to claim.

How do the breaker and the retries fit together? The breaker sits closest to the call, inside the retry loop, and `CircuitOpen` is not a retryable error. Once the breaker opens, the next retry fails immediately and the retry loop gives up instead of sleeping and trying again against a service we already know is down.

## What we left out

Quotas measured in days or months, like 10,000 calls a month on a free plan, are a different system. A token bucket that refills over a month would lose its state to an expiry or a failover, so those counts belong in a durable database and get checked less precisely, often in batches. Limits on how many requests can run at once, rather than how many can start per second, protect a service better when request costs vary a lot. Netflix's work on adaptive concurrency limits goes as far as finding that number on its own from measured latency. And real attacks are handled before any of this, by DDoS protection at the edge.

## Further reading

- [Scaling your API with rate limiters](https://stripe.com/blog/rate-limiters), Stripe. The four kinds of limiter Stripe runs in production, with token buckets in Redis.
- [Counting things, a lot of different things](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/), Cloudflare. The sliding window counter at Cloudflare's scale, and how close its estimate gets.
- [Redis Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/). Hash slots, hash tags and failover, straight from the source.
- [RateLimit header fields](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/), IETF draft. Where the response headers are heading.
- [Exponential backoff and jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/), Marc Brooker. A simulation of why full jitter beats the alternatives.
- [CircuitBreaker](https://martinfowler.com/bliki/CircuitBreaker.html), Martin Fowler. The short original description of the pattern.
- [concurrency-limits](https://github.com/Netflix/concurrency-limits), Netflix. Adaptive limits on requests in flight, for when a fixed rate isn't enough.
