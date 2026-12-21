+++
title = "Event Aggregator"
description = "Counting 86 million clicks a day, per link and per minute, exactly."
weight = 6

[extra]
subtitle = "Counting 86 million clicks a day, per link and per minute, exactly."
status = "9 stages"
+++

Many services need to count things as they happen: clicks on a link, views of a page, calls to an API. The people who own those links and pages want to see the counts, minute by minute, for any stretch of time they choose, and they want to see a click within a minute of it happening. When the counts are used for billing, as with ad clicks, they also have to be exact: a lost click is lost money, and a click counted twice is a refund.

An *event aggregator* turns a stream of events into counts per key and per time window, as they arrive. Here the events are clicks, the key is the link that was clicked, and the window is one minute. Each click carries an id, the link and the time it happened, and each link belongs to an owner who queries its counts.

Let's describe the load. Say there are 10,000,000 links, and the service sees 1,000 clicks per second on average, with peaks of 10,000 per second, since traffic in a busy hour often runs about 10 times the average. That's 1,000 × 86,400 = 86,400,000 clicks a day. At about 100 bytes a click, that's 86,400,000 × 100 = 8.64 GB of raw clicks a day. Owners query the clicks per minute for any of their links over any range, and expect an answer in under a second.

Three facts shape the design. The counts must be *fresh*: a click shows up within about a minute. They must be *exact*: no click lost, none counted twice. And clicks arrive messily: a phone retries a click it isn't sure was sent, and a phone that lost its signal sends a click minutes after it happened.

That gives the trade-off this page keeps coming back to: *freshness* against *exactness*. The fastest count is one we update the moment a click arrives, and it's the one most likely to be wrong. The surest count is one we take after every click has arrived, and that's a day late. If counts could wait a day, a nightly job would be all we need. If they could be approximate, the [streaming top-K](@/systems/streaming-top-k.md) page's tricks would do.

We'll leave out detecting fraudulent clicks, counting unique visitors, and breaking counts down by country or device.

We'll follow one link, Bob's link 42, through two minutes starting at 12:00. Times are when the click happened and when it reached us:

| Click | Happened | Arrived | What's odd |
|---|---|---|---|
| e1 | 12:00:05 | 12:00:05 | |
| e2 | 12:00:40 | 12:00:40 | |
| e2 | 12:00:40 | 12:00:41 | the phone retried |
| e3 | 12:00:55 | 12:02:05 | the phone was offline |
| e4 | 12:01:10 | 12:01:10 | |
| e5 | 12:01:45 | 12:01:45 | |

<figure class="wide">
<svg class="fig" viewBox="0 0 640 232" role="img" aria-label="One row per click on a timeline from 12:00 to 12:02:10. e1, e2, e4 and e5 arrive the moment they happen. e2's retry happened at 12:00:40 and arrives a second later. e3 happened at 12:00:55, in the 12:00 minute, and arrives at 12:02:05.">
<rect x="110" y="26" width="228" height="148" class="node verify"/>
<rect x="566" y="26" width="46" height="148" class="node verify"/>
<text x="224.0" y="18" class="elab" text-anchor="middle">12:00 minute</text>
<text x="452.0" y="18" class="elab" text-anchor="middle">12:01 minute</text>
<text x="588.8" y="18" class="elab" text-anchor="middle">12:02</text>
<text x="96" y="46" class="dmono" text-anchor="end">e1</text>
<line x1="110" y1="42" x2="612" y2="42" class="grid"/>
<circle cx="129" cy="42" r="7" class="node store"/>
<circle cx="129" cy="42" r="3.5" class="hl"/>
<text x="96" y="70" class="dmono" text-anchor="end">e2</text>
<line x1="110" y1="66" x2="612" y2="66" class="grid"/>
<circle cx="262" cy="66" r="7" class="node store"/>
<circle cx="262" cy="66" r="3.5" class="hl"/>
<text x="96" y="94" class="dmono" text-anchor="end">e2 retry</text>
<line x1="110" y1="90" x2="612" y2="90" class="grid"/>
<circle cx="262" cy="90" r="7" class="node store"/>
<circle cx="266" cy="90" r="3.5" class="hl"/>
<text x="96" y="118" class="dmono" text-anchor="end">e3</text>
<line x1="110" y1="114" x2="612" y2="114" class="grid"/>
<line x1="319" y1="114" x2="578" y2="114" class="dedge"/>
<circle cx="319" cy="114" r="7" class="node store"/>
<circle cx="585" cy="114" r="3.5" class="hl"/>
<text x="96" y="142" class="dmono" text-anchor="end">e4</text>
<line x1="110" y1="138" x2="612" y2="138" class="grid"/>
<circle cx="376" cy="138" r="7" class="node store"/>
<circle cx="376" cy="138" r="3.5" class="hl"/>
<text x="96" y="166" class="dmono" text-anchor="end">e5</text>
<line x1="110" y1="162" x2="612" y2="162" class="grid"/>
<circle cx="509" cy="162" r="7" class="node store"/>
<circle cx="509" cy="162" r="3.5" class="hl"/>
<text x="110.0" y="196" class="tick" text-anchor="middle">12:00:00</text>
<line x1="110" y1="174" x2="110" y2="182" class="grid"/>
<text x="338.0" y="196" class="tick" text-anchor="middle">12:01:00</text>
<line x1="338" y1="174" x2="338" y2="182" class="grid"/>
<text x="566.0" y="196" class="tick" text-anchor="middle">12:02:00</text>
<line x1="566" y1="174" x2="566" y2="182" class="grid"/>
<circle cx="114.0" cy="218" r="7" class="node store"/>
<text x="126.0" y="222" class="elab" text-anchor="start">when it happened</text>
<circle cx="342.0" cy="218" r="3.5" class="hl"/>
<text x="354.0" y="222" class="elab" text-anchor="start">when it arrived</text>
</svg>
<figcaption>When each click happened and when it reached us. The retry is a second copy of e2; e3 belongs to 12:00 but shows up in 12:02.</figcaption>
</figure>

The right answer is 3 clicks in the 12:00 minute (e1, e2 and e3) and 2 in the 12:01 minute (e4 and e5). Counting the clicks that arrived in each minute instead gives 3, 2 and 1: e1, e2 and e2's retry; e4 and e5; and e3 in a 12:02 minute it never happened in. The first two are right only by accident, because the retry is standing in for e3.

1. [Counting when asked](#stage-1-counting-when-asked): store every click and count at query time.
2. [Counting ahead in batches](#stage-2-counting-ahead-in-batches): fast queries, an hour late.
3. [Counting as clicks arrive](#stage-3-counting-as-clicks-arrive): a log, a stream processor and one-minute windows.
4. [Duplicates](#stage-4-duplicates): an id for every click, and remembering them.
5. [Late clicks](#stage-5-late-clicks): when a minute is finished, and what to do after.
6. [Many machines and hot links](#stage-6-many-machines-and-hot-links): splitting by link, and splitting one link.
7. [Crashes](#stage-7-crashes): never losing a click, never counting one twice.
8. [Storing and querying](#stage-8-storing-and-querying): per-minute counts, rolled up into hours and days.
9. [Reconciling](#stage-9-reconciling): a slow, exact recount that corrects the fast one.

## Stage 1 · Counting when asked

The simplest thing that works: store every click as a row in a database, and when Bob asks for link 42's clicks per minute, count them with a query that groups by minute. For our two minutes, it counts e1, e2, e2 again, e3, e4 and e5. That's already wrong, since e2 is there twice, but let's look at the speed first.

Thirty days of clicks is 30 × 86,400,000 = 2,592,000,000 rows, about 259 GB. With an index on link and time, a query only reads the rows for one link. But say a busy link gets 10 clicks per second. In 30 days that's 10 × 2,592,000 = 25,920,000 rows, and at a million rows per second, a query for the month takes 26 seconds. Meanwhile, the same database is taking up to 10,000 inserts per second.

The query is slow because it does the counting, every time anyone asks. The counts for a minute don't change once the minute is over, so we're recounting the same clicks over and over.

## Stage 2 · Counting ahead in batches

So let's count once, ahead of time. Every hour, a batch job reads the last hour's raw clicks, 1,000 × 3,600 = 3,600,000 on average, and writes one row per link per minute: `(link, minute, clicks)`. Queries read those rows instead of the clicks.

The busy link now has one row per minute, 60 × 24 × 30 = 43,200 rows for the month, and a query reads them in milliseconds. A batch job can also remove e2's duplicate, since it sees the whole hour at once, and it counts e3 in the right minute, if e3 has arrived by the time the job runs.

Are we done? Not quite. Bob clicks his own link at 12:05 and sees nothing until the job runs at 13:00, plus however long it takes. We wanted a minute, and we have more than an hour. The job could run more often, but every run reads all its clicks again, and a job every minute is really a stream processor written badly.

## Stage 3 · Counting as clicks arrive

Instead of reading clicks in big batches, we count each click as it arrives. Clicks go first into a *log*, such as Kafka: an append-only list that keeps every click in order, for days, and lets readers start from any position. A *stream processor* reads the log and keeps a count for each link and minute in memory. When a minute is over, it writes that minute's rows to the store:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 114" role="img" aria-label="Click servers give each click an id and append it to a log kept 7 days. A stream processor reads the log in order and counts per link and minute in memory, writing rows to the store each minute. Bob's dashboard reads the store.">
<defs><marker id="st" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="30" width="100" height="52" class="node"/>
<text x="50" y="53" class="dmono" text-anchor="middle">click servers</text>
<text x="50" y="69" class="elab" text-anchor="middle">add an id</text>
<rect x="125" y="30" width="90" height="52" class="node"/>
<text x="170" y="53" class="dmono" text-anchor="middle">log</text>
<text x="170" y="69" class="elab" text-anchor="middle">kept 7 days</text>
<rect x="240" y="30" width="130" height="52" class="node store"/>
<text x="305" y="53" class="dmono" text-anchor="middle">processor</text>
<text x="305" y="69" class="elab" text-anchor="middle">counts in memory</text>
<rect x="395" y="30" width="120" height="52" class="node"/>
<text x="455" y="53" class="dmono" text-anchor="middle">store</text>
<text x="455" y="69" class="elab" text-anchor="middle">link-minute rows</text>
<rect x="540" y="30" width="100" height="52" class="node"/>
<text x="590" y="53" class="dmono" text-anchor="middle">dashboard</text>
<text x="590" y="69" class="elab" text-anchor="middle">Bob's queries</text>
<line x1="102" y1="56" x2="121" y2="56" class="dedge" marker-end="url(#st)"/>
<line x1="217" y1="56" x2="236" y2="56" class="dedge" marker-end="url(#st)"/>
<line x1="372" y1="56" x2="391" y2="56" class="dedge" marker-end="url(#st)"/>
<line x1="538" y1="56" x2="519" y2="56" class="dedge" marker-end="url(#st)"/>
<text x="112" y="104" class="tick" text-anchor="middle">clicks</text>
<text x="227" y="104" class="tick" text-anchor="middle">in order</text>
<text x="382" y="104" class="tick" text-anchor="middle">each minute</text>
<text x="528" y="104" class="tick" text-anchor="middle">reads</text>
</svg>
<figcaption>Counting as clicks arrive. The log keeps every click; the processor keeps only the counts.</figcaption>
</figure>

The counting itself is small:

```python
from collections import defaultdict

class MinuteCounter:
    def __init__(self) -> None:
        # (link, minute) -> clicks; minute 0 is 12:00
        self.counts: dict[tuple[str, int], int] = defaultdict(int)

    def add(self, link: str, t: int) -> None:
        self.counts[(link, t // 60)] += 1  # t: s after 12:00

    def flush(self, before: int) -> list[tuple[str, int, int]]:
        done = [(k, m, n) for (k, m), n in self.counts.items()
                if m < before]
        for k, m, _ in done:
            del self.counts[(k, m)]
        return done  # (link, minute, clicks) rows to store
```

`add` puts each click in the minute it happened, using the click's own time, not the time it arrived. `flush` hands over every minute before a given one as rows and forgets them. How much memory does this need? At the peak of 10,000 clicks per second, a minute holds at most 600,000 clicks, so at most 600,000 link-minute counts; at about 50 bytes each, 30 MB.

Freshness is now about a minute: e1 is in the store shortly after 12:01. But two of our clicks break it. e2's retry is counted again, so 12:00 says 4 instead of 3. And when do we flush 12:00? If we flush when the clock passes 12:01, e3, which happened at 12:00:55 but arrives at 12:02:05, finds its minute already written. The next two stages fix these.

## Stage 4 · Duplicates

The retry is the same click, sent twice because the phone didn't hear back the first time. We can't tell that from the link and the time: Bob might really click twice in a second. So every click gets an id, created once where the click happens and sent again with every retry. Counting a click only the first time we see its id makes retries harmless:

```python
class Dedup:
    def __init__(self, keep: int = 600) -> None:
        self.seen: dict[str, int] = {}  # event id -> time seen
        self.keep = keep  # remember ids for 10 minutes

    def first_time(self, event_id: str, now: int) -> bool:
        if event_id in self.seen:
            return False  # a retry: already counted
        self.seen[event_id] = now
        return True
```

How long must we remember ids? As long as retries can still arrive. Say 10 minutes. At the peak, that's 10,000 × 600 = 6,000,000 ids, about 96 MB at 16 bytes each, plus a sweep that forgets ids older than 10 minutes.

Could a [Bloom filter](@/systems/storage-and-retrieval.md#stage-5-the-lsm-tree) do this in less memory? It could, but its mistakes go the wrong way for us: now and then it says it has seen an id that it hasn't, and we'd drop a real click. For exact counts, we keep the ids.

The id also has to be trusted. If anyone could invent ids, a script could send a million clicks with a million fresh ids. So the id is issued by our service when the link is shown, and signed, so the processor can check it's genuine before counting it.

## Stage 5 · Late clicks

e3 happened at 12:00:55 and arrived at 12:02:05, after the minute it belongs to looked finished. This is the difference between *event time*, when something happened, and *processing time*, when we see it. Counting by event time is what gives the right answer. The hard part is knowing when a minute is finished, because there's always a chance one more click from it is still on its way.

A *watermark* is the processor's guess at how far event time has got: "I've probably seen every click before this time." A simple one is the newest event time seen so far, minus a lag. With a lag of 30 seconds, minute 12:00 is closed and written once we've seen a click from 12:01:30 or later:

```python
class WatermarkCounter(MinuteCounter):
    LAG = 30  # seconds we wait for stragglers

    def __init__(self) -> None:
        super().__init__()
        self.newest = 0  # latest event time seen
        self.closed = 0  # every minute before this is written

    def on_event(self, link: str, t: int) -> list[tuple]:
        if t // 60 < self.closed:  # late: its minute is written
            return [(link, t // 60, 1)]  # add 1 to the stored row
        self.add(link, t)
        self.newest = max(self.newest, t)
        watermark = self.newest - self.LAG
        self.closed = max(self.closed, watermark // 60)
        return self.flush(self.closed)
```

A click whose minute is already closed isn't dropped. It becomes a row that adds 1 to the stored count. Here's our link through it, with the duplicate already removed in stage 4:

| Arrives | Click | Newest | Watermark | Writes |
|---|---|---|---|---|
| 12:00:05 | e1 | 12:00:05 | 11:59:35 | |
| 12:00:40 | e2 | 12:00:40 | 12:00:10 | |
| 12:01:10 | e4 | 12:01:10 | 12:00:40 | |
| 12:01:45 | e5 | 12:01:45 | 12:01:15 | 12:00: 2 clicks |
| 12:02:05 | e3 | 12:01:45 | 12:01:15 | 12:00: add 1, now 3 |

<figure class="wide">
<svg class="fig" viewBox="0 0 640 202" role="img" aria-label="An event-time axis from 12:00 to 12:02. Clicks e1, e2, e4 and e5 are marked. The newest event time is 12:01:45; the watermark, 30 seconds behind, is at 12:01:15, so the 12:00 minute is closed and written with 2 clicks. e3, from 12:00:55, arrives after that and adds 1, making 3.">
<defs><marker id="wm" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="60" y="40" width="252" height="70" class="node verify"/>
<text x="186.0" y="32" class="elab" text-anchor="middle">12:00: closed, written</text>
<line x1="60" y1="110" x2="585" y2="110" class="grid"/>
<line x1="60" y1="104" x2="60" y2="116" class="grid"/>
<text x="60.0" y="132" class="tick" text-anchor="middle">12:00:00</text>
<line x1="312" y1="104" x2="312" y2="116" class="grid"/>
<text x="312.0" y="132" class="tick" text-anchor="middle">12:01:00</text>
<line x1="564" y1="104" x2="564" y2="116" class="grid"/>
<text x="564.0" y="132" class="tick" text-anchor="middle">12:02:00</text>
<circle cx="81" cy="80" r="6" class="node store"/>
<text x="81.0" y="66" class="dmono" text-anchor="middle">e1</text>
<circle cx="228" cy="80" r="6" class="node store"/>
<text x="228.0" y="66" class="dmono" text-anchor="middle">e2</text>
<circle cx="354" cy="80" r="6" class="node store"/>
<text x="354.0" y="66" class="dmono" text-anchor="middle">e4</text>
<circle cx="501" cy="80" r="6" class="node store"/>
<text x="501.0" y="66" class="dmono" text-anchor="middle">e5</text>
<line x1="501" y1="90" x2="501" y2="116" class="dedge dash"/>
<text x="501.0" y="150" class="tick" text-anchor="middle">newest</text>
<line x1="375" y1="90" x2="375" y2="116" class="dedge dash"/>
<text x="375.0" y="150" class="tick" text-anchor="middle">watermark</text>
<path d="M501,96 L379,96" class="dedge" fill="none" marker-end="url(#wm)"/>
<text x="438.0" y="90" class="tick" text-anchor="middle">30 s</text>
<circle cx="291" cy="80" r="6" class="hl"/>
<text x="291.0" y="66" class="dmono" text-anchor="middle">e3</text>
<text x="291.0" y="176" class="elab" text-anchor="middle">e3 arrives at 12:02:05, after its minute closed:</text>
<text x="291.0" y="192" class="elab" text-anchor="middle">its row adds 1 to 12:00, making 3</text>
</svg>
<figcaption>The watermark trails the newest click by 30 seconds. Every minute behind it is written; a click that lands there later becomes a correction.</figcaption>
</figure>

The lag is the lever in small. A longer lag means fewer late clicks and corrections, and staler counts. A shorter one means fresher counts that change more often after they're written. Thirty seconds keeps a minute's count within about 1.5 minutes of real time, and the rows for late clicks keep it right.

How late is too late? We accept corrections for an hour. A click that arrives a day late is rare, and stage 9 picks it up.

## Stage 6 · Many machines and hot links

One processor can't take 10,000 clicks per second forever, so we split the work. The log is divided into *partitions*, and each click goes to a partition chosen by hashing its link, so all of link 42's clicks land in the same one and one processor counts them. It's the same idea as the [rate limiter's](@/systems/rate-limiter.md#stage-6-a-million-requests-per-second) shards: hash a key to a fixed set of owners.

Say one partition and its processor handle 2,000 clicks per second. The peak of 10,000 needs at least 5; we use 16, so each gets 10,000 / 16 = 625 at the peak, with room to grow.

Then link 42 goes viral and gets 3,000 clicks per second on its own. Hashing sends all of them to one partition, which now has 3,000 + 625 = 3,625 per second, well over its 2,000, and falls behind while the other 15 sit mostly idle:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 196" role="img" aria-label="Left: 16 partitions at 625 clicks per second each, except one at 3,625, above the 2,000 a processor can handle. Right: link 42 split into four keys on four partitions, each at 1,375, under 2,000.">
<line x1="0" y1="150" x2="290" y2="150" class="grid"/>
<text x="145" y="186" class="tick" text-anchor="middle">link 42 on one partition</text>
<line x1="0" y1="90" x2="290" y2="90" class="dedge dash"/>
<rect x="4" y="131" width="14" height="19" class="bar"/>
<rect x="22" y="131" width="14" height="19" class="bar"/>
<rect x="40" y="131" width="14" height="19" class="bar"/>
<rect x="58" y="131" width="14" height="19" class="bar"/>
<rect x="76" y="131" width="14" height="19" class="bar"/>
<rect x="94" y="41" width="14" height="109" class="bar ours"/>
<rect x="112" y="131" width="14" height="19" class="bar"/>
<rect x="130" y="131" width="14" height="19" class="bar"/>
<rect x="148" y="131" width="14" height="19" class="bar"/>
<rect x="166" y="131" width="14" height="19" class="bar"/>
<rect x="184" y="131" width="14" height="19" class="bar"/>
<rect x="202" y="131" width="14" height="19" class="bar"/>
<rect x="220" y="131" width="14" height="19" class="bar"/>
<rect x="238" y="131" width="14" height="19" class="bar"/>
<rect x="256" y="131" width="14" height="19" class="bar"/>
<rect x="274" y="131" width="14" height="19" class="bar"/>
<line x1="340" y1="150" x2="630" y2="150" class="grid"/>
<text x="485" y="186" class="tick" text-anchor="middle">link 42 split four ways</text>
<line x1="340" y1="90" x2="630" y2="90" class="dedge dash"/>
<rect x="344" y="131" width="14" height="19" class="bar"/>
<rect x="362" y="131" width="14" height="19" class="bar"/>
<rect x="380" y="109" width="14" height="41" class="bar ours"/>
<rect x="398" y="131" width="14" height="19" class="bar"/>
<rect x="416" y="131" width="14" height="19" class="bar"/>
<rect x="434" y="109" width="14" height="41" class="bar ours"/>
<rect x="452" y="131" width="14" height="19" class="bar"/>
<rect x="470" y="131" width="14" height="19" class="bar"/>
<rect x="488" y="131" width="14" height="19" class="bar"/>
<rect x="506" y="109" width="14" height="41" class="bar ours"/>
<rect x="524" y="131" width="14" height="19" class="bar"/>
<rect x="542" y="131" width="14" height="19" class="bar"/>
<rect x="560" y="131" width="14" height="19" class="bar"/>
<rect x="578" y="109" width="14" height="41" class="bar ours"/>
<rect x="596" y="131" width="14" height="19" class="bar"/>
<rect x="614" y="131" width="14" height="19" class="bar"/>
<text x="296" y="94.0" class="tick" text-anchor="start">2,000</text>
<text x="101" y="35.25" class="val" text-anchor="middle">3,625</text>
<text x="387" y="102.75" class="val" text-anchor="middle">1,375</text>
<text x="150" y="168" class="tick" text-anchor="middle">16 partitions, clicks per second</text>
<text x="490" y="168" class="tick" text-anchor="middle">16 partitions, clicks per second</text>
</svg>
<figcaption>One viral link overloads its partition. Split into four keys, it fits under the 2,000 line everywhere.</figcaption>
</figure>

The fix is to split the hot link itself. For links on a short list of hot ones, the server that receives a click adds a random suffix from 0 to 3, so link 42's clicks go out as `42#0` to `42#3`, four keys in four partitions, 750 clicks per second each, so each of those has 750 + 625 = 1,375, under 2,000. Each processor counts its part as usual. A second, tiny step adds the four partial counts for each minute back into one row for link 42, which is only 4 numbers per minute.

Which links are hot? The processors already know: any link above, say, 500 clicks per second in the last minute goes on the list, and the servers that receive clicks reread the list every few seconds.

## Stage 7 · Crashes

A processor holds a lot in memory: the open minutes' counts, the ids it has seen, its watermark. Machines crash. When one does, the log still has every click, kept for 7 days, so nothing is lost if the processor can find where to start reading again. The question is where.

Suppose the processor writes rows to the store and, separately, saves its position in the log. If it crashes after writing the rows but before saving the position, it rereads those clicks and counts them again. If it saves the position first and crashes before the rows are written, those clicks are never counted. Either order breaks exactness.

So it does both at once. Every time it writes rows, it also saves a *checkpoint*, its in-memory state and its position in the log, in the same transaction:

```python
def checkpoint(db, rows: list[tuple], state: bytes,
               partition: int, offset: int) -> None:
    with db:  # one transaction: all of it or none of it
        db.executemany(
            "INSERT INTO counts VALUES (?, ?, ?) "
            "ON CONFLICT (link, minute) "
            "DO UPDATE SET clicks = clicks + excluded.clicks",
            rows)
        db.execute(
            "INSERT OR REPLACE INTO checkpoints VALUES (?, ?, ?)",
            (partition, offset, state))
```

Either the rows and the checkpoint are both saved, or neither is. After a crash, the processor loads its last checkpoint, which matches what's in the store exactly, and rereads the log from that position. Clicks after it are counted once, because nothing after it was saved. This is what *exactly once* means in practice: not that each click is processed once, but that its effect is saved once.

How big is a checkpoint? At the peak, each of the 16 processors holds about 600,000 / 16 = 37,500 open counts, about 2 MB, and 6,000,000 / 16 = 375,000 ids, about 6 MB: 8 MB per checkpoint, once a minute.

<figure class="wide">
<svg class="fig" viewBox="0 0 640 186" role="img" aria-label="A log partition with offsets 1 to 10; 1 to 5 are counted and saved, 6 to 10 would be reread after a crash. The processor writes count rows and a checkpoint holding offset 5 and its state in one transaction.">
<defs><marker id="cp" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="0" y="24" class="tick" text-anchor="start">log, partition 7</text>
<rect x="0" y="32" width="36" height="30" class="node store"/>
<text x="18" y="52" class="dmono" text-anchor="middle">1</text>
<rect x="40" y="32" width="36" height="30" class="node store"/>
<text x="58" y="52" class="dmono" text-anchor="middle">2</text>
<rect x="80" y="32" width="36" height="30" class="node store"/>
<text x="98" y="52" class="dmono" text-anchor="middle">3</text>
<rect x="120" y="32" width="36" height="30" class="node store"/>
<text x="138" y="52" class="dmono" text-anchor="middle">4</text>
<rect x="160" y="32" width="36" height="30" class="node store"/>
<text x="178" y="52" class="dmono" text-anchor="middle">5</text>
<rect x="200" y="32" width="36" height="30" class="node"/>
<text x="218" y="52" class="dmono" text-anchor="middle">6</text>
<rect x="240" y="32" width="36" height="30" class="node"/>
<text x="258" y="52" class="dmono" text-anchor="middle">7</text>
<rect x="280" y="32" width="36" height="30" class="node"/>
<text x="298" y="52" class="dmono" text-anchor="middle">8</text>
<rect x="320" y="32" width="36" height="30" class="node"/>
<text x="338" y="52" class="dmono" text-anchor="middle">9</text>
<rect x="360" y="32" width="36" height="30" class="node"/>
<text x="378" y="52" class="dmono" text-anchor="middle">10</text>
<text x="100" y="82" class="elab" text-anchor="middle">counted and saved</text>
<text x="300" y="82" class="elab" text-anchor="middle">reread after a crash</text>
<rect x="0" y="110" width="180" height="52" class="node"/>
<text x="90" y="133" class="dmono" text-anchor="middle">processor</text>
<text x="90" y="149" class="elab" text-anchor="middle">counts, ids, watermark</text>
<rect x="220" y="96" width="320" height="82" class="node design"/>
<text x="232" y="114" class="tick" text-anchor="start">one transaction</text>
<rect x="232" y="124" width="140" height="42" class="node"/>
<text x="302" y="142" class="dmono" text-anchor="middle">rows</text>
<text x="302" y="158" class="elab" text-anchor="middle">12:00, link 42, +2</text>
<rect x="386" y="124" width="142" height="42" class="node"/>
<text x="457" y="142" class="dmono" text-anchor="middle">checkpoint</text>
<text x="457" y="158" class="elab" text-anchor="middle">offset 5, state</text>
<line x1="182" y1="136" x2="216" y2="136" class="dedge" marker-end="url(#cp)"/>
</svg>
<figcaption>Rows and checkpoint are saved together. After a crash, the processor loads offset 5 and its state, and rereads from 6.</figcaption>
</figure>

## Stage 8 · Storing and querying

The store holds one row per link per minute with clicks. On average a minute has 60,000 clicks spread over fewer links; say 30,000 link-minutes, so 30,000 × 1,440 = 43,200,000 rows a day, about 1.3 GB at 30 bytes each.

Bob's dashboard asks for his 50 links, per day, for the last 30 days. From the minute table, that's 50 × 30 × 1,440 = 2,160,000 rows to add up, too slow to do on every page load. So as each hour closes, we add its minute rows into an hour table, and each day into a day table. These are *rollups*: the same counts, at coarser grain, computed once.

<figure class="wide">
<svg class="fig" viewBox="0 0 640 132" role="img" aria-label="Minute rows are added up into an hour table every hour and a day table every day. Bob's last hour per minute reads 3,000 rows from the minute table; his last 30 days per day reads 1,500 rows from the day table.">
<defs><marker id="ru" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="30" width="180" height="52" class="node"/>
<text x="90" y="53" class="dmono" text-anchor="middle">minute table</text>
<text x="90" y="69" class="elab" text-anchor="middle">1,440 rows a day, per link</text>
<rect x="230" y="30" width="180" height="52" class="node"/>
<text x="320" y="53" class="dmono" text-anchor="middle">hour table</text>
<text x="320" y="69" class="elab" text-anchor="middle">24 rows a day, per link</text>
<rect x="460" y="30" width="180" height="52" class="node"/>
<text x="550" y="53" class="dmono" text-anchor="middle">day table</text>
<text x="550" y="69" class="elab" text-anchor="middle">1 row a day, per link</text>
<line x1="182" y1="56" x2="226" y2="56" class="dedge" marker-end="url(#ru)"/>
<line x1="412" y1="56" x2="456" y2="56" class="dedge" marker-end="url(#ru)"/>
<text x="204" y="20" class="tick" text-anchor="middle">hourly</text>
<text x="434" y="20" class="tick" text-anchor="middle">daily</text>
<text x="90" y="104" class="elab" text-anchor="middle">last hour, per minute:</text>
<text x="90" y="120" class="dmono" text-anchor="middle">50 × 60 = 3,000 rows</text>
<text x="550" y="104" class="elab" text-anchor="middle">last 30 days, per day:</text>
<text x="550" y="120" class="dmono" text-anchor="middle">50 × 30 = 1,500 rows</text>
</svg>
<figcaption>Rollups. Each query reads the coarsest table that answers it.</figcaption>
</figure>

Bob's 30 days now come from the day table: 50 × 30 = 1,500 rows. His last hour, per minute, comes from the minute table: 50 × 60 = 3,000 rows. Both are milliseconds. A late click adds to its minute row, and to that minute's hour and day rows too.

Queries are by owner, so the store is split by owner: all of Bob's links live on the same machine, and his dashboard asks one machine instead of all of them.

## Stage 9 · Reconciling

Everything so far is fast and, as far as we know, exact. But "as far as we know" is doing a lot of work. A bug in a new version of the processor, a click a day late, a hot link merged wrong: any of these makes a count slightly off, and nothing in the stream would notice.

So we count everything a second time, slowly. Alongside the processors, every raw click is copied from the log to cheap object storage, 8.64 GB a day. Every night, a batch job reads the whole day, removes duplicates across the whole day rather than 10 minutes, counts every link and minute from scratch, and compares its counts with the store. Where they differ, the batch count wins and the store is corrected; if they differ often, something is broken, and someone is alerted.

This pairing has a name, the *lambda architecture*: a fast path for fresh counts and a slow path for exact ones, with the slow one correcting the fast one. It's the page's lever, resolved by having both: fresh counts within a minute, made exact within a day.

## The whole design

<figure class="wide">
<svg class="fig" viewBox="0 0 640 224" role="img" aria-label="Click servers give each click an id and split hot links, appending to a log with 16 partitions. Processors remove duplicates, track the watermark and count, writing rolled-up rows by owner to the store, which the dashboard reads. Raw clicks are also copied to object storage, where a nightly recount corrects the store.">
<defs><marker id="wh" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="30" width="100" height="52" class="node"/>
<text x="50" y="53" class="dmono" text-anchor="middle">click servers</text>
<text x="50" y="69" class="elab" text-anchor="middle">id, hot split</text>
<rect x="120" y="30" width="100" height="52" class="node"/>
<text x="170" y="53" class="dmono" text-anchor="middle">log</text>
<text x="170" y="69" class="elab" text-anchor="middle">16 partitions</text>
<rect x="240" y="30" width="130" height="52" class="node store"/>
<text x="305" y="53" class="dmono" text-anchor="middle">processors</text>
<text x="305" y="69" class="elab" text-anchor="middle">dedup, watermark</text>
<rect x="390" y="30" width="120" height="52" class="node"/>
<text x="450" y="53" class="dmono" text-anchor="middle">store</text>
<text x="450" y="69" class="elab" text-anchor="middle">rollups, by owner</text>
<rect x="530" y="30" width="110" height="52" class="node"/>
<text x="585" y="61" class="dmono" text-anchor="middle">dashboard</text>
<line x1="102" y1="56" x2="116" y2="56" class="dedge" marker-end="url(#wh)"/>
<line x1="222" y1="56" x2="236" y2="56" class="dedge" marker-end="url(#wh)"/>
<line x1="372" y1="56" x2="386" y2="56" class="dedge" marker-end="url(#wh)"/>
<line x1="528" y1="56" x2="512" y2="56" class="dedge" marker-end="url(#wh)"/>
<rect x="120" y="140" width="100" height="52" class="node"/>
<text x="170" y="163" class="dmono" text-anchor="middle">raw clicks</text>
<text x="170" y="179" class="elab" text-anchor="middle">8.64 GB a day</text>
<rect x="240" y="140" width="130" height="52" class="node design"/>
<text x="305" y="163" class="dmono" text-anchor="middle">nightly recount</text>
<text x="305" y="179" class="elab" text-anchor="middle">whole-day dedup</text>
<line x1="170" y1="84" x2="170" y2="136" class="dedge" marker-end="url(#wh)"/>
<line x1="222" y1="166" x2="236" y2="166" class="dedge" marker-end="url(#wh)"/>
<path d="M372,166 L450,166 L450,86" class="dedge" fill="none" marker-end="url(#wh)"/>
<text x="458" y="128" class="tick" text-anchor="start">corrects</text>
<text x="305" y="104" class="elab" text-anchor="middle">fast path: within a minute</text>
<text x="305" y="214" class="elab" text-anchor="middle">slow path: exact by morning</text>
</svg>
<figcaption>The whole design. The fast path gives counts within a minute; the slow path makes them exact by the next morning.</figcaption>
</figure>

Our link through all of it: e1, e2 and e4 arrive and are counted in their minutes. e2's retry has an id the processor has seen, and is dropped. e5 moves the watermark past 12:01:15, so minute 12:00 is written with 2 clicks, along with a checkpoint. e3 arrives late, and its row adds 1, making 3. Bob's dashboard reads 3 and 2. That night, the batch job counts the day's raw clicks, gets 3 and 2 as well, and changes nothing.

| Piece | Fresh or exact | What it buys | What it costs |
|---|---|---|---|
| Log | both | every click kept 7 days, replayable | 60 GB of storage |
| Stream processor | fresh | counts within about a minute | memory: 30 MB of open counts |
| Click ids | exact | retries counted once | 96 MB of ids; signing |
| Watermark, 30 s lag | both | the right minute for late clicks | corrections after a minute is written |
| 16 partitions | fresh | 10,000 clicks per second | a hot link needs splitting |
| Checkpoints | exact | no loss or double count after a crash | 8 MB per processor per minute |
| Rollups | fresh queries | 1,500 rows instead of 2,160,000 | more rows to update for late clicks |
| Nightly recount | exact | every count checked, every day | a second copy of the raw clicks |

## What we left out

Telling real clicks from bots and fraud, which needs its own models and its own page. Counting unique visitors, which needs a sketch like HyperLogLog. Breaking counts down by country, device or campaign, which turns the store into an analytics database. And deleting old raw clicks on a schedule, which matters for privacy as much as for space.

## Further reading

- [Designing Data-Intensive Applications](https://dataintensive.net/), Kleppmann. Chapter 11 covers logs, stream processing, event time and exactly-once.
- [The world beyond batch: Streaming 101](https://www.oreilly.com/radar/the-world-beyond-batch-streaming-101/), Tyler Akidau. Event time against processing time, and windows.
- [The world beyond batch: Streaming 102](https://www.oreilly.com/radar/the-world-beyond-batch-streaming-102/), Tyler Akidau. Watermarks, late data and corrections.
- [An overview of end-to-end exactly-once processing in Apache Flink](https://flink.apache.org/2018/02/28/an-overview-of-end-to-end-exactly-once-processing-in-apache-flink-with-apache-kafka-too/), Piotr Nowojski. How checkpoints and transactions fit together.
- [Exactly-once semantics are possible: here's how Kafka does it](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/), Neha Narkhede. Exactly once inside the log itself.
- [Questioning the lambda architecture](https://www.oreilly.com/radar/questioning-the-lambda-architecture/), Jay Kreps. The case for a single replayable stream instead of two paths.
- [End-to-end exactly-once aggregation over ad streams](https://www.youtube.com/watch?v=hzxytnPcAUM), Yelp. A real system built this way, with offsets stored next to the counts.
