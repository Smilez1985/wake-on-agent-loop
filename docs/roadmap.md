# Roadmap

Status: 2026-12-13 — scaffold, no code. What follows are the decisions that shape
the first code and everything after it. The rest is still empty.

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
- **Measured, not assumed.** A number in here carries its source; the number is
  not the conclusion, so state both if a decision rests on it.

---

## Gates

Two lists that are not phases, because they apply to everything. An item belongs
here only when it is genuinely blocking.

### Before the first commit of code

- [ ] **One long-lived process per agent host, and it is called the watchdog.**
      Goal: a single process owns the liveness of an agent host — it keeps the
      doorbell listening, supervises the session (including deciding when a
      session is spent), and watches memory pressure. Started once; one status,
      one stop, one log.
      Why it is a gate: with separate movers, one of them is regularly forgotten
      at start-up, and a forgotten keeper looks exactly like a dead agent. Also
      two processes cannot both decide to hand a session over.
      Blocker: the doorbell contract must say what the watchdog does when a
      second instance starts — refuse, never deliver twice.

- [ ] **No runtime repair helpers.**
      Goal: a defect is fixed where it originates, and the repair tool is deleted
      in the same change.
      A helper may stay only if what it does cannot live inside the component it
      serves: it must run from outside (a check that has to see the tree from
      outside it), it is shared by two components, or it is a transport.
      Everything else — the wrapper that resets a state the code should not have
      set, the reconciler that fixes what a bad write left behind, the second
      script that starts the first one properly — is removed together with the
      defect it papers over.
      How to tell: delete the repair, run the tests. Green means it was already
      unnecessary. Red means the defect is now visible, which is where it belongs.

- [ ] **A size limit per document type, enforced by a check.**
      Goal: no document grows past what its reader can use, and the limit differs
      per type because the cost differs.

      | Type | Limit | Source and reason |
      |---|---|---|
      | `SKILL.md` body | **≤ 500 lines** | The host app's own contribution checklist says "body under 500 lines (more in `references/`)"; the format's authoring guidance says the same. Everything longer goes into `references/` files the skill links. |
      | `SKILL.md` frontmatter | name ≤ 64 characters, description ≤ 1024; aim for ~100 words together | The pair is in context permanently and decides whether the skill triggers at all. |
      | `SKILL.md` bundled files | no limit | They are read only when needed — the reason a long skill is split rather than shortened. |
      | `SOUL.md` body | **≤ 3000 units**, counted by the app (CJK character = 1, each space-separated word = 1) | This is the app's enforced cap. Over it, the personality body is not truncated — it is **left out of the prompt entirely** until the file is shortened, so an over-long soul silently becomes no soul. |
      | `GLOBAL.md` | **no cap in the app.** Our own rule: ≤ 120 lines | Nothing stops it; the cost is that it is part of every prompt in every turn. The limit is ours, not the platform's — say so when someone asks. |
      | daily memory file | no cap; append-only | It is a log, not a document. Length is the point; rewriting is the defect. |
      | directory `README.md` | ≤ 80 lines | Our rule. Orientation, not a manual. |

      Measured against reality (2026-12-13): the `GLOBAL.md` in use is 40 lines /
      1.9 KB, about 460 tokens — a third of the line budget, so the rule is a guard
      and not a constraint. A `SOUL.md` that grows is the more dangerous of the two,
      because its failure is silent.

      Blocker: none for the limit; the check needs the first test to exist.

### Before a release

- [ ] **Every gate above holds in the released tree**, not only in the working
      copy — verified on a fresh clone, with the check demonstrated failing on a
      planted case.

## Phases

### Phase 1 — gateway and installer

- [ ] **The gateway as a single binary-style entry point**: serve, sign in,
      knock, acknowledge, and a status command that tells the truth about what it
      is doing.
- [ ] **Installer with a working counterpart**: install, uninstall, and a
      self-update that keeps the previous version until the new one answers a
      health check.
- [ ] **First end-to-end run on one host**: one agent, one message, one turn,
      and a gateway with no copy left afterwards.

### Phase 2 — the lifecycle skills

Order is the path a stranger walks, not the order of our folders.

- [ ] `session-start` — read what arrived, register the doorbell, hand the
      watchdog its work.
- [ ] `handover` — write the state of a session as a file, send it as a message.
- [ ] `session-switch` — a new session when the current one is spent.
