+++
title = "Context Engineering"
description = "Choosing what a model sees on every call."
weight = 2

[extra]
subtitle = "Choosing what a model sees on every call."
status = "7 sections"
+++

A model knows two things: what it learned in training, and what's in its window for this one call. The [LLM fundamentals](@/agentic-systems/llm-fundamentals.md) page ended there. By the time we use a model, its training is fixed. The window is ours: every token in it is put there by our code. So in a system built around an unpredictable component, the window is the most deterministic lever we have.

*Context engineering* is deciding what goes into the model's window on each call: the instructions, the tools it can use, the data, what has happened so far, and in what order.

It matters in both directions. With too little, the model reasons well about the wrong things: it can't ask for a log line it doesn't know exists, so it fills the gap with something plausible. With too much, every call costs more and takes longer, and the evidence that matters gets buried among the evidence that doesn't.

Let's put numbers on it. Say the window holds 200,000 tokens. The checkout service writes 2,000 log lines a minute at about 25 tokens a line, which is 2,000 × 25 = 50,000 tokens a minute. The hour before an incident is 60 × 50,000 = 3,000,000 tokens: 15 full windows, for one service. We can't send everything, so something has to choose. And even a window we could fill shouldn't be filled: at $3 per million tokens, a full one costs 200,000 × $3 / 1,000,000 = $0.60 to read, on every call.

The lever this page keeps coming back to is completeness against focus: everything the model might need, against only what it needs. Cost and speed follow focus.

We'll follow the assistant from the last page, with one change: it can now call tools to search logs, read metrics and list deploys. The next page builds the loop around it. Here we need one fact about that loop: every call sends the whole window again, so each tool result is read again by every later call. The question is the same:

```text
Checkout errors jumped from 0.1% to 5% at 14:05. Why?
```

1. [What goes into the window](#1-what-goes-into-the-window): instructions, tools, examples, history.
2. [The budget](#2-the-budget): how fast a window grows, in tokens and dollars.
3. [Up front or on demand](#3-up-front-or-on-demand): what we load, and what the model fetches.
4. [Caching](#4-caching): keeping the start of the window the same.
5. [Shrinking](#5-shrinking): trimming, summarizing and handing work to subagents.
6. [Memory outside the window](#6-memory-outside-the-window): notes the model writes and reads back.
7. [When context goes wrong](#7-when-context-goes-wrong): missing evidence, stale guesses and instructions that disagree.

## 1 · What goes into the window

Every call is a list of messages, and every message is tokens. Here's our assistant's 10th call, drawn to scale:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 140" role="img" aria-label="One bar, 50,000 tokens wide. The first sliver is the system prompt (1,000), tools (3,000) and examples (1,000); the remaining nine tenths are nine tool results of 5,000 tokens each.">
<rect x="10" y="64" width="12" height="28" class="bar ours"/>
<line x1="16.0" y1="20" x2="16.0" y2="64" class="grid"/>
<text x="22.0" y="16" class="dmono" text-anchor="start">system prompt: 1,000</text>
<rect x="22" y="64" width="36" height="28" class="bar ours"/>
<line x1="40.0" y1="36" x2="40.0" y2="64" class="grid"/>
<text x="46.0" y="32" class="dmono" text-anchor="start">tools: 3,000</text>
<rect x="58" y="64" width="12" height="28" class="bar ours"/>
<line x1="64.0" y1="52" x2="64.0" y2="64" class="grid"/>
<text x="70.0" y="48" class="dmono" text-anchor="start">examples: 1,000</text>
<rect x="71" y="64" width="58" height="28" class="bar"/>
<rect x="131" y="64" width="58" height="28" class="bar"/>
<rect x="191" y="64" width="58" height="28" class="bar"/>
<rect x="251" y="64" width="58" height="28" class="bar"/>
<rect x="311" y="64" width="58" height="28" class="bar"/>
<rect x="371" y="64" width="58" height="28" class="bar"/>
<rect x="431" y="64" width="58" height="28" class="bar"/>
<rect x="491" y="64" width="58" height="28" class="bar"/>
<rect x="551" y="64" width="58" height="28" class="bar"/>
<text x="10" y="112" class="tick" text-anchor="start">0</text>
<text x="610.0" y="112" class="tick" text-anchor="end">50,000 tokens</text>
<text x="350.0" y="130" class="elab" text-anchor="middle">9 tool results, 5,000 tokens each</text>
</svg>
<figcaption>The 10th call, to scale. The instructions, tools and examples are a sliver at the start; almost everything is tool results.</figcaption>
</figure>

The *system prompt* holds our instructions. It's tempting to write it as a list of rules: if the error rate is above 1%, check deploys; if latency is up, check the database. But a list of if-else rules is trying to make the model into a deterministic program, and it breaks in the same place a program does, on the case nobody wrote down. What works better is the goal, the constraints and how to judge evidence, at the level a good engineer would brief a colleague. Ours is about 1,000 tokens.

The *tool descriptions* come next: each tool's name, what it does, and its parameters. They're context too, read on every call. Our 6 tools at about 500 tokens each are 3,000 tokens. Tools that overlap, like `search_logs` and `grep_logs`, make the model guess between them, so fewer, clearly different tools are better.

*Examples* are a few worked cases: a past incident, the tools that were called, and the diagnosis that came out. Two good examples steer the format and the way of reasoning better than a page of rules. The model copies them closely, though, so they should differ from each other, or every diagnosis will look like the first example. Ours are 2 × 500 = 1,000 tokens.

Then the *history*: the question, each tool call the model made, and each result that came back. That's where nearly all the tokens are, and it's the only part that grows.

## 2 · The budget

Say an investigation takes 10 calls, and each one asks for a log search that returns 200 lines, which is 200 × 25 = 5,000 tokens. The fixed start (system prompt, tools and examples) is 1,000 + 3,000 + 1,000 = 5,000 tokens. Ignoring the model's own short replies, the 1st call reads 5,000 tokens, the 2nd reads 10,000, and the 10th reads 5,000 + 9 × 5,000 = 50,000:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 238" role="img" aria-label="Paired bars for calls 1 to 10. With raw results the window grows from 5,000 to 50,000 tokens; with trimmed results it grows from 5,000 to 9,500.">
<line x1="40" y1="196" x2="630" y2="196" class="grid"/>
<rect x="52" y="181" width="22" height="15" class="bar"/>
<rect x="76" y="181" width="22" height="15" class="bar ours"/>
<text x="75" y="212" class="tick" text-anchor="middle">1</text>
<rect x="110" y="166" width="22" height="30" class="bar"/>
<rect x="134" y="180" width="22" height="16" class="bar ours"/>
<text x="133" y="212" class="tick" text-anchor="middle">2</text>
<rect x="168" y="151" width="22" height="45" class="bar"/>
<rect x="192" y="178" width="22" height="18" class="bar ours"/>
<text x="191" y="212" class="tick" text-anchor="middle">3</text>
<rect x="226" y="136" width="22" height="60" class="bar"/>
<rect x="250" y="176" width="22" height="20" class="bar ours"/>
<text x="249" y="212" class="tick" text-anchor="middle">4</text>
<rect x="284" y="121" width="22" height="75" class="bar"/>
<rect x="308" y="175" width="22" height="21" class="bar ours"/>
<text x="307" y="212" class="tick" text-anchor="middle">5</text>
<rect x="342" y="106" width="22" height="90" class="bar"/>
<rect x="366" y="174" width="22" height="22" class="bar ours"/>
<text x="365" y="212" class="tick" text-anchor="middle">6</text>
<rect x="400" y="91" width="22" height="105" class="bar"/>
<rect x="424" y="172" width="22" height="24" class="bar ours"/>
<text x="423" y="212" class="tick" text-anchor="middle">7</text>
<rect x="458" y="76" width="22" height="120" class="bar"/>
<rect x="482" y="170" width="22" height="26" class="bar ours"/>
<text x="481" y="212" class="tick" text-anchor="middle">8</text>
<rect x="516" y="61" width="22" height="135" class="bar"/>
<rect x="540" y="169" width="22" height="27" class="bar ours"/>
<text x="539" y="212" class="tick" text-anchor="middle">9</text>
<rect x="574" y="46" width="22" height="150" class="bar"/>
<rect x="598" y="168" width="22" height="28" class="bar ours"/>
<text x="597" y="212" class="tick" text-anchor="middle">10</text>
<text x="335" y="228" class="tick" text-anchor="middle">call</text>
<text x="585" y="40" class="val" text-anchor="middle">50,000</text>
<text x="609" y="161.5" class="val" text-anchor="middle">9,500</text>
<text x="63" y="175" class="val" text-anchor="middle">5,000</text>
<rect x="60" y="14" width="12" height="12" class="bar"/>
<text x="78" y="24" class="elab" text-anchor="start">raw results, 5,000 tokens each</text>
<rect x="60" y="34" width="12" height="12" class="bar ours"/>
<text x="78" y="44" class="elab" text-anchor="start">trimmed to 500 each (section 5)</text>
</svg>
<figcaption>The window on each of the 10 calls. Each result stays in every later call, so the raw window grows by 5,000 tokens a call.</figcaption>
</figure>

Every result is read again by every later call, so the total grows much faster than the window. The 10 calls read 5,000 × (1 + 2 + … + 10) = 5,000 × 55 = 275,000 tokens: $0.825 for one investigation, to answer one question. Most of those tokens are log lines that said nothing useful the first time.

Cost isn't the only problem. [Section 7](@/agentic-systems/llm-fundamentals.md#7-the-context-window-and-chat) of the last page showed that models miss what's in the middle of a long window, and newer tests find accuracy dropping as the input grows even on simple tasks, an effect sometimes called *context rot*. A 50,000-token window of mostly routine log lines is a worse place to reason than a 9,500-token window of the lines that matter. The short bars show that window; section 5 shows how to get there.

## 3 · Up front or on demand

There are two ways to get data into the window. We can load it *up front*: our code decides what's relevant and puts it in before the first call. Or the model can fetch it *on demand*: we give it tools, and it asks for what it needs as it goes.

<figure class="wide">
<svg class="fig" viewBox="0 0 640 222" role="img" aria-label="Two flows. Up front: our code picks data, puts it in the window, and the model reads it. On demand: the model asks for search_logs, our code runs it, the result goes into the window, and the next call reads it.">
<defs><marker id="fe" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<text x="0" y="16" class="nline" text-anchor="start">up front</text>
<rect x="0" y="28" width="170" height="40" class="node"/>
<text x="85" y="53" class="dmono" text-anchor="middle">our code picks</text>
<rect x="250" y="28" width="110" height="40" class="node store"/>
<text x="305" y="53" class="dmono" text-anchor="middle">window</text>
<rect x="440" y="28" width="110" height="40" class="node"/>
<text x="495" y="53" class="dmono" text-anchor="middle">model</text>
<line x1="172" y1="48" x2="246" y2="48" class="dedge" marker-end="url(#fe)"/>
<line x1="362" y1="48" x2="436" y2="48" class="dedge" marker-end="url(#fe)"/>
<text x="0" y="110" class="nline" text-anchor="start">on demand</text>
<rect x="0" y="122" width="110" height="40" class="node"/>
<text x="55" y="147" class="dmono" text-anchor="middle">model</text>
<rect x="250" y="122" width="170" height="40" class="node"/>
<text x="335" y="147" class="dmono" text-anchor="middle">our code runs it</text>
<rect x="500" y="122" width="110" height="40" class="node store"/>
<text x="555" y="147" class="dmono" text-anchor="middle">window</text>
<line x1="112" y1="142" x2="246" y2="142" class="dedge" marker-end="url(#fe)"/>
<text x="180" y="134" class="dmono" text-anchor="middle">search_logs(…)</text>
<line x1="422" y1="142" x2="496" y2="142" class="dedge" marker-end="url(#fe)"/>
<text x="459" y="134" class="elab" text-anchor="middle">result</text>
<line x1="555" y1="164" x2="555" y2="196" class="dedge dash"/><line x1="555" y1="196" x2="55" y2="196" class="dedge dash"/>
<line x1="55" y1="196" x2="55" y2="166" class="dedge dash" marker-end="url(#fe)"/>
<text x="305" y="212" class="elab" text-anchor="middle">the next call reads it, and may ask for more</text>
</svg>
<figcaption>Up front, our code guesses what matters before the first call. On demand, the model asks for it as the evidence comes in, one call at a time.</figcaption>
</figure>

Up front is cheap and predictable: one call, and our code decides exactly what's there. But it's a guess made before anyone knows the cause. If we load checkout's logs and the cause is in the payment service, the model can't see it.

On demand costs more calls, but each one is aimed: the model reads the error rate, sees it jump at 14:05, asks for deploys around 14:00, and only then searches the logs of the service that changed. It's how a person investigates, and it only loads what the investigation has shown to be worth reading.

The best mix is usually both. Load what's cheap and always needed: the alert, the error rate around it, the deploys of the last hour. Let the model fetch everything else. This is the same rule as the rest of the series, applied to data: our code decides whatever can be decided in advance, and the model decides the rest.

Some sources can't be searched by filters at all. Past postmortems are prose, and the one that matters might say "the pool ran dry" where our search says "connection limit". For those, we split the text into chunks, store each chunk's [embedding](@/agentic-systems/llm-fundamentals.md#3-embeddings), and fetch the chunks closest to the question. That's *retrieval*, and to the window it's one more tool result.

## 4 · Caching

Reading a prompt means running every token through every layer, and [section 8](@/agentic-systems/llm-fundamentals.md#8-prefill-and-decode) of the last page showed the model keeps that work for each token in its KV cache. Providers can keep that cache between calls too. If a call starts with exactly the same tokens as an earlier one, the work for that shared start is reused, and those tokens are billed at a fraction of the price, often a tenth.

The catch is the word *start*. The cache only matches from the first token onwards, and it stops at the first token that's different. Everything after that is read in full again:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 226" role="img" aria-label="Three calls. Call 1 reads 5,000 new tokens. Call 2 reuses those 5,000 from the cache and reads 5,000 new. Call 3 reuses 10,000 and reads 5,000 new. A fourth row shows call 3 with a timestamp at the start: all 15,000 tokens are read in full.">
<text x="162" y="31" class="dmono" text-anchor="end">call 1</text>
<rect x="173" y="14" width="88" height="24" class="bar ours"/>
<text x="272.0" y="31" class="elab" text-anchor="start">5,000 new</text>
<text x="162" y="67" class="dmono" text-anchor="end">call 2</text>
<rect x="173" y="50" width="88" height="24" class="bar"/>
<rect x="263" y="50" width="88" height="24" class="bar ours"/>
<text x="362.0" y="67" class="elab" text-anchor="start">5,000 new, 5,000 cached</text>
<text x="162" y="103" class="dmono" text-anchor="end">call 3</text>
<rect x="173" y="86" width="178" height="24" class="bar"/>
<rect x="353" y="86" width="88" height="24" class="bar ours"/>
<text x="452.0" y="103" class="elab" text-anchor="start">5,000 new, 10,000 cached</text>
<text x="162" y="153" class="dmono" text-anchor="end">call 3, timestamp first</text>
<rect x="173" y="136" width="268" height="24" class="bar ours"/>
<text x="452.0" y="153" class="elab" text-anchor="start">15,000 new</text>
<rect x="172" y="186" width="12" height="12" class="bar"/>
<text x="190" y="196" class="elab" text-anchor="start">from the cache, a tenth of the price</text>
<rect x="172" y="206" width="12" height="12" class="bar ours"/>
<text x="190" y="216" class="elab" text-anchor="start">read in full</text>
</svg>
<figcaption>Each call's start is the last call's whole window, so only the new result is read in full. A timestamp at the very start makes every call different from its first token.</figcaption>
</figure>

That's why the window is built in a fixed order, from what never changes to what changes most:

```python
def build_window(system: str, tools: list[dict],
                 examples: list[dict], history: list[dict],
                 question: str) -> list[dict]:
    # Never changes during an investigation: cached.
    start = [{"role": "system", "content": system},
             {"role": "tools", "content": tools},
             *examples]
    # Grows by one result per call, and is never edited.
    return start + history + [{"role": "user",
                               "content": question}]
```

The system prompt, the tools and the examples are the same in all 10 calls, so they're always cached. And because the history only grows at the end and is never edited, each call's start is the previous call's whole window. Of our 275,000 tokens, only the first call's 5,000 and the 9 new results of 5,000 are read for the first time: 5,000 + 9 × 5,000 = 50,000. The other 225,000 come from the cache.

Small things break this. A timestamp in the first line of the system prompt, like `current time: 14:07:31`, makes every call different from its first line, so nothing is ever reused. Adding or removing a tool in the middle of an investigation changes the start too. And so does editing an old result in the history, which matters for the next section: we shrink results when they come in, not later.

There's a second kind of cache with a similar name. A *semantic cache* stores whole answers, keyed by the question's [embedding](@/agentic-systems/llm-fundamentals.md#3-embeddings). When a new question lands close enough to an old one, it returns the old answer without calling the model at all. For a support bot that hears "where's my order?" a thousand ways a day, that saves most of the calls. For us it's dangerous: "checkout errors jumped at 14:05" and "checkout errors jumped at 15:05" sit right next to each other in embedding space, and they're different incidents with different causes. Close in meaning isn't the same question, so a semantic cache only suits questions whose answers don't depend on the details, and ours do.

## 5 · Shrinking

The cheapest token is one that never goes in. The first place to shrink is the tool result, before it joins the history. A log search that returns 200 lines doesn't need to show all 200:

```python
def trim(lines: list[str], keep: int = 20) -> str:
    # A search returned 200 lines; keep the ones that matter.
    errors = [l for l in lines if " ERROR " in l]
    head = lines[:3]  # what the time range looked like
    picked = (head + errors)[:keep]
    dropped = len(lines) - len(picked)
    note = f"[{dropped} more lines; narrow the search]"
    return "\n".join(picked + ([note] if dropped else []))
```

The error lines are the point of the search, and the first few lines show what normal looked like. The note at the end matters most: it tells the model that something was dropped and how to get it, so it doesn't conclude that the rest doesn't exist. Twenty lines of 25 tokens is 500 tokens instead of 5,000, and the 10th call reads 5,000 + 9 × 500 = 9,500 tokens. The 10 calls together read 10 × 5,000 + 500 × (0 + 1 + … + 9) = 50,000 + 22,500 = 72,500 tokens, about a quarter of the 275,000.

The second place is the history itself. When it gets long, we can ask the model to write a summary of what it has found so far, say 1,000 tokens: what it checked, what it ruled out, and what it suspects. Then we start a new window with the same fixed start, the summary and the question. This is a *summarized handoff*. It loses detail, and the cache starts over after the fixed start, so it's for long investigations, not every call. Some providers now offer this as *compaction*, clearing old tool results or summarizing for us when the window fills; it's the same trade with less code.

The third is to give the reading to someone else. A *subagent* is a separate call with its own fresh window and a narrow job: "read the database metrics and logs from 13:50 to 14:10, and report anything unusual in under 200 tokens."

<figure class="wide">
<svg class="fig" viewBox="0 0 640 190" role="img" aria-label="A main agent sends a task to two subagents, one for the database and one for payments. Each reads 40,000 tokens in its own window and sends back a 200-token report.">
<defs><marker id="sa" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="120" y="10" width="400" height="50" class="node store"/>
<text x="320" y="32" class="dmono" text-anchor="middle">main agent</text>
<text x="320" y="48" class="elab" text-anchor="middle">keeps the decisions</text>
<rect x="40" y="130" width="240" height="50" class="node"/>
<text x="160" y="152" class="dmono" text-anchor="middle">subagent: database</text>
<text x="160" y="168" class="elab" text-anchor="middle">reads 40,000 tokens</text>
<line x1="100" y1="62" x2="100" y2="126" class="dedge dash" marker-end="url(#sa)"/>
<text x="94" y="98" class="elab" text-anchor="end">task</text>
<line x1="220" y1="128" x2="220" y2="64" class="dedge" marker-end="url(#sa)"/>
<text x="226" y="98" class="elab" text-anchor="start">200 tokens</text>
<rect x="360" y="130" width="240" height="50" class="node"/>
<text x="480" y="152" class="dmono" text-anchor="middle">subagent: payments</text>
<text x="480" y="168" class="elab" text-anchor="middle">reads 40,000 tokens</text>
<line x1="420" y1="62" x2="420" y2="126" class="dedge dash" marker-end="url(#sa)"/>
<text x="414" y="98" class="elab" text-anchor="end">task</text>
<line x1="540" y1="128" x2="540" y2="64" class="dedge" marker-end="url(#sa)"/>
<text x="546" y="98" class="elab" text-anchor="start">200 tokens</text>
</svg>
<figcaption>Each subagent does its reading in its own window. The main window only gets the reports.</figcaption>
</figure>

The subagent might read 40,000 tokens to write those 200. The tokens are still paid for; what's saved is the main window, which gets the conclusion without the reading. Two subagents can also read at the same time. The cost is that subagents don't see each other's windows, so they're good at reading and reporting, and bad at decisions that depend on each other. The main agent should keep the decisions.

## 6 · Memory outside the window

The model remembers nothing between calls, but the system can. *Memory* is anything the agent writes somewhere outside the window and our code reads back in later.

Within one investigation, the simplest memory is a notes file. Every few calls the model updates it: "deploy 4812 at 14:03 changed the connection pool size. Database latency flat from 13:50 to 14:10. Next: compare pool settings before and after." Unlike the history, the notes are rewritten, not appended, so they stay short and always say the current state. They also survive a summarized handoff whole.

Across investigations, memory is what makes the 50th incident easier than the 1st. After each one we can store the cause and the evidence that found it, and the next investigation can fetch the ones that look similar, by the same retrieval as section 3.

Who writes a memory matters as much as what's in it. There are three options. The model can decide, by calling a `remember` tool when it finds something worth keeping; it sees what matters, but it may also save its own wrong guesses. Our code can write it when the fact is known for certain, like the confirmed cause from the postmortem rather than the agent's diagnosis. Or a background job can read each finished investigation afterwards and pull out what's worth keeping, which adds nothing to the time the on-call engineer waits. For our assistant, the cause comes from code and the lessons from the background job: deterministic where we can.

Memory is context too, with the same rules. Our code decides what's loaded, it costs tokens on every call it's in, and it can be wrong. A note that says "checkout errors are usually the database" will steer every future investigation towards the database. So memories need a date, and the source they came from.

## 7 · When context goes wrong

Most failures of a well-built agent aren't the model reasoning badly. They're the model reasoning well about the wrong window. Three show up again and again.

**Missing evidence.** The model can only weigh what it sees. If our up-front loading picked checkout's logs and the cause is in the payment service, a sensible diagnosis about checkout comes back, and it's wrong. The fix is to load a wide, shallow view up front, like the error rate of every service around 14:05, and let the model go deep on demand. A wide view is cheap; a missing one can't be noticed.

**Stale conclusions.** At the 3rd call the model writes "this looks like the database". At the 6th, the database metrics come back flat. But the early guess is still in the history, and every later call reads it again, so the model keeps returning to it. The fix is the notes file from section 6: a current list of suspects with what ruled each one out, rewritten as evidence arrives, so the latest state is the one the model reads last.

**Instructions that disagree.** Our system prompt says the assistant is read-only. At the 4th call, a search returns a runbook that says "if the pool is exhausted, restart the checkout service." Which wins? Usually the system prompt, but not always, and "usually" isn't good enough for a restart. Two things help: label what comes from tools as data, not instructions, and don't rely on the window for anything that must never happen. If the assistant has no tool that can restart a service, no text anywhere can make it restart one. That's the rule of this series again: where the model's unpredictability could hurt, deterministic code holds the line.

## The whole picture

Our investigation, before and after:

| Technique | What it does | Our numbers | What it costs |
|---|---|---|---|
| Fixed order | stable start first, history appended | 225,000 of 275,000 tokens cached | nothing, if we keep the order |
| Load some up front | alert, error rates, deploys | 1 call instead of several | a guess about what matters |
| Fetch on demand | the model searches as it goes | only what the evidence points to | more calls |
| Trim results | 20 lines, with a note | 5,000 → 500 tokens per result | lines the model might have wanted |
| Summarized handoff | replace history with a summary | 50,000 → about 6,000 tokens | detail, and the cache |
| Subagents | read elsewhere, report briefly | 40,000 tokens read, 200 kept | they can't coordinate |
| Notes | current state, rewritten | a few hundred tokens | can go stale if not dated |

Every row moves along the same lever: giving up a little completeness to keep the window focused, with our code deciding which little.

## What we left out

Retrieval in depth: chunking, ranking and the stores built for it. How each provider's cache and compaction work in detail, and their prices. And tuning prompts automatically, which needs the measuring that the evals page is about.

## Further reading

- [Context engineering](https://simonwillison.net/2025/Jun/27/context-engineering/), Simon Willison. Why the term fits better than "prompt engineering".
- [How to fix your context](https://simonwillison.net/2025/Jun/29/how-to-fix-your-context/), Simon Willison. Notes on the fixes for the failures in section 7.
- [How contexts fail, and how to fix them](https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html), Drew Breunig. Names for the ways a long window goes wrong.
- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents), Anthropic. System prompts at the right level, fetching on demand, compaction and notes.
- [Context engineering for AI agents: lessons from building Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus), Yichao Ji. Why a stable, append-only window matters for the cache.
- [Context rot](https://research.trychroma.com/context-rot), Chroma. How accuracy falls as the input grows.
- [Lost in the Middle](https://arxiv.org/abs/2307.03172), Liu and others. Models miss what's in the middle of long prompts.
- [Don't build multi-agents](https://cognition.ai/blog/dont-build-multi-agents), Cognition. The case against subagents that make decisions.
