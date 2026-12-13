# wake on agent loop

**An LLM agent can be woken.** If an external stimulus appends a prompt to a
running session, that creates a turn. This repository is about making that loop
usable: a stimulus arrives, an agent acts, the result is itself a stimulus for
somebody else.

**Status: scaffold.** The repository currently holds the design, the roadmap and
this README. The roadmap is empty and states only what belongs in it; code is
written when the design says what it should do, and nothing here runs yet.

## The problem

An LLM agent does not exist between two messages. It is not a process that can
wait, subscribe to a topic, or react to anything on its own. Ask it to watch
something and it will politely forget you asked.

But an agent *can* be woken. Give it a new turn — a prompt appended to a live
session — and it acts. The whole idea rests on that one sentence.

That changes the question. Not "how do agents talk to each other", but:

> Who is allowed to create a turn, when, and how does the sender know it
> actually happened?

## The shape

Three parts, deliberately separable:

| Part | Responsibility | Cares about |
|---|---|---|
| **Gateway** | Holds a message until the recipient confirms a turn was created. Knows one route per participant. | Durability, routing, acknowledgement |
| **Doorbell** | A tiny listener inside the agent's own environment. Turns an incoming message into a prompt for a session. | Session selection, local plumbing |
| **Skills** | Agent-side behaviour written in the `SKILL.md` format: what to do with a delivered message, how to hand work over, how to start a session. | Convention, not transport |

The gateway does not know what an agent is. The doorbell does not know where
the message came from. Only the skill knows what the message *means* — and a
skill is just text the agent reads.

## Delivery, not notification

A notification says "something happened". This says: **a turn happened, or it
did not, and the sender will know which.**

- The gateway keeps the message until the doorbell acknowledges that a prompt
  exists. Delivery is not the HTTP 200; it is the acknowledgement.
- If the recipient is unreachable, the gateway knocks again — and delivers the
  moment the recipient reports it is awake.
- Exactly one route per participant, taken from the last sign-in. A wake-up call
  to a doorbell that no longer owns that route is refused, and the route is
  dropped rather than guessed at.

Knocking is not an afterthought of delivery. **Knocking is the delivery.**

## What the repository will contain

```
gateway/       the always-on server: store, routes, acknowledgement
doorbell/      the listener inside the agent environment
skills/        agent skills in SKILL.md format
installer/     device-side install, every step with its counterpart
tools/         checks that prove something (see "Rules")
docs/          design, roadmap, changelog, research notes
tests/         unit tests plus counter-tests that mutate and expect red
```

Every directory carries its own README once it has content. The design is in
[docs/design.md](docs/design.md), what is missing and in which order in
[docs/roadmap.md](docs/roadmap.md), what changed in
[docs/changelog.md](docs/changelog.md).

## Rules that shape the code

Not a style guide — the handful of rules that have cost real failures and are
therefore not negotiable. They are written out in
[docs/design.md](docs/design.md#rules); the short version:

- **Never guess.** Look it up, measure it, or say that you did not.
- **Silent success is the most dangerous failure.** A step that reports "ok"
  without having done anything is worse than one that fails loudly.
- **Built is only when wired.** A component that exists but is not connected is
  not built.
- **A check must be able to see.** Every checker is itself checked by mutation:
  break the thing on purpose, the check must go red. A check that is always
  green proves nothing.
- **Every install step has its counterpart.** No installation without an
  uninstall, no self-update without a way back.
- **What a process creates, it removes.**

## What this is not

- **Not a message bus.** There is no topic tree, no fan-out, no broadcast
  semantics. One message, one recipient, one turn.
- **Not a framework.** No plugin API, no SDK to learn first. If you can serve
  HTTP and read a file, you can implement either end.
- **Not a replacement for human contact.** It moves work, not conversations.

## Requirements

- An agent environment that can (a) receive an HTTP request from inside its own
  sandbox and (b) schedule a prompt for a session. The reference implementation
  targets [OpenMinis](https://github.com/OpenMinis/OpenMinis); other environments
  follow once the reference works end to end.
- One small always-on host for the gateway — the cheapest computer you own with a
  network connection is enough. It does not need to be reachable from the
  internet: participants dial out.

## License

MIT — see [LICENSE](LICENSE).
