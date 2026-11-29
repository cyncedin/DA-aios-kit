---
name: import-project
description: Moves an existing ChatGPT project, custom GPT or Claude project into this AIOS folder. Use when the user says "import my project", "bring over my Claude project", «φέρε το project μου», «μετέφερε το project», or drops exported files into inbox/. Sorts instructions and files into the right folders so one folder replaces many separate chat projects.
---

# Import a chat project

Why this exists: a project in ChatGPT or Claude only knows itself and lives inside one tool. This folder works in any tool and connects everything. This skill moves what is in a chat project into the folder, without losing anything and without duplicates.

## Step 1: collect (one project at a time)

Ask which project to import. Then offer the quick way first.

**Quick way: the old project packs itself.** The user sends this sentence inside the old project (Claude project or ChatGPT project):

> «Φτιάξε μου ένα ZIP για download με: τις οδηγίες αυτού του project σε `instructions.md`, κάθε αρχείο του project knowledge ως ξεχωριστό αρχείο, ένα `summary.md` με ό,τι έχουμε αποφασίσει στα chats, και ένα `files.md` με τη λίστα όλων των αρχείων του project. Αν κάποιο αρχείο δεν το βλέπεις ολόκληρο, γράψ' το στο `files.md`.»

In Claude this needs "Code execution and file creation" turned on (Settings > Capabilities). The user downloads the ZIP and drags it into `inbox/`. Unzip it, then **check it against `files.md`**: every listed file present, nothing marked incomplete. The model may not see all files of a large project in full. For anything missing or incomplete, ask the user to drag the original file into `inbox/`. Treat `summary.md` as unverified: mark facts from it "from project summary, please check" until the user confirms.

**Manual way (if no ZIP comes back):**

- **Instructions:** open the project, open its instructions (custom instructions / project instructions), copy everything and paste it here.
- **Files:** drag the project's files (PDFs, docs, images) into `inbox/`, or paste the text directly. The originals are usually on the computer or in Drive.
- **Important chats (optional):** copy the useful part of a chat with decisions or a finished text and paste it here.

Save everything immediately, unchanged, to `inbox/<YYYY-MM-DD>-<project-slug>/` (instructions as `instructions.md`, pasted text as `notes.md`). Get the real date from the clock or shell. This raw copy is the safety net.

## Step 2: sort

Read what is in the inbox folder and propose where each piece goes. Show the plan as a short table before writing anything:

| Piece | Goes to | Why |
|---|---|---|
| Facts about me or my role | `context/about-me.md` | |
| Facts about the company | `context/about-company.md` | |
| How to write, tone, style rules | `references/voice.md` | |
| Project or event specific instructions and files | `projects/<name>/` | |
| Glossaries, guidelines, reference documents | `references/` | |
| Repeated instructions like "always do X when I ask for Y" | candidate skill, see Step 4 | |

Rules for sorting:
- Merge, don't duplicate. If a fact is already in a file, keep one version. If two versions conflict, ask the user which one is right.
- Keep the user's wording for style rules and instructions.
- Note the origin at the top of each new or changed section: "Imported from ChatGPT project <name>, YYYY-MM-DD".
- Leave out passwords, contracts, fees and private personal data, and say so.

## Step 3: write

After the user approves the plan, write the files. Then move the inbox folder to `archives/imports/` (never delete it). Show what changed in 3 to 5 bullets.

## Step 4: offer skills

If the project instructions contain a repeated recipe ("when I send you a press kit, write..."), say: *"This looks like a skill. Shall we turn it into one? Say «φτιάξε skill»."*

## Step 5: test

Suggest one question the old chat project could answer, and ask it now in this folder. If the answer is weaker than before, find out what is missing and add it.
