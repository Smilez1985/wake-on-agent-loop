# Changelog

Notable changes, one entry per release, newest first. Written for whoever has to
know what is different — not for whoever wants to know how hard it was.

## Unreleased — scaffold

- Repository starts: `README.md`, `LICENSE` (MIT), `docs/design.md`,
  `docs/roadmap.md`, this file. No code, nothing claimed to run.
- `docs/design.md` states the contract between the three parts: four message
  states with exactly one transition that deletes anything, the invariant that a
  message is delivered when a turn exists (and the duplicates that buys), routes
  from sign-in, session selection, a failure table, trust boundaries, thirteen
  prohibitions, and six things deliberately left open.
- The skills are described as what they are: the session lifecycle — start,
  handover, switch, and keeping the doorbell alive — not a footnote to delivery.
  A reader who is not one of us needs exactly that part.
- `docs/design.md` opens with the platform contract: the fixed data directories
  of the host app are contract, not configuration — they are where secrets are
  stored so that they never travel through a conversation.
- `docs/roadmap.md` gains its first entries — the decisions that shape the first
  code: one long-lived watchdog process per host instead of several movers of
  which one is regularly forgotten; no helpers that repair a defect at runtime,
  with a criterion for the helpers that may stay; and a size limit per document
  type, each with its source: `SKILL.md` body under 500 lines (the host app's own
  contribution checklist and the format's authoring guidance agree), `SOUL.md`
  under 3000 app-counted units because an over-long soul is dropped from the
  prompt *entirely* instead of truncated, `GLOBAL.md` under 120 lines as our own
  rule — the app imposes no cap there, and the table says so. Phase 1
  and 2 name the gateway, the installer and the lifecycle skills in the order a
  new user meets them.
- `docs/roadmap.md` states the rules for what belongs in it: intentions with a goal, blockers named as blockers, nothing done, no
  dates as promises, standing duties not as checkboxes.
- Written in English from the first line: the audience is public, and a document
  that exists twice — once as design, once as translation — drifts apart.
