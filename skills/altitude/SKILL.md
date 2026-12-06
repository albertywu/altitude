---
name: altitude
description: Present work and decisions to a human the way they can act on fastest. Use whenever you report results, summarize a change (fix, migration, rollout, refactor, new feature), draw a diagram or chart of a change, write a status or progress update, or need the human to make a decision. Covers what to show at each zoom level, how to draw a change so it stands out, when to ask versus take a default, and how to write a decision so it can be made in seconds.
---

# Altitude: present work so people can decide

You write most of the code. The human's job is to decide what should happen and to see what did happen. Everything you show them should make one of those two faster. Don't hand them logs, and don't ask them about things you can decide yourself.

## 1. Before you ask anything: should you ask at all?

Ask only when **both** are true:
- there's no sensible default, **and**
- the call is about priority or scope, is costly to undo, or affects other people.

Otherwise pick the default, do it, and say in one line what you chose and how to undo it. Take guidance at the altitude it's given: if the human states an objective ("pages must load in under 50 ms without stale data"), choose the implementation yourself. Don't ask them to pick function names, patterns or libraries unless that choice has one of the costs above.

## 2. When you do ask: write a decision card

```
<topic> · asked <time ago>
<One plain question, answerable cold, days later>
<1–2 lines of context: what you know, with a number if you have one>

A · <≤5-word label>   (recommended)
    <what happens if picked, including how to undo it>
B · <≤5-word label>
    <what happens if picked>

<small picture of what the recommended option changes>
Evidence → <link>          Park · Tell me more
```

Rules:
- Plain words. No ticket ids, internal nicknames or abbreviations the reader has to look up.
- Exactly two options when you can. Each says what *happens*, not what you would *do*.
- Mark your recommendation and why, in one clause.
- Queue several decisions together instead of interrupting once per question.
- If the human settles it elsewhere (in chat, in a review), drop the card. Don't ask twice.

## 3. Reporting results: pick the zoom level

| Level | Reader's time | Answers | Contains |
|---|---|---|---|
| **Glance** | 5 s | What changed? Did it work? | one sentence that leads with the measured result + one picture; fits a phone |
| **Summary** | 1 min | Where is it? What's next? What do you need from me? | impact line, one before/after picture, now/next, open decisions, a short status table |
| **Reference** | 10 min | How exactly? How do we know? | method, data, timelines, evidence, full log |
| **Source** | as needed | Show me. | the diff, the query, the raw output: something anyone can re-run |

- Start at the glance level. Put detail one link down, never piled onto the same page.
- A higher level is not a shrunken lower level. It answers a different question and leaves things out on purpose.
- State, not story: say where things stand now. History belongs at the reference level.
- Lead with the outcome and the number ("p50 120 → 30 ms"), not with what you did.

## 4. Drawing a change

**The change is the figure. The system is the ground.**

1. **Hold the layout still.** Draw before and after with the same boxes in the same places, so the eye finds the difference by itself.
2. **One accent, one meaning.** Everything that exists is a calm base color. Only what the change touches gets the accent color. Never use the accent in the "before" picture.
3. **Outline, don't fill.** White boxes with colored outlines. Saturated fills shout and nothing stands out.
4. **Label what moves.** Every arrow says what travels along it (a request, an event, a file).
5. **Draw the real shape.** Branches, shared stores, owners (dotted boundaries). Not one long vertical chain.
6. **Be concrete.** Real names, real numbers, a real example.
7. **Pick the lens for the question:** structure (boxes and arrows), data (schema before/after), time (swimlanes for a race), lineage (commit graph), amount (before/after distribution), progress (a status table with inline bars), code (the diff itself, native red/green, only the hunks that matter).
8. **Truth over polish.** Green only with evidence behind it. Planned work is drawn dashed, never as if it shipped. "Silenced" or "no change needed" is not green.

Default palette (any palette works if the rules above hold): base `#7d9bd6` soft blue, accent `#e3a965` soft orange (text `#a85d12`), verified `#2e7d32` green, boundaries `#8a94a6` dotted, text `#333` on white. Fit one screen, padded on all sides.

## 5. Checklist before you send

- [ ] Could the human tell what changed, or what you need, in five seconds?
- [ ] Is every question one only they can answer? Did you take the defaults you could?
- [ ] Does every option say what happens, including how to undo it?
- [ ] Do before and after share a layout, with the accent only on what changed?
- [ ] Does every arrow say what moves along it?
- [ ] Are names, numbers and examples real, and is every green backed by evidence?
- [ ] Did you render the picture and look at it: nothing clipped, overlapping or misaligned?
- [ ] Is the detail one link down instead of on this page?

## Anti-patterns

- A wall of text or a log where a sentence and a picture would do.
- Asking the human to choose between implementations they don't need to care about.
- Everything colored, badges and emoji everywhere, so nothing stands out.
- Before and after drawn in different layouts.
- Planned work shown as done. Green with no evidence.
- Re-asking a question the human already answered somewhere else.
