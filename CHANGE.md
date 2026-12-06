# Show the change

A small visual language for explaining change: a fix, a migration, a rollout, a refactor, a new process, a detour. It works at every zoom level, from one line of code to a whole program of work, and in any domain. It rests on one idea:

> **The change is the figure. Everything else is the ground.**

Every picture of a change has two jobs: show the system well enough that the reader knows where they are, and make the change impossible to miss. The ground should be calm and familiar so the figure can stand out.

These are principles, not rules. The colors and sizes under [House style](#house-style) are one dialect; the ideas carry over to any palette, tool or medium.

![A profile service before and after adding a read cache](img/cache.png)

*Adding a read cache. The layout is the same on both sides. Only what the change touches is orange.*

---

## Contents

- [Principles](#principles)
  - [Seeing the change](#seeing-the-change)
  - [Reading the system](#reading-the-system)
  - [Zooming](#zooming)
- [Zoom levels](#zoom-levels)
- [Lenses](#lenses)
- [Examples](#examples)
- [Decisions: steering many agents](#decisions-steering-many-agents)
- [House style](#house-style)
- [Checklist before you share](#checklist-before-you-share)
- [Anti-patterns](#anti-patterns)

---

## Principles

### Seeing the change

#### 1. Change is the figure, the system is the ground

Everything that stays the same steps back: one calm color, outlined, the same weight everywhere. Only the change gets the accent, so the eye lands there first. If a reader has to hunt for what changed, the picture failed, however pretty it is.

#### 2. Hold the layout still

Before and after use the same layout, so the reader's eye does the diff for you. Position means identity: a box doesn't move unless the thing really moved. If something new appears, leave its slot empty in the "before". If something goes away, keep it in place on the "after" side, drawn dashed.

#### 3. One accent, one meaning

The accent color means "this changes", and nothing else. It never means severity, importance or "look here". A bug in the "before" picture is not red; it is explained in words, a label or a numbered note. When color carries one meaning, readers learn it in one glance and trust it afterwards.

Green is *earned*: use it only for a result that has been verified (the metric is clean, the alert stopped), and put the evidence next to it.

#### 4. Outline, don't fill

Weight comes from line, not paint. White space keeps the accent loud. Filled, saturated boxes shout, and when everything shouts the change disappears. Callout boxes in prose follow the same idea: a thin colored border on white beats a tinted block.

### Reading the system

#### 5. Label what moves

Every arrow says what travels along it: a request, a token, a row, an event, money, a person. Put the label on a small solid pill so the line never runs through the text. Solid lines are calls and data; dashed lines are replies, or things that never arrive. Draw the reply going back to its real caller, not a shortcut to wherever it ends up.

#### 6. Draw the real shape

Stages go left to right, lanes go top to bottom. Show fan-in where two paths meet a shared store, fan-out where one thing triggers several, and who owns what (a dotted, neutral boundary around each owner's pieces). Draw a straight chain only when it really is one. A balanced grid that fits on one screen beats a long vertical stack.

#### 7. Be concrete

Use real names, real fields, real numbers and one real example. "Cache" says little; "`profile:{id}`, 5 min TTL" says what it is. When stored data matters, draw the table with its columns. Say what a thing *is* before you give its numbers.

### Zooming

#### 8. Pick the lens for the question

Structure gets boxes and arrows. Order and races get a timeline. Amounts get bars on a shared axis. Progress gets a table. Version history gets a commit graph. Use one lens per picture; if you need two, draw two pictures. A box diagram can't explain a race, and a timeline can't show architecture.

#### 9. Change altitude with a link, not a scroll

Each zoom level answers its own question and links one level down. Nobody should have to read the detail to get the point, and nobody who wants the detail should have to ask for it. See [Zoom levels](#zoom-levels).

#### 10. State, not story

Summaries show where things stand and what comes next. Done work fades (greyed out); the current step is bold. History, timestamps and logs go one level down. A summary that reads like a log has lost its reader.

#### 11. Truth over polish

Never draw planned work as done. A changed piece moves through planned (dashed accent), shipped (solid accent) and verified (green, with evidence). Render the picture and look at it before you share it: nothing clipped, nothing overlapping, every arrow landing where it should. Every claim should point at evidence someone else can check or re-run.

---

## Zoom levels

The same grammar at every altitude. Each level answers a different question for a reader with a different amount of attention to spend.

![Glance, summary, reference, source](img/ladder.png)

| Level | Time | Answers | Contains |
|---|---|---|---|
| **Glance** | 5 seconds | What changed? Did it work? | one sentence with the measured impact + one picture; readable on a phone |
| **Summary** | 1 minute | Where is it? What's next? What do you need from me? | impact line, one before/after picture, now/next, decisions, a short status table |
| **Reference** | 10 minutes | How exactly? How do we know? | timelines, data, method, evidence, the full log |
| **Source** | as long as it takes | Show me. | the diff, the query, the raw log: something anyone can re-run |

A few things hold across levels:

- **The same change keeps the same accent at every level.** The orange box on the phone card is the same orange box on the summary page and the same lines in the diff.
- **Higher levels are not shrunken versions of lower ones.** A glance is not a summary in a smaller font; it answers a different question and leaves things out on purpose.
- **Each level links down, never sideways.** The reader picks how deep to go.

---

## Lenses

Pick the picture that fits the question. The change gets the accent the same way in each one.

| Lens | Question | Picture | How the change shows |
|---|---|---|---|
| **Structure** | Where does it sit? What talks to what? | boxes and labeled arrows on a stage × lane grid; dotted owner boundaries | changed boxes and arrows take the accent; removed ones stay in place, dashed |
| **Data** | What is stored, and how is it found? | the table drawn with its columns, lookup keys bold | only the changed column or value takes the accent |
| **Time** | In what order? Why does it race? | one lane per actor, a time axis, events as small marks | the new sync point or reordering takes the accent |
| **Lineage** | Which version? Which ancestor? | a commit or version graph | the new or moved refs take the accent; replaced ones stay, dashed |
| **Amount** | How much did it move? | before and after bars on one shared axis from zero | before in the base color, after in the accent, the number on every bar |
| **Progress** | Where are we? What's next? | one status table, one row per step | done rows fade, the current row is bold; never planned-as-done |
| **Place** | Where does it happen? | the real map, same scale on both sides | the new route or area takes the accent; what's dropped is dashed |
| **Code** | What exactly changed? | the diff itself | keep the native red/green: readers already know it |

The last row is a deliberate exception. When a medium already has a notation its readers know (diffs, maps, music, circuit diagrams), keep that notation. The language is about the principles, not about repainting other people's conventions.

---

## Examples

All examples use the [house style](#house-style): blue for what exists, orange for what the change touches, green for verified results, dotted grey for boundaries.

### 1. Structure: adding a component

The picture at the top of this page: adding a read cache to a profile service.

**What to notice**
- The cache column is empty in "before", so nothing else moves when it appears.
- Both handlers are orange because their code changes (one reads the cache first, the other evicts after writing). The browser stays blue: it does exactly what it did before.
- The `profiles` table stays blue: its schema did not change.
- The cache hit is a dashed arrow going back to its real caller.

### 2. Structure: removing and replacing

![A nightly export job replaced by a change stream](img/removal.png)

**What to notice**
- The removed job keeps its exact place, drawn dashed in the accent, labeled "removed". Removal is a change too.
- The new stream sits in a lane that was empty before. The warehouse and dashboards keep their positions and their color.
- The outcome (dashboards are fresh within seconds, not a day) goes in the caption, not in a recolored box: the dashboards themselves didn't change.

### 3. Process: people, not services

![Review routing before and after](img/process.png)

**What to notice**
- The language isn't about software; boxes can be people, teams or steps.
- Problems in the "before" are numbered in the base color and explained in one line underneath. After the fix, the same numbers are struck through in grey. No red needed.
- The new docs-only path is a lane of its own, so the main path keeps its shape.

### 4. Data: a schema change

![orders table before and after adding a status value and a column](img/data.png)

**What to notice**
- The table is drawn concretely, with its columns. Lookup keys are bold.
- Only the new enum value and the new column take the accent. The table's outline stays blue, because the table itself still exists and mostly hasn't changed.

### 5. Time: fixing a race

![Two requests racing on a balance, before and after a row lock](img/time.png)

**What to notice**
- A structure diagram can't show this bug; a timeline can. One lane per actor, plus a lane for the shared state.
- The bug is described in a sentence under the "before", not painted red.
- The fix is one new sync point (the dashed orange barrier) plus the lock and unlock steps. The reads and writes themselves stay blue.

### 6. Lineage: a rebase

![A branch before and after rebasing onto main](img/lineage.png)

**What to notice**
- `main` keeps its exact positions in both pictures.
- The replayed commits are new (orange). The old ones stay where they were, dashed: replaced, not silently gone.

### 7. Amount: did it work?

![Load time p50/p90/p99 before and after](img/amount.png)

**What to notice**
- One shared axis that starts at zero, so bar length is honest.
- The number is written on every bar; nobody has to read the axis.
- Before is in the base color, after in the accent, so this chart reads the same way as the diagrams.

### 8. Place: a detour

![A bus route before and during a bridge closure](img/geo.png)

**What to notice**
- Same map, same scale, same position on both sides.
- The detour and the new stop are orange; the skipped segment is dashed orange. The closed bridge is said in words.
- The street grid and river are scenery: light grey, unlabeled except where needed.

### 9. Progress: a rollout at a glance

Progress is a table, and plain Markdown is enough:

| # | Step | Status | Note |
|---|---|---|---|
| 1 | ~~Design review~~ | ✓ Done | ~~approved~~ |
| 2 | ~~Build behind a flag~~ | ✓ Done | ~~tests green~~ |
| **3** | **Roll out to 10%** | **● In progress** | **error rate flat so far** |
| 4 | Roll out to 100% | ○ To do | after 48 h at 10% |
| 5 | Remove the flag | ○ To do | |

**What to notice**
- One row per step, in order, so it reads as history → now → what's left.
- Done rows fade (in HTML, grey them out; in Markdown, strikethrough is the closest thing). The current row is bold.
- Each note is a few words. Timestamps and evidence go one level down.

### 10. Code: the diff is the picture

At source level, the diff already is the before/after picture, and its red/green is a dialect every engineer reads:

```diff
 def get_profile(user_id):
-    return db.select("profiles", id=user_id)
+    cached = cache.get(f"profile:{user_id}")
+    if cached:
+        return cached
+    row = db.select("profiles", id=user_id)
+    cache.set(f"profile:{user_id}", row, ttl=300)
+    return row
```

Show only the hunks that matter, and link to the full change.

### 11. Glance: the same change for a phone

![A phone-sized card: one sentence, one picture, a link](img/glance.png)

**What to notice**
- One sentence that leads with the measured result, and one tiny picture where the same box carries the same accent.
- A single link down to the summary. Nothing else.

### 12. Lifecycle of a changed piece

![Planned, shipped, verified](img/lifecycle.png)

**What to notice**
- The accent tracks the state of the change: dashed while planned, solid once shipped, green once verified.
- Green always comes with its evidence. "No change needed" or "silenced" is not green.

---

## Decisions: steering many agents

Once you run many agents at once, you stop writing most of the change yourself. What you produce is **decisions**: go or wait, A or B, this scope or that, stop. The same language applies: the decision is the figure, and the work behind it is the ground.

### What counts as a decision

A decision is any moment where you commit to something that changes what gets done:

- approve or ship: land it, roll it out
- pick between options
- set scope or priority
- stop, park or cancel work
- set a standing rule ("from now on…")
- hand work to someone

Questions, status checks and "explain X" are not decisions. Where it happens doesn't matter: tapping a button and typing "yes, roll it out" in a thread count the same.

### Decide at the right altitude

The most common mistake when working with agents is steering at the wrong level: dictating coding patterns, function names and step-by-step fixes. Models are now better than most people at that level, and an engineer who micromanages it ends up optimizing the wrong thing. State the **objective and the constraints** instead: who it's for, what good looks like, what must not break, what it may cost. Given product-level concerns, a model often finds a cleverer solution than the one you would have dictated.

A useful test: if a decision would still make sense to someone who never reads the code, it's at the right altitude. "Profile pages must load in under 50 ms without showing stale data" is a decision. "Add a 300-second TTL in `get_profile`" is the agent's job.

### The decision card

Agents should hand you decisions, not logs. A card is the glance level of a decision.

![A decision card: one question, two options with what each does, a small picture of the recommended option, links down](img/decision-card.png)

**What to notice**
- One question in plain words that still makes sense days later: no ticket ids, no internal nicknames. It says how long it has been waiting.
- Two options, each labeled in five words or fewer and saying what happens if you pick it, including how to undo it. The agent's recommendation is marked.
- A small picture of what the recommended option changes, in the same layout as the system, with the change in orange.
- One link down to the evidence, plus two ways out: *Park* (stop asking about this) and *Tell me more*.

A decision has zoom levels too: **Ask** (the question) → **Options** (what each one does) → **Picture** (A vs B, same layout) → **Evidence** (the thread, diff or data).

### The bar for asking

Every card costs attention. An agent should ask only when there's no sensible default **and** the call is about priority or scope, is costly to undo, or touches other people. Otherwise it takes the default and says what it chose. Queue the cards so the person can swipe through every open decision in one sitting instead of being interrupted once per agent.

### Measure leverage, not just count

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
- Most decisions sit at levels 2 and 3. Over time you want fewer 1s and 2s (agents should take those defaults themselves) and a larger share of 4s and 5s. That is the altitude shift above, measured.
- A score given when the decision is made is a guess. Re-score it later from what actually happened: did it ship, how many people did it reach, was it undone?

---

## House style

One dialect of the language. Treat these as defaults: change any of them, as long as the principles still hold.

| Token | Value | Used for |
|---|---|---|
| Base | `#7d9bd6` (soft blue) | everything that exists or is unchanged |
| Accent | `#e3a965` (soft orange), text `#a85d12` | only what the change touches |
| Verified | `#2e7d32` (green) | results proven by evidence, with a ✓ badge |
| Boundary | `#8a94a6`, 1.6 px, dotted | who owns what (services, teams, datastores) |
| Text | `#333` on white | box text and labels |
| Box | white fill, 3 px outline, corner radius 14, about 160–200 × 52 | components, steps, people |
| Arrow | 2 px S-curve, arrowhead in the arrow's color | flow between boxes |
| Label pill | white fill, 1 px border in the arrow's color, 11 px text, sized to the text | what moves along an arrow |
| Box text | 12.5 px, at most two short lines | names that say what a thing is |
| Canvas | one screen, padding on all four sides, left-to-right grid | fits a phone without zooming |

Two practical notes:

- **Size label pills to their text** (in SVG, measure with `getBBox()`), and leave about 130 px between boxes so a pill never touches a box or an arrowhead.
- **Compute the canvas from the content**, padded on all sides. Half of a 3 px stroke sits outside its box, so a box at the edge gets clipped.

---

## Checklist before you share

- [ ] Can someone tell what changed in five seconds?
- [ ] Do before and after use the same layout?
- [ ] Does the accent appear only on what the change touches, and nowhere in the "before"?
- [ ] Is every problem explained in words, not in red?
- [ ] Does every arrow say what moves along it?
- [ ] Are the names, numbers and example real?
- [ ] Does it fit on one screen (one phone screen at the glance level)?
- [ ] Is green backed by evidence, and planned work drawn as planned?
- [ ] Did you render it and look at it: nothing clipped, overlapping or misaligned?
- [ ] Is the detail one link down instead of piled onto this page?

---

## Anti-patterns

![The same system drawn loud and quiet](img/loud-vs-quiet.png)

- **Everything shouts.** Saturated fills, gradients, shadows, emoji headers, badges on every box. Nothing stands out, so the change doesn't either.
- **Color as a mood.** Red for "bad", green for "good", purple for "interesting". The reader can't tell which color means "this changed".
- **Silent arrows.** Lines that connect boxes without saying what travels between them.
- **Everything in one long chain.** The real system has branches, shared stores and owners; a vertical stack hides all of it.
- **Two layouts.** Before and after drawn differently, so the reader has to diff two pictures by hand.
- **The log as a summary.** Every timestamp and checkpoint on the top-level page. History belongs one level down.
- **The demo effect.** Planned work drawn as if it shipped. Green with no evidence behind it.
- **3D and animation.** Tilted blocks and moving pulses look impressive and make the change harder to see. Flat and still is easier to read.

---

Ideas, counterexamples and translations into other tools are welcome: open an issue or a pull request.
