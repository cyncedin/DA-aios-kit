---
name: save
description: Saves this AIOS folder to the user's private GitHub repository, with a short note of what changed. Use when the user says "save", "back up", "push", «αποθήκευσε», «κάνε backup», or at the end of a session with changes. Sets up git and a private repo the first time.
---

# Save to GitHub

Why: GitHub keeps every version of this folder. Nothing gets lost, every change can be undone, and the user can work on another computer. The same mechanism lets a team share skills: everyone always has the latest version.

Explain what you do in plain words, one line per step. Never use force push, never delete history.

If the folder was created from the template (`gh repo create aios --template ...`), git and the private repository already exist: skip to "Every time after that".

## First time (no `.git` folder yet)

1. Check that `git` and `gh` exist and that `gh auth status` shows a login. If not, stop and explain how to fix it (`gh auth login`).
2. `git init`, then create `.gitignore` with `.DS_Store` and `inbox/` (raw imports stay local).
3. Scan for secrets before the first commit: look for passwords, API keys, tokens. If you find any, stop and show the user.
4. First commit: "AIOS set up".
5. Create a **private** repository and push: `gh repo create aios --private --source . --push`. If the name is taken, ask for another one. Never create a public repository.
6. Show the repository link.

## Every time after that

1. `git status`. If nothing changed, say so and stop.
2. Show in 2 or 3 bullets what changed.
3. Commit with a short, clear message in English (e.g. "Add skill press-kit-to-draft", "Update voice samples").
4. `git push`. If push fails, explain the error in simple words. Don't try risky fixes.
