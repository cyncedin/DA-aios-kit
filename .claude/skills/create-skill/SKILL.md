---
name: create-skill
description: Turns a task the user repeats into a new skill in this AIOS. Use when the user says "make this a skill", "create a skill", «φτιάξε skill», «κάν' το skill», or describes a task they do every week the same way. Interviews briefly, writes .claude/skills/<name>/SKILL.md, then tests it once on a real example.
---

# Create a skill

A skill is a recipe: written instructions for a task that repeats, so the user can start it with one sentence instead of explaining it every time. It is a plain text file in `.claude/skills/<name>/SKILL.md`. Codex reads the same folder as `.agents/skills/`.

## Step 1: understand the task (one question at a time)

Ask only what is not already in the context files:

1. **The task:** What do you do, how often, and what triggers it? (e.g. "a press kit arrives by email")
2. **Input:** What do you start with? (files, a link, notes, a transcript)
3. **Output:** What should come out, in which format and language? Ask for one real example of a good result if there is one.
4. **Steps and rules:** How do you do it today, step by step? What must always or never happen?
5. **Check:** How do you know the result is good?

If the user did this task earlier in this session, use that as the example and ask less.

## Step 2: write the skill

Pick a short name in English, lowercase with dashes (e.g. `press-kit-to-draft`). Write `.claude/skills/<name>/SKILL.md`:

```
---
name: <name>
description: <what it does>. Use when <triggers, in the user's words, Greek and English>.
---

# <Title>

## Input
## Steps
## Output
## Rules
## Check before handing over
```

Rules for writing:
- The description decides when the skill starts. Put the real trigger phrases in it.
- Point to context files instead of copying them (e.g. "write in the voice from `references/voice.md`").
- Output goes to `outputs/<YYYY-MM-DD>-<name>/`.
- Keep it under 80 lines. Short and clear beats complete.
- Respect the rules in `AGENTS.md`: drafts, not publishing; the voice stays human.

## Step 3: test

Run the skill once on a real example. Show the result and ask: *"What is wrong or missing?"* Fix the skill file, not just the result. One or two rounds are enough.

## Step 4: register

Add one line for the new skill under "Skills" in `AGENTS.md`. Log it in `decisions/log.md`. Then say: *"Want to share it with the team? Say «αποθήκευσε» to save it to GitHub."*
