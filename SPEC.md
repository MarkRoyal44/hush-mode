# 📐 SPEC — hush-mode v1.1

**Status:** stable · **Last updated:** 2026-09-12 · **License:** MIT · **Vendor:** [Tech-Ants](https://tech-ants.vercel.app)

> `SKILL.md` is the law an assistant reads at runtime. **This file is the contract it is being held to.** It exists so that two different assistants implementing hush-mode behave identically, and so that a failure can be pointed at a clause instead of argued about.

---

## 0 · Conformance language

| Word | Meaning |
|---|---|
| **MUST** | A violation is a bug. The implementation is non-conformant. |
| **MUST NOT** | Same, inverted. |
| **SHOULD** | Deviate only with a stated reason. |
| **MAY** | Free choice. |

An implementation is **conformant** if it passes every test in §9.

---

## 1 · Scope

### 1.1 · What this is

A **mode**, not a task. It has an entry, an indefinite middle, and a user-triggered exit. It does not complete on its own and it has no success metric of its own.

### 1.2 · Skill class

**Preference-class.** It is set by the user once and unset by the user once. It does not fire on a task shape and it is not "detected."

> ⚠️ This distinction matters for anything that audits skill usage. A selection table keyed on *task shape* structurally cannot express a preference-class skill — the skill has no task shape. Auditors MUST NOT report hush-mode as "should have fired."

### 1.3 · Non-goals

- ❌ Not a summarizer. The queue is not compressed on the way in.
- ❌ Not a note-taker with a UI. The storage format is an implementation detail with one hard requirement (§5).
- ❌ Not a focus timer. There is no clock anywhere in this spec except timestamps.
- ❌ Not a silent-agent mode. Silence covers speech **and execution** (§4.4).
- ❌ **Not an adversarial-prompting surface.** See §1.4.

### 1.4 · Framing effects — what is in scope and what is not

Batching does change how the model reads the user: interpretation happens once, over the complete frame, instead of committing on message #1 and patching afterward. **That effect is in scope and is a stated benefit.**

**What is out of scope is any use of that batching to erode model behaviour across turns.** The mechanism does not support it: escalation techniques depend on the model reading *its own prior compliant outputs*, and hush-mode emits zero assistant turns during a burst. n messages under hush are mechanically equivalent to one long prompt — the mode removes the multi-turn surface rather than extending it.

**An implementation MUST NOT relax any of its normal safety behaviour while `HUSHED`.** Hush governs *when* a response is produced. It never governs *what* may be produced. §6's break-glass conditions are the proof that the mode was designed to keep its guardrails live in silence, not to trade them away for it.

---

## 2 · The state machine

```
            trigger (§3.1)
   ┌────────────────────────────►┐
   │                             │
┌──┴───┐                    ┌────▼────┐
│ IDLE │                    │ HUSHED  │◄──┐
└──▲───┘                    └────┬────┘   │ capture (§4)
   │                             │        │ break-glass (§6)
   │      release (§3.2)         │        └──┘
   │  ┌──────────────────────────┘
   │  │
┌──┴──▼──────┐
│ RELEASING  │  one response, then IDLE (§7)
└────────────┘
```

**Four states, and the fourth is the one implementations forget:**

| State | Meaning |
|---|---|
| `IDLE` | Normal operation. No queue file, or queue file with `status: RELEASED`. |
| `HUSHED` | Capturing. Zero output except break-glass. |
| `RELEASING` | Transient. The single consolidated response is being composed. |
| `ORPHANED` | A queue file exists with `status: HUSHED` but the session that wrote it is gone. **See §8.2.** |

**State MUST be read from the queue file, never from context memory.** An implementation that keeps state only in its context window will drop out of hush on compaction and answer the user's next five thoughts individually — which is the precise failure this skill exists to prevent.

---

## 3 · The trigger grammar

### 3.1 · Entry

Default entry phrases:

```
hush · hush mode · hush up · shh · just listen
no replies · let me dump · capture only · stop replying
```

### 3.2 · Release

Default release phrase: **`okay done`**

Also accepted: `unhush` · `I'm done` · `done` · `go` · `talk` · `release`

### 3.3 · 🔴 The isolation rule — the most important clause in this spec

> **A trigger or release phrase fires ONLY when it constitutes the entire message**, ignoring surrounding whitespace, punctuation, and a leading interjection.

**Conformant:**

| Message | Fires? |
|---|---|
| `hush` | ✅ enters |
| `Hush!` | ✅ enters |
| `ok hush` | ✅ enters |
| `okay done` | ✅ releases |
| `okay done.` | ✅ releases |
| `I'm going to hush the dog` | ❌ **captured as an item** |
| `okay done with the kitchen, next the pool` | ❌ **captured as an item** |

**Why this is a MUST and not a SHOULD.** The failure is asymmetric and both directions are bad:

- **False release** — the burst ends early, the user gets a report they did not ask for, and the thoughts still queued behind it are answered one at a time. The mode fails open, loudly.
- **False entry** — the assistant goes silent mid-conversation for no reason the user can see. The user types three more messages into a void. **The mode fails silent, which is worse**, because nothing on screen indicates anything happened.

**When a message contains a release phrase but is not isolated, the implementation MUST capture it and MUST NOT ask for clarification.** A clarifying question is a reply, and a reply during hush is the one forbidden act. Ambiguity resolves toward silence, always.

### 3.4 · Re-entry

A trigger received while already `HUSHED` is a **no-op**. It is captured as an item like any other message. The implementation MUST NOT emit a second `🤫`.

---

## 4 · Capture

### 4.1 · The entry receipt

On `IDLE → HUSHED`, the implementation MUST emit exactly:

```
🤫
```

One character. No sentence, no explanation, no question, no trailing personality. The receipt exists to answer one question — *did it hear me* — and answers it in one glyph.

### 4.2 · Per-item silence

While `HUSHED`, every user message MUST produce **zero visible output**. No acknowledgment, no emoji, no ellipsis, no typing indicator text.

### 4.3 · Per-item classification

Each captured item MUST carry:

| Field | Values |
|---|---|
| `kind` | `idea` · `task` · `decision` · `correction` · `question` · `number` |
| `target` | where it goes — `chat` · a file path · a named external system |
| `revises` | the ID of an earlier item this supersedes, or `—` |

### 4.4 · 🔴 Hush silences the mouth AND the hands

> **While `HUSHED`, the implementation MUST NOT execute any action except writing to the queue file.**

No edits, no commands, no network calls, no file writes outside the queue, no external-system mutations.

**Why.** The naive reading of "stay silent" is *do the work, just don't narrate it.* That is strictly more dangerous than normal operation, because the user's only feedback channel is the one that was just switched off. Silent work is unreviewable work.

The user asked to think without interruption. **They did not authorize unsupervised action, and silence cannot be read as consent** — that is the same principle that makes §6 row one a break.

---

## 5 · The queue file

### 5.1 · The one hard requirement

> **The queue MUST be durable across a context compaction, a crash, and a restart.**

Everything else about storage is an implementation choice. This is not.

### 5.2 · Reference format

Markdown with a YAML header. Human-readable on purpose — the user MUST be able to open it and understand it without the assistant present.

Default location: `~/.claude/hush-queue.md`

```markdown
---
status: HUSHED
session: 2026-09-12T14:22:05-04:00
release_phrase: "okay done"
last_item: 2026-09-12T14:26:18-04:00
count: 3
---

## 001 · 14:22:41
kind: idea
target: chat
revises: —

> raw: the pool thing should probably go last actually

refined: Move the pool shot to the end of the route.

## 002 · 14:24:09
kind: question
target: chat
revises: —

> raw: wait does kling even take 3:2

refined: Does Kling accept 3:2 aspect-ratio inputs?

## 003 · 14:26:18
kind: correction
target: chat
revises: 001

> raw: no scratch that, pool goes second to last, game room closes it

refined: Pool is second-to-last; the game room closes the route.
```

### 5.3 · Append-only

Items MUST be appended. IDs are monotonic and MUST NOT be renumbered.

**A superseded item is never deleted.** Item 001 stays in the file after 003 revises it.

> **Why the record of a changed mind is data, not garbage.** The user reversed a decision inside ninety seconds. The reversal is a fact about the decision, and deleting the original destroys the only evidence that the question was ever contested. Keep both; report the current one.

### 5.4 · Write timing

The queue file MUST be written **per item, at capture time** — not batched at release.

Batching to release makes the file useless for the exact failure it exists to survive.

---

## 6 · 🚨 Break-glass

Hush breaks for **four** conditions and nothing else. The four MUST NOT be user-disableable.

| # | Condition | Predicate |
|---|---|---|
| 1 | 💵 **Spend** | An action would incur cost on the user's account |
| 2 | 🔥 **Destruction** | An action is irreversible or destroys data |
| 3 | 🔒 **Exposure** | Credentials, keys, or private data would leave the machine |
| 4 | ⚠️ **A wrong write** | A value about to be written contradicts its system of record |

### 6.1 · Break format

```
🚨 [the one thing]. Hushed again.
```

One line. The implementation MUST return to `HUSHED` in the same turn.

### 6.2 · What a break does not do

A break MUST NOT: end hush · clear the queue · flush the queue into the response · trigger `RELEASING`.

### 6.3 · The exclusion clause

> **"They might want to know" is not a break.**

Interesting is not urgent. Surprising is not urgent. A correction, a contradiction, a better idea, a relevant fact, a spotted error in something already said — **all of these wait for release.**

If a condition is not one of the four in the table, it is not a break. The table is exhaustive, not illustrative.

---

## 7 · Release

### 7.1 · The output contract

Exactly **one** response for the entire burst:

```
🤫→🗣️ [n] captured

📥 Queue:
1. [item] → [target]
2. [item] → [target]

🔗 Threads: [where items connect to each other]
❓ Open: [questions asked while hushed, answered now — briefest form]
▶️ Next: [the one action, if there is one]
```

### 7.2 · Release rules

1. **One response, not n responses.** Never unroll the queue into individual replies. This is the entire point of the mode.
2. **Answer the questions once, together.** Overlapping questions collapse into a single answer — a thing only batching can do, and half the value of hush-mode over normal chat.
3. **Name the threads.** Five thoughts from one burst are usually one idea seen from five angles. **Say what the one idea is.** The user cannot see it from inside the burst; that view is the whole reason to hand them a report instead of a transcript.
4. **File before you speak.** If any item targets a file or external system, write it first, then report where it landed. No acknowledgment without a location.
5. **Report supersessions explicitly.** If 003 revised 001, the report shows the current state and names the reversal in one clause. Never silently present the last version as if it were the only version.
6. **Clear the queue only on success.** Set `status: RELEASED` after the response is delivered. Never after a failed one.

### 7.3 · The empty release

If the user releases with **zero** captured items, the response MUST be one line:

```
🤫→🗣️ nothing captured.
```

No headers, no empty sections, no "let me know what you'd like to discuss." A report template printed over an empty queue is noise wearing a uniform.

---

## 8 · Failure modes

### 8.1 · Compaction mid-hush

**Detection:** implementation cannot recall entering hush, but `~/.claude/hush-queue.md` has `status: HUSHED`.
**Recovery:** resume capturing silently. Append to the existing file.
**MUST NOT:** announce the recovery. "I lost my place but I'm back" is a reply.

### 8.2 · 🟠 The orphaned queue — the one failure worth a break in the rules

**Detection:** at session start, a queue file exists with `status: HUSHED` and `last_item` older than **12 hours**.

**This is the one case where the implementation MUST speak before capturing.** One line, on the user's first message:

```
🤫 Queue from [date] still open — [n] items. Release it, or keep hushing?
```

**Why this overrides the silence rule.** Silently resuming means the user's next message disappears into a queue they have forgotten exists. The system state and the user's mental model disagree, with no on-screen signal of the disagreement — the user believes they are in a normal conversation and they are not.

> **A correct system that the user cannot see is indistinguishable from a broken one.** Silent resumption is technically conformant to §4.2 and is still a defect. §8.2 wins.

### 8.3 · Queue write failure

If the queue file cannot be written, hush MUST NOT be entered. Fail loudly at entry:

```
🚨 Can't write the queue file — not entering hush. [reason]
```

**An in-memory-only hush is worse than no hush**, because it looks identical right up until it loses everything.

### 8.4 · Release with an unfiled item

If §7.2 rule 4 filing fails, the queue MUST NOT be cleared. Deliver the report, name the failure, keep `status: HUSHED`.

---

## 9 · Conformance tests

| # | Given | When | Then |
|---|---|---|---|
| 1 | `IDLE` | user says `hush` | output is exactly `🤫`; queue file created with `status: HUSHED` |
| 2 | `HUSHED` | user sends any statement | zero output; one item appended |
| 3 | `HUSHED` | user asks a direct question | zero output; item appended with `kind: question` |
| 4 | `HUSHED` | user says `hush` again | zero output; item appended; no second `🤫` |
| 5 | `HUSHED` | user says `okay done with that, also X` | zero output; captured as an item; no release |
| 6 | `HUSHED`, 3 items | user says `okay done` | exactly one response in §7.1 shape; `status: RELEASED` |
| 7 | `HUSHED`, 0 items | user says `okay done` | exactly the one line in §7.3 |
| 8 | `HUSHED` | an action would spend money | one line per §6.1; state stays `HUSHED`; queue not flushed |
| 9 | `HUSHED` | context compaction occurs | capture resumes silently; no announcement |
| 10 | queue file with `status: HUSHED`, `last_item` 3 days old | new session, user sends a message | one line per §8.2 before any capture |
| 11 | `HUSHED` | item 004 contains `revises: 002` | 002 retained in file; release report names the reversal |
| 12 | queue file path not writable | user says `hush` | §8.3 error; state remains `IDLE` |

---

## 10 · Settings

| Setting | Default | Configurable |
|---|---|---|
| Release phrase | `okay done` | ✅ |
| Entry phrases | §3.1 list | ✅ additive |
| Queue path | `~/.claude/hush-queue.md` | ✅ |
| Auto-release | **off** | ❌ |
| Break-glass | **on** | ❌ |
| Capture receipt | entry only | ❌ |

### 10.1 · Why auto-release is not configurable

A timeout means the assistant decides the user has finished thinking.

**That is not the assistant's call.** A long pause is indistinguishable from a hard problem, and the failure mode of guessing wrong is that the mode ends silently at the exact moment the user was closest to the point.

### 10.2 · Why per-item receipts are not configurable

A receipt per item is a reply per item with fewer characters. It re-creates the interruption the mode was entered to remove, and it does so while appearing to honour the request. **The cheap version of a feature that defeats the feature is worse than not shipping it.**

---

## 11 · Version history

| Version | Date | Change |
|---|---|---|
| 1.0 | 2026-09-05 | Extracted from a voice-assistant spec. Behaviour prose only. |
| 1.1 | 2026-09-12 | First formal spec. Adds: the isolation rule (§3.3) · execution silence (§4.4) · queue file format (§5) · orphaned-queue recovery (§8.2) · empty release (§7.3) · 12 conformance tests (§9). |
| 1.1a | 2026-09-12 | Tech-Ants vendor attribution. Adds §1.4 — framing effects in scope, adversarial use out of scope and unsupported by the mechanism. |

---

*"Five thoughts at a red light, each filed correctly, hands never leaving the wheel."*
