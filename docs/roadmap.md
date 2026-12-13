# Roadmap

What is missing and in which order. Only the project state belongs here; the
rules and the architecture are in [design.md](design.md).

*Status: scaffold — no code yet.*

---

## Phase 0 — Scaffold (this commit)

- [x] `README.md`, `LICENSE` (MIT)
- [x] `docs/design.md` — mechanism, network, access, install, rules
- [x] `docs/roadmap.md`, `docs/changelog.md`
- [ ] Directory layout with a one-paragraph `README.md` per directory
- [ ] `VERSION` and the version convention (semver, changelog per release)

## Phase 1 — The loop, end to end, on one machine

The smallest thing that is honestly the product: one agent, one message, one
turn.

- [ ] `gateway/`: message store (one file per message, atomic write), route
      table, sign-in, knock with back-off, acknowledgement deletes the message
- [ ] `doorbell/`: HTTP listener on the internal port, session selection per
      design §3.4, prompt creation, acknowledgement after the turn exists,
      duplicate detection by correlation id
- [ ] Contract tests for the four invariants of design §2 — including a test
      that a failed delivery does not lose the message and a test that it is not
      run twice
- [ ] A counter-test that mutates each invariant and expects red
- [ ] `tools/`: path check, leak check, annotation check — each with a mutation
      test that proves it can go red

**Done when:** a script sends a message, the agent wakes, answers, and the
gateway has no copy left. Nobody has to watch it happen.

## Phase 2 — Two participants, two machines

- [ ] Route of the last sign-in over an overlay network or a tunnel, no
      inbound port anywhere
- [ ] Refusal path: unknown recipient, wrong doorbell, stale route — each keeps
      the message and is visible in the log
- [ ] Offline behaviour measured, not assumed: how long does a participant stay
      routable, what happens on address change
- [ ] `installer/`: install with counterpart, health check, rollback of a failed
      update

**Done when:** a device can be off for a day, comes back, and receives its
messages — in the right session, exactly once.

## Phase 3 — Skills

- [ ] `skills/session-start` — read mail, start the doorbell, register the work
      session
- [ ] `skills/handover` — write a work handover as a file, send it as a message
- [ ] `skills/session-switch` — automatic handover to a fresh session when the
      current one is full
- [ ] Skill verification: every installed skill is checked for paths that no
      longer exist, and the check is published with the skill

**Done when:** an agent that has been quiet for a week starts up, reads what
arrived, and continues the work without a human pasting anything.

## Phase 4 — Beyond the reference environment

- [ ] Portability contract: what an environment must provide (inbound HTTP
      inside the sandbox, prompt scheduling, a writable state directory)
- [ ] Second implementation of the doorbell against that contract
- [ ] Document the differences honestly instead of hiding them behind an
      adapter

**Done when:** the contract is written, and one further environment passes the
same contract tests.

## Phase 5 — Not in this scaffold

Two further components — a shared board and a conversation history — are being
built inside the reference tree, as unfinished parts of an extension. They come
here once they are merged and working there: their design, their rules and their
code travel together, and none of them is translated ahead of time.

Until then this repository stays what it is: the loop, end to end, and nothing
that does not yet exist in running form.

## Before the first code commit — blocking

- [ ] Secret scan over the working tree **and** the staged diff
- [ ] No credential, address, host name or device name in any example
- [ ] Every new file at the root is either necessary or removed

## Before a release — blocking

- [ ] Scan over the **full history**, not just the working tree
- [ ] Every shipped check demonstrated failing on a planted case
- [ ] Install and uninstall exercised on a clean machine
- [ ] Tag matches `VERSION`, changelog entry exists, links in `README.md` resolve
