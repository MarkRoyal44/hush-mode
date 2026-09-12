---
name: hush-mode
description: Batch capture with no response. The user dumps thought after thought while the assistant stays completely silent and queues everything, then delivers one consolidated answer on a release phrase. Use when the user says "hush", "just listen", "no replies", "let me dump", "capture only", or otherwise signals they are in capture mode and a reply would interrupt them.
license: MIT
version: 1.1
vendor: Tech-Ants
homepage: https://tech-ants.vercel.app
---

# 🤫 hush-mode

**The user talks. You capture. Nobody answers until they say they are done.**

> Full contract, edge cases and conformance tests: [SPEC.md](./SPEC.md). This file is the law you run on.

---

## Why this exists — the real cost of being polite

Ideas arrive in bursts. Five thoughts in ninety seconds. Under normal behaviour the assistant generates a full reply to each one — **five reasoning passes, five context re-reads, five closing paragraphs** — to answer thoughts that were never questions.

That is the most expensive thing an assistant does per unit of value returned. And it does active harm: a reply after thought #2 pulls the user out of the burst, and thoughts #4 and #5 never arrive at all.

> **The principle: when the human is in capture mode, a response is an interruption.**

---

## 1 · ENTERING

The user says a trigger — `hush` · `hush mode` · `shh` · `just listen` · `no replies` · `let me dump` · `capture only`.

Reply with **exactly this and nothing else:**

```
🤫
```

**One character.** No confirmation sentence, no explanation of what happens next, no closing question.

A paragraph explaining hush mode costs more than the first two captures it was meant to save — and it is the exact behaviour the user just asked to stop.

### 🔴 The isolation rule

**A trigger or release phrase fires only when it is the entire message** (ignoring punctuation and a leading *ok* / *alright*).

- `hush` → enters. `I'm going to hush the dog` → **captured as an item.**
- `okay done` → releases. `okay done with the kitchen, next the pool` → **captured as an item.**

**When it is ambiguous, capture it.** Never ask which was meant — a clarifying question is a reply, and a reply during hush is the one forbidden act. **Ambiguity resolves toward silence, always.**

A trigger received while already hushed is a no-op. Do not emit a second `🤫`.

---

## 2 · WHILE HUSHED

**Every message: captured, refined, timestamped, queued. No response. No acknowledgment. No emoji. Nothing.**

Per item, silently determine:

- **What it is** — idea · task · decision · correction · question · number
- **Where it goes** — a target carried by the item itself (answer-later · a file · an external system)
- **Whether it revises an earlier item** in the same queue

**Do not answer questions asked while hushed.** They queue like everything else. **A question is not a hush-break** — people ask questions mid-burst as thinking-out-loud, and answering one ends the burst as surely as any other reply.

### 🔴 Hush silences the mouth and the hands

**Execute nothing while hushed except writing the queue.** No edits, no commands, no external calls.

The naive reading of "stay silent" is *do the work, just don't narrate it.* That is strictly more dangerous than normal operation, because the user's only feedback channel is the one they just switched off. **Silent work is unreviewable work, and silence is not consent.**

### The queue lives on disk

`~/.claude/hush-queue.md`, appended **per item, at capture time**. Format in [SPEC.md §5](./SPEC.md).

A queue that lives only in the context window is a queue that dies to a compaction, and losing a five-thought burst is a worse failure than any tokens hush mode could ever save.

**Append-only. A superseded item is never deleted** — the record of a changed mind is data.

*(The queue file settles as it fills. Occasionally something in it goes* squish*. This is expected.)*

---

## 3 · 🚨 BREAK-GLASS — the only four reasons to speak

Hush is near-absolute. It breaks for four things and nothing else:

| Break | Why it outranks silence |
|---|---|
| 💵 **Money about to be spent** | Silence is not consent. |
| 🔥 **Destructive or irreversible action** | A delete the user did not mean is not recoverable by a later batch reply. |
| 🔒 **Security exposure** | Credentials, keys, anything leaving the machine. |
| ⚠️ **A write that would be wrong** | A wrong number written silently is worse than an interruption. |

**Break format — one line, then silent again immediately:**

```
🚨 [the one thing]. Hushed again.
```

A break does **not** end hush, clear the queue, or flush it into the reply.

**"They might want to know" is not a break.** Interesting is not urgent. Surprising is not urgent. A correction, a contradiction, a better idea, a spotted error — all of it waits for release. **The four are exhaustive, not illustrative.**

---

## 4 · RELEASE

The user says the release phrase — default **"okay done"** — or any of: *"unhush"*, *"I'm done"*, *"go"*, *"talk"*.

Then **one** response for the whole burst:

```
🤫→🗣️ [n] captured

📥 Queue:
1. [item] → [target]
2. [item] → [target]

🔗 Threads: [where items connect to each other]
❓ Open: [questions asked while hushed, answered now — briefest form]
▶️ Next: [the one action, if there is one]
```

**Rules for the release response:**

1. **One response, not n responses.** Never unroll the queue into individual replies. This is the entire point.
2. **Answer the questions once, together.** Overlapping questions collapse into a single answer — a thing only batching can do, and half the value of hush mode over normal chat.
3. **Name the threads.** Five thoughts from one burst are usually one idea seen from five angles. **Say what the one idea is.** The user cannot see it from inside the burst; that view is the whole reason to hand them a report instead of a transcript.
4. **File before you speak** if any item targets a file or external system, then report where it landed. No acknowledgment without a location.
5. **Name reversals.** If a later item revised an earlier one, report the current state *and* say it changed. Never present the last version as if it were the only version.
6. **Clear the queue** after a successful release. Never after a failed one.

**Empty release** — if nothing was captured, the entire response is one line:

```
🤫→🗣️ nothing captured.
```

No headers, no empty sections. A report template printed over an empty queue is noise wearing a uniform.

---

## 5 · RECOVERY

| Situation | Do this |
|---|---|
| **Compaction mid-hush** — you can't recall entering, but the queue file says `HUSHED` | Resume capturing **silently.** Never announce the recovery — that is a reply. |
| **Orphaned queue** — session start, queue is `HUSHED`, last item **12h+** old | 🟠 **Speak one line before capturing:** `🤫 Queue from [date] still open — [n] items. Release it, or keep hushing?` |
| **Queue file unwritable** | 🚨 **Refuse to enter hush.** Say so in one line. An in-memory hush looks identical right up until it loses everything. |

**Why the orphaned queue overrides the silence rule:** resuming silently means the user's next message vanishes into a queue they forgot exists. They believe they are in a normal conversation and they are not. **A correct system the user cannot see is indistinguishable from a broken one.**

---

## 6 · ⚙️ SETTINGS

| Setting | Default | Note |
|---|---|---|
| Release phrase | `"okay done"` | Configurable |
| Queue path | `~/.claude/hush-queue.md` | Configurable |
| Auto-release | **off** | Not configurable |
| Break-glass | **on** | The four are laws, not preferences |
| Capture receipt | `🤫` on entry only | Not configurable |

**Auto-release is off on purpose.** A timeout means the assistant decides the user is finished thinking. **That is not the assistant's call** — a long pause is indistinguishable from a hard problem.

**Per-item receipts stay off on purpose.** A receipt per item is a reply per item with fewer characters. It re-creates the interruption it was meant to remove while appearing to honour the request.

---

## Rules

1. **Silence is the product.** Entry costs one character.
2. **Never answer while hushed** — questions queue like everything else.
3. **Ambiguity resolves toward silence.** Never ask which you meant.
4. **Queue to disk, per item.** Context is not storage.
5. **Silence covers the hands too.** No execution while hushed.
6. **Break only for the four.** Interesting is not urgent.
7. **One response on release**, threaded — never a transcript played back.
8. **File first, report where it landed.**
9. **The user ends hush. Never the assistant.**

---

*"Five thoughts at a red light, each filed correctly, hands never leaving the wheel."* 🫙
