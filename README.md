# 🤫 hush-mode

**Batch capture with zero replies. You dump, it queues, you get one answer at the end.**

A skill file for AI assistants. Plain markdown, no dependencies, no build step, no runtime.

<sub>A **[Tech-Ants](https://tech-ants.vercel.app)** product.</sub>

---

## The problem

You have five thoughts in ninety seconds.

You type the first one. The assistant writes you four paragraphs. You read them — you didn't want them, but they're there, so you read them. By the time you look up, thought #4 is gone and thought #5 never formed.

**You paid for that twice.** Once in tokens, for five reasoning passes answering things that were never questions. Once in the three ideas the interruption cost you, which were the expensive ones.

> **When a person is in capture mode, a response is an interruption.**

Every assistant is tuned to be responsive, which is correct almost always and exactly wrong here. There is no setting for *"I am thinking out loud, hold everything."*

This is that setting.

---

## How it works

```
> hush
🤫

> the pool shot should probably go last
> wait does kling even take 3:2 input
> no scratch that, pool goes second to last, game room closes it
> and bill the extra revision as a change order not a fix
> okay done
```

```
🤫→🗣️ 4 captured

📥 Queue:
1. Move pool shot to end of route          → revised by #3
2. Does Kling accept 3:2 inputs?           → answered below
3. Pool second-to-last, game room closes   → current
4. Bill extra revision as change order     → pricing doc

🔗 Threads: 1 and 3 are the same decision, reversed inside 90 seconds —
   the route now ends on the game room, not the pool.
   4 is not about the route at all. It's the first pricing rule you've written.

❓ Open: Yes — Kling takes 3:2. Don't crop the inputs; generate 16:9
   and reframe vertical in the edit.

▶️ Next: pricing doc doesn't exist yet. Want one?
```

**Four messages in. One answer out.** And it caught something you couldn't see from inside the burst: that thought #4 wasn't part of the conversation you thought you were having.

---

## 🧭 The second use: priming the response route

The obvious use is saving tokens. The less obvious one is **control over how the model reads you.**

Normally, an assistant commits to an interpretation on your *first* message. Everything after that is it defending or patching that first read. If thought #1 was the vaguest one — and it usually is, it's the one you hadn't finished forming — the whole exchange inherits it.

Under hush, nothing is generated until release. So the model's **first and only interpretation pass happens over the complete frame:** all five thoughts, the correction you made at #3, the constraint you remembered at #4.

```
> hush
> building a pricing page
> audience is contractors, not startups
> they hate anything that looks like a SaaS table
> actually the real constraint is it has to work printed out
> okay done
```

Message #1 alone gets you a SaaS pricing table. **The same five messages batched get you something printable for contractors**, because the constraint arrived before the interpretation instead of after it.

**This is a real lever, and it's worth naming:** you are choosing *when* the model is allowed to form an opinion. Batch the frame, and you buy one good interpretation instead of four corrections to a bad one.

### ⚠️ What this is not

It is **not** a multi-turn jailbreak vector, and the mechanism is the reason why.

Attacks that escalate across turns work by getting the model to **read its own prior compliant answers** — each small concession becomes context that makes the next one easier. Hush-mode produces **zero assistant turns during the burst.** There are no prior answers to build on. Five messages under hush are, mechanically, one long prompt.

**It removes the exact thing those techniques exploit.** If anything, hush-mode is a weaker surface than normal chat, not a stronger one.

---

## What makes it different from "just be quiet"

Anyone can tell an assistant to stop replying. That lasts about two turns and fails in ways you won't notice.

Five clauses do the actual work:

### 🔒 The queue is on disk, not in the context window

Context gets compacted. When it does, an in-memory queue evaporates and the assistant starts answering your thoughts one at a time again — **and it looks completely normal while doing it.**

Every item is appended to a file at capture time. Compaction, crash, restart: the burst survives.

### 🤐 The isolation rule

`okay done` releases. `okay done with the kitchen, next the pool` does not.

Without this, every message that happens to contain a release word ends your burst early. **And when it's ambiguous, it captures** — it never stops to ask which you meant, because asking is a reply, and a reply is the one forbidden act.

### ✋ Silence covers the hands, not just the mouth

The naive version of "stay quiet" is *do the work, just don't narrate it.*

That is **more** dangerous than normal operation, because the only channel you had for reviewing its work is the one you just turned off. While hushed it executes nothing — no edits, no commands, no calls. It captures.

**You asked to think without interruption. You did not authorize unsupervised action.**

### 🚨 Four things still break the silence

Money about to be spent · something irreversible · credentials leaving the machine · a write that contradicts a source of truth.

One line, then silent again. And the list is **exhaustive, not illustrative** — "they might want to know" is not on it. Interesting is not urgent.

### 🟠 It tells you when a queue is still open

Start a session with a queue left `HUSHED` from three days ago and it says so — before capturing anything.

Silently resuming means your next message disappears into a queue you forgot about. You'd believe you were in a normal conversation and you would not be. **A correct system you can't see is indistinguishable from a broken one.**

---

## Install

**Claude Code / local agents:**

```bash
git clone https://github.com/MarkRoyal44/hush-mode.git
cp -r hush-mode ~/.claude/skills/hush-mode
```

Windows (PowerShell):

```powershell
git clone https://github.com/MarkRoyal44/hush-mode.git
Copy-Item -Recurse hush-mode "$env:USERPROFILE\.claude\skills\hush-mode"
```

**Claude.ai** — Settings → **Skills** → **Add** → upload `SKILL.md` (or zip the folder). The YAML frontmatter carries everything the uploader needs.

**Cursor / Windsurf / Continue / anything else** — paste `SKILL.md` into your rules or system prompt. Most of it survives intact.

### Verify

Say `hush`. A correct install answers with **exactly one character:**

```
🤫
```

**If you get a paragraph explaining what hush mode will do, the install is wrong** — the assistant is reading the file as documentation instead of as law. That paragraph costs more than the first two captures it was meant to save, and it is the exact behaviour you just asked it to stop.

Full setup, configuration and troubleshooting: **[INSTALL.md](./INSTALL.md)**

---

## Files

| File | What it is |
|---|---|
| **[SKILL.md](./SKILL.md)** | The law the assistant loads and runs on. This is the product. |
| **[SPEC.md](./SPEC.md)** | The contract — state machine, queue format, failure modes, 12 conformance tests. Read this to port it or to argue with it. |
| **[INSTALL.md](./INSTALL.md)** | Setup, configuration, troubleshooting. |

---

## Settings worth knowing

| Setting | Default | Changeable |
|---|---|---|
| Release phrase | `okay done` | ✅ |
| Queue file path | `~/.claude/hush-queue.md` | ✅ |
| Auto-release timeout | **off** | ❌ |
| Break-glass | **on** | ❌ |
| Per-item receipts | **off** | ❌ |

**Two of those are locked on purpose, and both for the same reason.**

An auto-release timeout means the assistant decides you've finished thinking. A long pause is indistinguishable from a hard problem — guess wrong and the mode ends silently at the exact moment you were closest to the point.

A receipt per item is a reply per item with fewer characters. It rebuilds the interruption you removed, while looking like it honoured the request. **The cheap version of a feature that defeats the feature is worse than not shipping it.**

---

## Where it came from

Designed as one task inside a private voice-assistant spec — the driving-and-thinking case, where a reply is not just unwanted but genuinely unsafe to read.

**It turned out to have nothing to do with voice.** The principle is about capture mode, and capture mode happens on a keyboard just as often. It was a chat skill wearing a microphone.

Extracted, generalized, MIT licensed.

---

## Related

Part of a small set of skills built around one idea — **silence is a feature, and interruption has a price:**

- 👁️ **[when-to-skill](https://github.com/MarkRoyal44/when-to-skill)** — a dormant auditor that costs nothing until it has something real to say, then tells you which of your skills should have fired, which are missing, and which ran and changed nothing.

---

Built and maintained by **[Tech-Ants](https://tech-ants.vercel.app)** — web builds, AI installs, and the context layer underneath them.

MIT licensed. Take it, fork it, rename it.

*"Five thoughts at a red light, each filed correctly, hands never leaving the wheel."* 🫙
