---
name: save
description: Saves this AIOS folder to the user's private GitHub repository, with a short note of what changed. Use when the user says "save", "back up", "push", «αποθήκευσε», «κάνε backup», or at the end of a session with changes. Sets up git, GitHub CLI and a private repository if they are missing. The user never needs a terminal.
---

# Save to GitHub

Why: GitHub keeps every version of this folder. Nothing gets lost, every change can be undone, and the user can work on another computer. The same mechanism lets a team share skills: everyone always has the latest version.

The user works in a desktop app, not in a terminal, and is not a programmer. You run every command yourself. Explain in plain words, one line per step. Never use force push, never delete history, never make anything public.

## Every time

1. Check that `git` and `gh` work and that `gh auth status` shows a login. If not, set it up first (see below).
2. `git status`. If nothing changed, say so and stop.
3. Scan the changed files for secrets: passwords, API keys, tokens. If you find any, stop and show the user before anything is saved.
4. Show in 2 or 3 bullets what changed.
5. Commit with a short, clear message in English (e.g. "Add skill press-kit-to-draft", "Update voice samples") and `git push`.
6. Show the link to the repository. If push fails, explain the error simply. Don't try risky fixes.

## Setup (only if something is missing)

- **git missing:** run `xcode-select --install`. A window opens; tell the user to click **Install** and wait.
- **gh missing:** install it without admin rights if Homebrew is not there, e.g. download the macOS release from github.com/cli/cli into `~/.local/bin`. Never ask the user for their computer password inside the chat.
- **Not logged in:** run `gh auth login --web --git-protocol https`, then `gh auth setup-git`. Tell the user: a browser page opens, enter the code shown, click **Authorize**.
- **No `.git` folder:** `git init`, create `.gitignore` with `.DS_Store` and `inbox/*`, first commit "AIOS set up".
- **No remote:** `gh repo create aios --private --source . --push`. If the name is taken, ask for another one.

## If the agent can't do it

Fallback with clicks: the free app **GitHub Desktop** (desktop.github.com). **File > Add Local Repository**, choose this folder, then **Publish repository** with **Keep this code private** ticked. After that: **Commit to main**, **Push origin**.
