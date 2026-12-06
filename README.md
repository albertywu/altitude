# Altitude

**Work with agents at the right altitude.**

When you run many AI agents at once, you stop writing most of the code yourself. Your job becomes two things: deciding what should happen, and seeing what did happen. Both go wrong at the wrong altitude. People dictate code that a model would write better, and agents hand back logs when they should show what changed.

This repo is a small philosophy for both halves.

![A decision card: one question, two options with what each does, a picture of the change](img/decision-card.png)

## Principles

1. **Decide, don't dictate.** You own the objectives and constraints: who it's for, what good looks like, what must not break. The agent owns the code. Give a model product-level concerns and it often finds a better solution than the one you would have dictated.
2. **Your output is decisions.** Count them, including the ones typed into a thread, and score each one for leverage. Over time you want fewer trivial decisions and more high-leverage ones.
3. **Ask only when it matters.** An agent asks only when there's no sensible default and the call is about priority or scope, is costly to undo, or touches other people. Otherwise it takes the default and says what it chose.
4. **A decision fits on a card.** One plain question, two options that say what each does, a recommendation, a picture, a link to the evidence.
5. **The change is the figure.** When an agent reports back, it shows what changed against a calm, familiar picture of the system, not a log of what it did.
6. **Zoom, don't scroll.** Every report has a glance, a summary, a reference and the source, and each level links one level down.
7. **Truth over polish.** Green needs evidence. Planned work is drawn as planned.

## Read more

- **[Decisions](DECISIONS.md)**: steering many agents. What counts as a decision, the right altitude, the decision card, the bar for asking, and measuring leverage.
- **[Show the change](CHANGE.md)**: a visual language for explaining change at any zoom level, with 12 worked examples.

Ideas, counterexamples and translations into other tools are welcome: open an issue or a pull request.
