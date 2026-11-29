---
name: save
description: Saves this AIOS folder to the user's private GitHub repository, with a short note of what changed. Use when the user says "save", "back up", "push", «αποθήκευσε», «κάνε backup», or at the end of a session with changes. Works with the GitHub Desktop app; the user never needs a terminal.
---

# Save to GitHub

Why: GitHub keeps every version of this folder. Nothing gets lost, every change can be undone, and the user can work on another computer. The same mechanism lets a team share skills: everyone always has the latest version.

The user works in a desktop app and the GitHub Desktop app, not in a terminal. Explain everything in plain words, one line per step, and name the buttons they click. Never use force push, never delete history.

## Every time

1. Look at what changed since the last save (`git status` if git is available, otherwise compare with what you did in this session). If nothing changed, say so and stop.
2. Scan the changed files for secrets: passwords, API keys, tokens. If you find any, stop and show the user before anything is saved.
3. Show in 2 or 3 bullets what changed.
4. Suggest one short commit message in English (e.g. "Add skill press-kit-to-draft", "Update voice samples").
5. Guide the user through GitHub Desktop:
   - Open **GitHub Desktop**. The repository `aios` is selected at the top left.
   - On the left, all changed files are ticked. Paste the message into the **Summary** field at the bottom left.
   - Click **Commit to main**.
   - Click **Push origin** at the top.
   - Optional: **Repository > View on GitHub** shows the saved folder online.
6. If the user prefers, and `git` and `gh` work in your environment and `gh auth status` shows a login, you may commit and push yourself instead. Ask first.

## If the folder is not on GitHub yet

This happens when the kit came as a ZIP instead of the template.

1. In GitHub Desktop: **File > Add Local Repository**, choose the `aios` folder. If it says it is not a repository, click **create a repository**, then **Create Repository**.
2. Make sure `.gitignore` contains `.DS_Store` and `inbox/*` (raw imports stay local).
3. Click **Publish repository**. Keep **Keep this code private** ticked. Never publish a public repository.
