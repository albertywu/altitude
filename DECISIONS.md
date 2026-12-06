# Decisions: steering many agents

*Part of [Altitude](README.md).*

Once you run many agents at once, you stop writing most of the change yourself. What you produce is **decisions**: go or wait, A or B, this scope or that, stop. The same idea as [Show the change](CHANGE.md) applies: the decision is the figure, and the work behind it is the ground.

## What counts as a decision

A decision is any moment where you commit to something that changes what gets done:

- approve or ship: land it, roll it out
- pick between options
- set scope or priority
- stop, park or cancel work
- set a standing rule ("from now on…")
- hand work to someone

Questions, status checks and "explain X" are not decisions. Where it happens doesn't matter: tapping a button and typing "yes, roll it out" in a thread count the same.

## Decide at the right altitude

The most common mistake when working with agents is steering at the wrong level: dictating coding patterns, function names and step-by-step fixes. Models are now better than most people at that level, and an engineer who micromanages it ends up optimizing the wrong thing. State the **objective and the constraints** instead: who it's for, what good looks like, what must not break, what it may cost. Given product-level concerns, a model often finds a cleverer solution than the one you would have dictated.

A useful test: if a decision would still make sense to someone who never reads the code, it's at the right altitude. "Profile pages must load in under 50 ms without showing stale data" is a decision. "Add a 300-second TTL in `get_profile`" is the agent's job.

## The decision card

Agents should hand you decisions, not logs. A card is the glance level of a decision.

![A decision card: one question, two options with what each does, a small picture of the recommended option, links down](img/decision-card.png)

**What to notice**
- One question in plain words that still makes sense days later: no ticket ids, no internal nicknames. It says how long it has been waiting.
- Two options, each labeled in five words or fewer and saying what happens if you pick it, including how to undo it. The agent's recommendation is marked.
- A small picture of what the recommended option changes, in the same layout as the system, with the change in orange.
- One link down to the evidence, plus two ways out: *Park* (stop asking about this) and *Tell me more*.

A decision has zoom levels too: **Ask** (the question) → **Options** (what each one does) → **Picture** (A vs B, same layout) → **Evidence** (the thread, diff or data).

## The bar for asking

Every card costs attention. An agent should ask only when there's no sensible default **and** the call is about priority or scope, is costly to undo, or touches other people. Otherwise it takes the default and says what it chose. Queue the cards so the person can swipe through every open decision in one sitting instead of being interrupted once per agent.

## Measure leverage, not just count

Counting decisions tells you how much steering you do. It doesn't tell you whether the steering mattered. Score each decision for **leverage**, from 1 to 5:

| Level | Meaning | Example |
|---|---|---|
| **5 · Strategic** | sets direction for a project or area: many people, weeks of work | start a new project |
| **4 · High** | a production change, touches other people or teams, or costly to undo | roll a release out to every laptop |
| **3 · Meaningful** | ships or reshapes a feature, or sets a standing rule for how agents work | "from now on, no acknowledgement posts" |
| **2 · Local** | steers one task | put the screenshots in one image |
| **1 · Trivial** | wording, formatting, a one-off preference | answer in the other thread |

![Decisions in six days, by leverage](img/leverage.png)

**What to notice**
- Counting only button taps (36) missed most of the steering: decisions typed into threads were more than ten times as many.
- Most decisions sit at levels 2 and 3. Over time you want fewer 1s and 2s (agents should take those defaults themselves) and a larger share of 4s and 5s. That is the altitude shift, measured.
- A score given when the decision is made is a guess. Re-score it later from what actually happened: did it ship, how many people did it reach, was it undone?

## What's left for people

Give a model the freedom and it makes basic product decisions better than most people. On 29 real decision cards in one month, the human picked the agent's recommendation 25 times (86%). The four overrules were about **trust and risk** (how secrets get restored), **taste** (a placeholder mark versus a real icon), **people** (whether to post an announcement) and **direction** (the next step for a product's rules).

What stays human: **authority over risk** (owning risky calls and having the standing to make them), **the physical world** (where software meets hardware, places and people), **wanting things** (which problems are worth solving, when to stop), **context the model can't see**, **taste**, **people**, and, half joking, **touching grass**. Tools worth building:

- **Agreement autopilot:** track agree/overrule per kind of decision. Where agreement is near 100%, the agent decides and tells you.
- **Veto instead of approve:** the agent acts and you get an undo window.
- **Context pipe:** feed agents what only you know, so the gap is information, not judgment.
- **A model of your taste:** learn from overrules, and ask only when the prediction is shaky.
- **Outcome loop:** re-score decisions from what actually happened.
- **Direction cards:** the agent proposes what's worth doing next. You steer the overall direction.
