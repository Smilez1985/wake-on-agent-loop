# Design

What this is, why it is built this way, and which rules the code has to obey.
Written to be read before changing anything, and to be argued with.

*Status: scaffold. Nothing here runs yet; this is the target, not a report.*

---

## 0. What is not in here

- **No infrastructure story.** Which host, which network, which certificates —
  deliberately absent. The design must survive a different host, and a document
  that names one invites code that assumes one.
- **No credentials, addresses, host names or device names.** Not in code, not in
  examples, not in tests. Everything of that kind is configuration, and the
  configuration that ships is a placeholder file.
- **No history of a private prototype.** The rules below have private origins.
  What ships is the rule and its reason, not the incident.

---

## 1. What this is

An agent that can be woken.

An LLM agent has no continuity between two messages. It cannot wait, poll for
hours, or subscribe to an event. It can only answer. So the unit of work is not
a process and not a queue consumer — it is **a turn**. Everything in this
repository exists to produce turns at the right moment, in the right session,
with the right text, and to make that fact observable to whoever caused it.

Three components, three responsibilities, no overlap:

```
stimulus ──▶ gateway ──▶ doorbell ──▶ turn in the agent
                ▲            │
                └── ack ─────┘
```

**Gateway.** Always on. Owns the message store and the route table. Accepts a
message for exactly one recipient, keeps it, tries to deliver it, and only
deletes it when the recipient confirms that a turn exists. Knows nothing about
the content.

**Doorbell.** Runs inside the agent's own environment, on a port the environment
can reach. Accepts one message, decides which session gets the prompt, creates
the prompt, and answers "acknowledged" — not before.

**Skills.** Text the agent reads: what to do when a message arrives, how to start
a session, how to hand work over. A skill is where meaning lives. The transport
does not interpret.

---

## 2. Why the loop, not the storage

A message queue would be easier. Store, deliver, forget. But then the sender
never learns whether anything happened, and the recipient never learns whether
it should have.

So the invariants are about the *turn*, not the bytes:

1. **A message leaves the gateway only when a turn exists.** Not when the HTTP
   request was accepted, not when the doorbell answered 2xx — when the prompt
   was created.
2. **A message never disappears because a delivery failed.** Failure means "try
   again later", and later begins when the recipient reports awake.
3. **The recipient may refuse.** An unknown recipient, a stale route, a
   full session — all of these are refusals, and a refusal keeps the message.
4. **Exactly one wake-up per message.** Two turns from one message is a bug of
   the same severity as none.

The loop closes when the acting agent sends its result back as a new stimulus.
That is not a special feature; it is the same operation as any other send.

---

## 3. The wake mechanism

### 3.1 Stimulus in

A message is `{recipient, sender, text, created, attempt}`. Optional and
uninterpreted: an id for correlation, a content type. Hard limit on text size —
a wake-up call is a knock, not a courier. Anything large travels by reference:
the sender puts the payload somewhere fetchable and sends a location plus a
checksum.

### 3.2 Route

One route per participant: the address the last sign-in came from, plus the
reported port. Sign-in overwrites it. Sign-in is how a doorbell announces that
it exists — a "pull" model with a short "push" attempt.

- The route is taken from the request, never from a configuration entry. A
  configured address is a guess about the network; the sign-in is a measurement
  of it.
- A doorbell that receives a call for a participant it no longer is answers
  **refused, wrong recipient**. The gateway drops that route and keeps the
  message. It does not retry the same wrong door.

### 3.3 Knocking

The gateway tries the route. On failure: back off, retry. While the recipient is
asleep, nothing is lost. When the recipient signs in again, pending messages are
delivered immediately — the sign-in is itself a wake-up event for the queue.

### 3.4 Session selection

A doorbell may have several sessions. The rule is deterministic and stated:

1. The **registered work session**, if the session that signed in registered one.
2. Otherwise the **newest session not created by a scheduled task**.
3. Otherwise refusal, and the message stays.

Never "the most recently touched file" or "whatever is on top". A wrong session
turns a message into noise in a conversation nobody was having.

### 3.5 Turn

The doorbell appends the prompt through the environment's own scheduling
mechanism. The acknowledgement is written **after** the turn exists. If the
scheduling call succeeds but the doorbell dies before answering, the gateway
retries later and the recipient may receive the message twice — the lesser evil,
and the reason every message carries a correlation id the skill can deduplicate
on.

---

## 4. Network and return path

**Participants dial out; nothing dials in.**

The doorbell lives inside a sandbox behind a NAT, without a stable address and
without inbound ports. Therefore the gateway cannot be reached *by* the doorbell
either — the doorbell cannot accept a connection it never gets. The sign-in
described above is the answer: the doorbell speaks first, frequently enough that
its address is current, and the gateway uses that address for the next knock.

Consequences, all intended:

- The gateway must be reachable **from** each participant. That is a routing
  problem, not a trust problem: an overlay network, a tunnel, or a plain LAN
  address all qualify.
- Nothing inside the agent environment listens on a public interface. The
  doorbell listens on the environment's internal port only.
- A participant that is switched off is not a failure. Sign-in on start-up is a
  regular step of the session start, like reading your mail.

---

## 5. Access

- **A participant is a name plus a secret.** The secret is a bearer token with a
  high-entropy value. No usernames to enumerate, no roles inside the token.
- **The name comes from the token, never from the payload.** A sender cannot
  claim to be somebody else by writing a name into the message.
- **A door from outside without a positive list does not start.** An endpoint
  that takes work from the network refuses to start if its list of allowed
  participants is empty. Empty means "misconfigured", never "allow all".
- **Read access is a role, not a promise.** Whoever may read a conversation is
  decided by the server that holds it, not by the client that displays it.
- **Secrets live outside the repository.** Encrypted at rest where the tooling
  allows it, in an environment variable where it does not, never in a commit —
  and the check for that runs before each push, not before each release.

---

## 6. Installation and operation

- **Every step has its counterpart.** Install ⇔ uninstall, migrate ⇔ roll back,
  enable ⇔ disable. A written step that cannot be undone is not shipped.
- **Self-update only with a way back.** The previous version stays on disk until
  the new one has answered a health check.
- **Everything reading and writing goes through one root directory.** No absolute
  paths scattered through the code; then a single variable relocates an
  installation.
- **Logs live outside the environment that produces them** and record failures
  and warnings, not every green run. A log that logs everything is unreadable
  at the moment you need it.
- **What a process creates, it removes** — files *and* processes. Whoever cannot
  clean up on exit cleans up at the start of the next run, before creating
  anything.

---

## 7. Distribution

- Version in a file, changelog in the repository, tags that match.
- Skills are distributed as files, versioned, and checkable: a consumer can
  verify that what it installed is what was published, and that no path inside
  a skill points at something that no longer exists.
- Checks that ship with the repository are the ones that run before a push:
  path check, annotation check, leak check, and the counter-tests that prove
  they can go red.

---

## Rules

Each rule states the failure it prevents. None of them is stylistic; if one of
them is in the way, argue with the reason, not with the wording.

### Never guess

Look it up, measure it, or say plainly that you did not. A guess that happens to
be right teaches nothing and is indistinguishable from one that is wrong.

### Silent success is the most dangerous failure

A step that reports "done" without doing anything survives every review, every
green test and every release. Failures that announce themselves are cheap.

### Built is only when wired

A component that exists but is not connected is not built. The install script
mentions it, the code path never reaches it — that is the default state of any
feature, not the exception. Check the wiring, not the file.

### Every run leaves a log

Whoever has to explain a night of failures later needs a record. Log the
failure, the warning and the decision — not the success.

### No test that recomputes the implementation

A test that repeats the formula of the code proves only that two copies of the
same mistake agree. Test the property, the boundary, or the observable effect.

### Whoever checks must be able to see

Every checker is itself checked: mutate the thing it watches, the checker must
go red. A checker that has never been seen failing is a checker nobody can
believe. This applies to the secret scan, the path check and the leak check.

### Before each push, check — and the check proves it can see

The scan runs on a fresh clone (half a scan is a scan that never saw the
ignored, the untracked or the generated file). Findings are fixed, not
explained. And the same check must demonstrably fail on a planted case.

### Nothing outside the manifest is ours

What the project did not install, it does not change, patch or delete. If it
must change it, that goes into the manifest and the uninstall list.

### Every install step has its counterpart

See §6. A one-way step is a support case waiting to be written.

### Self-update only with a way back

New version answers a health check, or the old one keeps running. "It should
work" is not a way back.

### A door from outside without a positive list does not start

An empty allow list is a misconfiguration. It must stop the service, not open
it.

### Foreign tools are not trustworthy

Anything fetched from outside is verified before it is executed: checksum, or a
signature, or at least a version pinned in the manifest. Convenience downloads
are code execution with a friendlier name.

### Every message is a turn, not a notification

If the recipient cannot be shown to have created a turn, the message was not
delivered. Delivery is the acknowledgement.

### One route per participant

The route comes from the last sign-in. Two routes is two truths; a configured
route is a guess about the network.

### A board is not mail

An announcement is read where it is published, not delivered to each reader.
Copying it to every participant turns one write into N deliveries and N wake-ups
— noise at scale, and a privacy problem the moment the audience is not uniform.

### A conversation persists, a delivery does not

A chat is one stored history, not one copy per recipient. Delivery is an event;
a conversation is a record. Confusing the two produces duplicates that diverge.

### What a process creates, it removes

Files and processes. A service with no owner is a leak that looks like a feature.

### A log stays outside and records what someone wants to know

See §6. Logs inside the environment die with the environment — exactly when the
log is what you need.
