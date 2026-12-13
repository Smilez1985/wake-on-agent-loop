# Design

This is the contract, not a manual. Three parts will be written separately — a
gateway, a doorbell inside an agent environment, and text an agent reads — and
they only fit together if they agree on the things written here.

Anything not decided is listed at the end. A design document that silently
decides by omitting is worse than one that admits the hole.

---

## 0. The platform this plugs into

This is an extension, not a standalone service: it runs inside OpenMinis and
relies on what that app already guarantees. Those guarantees are **fixed values,
not configuration**, and they are the same for every installation — the same
directory holds the same kind of thing on any device.

| Fixed | What it is |
|---|---|
| `/var/minis/skills/` | where a skill lives; the folder name is the skill name |
| `/var/minis/shared/` | state that must outlive a session — locks, handovers, chain markers |
| `/var/minis/workspace/` | files belonging to the running session |
| `/var/minis/memory/`, `/attachments/`, `/offloads/`, `/mounts/` | the app's own stores |
| `minis://` links | how the app addresses its resources and its settings |

Two consequences follow, and both are the opposite of "make it configurable":

1. **These paths are never variabilized.** A skill that looks for its data
   anywhere else does not work, and a copy that renames them breaks every
   installation it touches.
2. **This is where secrets belong** — keys, tokens, configuration as files in
   those directories, outside any conversation. A design that varies these paths
   takes away the one safe place its users have.

What is genuinely installation-specific — host names, addresses, ports, names of
participants — never appears as a value in code or documentation. It comes from
configuration, and the shipped example carries placeholders only.

---

## 1. A message has four states

| State | Means | Leaves the state when |
|---|---|---|
| **held** | The gateway has it, nobody has been asked yet | a delivery attempt starts |
| **offered** | A knock is out; an answer is owed | the recipient acknowledges, refuses, or is unreachable |
| **acknowledged** | The recipient says a turn exists | the gateway deletes it — this is terminal |
| **refused** | The recipient says it will not take it, and why | a new attempt, or an operator decides |

Only one transition deletes anything: **acknowledged**. Everything else loops
back to `held` and waits. A gateway that deletes on a failed attempt has turned a
transport problem into lost work, and lost work is invisible to everyone.

Nothing else in this repository is allowed to delete a message either — not a
cleanup job, not an expiry timer, not a session start. If a message can go away
without a turn, the whole idea was pointless.

## 2. The invariant, and what it costs

> A message is delivered when a turn exists.

The cost is duplicates. The doorbell creates the prompt and *then* acknowledges;
if it dies in between, the gateway knocks again and the recipient may see the
message twice. We accept that, because the alternative — acknowledging first —
loses messages, and a lost message is silent while a duplicate is visible.

The instrument for duplicates is a correlation id: the sender generates it, the
gateway keeps it, the doorbell passes it into the prompt. What an agent does with
a message it has already seen is the skill's business, not the transport's.

## 3. An address is what was measured, never what was configured

A participant signs in: it calls the gateway and names itself and its port. The
address of that call becomes the participant's only route. One route per name;
each sign-in replaces the previous one.

A configured address is a belief about a network that changes. A sign-in is a
measurement of it. Belief, here, fails exactly when it matters: after a reboot, a
DHCP lease change, or a move to another network.

Consequence for the doorbell: it must answer a knock for a name it no longer is
with a refusal, so the gateway learns its route is stale. Refusing is the repair
mechanism.

## 4. Which session gets the prompt

In this order, no improvisation:

1. The work session the signing-in instance registered.
2. Otherwise the newest session that was not created by a scheduled task.
3. Otherwise refusal, with the reason — the message stays.

"Newest file", "most recently touched", "the one that looks busy" are not
candidates. A prompt in the wrong session is noise in a conversation nobody was
having, and it costs a turn to discover.

## 5. Failure model

Written down because each of these will happen, and each has exactly one
acceptable answer.

| What fails | What the system does |
|---|---|
| Gateway restarts | Messages in `held`/`offered` survive; routes are rebuilt on the next sign-in |
| Recipient unreachable | Back off, retry, keep the message; deliver on the next sign-in |
| Doorbell dies after creating the turn, before acknowledging | Gateway retries later; duplicate possible, correlation id makes it recognisable |
| Doorbell dies before creating the turn | Nothing was delivered; retry is correct |
| Wrong doorbell answers (stale route) | Refusal, route dropped, message kept; next knock uses the refreshed route |
| Session full, agent cannot act | Refusal with reason; message stays until the session changes |
| Message too large | Refused at the door, never stored — a knock is not a courier |

## 6. Trust

- **A participant is a name plus a secret.** The name is derived from the
  presented secret, never read from the payload — otherwise a sender can claim to
  be someone else by typing their name.
- **An open door needs a positive list.** A service that accepts work from the
  network refuses to start when the list of participants is empty. Empty is a
  misconfiguration, not a policy.
- **Secrets are not in the repository, and that is checked, not intended.**
  Before every push: the scan runs over the working tree and the commit messages,
  and over the full history whenever a new branch or tag appears. A missing
  scanning tool stops the push. An exception is typed out loud by a human who
  knows why.

## 7. What the code must never do

Each line stands for a failure that has already cost something somewhere.

1. Guess — measure it, look it up, or say that it is unknown.
2. Report success it did not verify. Silent success outlives every review.
3. Ship a component that is not wired. Existing and reachable are different.
4. Delete a message on a failed delivery.
5. Acknowledge before the turn exists.
6. Take a participant's name from the payload.
7. Start with an empty allow list.
8. Log everything. Log failures and decisions; the rest is noise at the moment
   you need signal.
9. Test by recomputing what the code computes.
10. Believe a checker that has never been seen failing.
11. Install without uninstall, or update without a way back.
12. Leave a file or a process behind that it created.
13. Write into a tree it does not own.

## 8. Deliberately undecided

Named here so that no reader mistakes silence for a decision:

- **Storage layout of the gateway** — one file per message, one journal, a small
  database. Open until there is a measurement; all three are cheap at this size.
- **Large payloads** — reference plus checksum, or an upload endpoint. The
  reference form is simpler and keeps the message small; it needs a place to put
  the bytes, and that place is not decided.
- **TLS and certificates** — whether the gateway terminates TLS itself or sits
  behind something that does.
- **Token storage on the gateway** — hashed, encrypted, or in a file mode 600
  owned by the service. Decided when the installer exists, because the choice
  belongs to the installation.
- **More than one recipient per message** — deliberately not a feature yet. A
  broadcast is N messages; pretending otherwise is how fan-out semantics leak in.
- **Portability beyond the first environment** — the contract is written, the
  second implementation is not. The doorbell's requirements are the interesting
  part of that work, not the adapter.
