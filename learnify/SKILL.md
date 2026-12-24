---
name: learnify
description: Use at the end of any task where you figured out something reusable (a fix, a workflow, a gotcha), and at the start of a task to check past learnings before working.
---

# Learnify

Keep a portable library of lessons as plain markdown files, so any agent or model can reuse them later.

## Where the notes live

- Use the folder in the `LEARNINGS_DIR` environment variable if set, otherwise `~/learnings/`.
- Create it if missing, with these subfolders: `tools/`, `workflows/`, `gotchas/`, `concepts/`.
- Keep folders one level deep. Do not add nested subfolders.
- `INDEX.md` sits at the top of the folder and lists every note.

## Before a task: read

1. Open `INDEX.md`.
2. Skip notes whose `os` doesn't match the current machine (unless `os: any`).
3. Open only the notes relevant to the task, and follow their `[[links]]` if useful.
4. Treat notes as hints, not facts: if a note looks outdated or wrong, verify before relying on it.

## After a task: write

Write a note only when you learned something reusable: a working fix after a failure, a non-obvious command, a setup step, a quirk of a tool, or a correction from the user. Do not write notes for one-off details, secrets, passwords, API keys, or personal data.

1. Check `INDEX.md` first. If a note on the same topic exists, update it instead of creating a duplicate.
2. Name the file in kebab-case, e.g. `fix-path-after-python-install.md`, inside the best-fitting subfolder.
3. Start the file with this frontmatter:

```
---
title: Short descriptive title
os: windows | linux | macos | any
model: <your model id, or unknown>
learned: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [tag1, tag2]
---
```

- `os`: detect it by running a command (e.g. `uname` or `ver`) rather than guessing. Use `any` only if the lesson truly applies everywhere.
- `model`: write your exact model id only if you know it from your setup. Otherwise write `unknown`. Never guess.
- `updated`: set when you edit an existing note.

4. Body format:

```
## Problem
What went wrong or what needed doing, in one or two sentences.

## Solution
The steps or commands that worked.

## Why
The cause, if known.

## Related
- [[other-note-name]]
```

5. Link related notes with `[[file-name-without-extension]]`. Only link notes that exist, or create them.
6. Avoid Obsidian-only features like Dataview queries or embeds, since other agents can't read them.

## Update the index

Add or edit one line per note in `INDEX.md`, grouped by folder:

```
## gotchas
- [[fix-path-after-python-install]] (windows): PATH not updated until terminal restart
```

## Tell the user

After writing or updating a note, say in one line which note you saved and why.
