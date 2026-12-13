# Changelog

All notable changes to this project. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versioning follows
semantic versioning, with a pre-release suffix while the project is in alpha.

## [Unreleased]

### Changed

- **Scope of the scaffold fixed: the loop, and nothing that does not yet run.**
  Two further components are being built inside the reference tree as an
  unfinished extension. They are not copied here, and nothing of them is
  translated ahead of time — design, rules and code travel together, and only
  once they are merged and working there. The two rules that only made sense
  with them are gone from `docs/design.md` and appear here in the changelog
  instead.

- **`docs/roadmap.md` is a rulebook, not a plan — and it is empty.** An earlier
  draft carried five phases written from the reference tree's backlog. That was
  wrong on two counts: it copied work that will be finished by the time this tree
  exists, and it turned a roadmap into a translation. The file now states what
  belongs in a roadmap and in which form (intentions with a goal, blockers named
  as blockers, nothing done, no dates as promises), and holds two empty gates and
  an empty phase list. The plan is written when there is something to plan.


- **The secret scan is mandatory, not advisory.** Every push runs
  `repo-hygiene` including its history check; a missing scanning tool stops the
  push instead of skipping the check. This repository gets the same gate as the
  reference tree once the first commit of code lands — a docs-only commit is
  covered by the same rule, because a repository is public from its first
  commit onwards.

### Added

- **Repository scaffold.** `README.md` (what this is, the three-part shape,
  what it is not), `LICENSE` (MIT), `docs/design.md` (mechanism, network and
  return path, access, installation, distribution, and the rules that shape the
  code), `docs/roadmap.md` (the rules for what a roadmap entry is, with empty
  gates and an empty phase list), and this changelog.


  Written in English from the start: the target audience is public, and a
  translation layer between design and code only produces two truths.

  Deliberately **no code** in this commit. The first code commit is gated by
  the scan checklist in the roadmap — a commit never leaves the history again,
  so the order is: clean the tree, then write.

  Two design decisions worth naming, because they were previously implicit:

  - **Delivery is the acknowledgement, not the response code.** The gateway
    deletes a message only when the doorbell confirms a turn exists. Everything
    in the store's lifecycle follows from that one sentence.
  - **Nothing names a host, an address or a device.** The design has to survive
    a different installation; a document that names one invites code that
    assumes one.
