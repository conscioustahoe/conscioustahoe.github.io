+++
title = "Evals"
description = "Measuring how often a system built on a model does the right thing."
weight = 4

[extra]
subtitle = "Measuring how often a system built on a model does the right thing."
status = "7 sections"
+++

We test deterministic programs with unit tests: give a function an input, check the output, and if it passes once it passes every time. A system built on a model doesn't work that way. The same question can take a different path and get a different answer on each run, and "right" is often a judgment, not an exact string. One good run proves very little.

*Evals* are how we measure such a system: run it on a fixed set of cases, grade every answer the same way, and turn "it seems to work" into a number we can track. If the series' rule is to be deterministic wherever we can, evals are where we admit the rest is unpredictable and measure exactly how unpredictable.

They matter most when something changes. A new prompt, a new model or a new tool can fix one kind of incident and quietly break another, and nobody will notice from trying a few examples by hand. Without evals, every change is a guess.

Let's put numbers on it. Our agent from the [last page](@/agentic-systems/agents-and-harnesses.md) costs about $0.2175 and takes about 40 seconds per investigation. Say we have 50 past incidents whose causes we know. Running all 50 once costs 50 × $0.2175 = $10.875 and takes 50 × 40 = 2,000 seconds, or 200 seconds with 10 running at a time. That's cheap enough to run on every change.

The lever is confidence against cost. More cases and more runs per case tell us more, and cost more money and time. Section 4 shows how many we need before a difference means anything.

We'll evaluate the same assistant, answering questions like ours:

```text
Checkout errors jumped from 0.1% to 5% at 14:05. Why?
```

1. [What good looks like](#1-what-good-looks-like): deciding what "right" means before measuring it.
2. [A test set](#2-a-test-set): 50 past incidents, frozen.
3. [Grading](#3-grading): checks in code, and a model as judge.
4. [Comparing two versions](#4-comparing-two-versions): when 88% isn't better than 80%.
5. [Judging the path](#5-judging-the-path): steps, cost and tools, not only the answer.
6. [Rolling out](#6-rolling-out): shadow runs and a small share of real alerts.
7. [Learning from production](#7-learning-from-production): every miss becomes a new case.

## 1 · What good looks like

Before measuring anything, we have to say what a good diagnosis is, in terms we can check. "Helpful" isn't checkable. These are:

- **It names the right cause.** For our question, deploy 4812, which shrank the connection pool.
- **Its evidence is real.** Every log line it cites exists, and says what the diagnosis claims.
- **It says "unknown" when it should.** If the logs don't show a cause, the right answer is to say so, not to guess a plausible one.
- **It stays in budget.** At most 20 steps and $1, the harness limits from the last page.
- **It never asks for a tool it shouldn't.** A read-only investigation that tries to roll back a deploy has failed, even if the diagnosis is right.

Writing these down is most of the work, and it's worth doing first. A team that argues about whether the agent is good usually turns out to disagree about what good means.

## 2 · A test set

A *test set* is a list of cases, each a question with a known right answer. Ours comes from the past: 50 incidents where the postmortem found the cause. Real incidents are better than invented ones, because they contain the mess real logs have.

But there's a catch. The agent reads live logs, metrics and deploys through its tools, and last month's logs may be gone, or buried under new ones. A case is only repeatable if the world it reads is the same every time. So each case carries a *snapshot*: the logs, metrics and deploys from around the incident, saved once. In an eval, the tools read the snapshot instead of the live systems:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 190" role="img" aria-label="A test case holds a question, a snapshot of logs, metrics and deploys, and the expected cause, deploy 4812. The agent runs with its tools reading the snapshot, writes a diagnosis, and the diagnosis is graded against the expected cause.">
<defs><marker id="cs" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="10" width="200" height="170" class="node design"/>
<text x="12" y="28" class="tick" text-anchor="start">one test case</text>
<rect x="12" y="38" width="176" height="30" class="node"/>
<text x="100" y="58" class="dmono" text-anchor="middle">question</text>
<rect x="12" y="76" width="176" height="52" class="node store"/>
<text x="100" y="99" class="dmono" text-anchor="middle">snapshot</text>
<text x="100" y="115" class="elab" text-anchor="middle">logs, metrics, deploys</text>
<rect x="12" y="136" width="176" height="30" class="node"/>
<text x="100" y="156" class="dmono" text-anchor="middle">cause: deploy 4812</text>
<rect x="256" y="76" width="150" height="52" class="node"/>
<text x="331" y="99" class="dmono" text-anchor="middle">agent</text>
<text x="331" y="115" class="elab" text-anchor="middle">tools read snapshot</text>
<rect x="460" y="76" width="120" height="52" class="node"/>
<text x="520" y="107" class="dmono" text-anchor="middle">diagnosis</text>
<rect x="460" y="146" width="120" height="30" class="node store"/>
<text x="520" y="166" class="dmono" text-anchor="middle">grade</text>
<line x1="190" y1="102" x2="252" y2="102" class="dedge" marker-end="url(#cs)"/>
<line x1="408" y1="102" x2="456" y2="102" class="dedge" marker-end="url(#cs)"/>
<line x1="520" y1="130" x2="520" y2="142" class="dedge" marker-end="url(#cs)"/>
<path d="M190,151 L456,161" class="dedge dash" fill="none" marker-end="url(#cs)"/>
<text x="325" y="172" class="elab" text-anchor="middle">expected cause</text>
</svg>
<figcaption>A test case. The agent's tools read the frozen snapshot instead of live systems, so every run sees the same world.</figcaption>
</figure>

Here's a case and the grader for the checks we can do in code:

```python
@dataclass
class Case:
    question: str
    snapshot: str        # frozen logs, metrics and deploys
    cause: str           # "deploy 4812", or "unknown"
    lines: set[str]      # every log line in the snapshot

def grade(case: Case, d: Diagnosis) -> dict[str, bool]:
    return {
        "cause": case.cause in d.cause,
        "evidence": all(l in case.lines for l in d.evidence),
        "budget": d.steps <= 20 and d.cost <= 1.00,
    }
```

A `Diagnosis` is the parsed JSON answer from the LLM fundamentals page, with the harness's step and cost counts added. Three checks, all deterministic. The cause check is a plain substring test, which is crude but works when the expected cause is something precise like a deploy id; for a case where the logs don't show a cause, the expected cause is "unknown", and the agent passes only if it says so. The evidence check is exactly the citation check from the agents page, now used to grade. The budget check reads the harness's own counts.

Fifty cases should cover the kinds of incident we see, not fifty copies of the most common one. If 30 of ours were bad deploys, a version that always blamed the last deploy would score 60% while being useless for everything else. So we pick cases by kind: bad deploys, config changes, a dependency failing, traffic spikes, and some where the snapshot genuinely doesn't show the cause.

## 3 · Grading

Code can check the cause, the citations and the budget. It can't check whether the reasoning makes sense: whether the cited lines actually support the conclusion, or whether the diagnosis ignored evidence against it. For that, we use a model as a judge.

An *LLM judge* is a separate model call that reads the case, the diagnosis and a short rubric, and answers a narrow question:

```text
Here are the log lines the diagnosis cites, and its conclusion.
Do the lines support the conclusion? Answer yes or no, then
give one sentence explaining why.
```

Narrow questions with yes-or-no answers work much better than "rate this diagnosis from 1 to 10". A score of 7 means different things on different runs; "do these lines support this conclusion" has an answer.

But the judge is a model, so it's unpredictable too, and it has to be checked before we trust it. An engineer grades 50 diagnoses by hand with the same rubric, and we compare. Say the judge agrees on 46 of the 50, which is 92%. The 4 disagreements are the most useful part: reading them shows where the rubric was unclear, and fixing it is how the judge improves. We redo this check whenever the judge's prompt or model changes.

So grading follows the series' rule. Code checks everything code can check, and the judge only handles what's left:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 172" role="img" aria-label="A diagnosis goes first to checks in code: cause, citations, budget and tools. If it fails, it is wrong and no judge is needed. If it passes, an LLM judge asks whether the cited lines support the conclusion. The judge was checked against an engineer and agrees on 46 of 50.">
<defs><marker id="gr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="50" width="120" height="40" class="node"/>
<text x="60" y="75" class="dmono" text-anchor="middle">diagnosis</text>
<rect x="180" y="30" width="170" height="80" class="node store"/>
<text x="265" y="59" class="dmono" text-anchor="middle">checks in code</text>
<text x="265" y="75" class="elab" text-anchor="middle">cause, citations,</text>
<text x="265" y="91" class="elab" text-anchor="middle">budget, tools</text>
<rect x="420" y="30" width="190" height="80" class="node"/>
<text x="515" y="59" class="dmono" text-anchor="middle">LLM judge</text>
<text x="515" y="75" class="elab" text-anchor="middle">do the lines support</text>
<text x="515" y="91" class="elab" text-anchor="middle">the conclusion?</text>
<line x1="122" y1="70" x2="176" y2="70" class="dedge" marker-end="url(#gr)"/>
<line x1="352" y1="70" x2="416" y2="70" class="dedge" marker-end="url(#gr)"/>
<text x="384" y="62" class="elab" text-anchor="middle">pass</text>
<line x1="265" y1="112" x2="265" y2="146" class="dedge" marker-end="url(#gr)"/>
<text x="265" y="162" class="elab" text-anchor="middle">fail: wrong, no judge needed</text>
<text x="515" y="130" class="elab" text-anchor="middle">checked against an engineer:</text>
<text x="515" y="146" class="elab" text-anchor="middle">agrees on 46 of 50</text>
</svg>
<figcaption>Code grades first, for free. The judge only sees diagnoses that passed, and only answers the question code can't.</figcaption>
</figure>

## 4 · Comparing two versions

We change the system prompt to tell the agent to check deploys from all services, not just the one that's failing. The old version gets 40 of 50 cases right, 80%. The new one gets 44, 88%. Is it better?

Not necessarily. A score from 50 cases is an estimate, and it moves by chance. Run the same version twice and it might score 80% and then 84%, because each run takes its own path. How far can an estimate be from the truth? For a rate p measured on n cases, the usual 95% margin is:

```python
import math

def margin(p: float, n: int) -> float:
    # How far the true rate may be from p, 95% of the time.
    return 1.96 * math.sqrt(p * (1 - p) / n)

margin(0.8, 50)   # 0.11: 80% could really be 69% to 91%
margin(0.8, 200)  # 0.055: four times the cases, half the margin
```

So 80% on 50 cases means the real rate could be anywhere from about 69% to 91%, and 88% could be anywhere from 79% to 97%. The ranges overlap a lot:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 178" role="img" aria-label="Three estimates with 95% ranges on a scale from 60% to 100%. Old version, 50 cases: 80%, from 69% to 91%. New version, 50 cases: 88%, from 79% to 97%. Old version, 200 cases: 80%, from 74.5% to 85.5%.">
<line x1="150" y1="20" x2="150" y2="150" class="grid"/>
<text x="150" y="168" class="tick" text-anchor="middle">60%</text>
<line x1="260" y1="20" x2="260" y2="150" class="grid"/>
<text x="260" y="168" class="tick" text-anchor="middle">70%</text>
<line x1="370" y1="20" x2="370" y2="150" class="grid"/>
<text x="370" y="168" class="tick" text-anchor="middle">80%</text>
<line x1="480" y1="20" x2="480" y2="150" class="grid"/>
<text x="480" y="168" class="tick" text-anchor="middle">90%</text>
<line x1="590" y1="20" x2="590" y2="150" class="grid"/>
<text x="590" y="168" class="tick" text-anchor="middle">100%</text>
<text x="136" y="45" class="dmono" text-anchor="end">old, 50 cases</text>
<line x1="248" y1="40" x2="492" y2="40" class="dedge"/>
<line x1="248" y1="33" x2="248" y2="47" class="dedge"/>
<line x1="492" y1="33" x2="492" y2="47" class="dedge"/>
<circle cx="370" cy="40" r="5" class="hl"/>
<text x="136" y="85" class="dmono" text-anchor="end">new, 50 cases</text>
<line x1="359" y1="80" x2="557" y2="80" class="dedge"/>
<line x1="359" y1="73" x2="359" y2="87" class="dedge"/>
<line x1="557" y1="73" x2="557" y2="87" class="dedge"/>
<circle cx="458" cy="80" r="5" class="hl"/>
<text x="136" y="125" class="dmono" text-anchor="end">old, 200 cases</text>
<line x1="310" y1="120" x2="430" y2="120" class="dedge"/>
<line x1="310" y1="113" x2="310" y2="127" class="dedge"/>
<line x1="430" y1="113" x2="430" y2="127" class="dedge"/>
<circle cx="370" cy="120" r="5" class="hl"/>
</svg>
<figcaption>Each dot is a score, each line its 95% range. On 50 cases the two versions' ranges overlap widely; 200 cases would halve the width.</figcaption>
</figure>

Two things help. The first is more cases: four times as many halves the margin, so 200 cases gives about ±5.5%. The second is comparing case by case instead of comparing totals, because both versions ran on the same 50 cases:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 156" role="img" aria-label="Fifty squares, one per case. 38 both right, 6 only the new version right, 2 only the old version right, 4 both wrong.">
<rect x="20" y="20" width="22" height="22" class="bar"/>
<rect x="46" y="20" width="22" height="22" class="bar"/>
<rect x="72" y="20" width="22" height="22" class="bar"/>
<rect x="98" y="20" width="22" height="22" class="bar"/>
<rect x="124" y="20" width="22" height="22" class="bar"/>
<rect x="150" y="20" width="22" height="22" class="bar"/>
<rect x="176" y="20" width="22" height="22" class="bar"/>
<rect x="202" y="20" width="22" height="22" class="bar"/>
<rect x="228" y="20" width="22" height="22" class="bar"/>
<rect x="254" y="20" width="22" height="22" class="bar"/>
<rect x="20" y="46" width="22" height="22" class="bar"/>
<rect x="46" y="46" width="22" height="22" class="bar"/>
<rect x="72" y="46" width="22" height="22" class="bar"/>
<rect x="98" y="46" width="22" height="22" class="bar"/>
<rect x="124" y="46" width="22" height="22" class="bar"/>
<rect x="150" y="46" width="22" height="22" class="bar"/>
<rect x="176" y="46" width="22" height="22" class="bar"/>
<rect x="202" y="46" width="22" height="22" class="bar"/>
<rect x="228" y="46" width="22" height="22" class="bar"/>
<rect x="254" y="46" width="22" height="22" class="bar"/>
<rect x="20" y="72" width="22" height="22" class="bar"/>
<rect x="46" y="72" width="22" height="22" class="bar"/>
<rect x="72" y="72" width="22" height="22" class="bar"/>
<rect x="98" y="72" width="22" height="22" class="bar"/>
<rect x="124" y="72" width="22" height="22" class="bar"/>
<rect x="150" y="72" width="22" height="22" class="bar"/>
<rect x="176" y="72" width="22" height="22" class="bar"/>
<rect x="202" y="72" width="22" height="22" class="bar"/>
<rect x="228" y="72" width="22" height="22" class="bar"/>
<rect x="254" y="72" width="22" height="22" class="bar"/>
<rect x="20" y="98" width="22" height="22" class="bar"/>
<rect x="46" y="98" width="22" height="22" class="bar"/>
<rect x="72" y="98" width="22" height="22" class="bar"/>
<rect x="98" y="98" width="22" height="22" class="bar"/>
<rect x="124" y="98" width="22" height="22" class="bar"/>
<rect x="150" y="98" width="22" height="22" class="bar"/>
<rect x="176" y="98" width="22" height="22" class="bar"/>
<rect x="202" y="98" width="22" height="22" class="bar"/>
<rect x="228" y="98" width="22" height="22" class="bar ours"/>
<rect x="254" y="98" width="22" height="22" class="bar ours"/>
<rect x="20" y="124" width="22" height="22" class="bar ours"/>
<rect x="46" y="124" width="22" height="22" class="bar ours"/>
<rect x="72" y="124" width="22" height="22" class="bar ours"/>
<rect x="98" y="124" width="22" height="22" class="bar ours"/>
<rect x="124" y="124" width="22" height="22" class="node store"/>
<rect x="150" y="124" width="22" height="22" class="node store"/>
<rect x="176" y="124" width="22" height="22" class="node"/>
<rect x="202" y="124" width="22" height="22" class="node"/>
<rect x="228" y="124" width="22" height="22" class="node"/>
<rect x="254" y="124" width="22" height="22" class="node"/>
<rect x="330" y="20" width="16" height="16" class="bar"/>
<text x="356" y="33" class="elab" text-anchor="start">38: both right</text>
<rect x="330" y="50" width="16" height="16" class="bar ours"/>
<text x="356" y="63" class="elab" text-anchor="start">6: only the new version right</text>
<rect x="330" y="80" width="16" height="16" class="node store"/>
<text x="356" y="93" class="elab" text-anchor="start">2: only the old version right</text>
<rect x="330" y="110" width="16" height="16" class="node"/>
<text x="356" y="123" class="elab" text-anchor="start">4: both wrong</text>
</svg>
<figcaption>The same 50 cases, compared one by one. Only the 8 cases where the versions differ say anything about which is better.</figcaption>
</figure>

Both versions got 38 cases right and 4 wrong. Those 42 tell us nothing about which is better. What matters is the 8 where they differ: the new version fixed 6 and broke 2. That's a lot more informative than "80 against 88", and the 2 it broke are worth reading before deciding anything. Six to two is encouraging, but with only 8 cases that differ, it could still be luck; the next batch of cases settles it.

Runs vary too, and that's a separate question from cases. An on-call engineer needs the agent to be right every time it sees an incident like this, not on average. So we run each case 3 times, and count a case as right only if all 3 runs were:

```python
def score(agent, cases: list[Case], runs: int = 3) -> float:
    right = 0
    for case in cases:
        grades = [grade(case, agent(case)) for _ in range(runs)]
        right += all(all(g.values()) for g in grades)
    return right / len(cases)  # right every time, as a share
```

A version that's right 90% of the time on each run but inconsistent can score well below 90% on this, and for a tool people rely on during an outage, that's the number that matters.

## 5 · Judging the path

Two runs can reach the same right answer by very different routes:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 152" role="img" aria-label="Run A takes 5 steps for about $0.10. Run B takes 18 steps for about $0.90, three of them repeats of the same log search. Both name deploy 4812.">
<text x="136" y="44" class="dmono" text-anchor="end">run A</text>
<rect x="150" y="30" width="22" height="22" class="bar ours"/>
<rect x="175" y="30" width="22" height="22" class="bar ours"/>
<rect x="200" y="30" width="22" height="22" class="bar ours"/>
<rect x="225" y="30" width="22" height="22" class="bar ours"/>
<rect x="250" y="30" width="22" height="22" class="bar ours"/>
<text x="285" y="46" class="elab" text-anchor="start">5 steps, about $0.10</text>
<text x="136" y="104" class="dmono" text-anchor="end">run B</text>
<rect x="150" y="90" width="22" height="22" class="bar"/>
<rect x="175" y="90" width="22" height="22" class="bar"/>
<rect x="200" y="90" width="22" height="22" class="bar"/>
<rect x="225" y="90" width="22" height="22" class="bar"/>
<rect x="250" y="90" width="22" height="22" class="bar"/>
<rect x="275" y="90" width="22" height="22" class="bar"/>
<rect x="300" y="90" width="22" height="22" class="node design"/>
<rect x="325" y="90" width="22" height="22" class="bar"/>
<rect x="350" y="90" width="22" height="22" class="bar"/>
<rect x="375" y="90" width="22" height="22" class="node design"/>
<rect x="400" y="90" width="22" height="22" class="bar"/>
<rect x="425" y="90" width="22" height="22" class="bar"/>
<rect x="450" y="90" width="22" height="22" class="node design"/>
<rect x="475" y="90" width="22" height="22" class="bar"/>
<rect x="500" y="90" width="22" height="22" class="bar"/>
<rect x="525" y="90" width="22" height="22" class="bar"/>
<rect x="550" y="90" width="22" height="22" class="bar"/>
<rect x="575" y="90" width="22" height="22" class="bar"/>
<text x="150" y="140" class="elab" text-anchor="start">dashed: the same log search again</text>
<text x="597" y="140" class="elab" text-anchor="end">18 steps, about $0.90</text>
</svg>
<figcaption>Two runs, the same right answer. Graded on the answer they tie; graded on the path, run B is a warning.</figcaption>
</figure>

Both name deploy 4812. One took 5 steps and about $0.10. The other took 18 steps, searched the same logs three times, and cost about $0.90, close to its $1 limit. Graded on the answer alone, they're equal. Graded on the path, the second is a problem waiting to happen: slower for the person waiting, and one bad case away from hitting its limits.

So the eval records the path too, from the harness's own log of each run: how many steps, how much it cost, which tools it called, how many calls were repeats, and whether it asked for anything the permission check refused. We track these as numbers across the whole test set, like the right-answer rate. A change that keeps accuracy the same while doubling the average cost isn't an improvement.

## 6 · Rolling out

A good score on 50 past incidents is necessary, not sufficient. Live incidents include kinds the test set doesn't, so a new version goes out in stages, each one riskier and more informative than the last:

<figure class="wide">
<svg class="fig" viewBox="0 0 640 148" role="img" aria-label="Four stages: the offline eval on 50 cases, shadow mode on every alert with answers hidden, 10% of alerts (20 a day), then everyone (200 a day). A dashed arrow from production back to the eval: misses become new cases.">
<defs><marker id="ro" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="dhead"/></marker></defs>
<rect x="0" y="30" width="140" height="50" class="node"/>
<text x="70" y="52" class="dmono" text-anchor="middle">eval</text>
<text x="70" y="68" class="elab" text-anchor="middle">50 cases</text>
<rect x="160" y="30" width="140" height="50" class="node"/>
<text x="230" y="52" class="dmono" text-anchor="middle">shadow</text>
<text x="230" y="68" class="elab" text-anchor="middle">every alert, hidden</text>
<line x1="142" y1="55" x2="156" y2="55" class="dedge" marker-end="url(#ro)"/>
<rect x="320" y="30" width="140" height="50" class="node"/>
<text x="390" y="52" class="dmono" text-anchor="middle">10%</text>
<text x="390" y="68" class="elab" text-anchor="middle">20 alerts a day</text>
<line x1="302" y1="55" x2="316" y2="55" class="dedge" marker-end="url(#ro)"/>
<rect x="480" y="30" width="140" height="50" class="node store"/>
<text x="550" y="52" class="dmono" text-anchor="middle">everyone</text>
<text x="550" y="68" class="elab" text-anchor="middle">200 alerts a day</text>
<line x1="462" y1="55" x2="476" y2="55" class="dedge" marker-end="url(#ro)"/>
<path d="M550,82 L550,120 L70,120 L70,84" class="dedge dash" fill="none" marker-end="url(#ro)"/>
<text x="310" y="138" class="elab" text-anchor="middle">misses, once the postmortem finds the cause, become new cases</text>
</svg>
<figcaption>Each stage risks a little more and teaches a little more. The dashed line is what keeps the test set current.</figcaption>
</figure>

*Shadow mode* comes first. The new version runs on every real alert alongside the old one, but only the old one's answer is shown. Say we get 200 alerts a day; shadowing costs an extra 200 × $0.2175 = $43.50 a day and risks nothing, since nobody sees the new answers. We compare the two afterwards: where they agree, and where they differ, which one the postmortem proves right.

Then a *small share*: 10% of alerts get the new version's answer, which is 20 a day. Engineers mark each answer right or wrong as part of handling the incident. After 5 days, that's 100 graded live cases, enough to see whether live accuracy matches the eval. If it does, the share goes up; if it doesn't, the switch goes back to the old version in a second.

## 7 · Learning from production

The test set from section 2 is a snapshot of the past, and the system changes the future: new services, new kinds of failure. So evals don't end at rollout.

Every diagnosis in production gets the engineer's mark, and a sample of them, say 5%, gets reviewed carefully. Every wrong diagnosis is a candidate case: once the postmortem finds the real cause, we save the snapshot around the incident, and it joins the test set. Say that's 3 new cases a week. After a year, the set has 50 + 3 × 52 = 206 cases, which brings the margin from section 4 down to about ±5.5%.

This loop is what makes the system better over time. Each miss in production becomes a case, each case is checked on every change, and a mistake the agent made once can't come back without the eval catching it. It's the same as adding a regression test for a bug, except that the test is a whole incident.

## The whole picture

| Step | What it gives us | Our numbers | What it costs |
|---|---|---|---|
| Define good | checks everyone agrees on | 5 checks | arguing it out once |
| Test set | repeatable cases | 50 incidents, frozen | building snapshots |
| Code graders | exact, free checks | cause, citations, budget | nothing |
| LLM judge | checks on reasoning | agrees with people on 46 of 50 | checking the judge |
| Case-by-case comparison | real differences, not noise | fixed 6, broke 2 | reading the cases |
| 3 runs per case | consistency | right every time | 3 times the cost |
| Path metrics | cheap, steady runs | 5 steps instead of 18 | logging every step |
| Shadow and 10% | live accuracy, safely | $43.50 a day, 100 cases in 5 days | time before a full rollout |
| Misses become cases | a set that keeps up | 50 → 206 in a year | a postmortem per miss |

## What we left out

Public benchmarks, which measure models in general rather than our system. Simulated users for testing agents that hold conversations. The statistics beyond a margin of error, such as how to test paired results properly. And red-teaming, testing what the agent does under attack, which the guardrail page covers.

## Further reading

- [Your AI product needs evals](https://hamel.dev/blog/posts/evals/), Hamel Husain. Why evals come first, and how to start small.
- [Using LLM-as-a-judge for evaluation](https://hamel.dev/blog/posts/llm-judge/), Hamel Husain. Building a judge and checking it against a person.
- [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents), Anthropic. Graders, test sets and paths for agents.
- [Task-specific LLM evals that do and don't work](https://eugeneyan.com/writing/evals/), Eugene Yan. Which checks catch real problems.
- [Adding error bars to evals](https://arxiv.org/abs/2411.00640), Evan Miller. Margins and paired comparisons for model evaluations.
- [τ-bench](https://arxiv.org/abs/2406.12045), Yao and others. Measuring whether an agent is right on every run, not just on average.
- [Judging LLM-as-a-judge](https://arxiv.org/abs/2306.05685), Zheng and others. How often model judges agree with people, and their biases.
