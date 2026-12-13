# Roadmap

**This file is empty on purpose.** It holds the rules for what belongs in it and
the form an entry takes — no plan. The plan is written when there is something to
plan: the first entry will be the first component that exists as a design and not
yet as code.

Nothing from any other tree is copied in here. What is finished elsewhere is not
a task; a task is something still missing **here**.

---

## What belongs in this file

- **Intentions, one per line, each with its goal.** An entry names what is
  missing and what "done" means. One sentence is enough; a paragraph means the
  design is missing, not the roadmap.
- **Blockers, named as blockers.** If an item cannot start until something else
  is true, say which thing and why.
- **Nothing else.** No findings, no lessons, no history of what happened. Those
  belong in the changelog or in `design.md` — this file answers only one
  question: what is still missing.

## What does not belong in this file

- **Anything done.** A ticked box is wrong twice: the change belongs in the
  changelog, and the tick tells a story nobody came here to read. When something
  is finished it leaves this file.
- **A standing task as a checkbox.** A duty that never ends is not an item — it
  is prose, or better, a check that runs by itself.
- **A date as a promise.** "When" may appear as a dependency ("after X"), not as
  a deadline that turns out false.
- **Rules and conventions.** They live in `design.md` and apply always; the
  roadmap is allowed to rot, the rules are not.

## Form

```
- [ ] **Short name of what is missing.** Goal: what done means, in one sentence.
      Blocker: the thing that has to be true first (only if there is one).
```

- **Priority from top to bottom.** No numbering scheme to maintain, no labels.
- **A status line at the top**, stating what is true today, dated. If it is
  wrong, it is deleted — not annotated.
- **Measured, not assumed.** A number in here carries the date it was measured,
  and the measurement is not the conclusion: state both.

## Gates

Two lists that are not phases, because they apply to every phase. An item moves
here only when it is genuinely blocking — a gate that is always half-open is not
a gate.

### Before the first commit of code

```


```

### Before a release

```


```

## Phases

```


```
