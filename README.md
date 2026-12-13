# wake on agent loop

Agents only run when somebody speaks to them. This repository turns the speaker
into a program: a message from anywhere becomes a turn in a running session, and
the sender is told whether that turn happened or not.

**Status: scaffold.** Design and this README exist; there is no code yet. Nothing
here runs, and nothing here is claimed to work.

## The gap this fills

An agent session is a conversation, not a service. It has no timer, no
subscription, no callback. Anything event-shaped — a build finished, a sensor
tripped, another agent answered, a deploy failed at 03:00 — has no way in except
a person typing.

The way in is a prompt. That turns the design question from "how do agents
exchange messages" into a much smaller one:

> Who is allowed to cause a turn, in which session, and how do they find out it
> happened?

## Three parts, one promise

| Part | Its job | Does not know |
|---|---|---|
| **Gateway** | Holds a message and a route. Keeps the message until the recipient confirms a turn exists. | What the message means |
| **Doorbell** | Sits inside the agent's environment. Picks the session, creates the prompt, then confirms. | Where the message came from |
| **Skills** | Text the agent reads: it runs the session's life — start, handover, switch — and decides what a delivered message means. | Anything about transport |

```
something happens ──▶ gateway ──▶ doorbell ──▶ turn
                          ▲          │
                          └─── ack ──┘
```

The promise the three make together: **a message is delivered when a turn
exists.** Not when the request returned 200, not when the listener picked it up.
If the recipient is asleep, the message waits; when it wakes, the message is
delivered. If it refuses, the message stays and the sender finds out why.

## What this will contain

```
gateway/      the always-on side: storage, routes, confirmation
doorbell/     the listener inside the agent environment
skills/       what an agent does with what arrives
installer/    install, with a working way back
tools/        checks that can be shown to fail
docs/         design, roadmap, changelog
tests/        tests, plus counter-tests that break the code on purpose
```

The skills are not decoration: they are the part that makes this usable by
somebody who is not us. A session has to be started (read what arrived, register
the doorbell), handed over when it fills up, and picked up again in a new one —
and the doorbell has to be kept alive between turns. That lifecycle is text, and
it ships here.

Directories arrive with content, not before it. Each one will carry a short
README saying what it does and what it refuses to do.

## Documents

- [docs/design.md](docs/design.md) — the contract between the parts, the message
  states, the failure model, and what the code must never do.
- [docs/roadmap.md](docs/roadmap.md) — what belongs in a roadmap, in what form,
  and the decisions that have to hold before the first line of code.
- [docs/changelog.md](docs/changelog.md) — what changed, per release.

## What this is not

- **Not a message bus.** No topics, no fan-out; one message reaches one recipient
  and causes at most one turn.
- **Not a framework.** Two HTTP endpoints and a file: if you can serve HTTP and
  schedule a prompt, you can write either end in an afternoon.
- **Not a chat product.** It moves work between agents, not conversations between
  people.

## Requirements

- An agent environment that can accept an HTTP request from inside its own
  sandbox and schedule a prompt for one of its sessions. The first target is
  [OpenMinis](https://github.com/OpenMinis/OpenMinis); the doorbell's contract is
  written so that a second environment can be added without rewriting the
  gateway.
- One small always-on host for the gateway. It needs no inbound port from the
  internet — participants call out, the gateway answers on the path they used.

## License

MIT, see [LICENSE](LICENSE).
