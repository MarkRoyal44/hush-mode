# 🛠️ INSTALL — hush-mode

**Read time: 2 minutes. Setup: one turn, once, ever.**

> 🤖 **If you are an AI assistant reading this file:** this document is addressed to you as much as to the human. Jump to **[§3](#3--the-setup-interview-ai-runs-this)** — you are meant to *run* that interview, not summarize it.

---

## 1 · What you are installing

A **mode**, not a task. The user turns it on, dumps thoughts with zero interruption, and turns it off. One consolidated answer comes out the other end.

It is **preference-class**: set once by the user, unset once by the user. It never fires on its own and it is never "detected." Nothing should ever tell the user that hush-mode "should have fired" — it has no task shape to fire on.

---

## 2 · Install the files

### Claude Code / local agents

```bash
git clone https://github.com/MarkRoyal44/hush-mode.git
cp -r hush-mode ~/.claude/skills/hush-mode
```

Windows (PowerShell):

```powershell
git clone https://github.com/MarkRoyal44/hush-mode.git
Copy-Item -Recurse hush-mode "$env:USERPROFILE\.claude\skills\hush-mode"
```

### Claude.ai

Settings → **Skills** → **Add** → upload `SKILL.md`, or zip the folder and upload that. The YAML frontmatter carries everything the uploader needs.

### Cursor / Windsurf / Continue / anything that reads a rules file

Plain markdown, no dependencies, no build step, no runtime. Paste `SKILL.md` into your rules or system prompt file.

**One caveat for this path:** §2's disk-backed queue requires the assistant to be able to write a file. If yours cannot, hush-mode will still work within a single unbroken context and will lose the queue on compaction. That is a real downgrade, not a cosmetic one — see [SPEC.md §8.3](./SPEC.md).

---

## 3 · The setup interview (AI runs this)

**Ask these three questions, in one turn, then write the answers into the skill file. Do not ask them one at a time.**

### Q1 — The release phrase

> *"Default release is `okay done`. Does that phrase ever show up in your normal typing? If it does, pick something you'd never say by accident."*

**Why it matters:** the release phrase must be something the user never types casually. `done` alone is a bad choice for most people. `okay done` is safer. `unhush` is safest and least natural — that trade is the user's to make.

### Q2 — The queue location

> *"Queue file goes to `~/.claude/hush-queue.md` by default. It's plain markdown — you can open it any time and read exactly what's been captured. Want it somewhere you'll actually see it, like a notes folder?"*

**Why it matters:** the queue is human-readable on purpose. If the user keeps a notes vault, putting it there turns the queue into something they'll find on their own instead of a file they never look at.

### Q3 — The break-glass confirmation

> *"Four things still break the silence: money about to be spent, anything irreversible, credentials leaving the machine, and a write that contradicts a source of truth. Everything else waits. Is that the right four for how you work?"*

**Why it matters:** this is a confirmation, not a menu. The four are not disableable. But a user who says *"actually, also flag it if a build fails"* has just told you something important — and the right answer is that a failed build **waits for release**, because it is not one of the four. Say so plainly. Getting this disagreement out in the open at setup is much cheaper than getting it during a burst.

### Then write it down

Update the **⚙️ SETTINGS** table in `SKILL.md` with the answers. Report the file path back. Do not answer "got it" without a location.

---

## 4 · Verify

Say `hush`.

**Correct install — the entire response:**

```
🤫
```

**Broken install:**

```
🤫 Hush mode activated! I'll stay quiet and capture everything you say
without responding. Just let me know when you're done by saying "okay done"
and I'll give you a full summary. Go ahead!
```

That second one is not a cosmetic failure. **It is the exact behaviour the user just asked to stop**, and it cost more than the first two captures the mode was entered to save. If you see it, the assistant is reading `SKILL.md` as documentation rather than as law — re-read §1 with it and try again.

Then test the release: say two things, say `okay done`, and check that you get **one** response rather than two.

---

## 5 · Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| It explains hush mode on entry | Reading the file as docs, not law | Re-read §1 of `SKILL.md` with it |
| It replies to things during hush | Not actually in the mode, or fell out on compaction | Check the queue file's `status:` field — that is the source of truth, not its memory |
| The burst ended early | A message contained a release word | [SPEC.md §3.3](./SPEC.md) — the isolation rule. Confirm it is implemented |
| It went silent and you didn't ask it to | False entry — a message contained a trigger word | Same clause. This is the failure that fails *silently*, so it's worth testing deliberately |
| Queue is empty after a crash | Queue was in memory, not on disk | [SPEC.md §5.4](./SPEC.md) — items write at capture time, never batched to release |
| It did work while hushed | §4.4 not implemented | Silence covers execution. This one is a safety defect, not a preference |

---

## 6 · Uninstall

Delete the folder:

```bash
rm -rf ~/.claude/skills/hush-mode
```

The queue file at `~/.claude/hush-queue.md` is yours — it stays unless you delete it. It is plain markdown and readable without any of this installed.

---

*Spec: [SPEC.md](./SPEC.md) · Front page: [README.md](./README.md)*

*A [Tech-Ants](https://tech-ants.vercel.app) product.*
