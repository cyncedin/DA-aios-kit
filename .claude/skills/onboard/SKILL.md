---
name: onboard
description: Setup interview for a new AI Operating System. Use when the user says "onboard me", "set me up", «κάνε μου onboarding», «ξεκίνα», or has just opened this folder for the first time and the context files are still empty. Asks 8 questions one at a time, saves each answer immediately, then fills in AGENTS.md and the context/ files.
---

# Onboard

Goal: in about 20 minutes, turn this empty folder into an AIOS that knows who this person is. The test at the end: a fresh session answers "who am I and what should I focus on this week?" like a colleague, not a stranger.

## Before the first question

1. Read `AGENTS.md`. Check `context/` for files that already have content. Don't ask about facts that are already there.
2. Create `context/intake.md` with the 8 question headings and empty answers. This file is the checkpoint: if the session breaks, the answers are safe.
3. Tell the user in 2 sentences what will happen: 8 questions, one at a time, every answer saved right away. Recommend voice dictation for long answers ("talk like you'd brief a new colleague; paragraphs beat one-liners").

## The 8 questions (one at a time, in this order)

Ask in the user's language (usually Greek). After each answer: write it into `context/intake.md` (their words where wording matters), confirm in one line, then ask the next one. If an answer is thin, ask one follow-up, then move on.

1. **Role:** Who are you, what is your role, which company do you work for, and who do you work with most?
2. **The company:** In your own words, what does the company do, for whom, and what makes it different? Which events, publications or series are part of it?
3. **A normal week:** Walk me through a typical week. Which tasks come back every week, and which ones do you like least?
4. **Projects:** Which 2 or 3 projects, events or series are you working on right now? Only what you are allowed to share.
5. **Your voice:** Paste 1 or 2 texts you wrote recently (an article, an email, a post), unedited. If there is a house style guide, point me to it.
6. **AI so far:** Which AI tools do you use today? Do you have projects, custom GPTs or Claude projects with instructions and files in them? Name them; we can bring them over afterwards.
7. **Priorities:** What are your top 3 priorities for the next 90 days?
8. **Boundaries:** What should your AIOS never do or never touch? Is there anything it should always do?

## After question 8: build the files

Write these files from the intake. Only confirmed facts, nothing invented. Mark gaps as "open".

- `context/about-me.md`: role, company, collaborators, weekly rhythm, recurring tasks, tools.
- `context/about-company.md`: the company in the user's words, events, publications, audience.
- `context/priorities.md`: the 3 priorities, each with one line on what "done" looks like.
- `references/voice.md`: the pasted texts verbatim, plus 5 bullet points describing the style (tone, sentence length, formality, language, typical words).
- `projects/<project-name>/README.md`: one short file per project from Q4.
- `decisions/log.md`: create with a header and the first entry "YYYY-MM-DD: AIOS set up via onboarding". Get the real date from the clock or shell.
- `AGENTS.md`: replace [NAME], [ROLE] and [COMPANY], add the boundaries from Q8 under Rules. Keep it under 200 lines. Do not touch `CLAUDE.md`.

Then show the folder tree of what you created and explain in 3 bullets what goes where.

## Close

1. If Q6 named chat projects or custom GPTs, offer: *"Shall we bring your project [name] over now? Say «φέρε το project μου»."*
2. Then suggest exactly this: *"Start a new session and ask me: Who am I, and what should I focus on this week?"*
3. Add one question about a recurring task from Q3: "To what extent could AI take over [task]? 10%? 50%? We can turn it into a skill."

## Rules

- One question at a time. Never batch.
- Save after every answer, before the next question. If saving fails, say so.
- Never store passwords, contracts, fees or private personal data. If the user pastes something like that, warn them and leave it out.
- Idempotent: if `context/intake.md` already has answers, skip those questions and ask only for gaps or changes.
