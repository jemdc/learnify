# learnify

An AI skill that takes notes on what it learns while you work with it.

Learnify keeps a portable library of lessons as plain Markdown files. When an agent figures out something reusable, like a fix that finally worked, a non-obvious command or a quirk of a tool, it writes a short note. Before the next task, it reads the notes that apply. Because the notes are ordinary `.md` files with simple frontmatter, any agent or model can read and add to them, not just the one that wrote them.

The skill itself is in [`skills/learnify/SKILL.md`](skills/learnify/SKILL.md).

## How it works

1. **Before a task, it reads.** The agent opens `INDEX.md`, skips notes written for a different operating system, and reads only the notes that apply to the task, so it doesn't repeat mistakes it has made before. It treats notes as hints and checks any that look outdated.
2. **After a task, it writes.** When the agent solved something it would otherwise have to rediscover, like a working fix after a failure, a setup step, a command with tricky flags, or a correction you gave it, it saves a short note in the best-fitting folder.
3. **It keeps the library tidy.** If a note on the same topic already exists, the agent updates it instead of making a duplicate, and adds or edits that note's line in `INDEX.md`.
4. **It tells you.** After saving or updating a note, the agent says in one line which note it saved and why.

## Intended use

- **When you switch agents or models.** A lesson one assistant learned on Monday is there for a different assistant on Tuesday. Each note records which model wrote it, so you can judge how much to trust it.
- **When you work on more than one machine.** Each note records its operating system, so a Windows fix isn't applied on Linux and the other way round.

It's meant for lessons that will come up again. It is not a journal or a log of everything the agent did.

## What it deliberately does not save

- Secrets of any kind: passwords, API keys, tokens, private keys.
- Personal data about you or anyone else.
- One-off details that won't matter next time, like a file name from a single task.

## Install

### Claude (claude.ai and the desktop app)

1. Download this repository, or just the `skills/learnify` folder.
2. Zip the `learnify` folder (from inside `skills/`) so that `SKILL.md` is inside it (`learnify/SKILL.md`).
3. In Claude, open **Settings**, find **Skills** (under Capabilities), and upload the zip.

### Claude Code

Copy the folder into your personal skills directory:

```bash
mkdir -p ~/.claude/skills
cp -r skills/learnify ~/.claude/skills/
```

Or put it in a project's `.claude/skills/` folder to use it only in that project.

### Other agents and models

The notes need no special software. To use them with another agent:

- Point the agent at `SKILL.md` (for example, paste it into its system prompt, or reference it from your `AGENTS.md` or rules file), or
- Simply tell it: "Before you start, read `~/learnings/INDEX.md` and any notes that apply. When you're done, save anything reusable in the same format."

## Configuration

By default the notes live in `~/learnings/`. To keep them somewhere else, set the `LEARNINGS_DIR` environment variable. A common choice is a folder inside an Obsidian vault, so you can browse and edit the notes there.

Linux or macOS (add to `~/.bashrc` or `~/.zshrc`):

```bash
export LEARNINGS_DIR="$HOME/Documents/ObsidianVault/learnings"
```

Windows (PowerShell, then open a new terminal):

```powershell
setx LEARNINGS_DIR "$env:USERPROFILE\Documents\ObsidianVault\learnings"
```

## Viewing notes in Obsidian

The notes are plain Markdown, so [Obsidian](https://obsidian.md) can open them as they are, with nothing to convert.

- **Open them:** in Obsidian, choose **Open folder as vault** and pick your learnings folder, or set `LEARNINGS_DIR` to a folder inside a vault you already use.
- **Obsidian-style links:** notes link to each other with `[[note-name]]`, the wiki-link style Obsidian uses. Write the file name without `.md` and without the folder, for example `[[fix-path-after-python-install]]`. Obsidian finds the file wherever it sits in the vault, so keep file names unique.
- **Backlinks and graph:** because notes link with `[[...]]`, Obsidian's backlinks pane shows which notes point to the one you're reading, and the graph view shows how your lessons connect.
- **Properties and tags:** the frontmatter (`os`, `model`, `learned`, `updated`, `tags`) shows as Properties at the top of each note, and the `tags` list works with Obsidian's tag search.

The skill avoids Obsidian-only features like Dataview queries or `![[embeds]]`, so other agents can still read every note. Outside Obsidian, a `[[link]]` is just text: an agent reads it as the name of the file to open next, and GitHub shows it as plain text rather than a clickable link.

## Folder layout

```
learnings/
├── INDEX.md          one line per note, grouped by folder
├── tools/            quirks and usage of specific tools and CLIs
├── workflows/        multi-step procedures that worked
├── gotchas/          traps, surprising behaviour, fixes after a failure
└── concepts/         background ideas worth remembering
```

Folders stay one level deep, which keeps the library easy to scan for both people and agents.

## Note format

Each note starts with frontmatter:

| Field | Meaning |
| --- | --- |
| `title` | Short descriptive title. |
| `os` | `windows`, `linux`, `macos` or `any`. The agent detects it with a command such as `uname` or `ver` rather than guessing. |
| `model` | The exact model id of the agent that wrote the note, only if it knows it from its setup. Otherwise `unknown`. |
| `learned` | Date the note was first written (`YYYY-MM-DD`). |
| `updated` | Date the note was last edited. |
| `tags` | A short list of keywords. |

The body has four sections: **Problem**, **Solution**, **Why** and **Related**.

## Examples

### A sample note

`learnings/gotchas/fix-path-after-python-install.md`:

```markdown
---
title: PATH not updated after installing Python on Windows
os: windows
model: unknown
learned: 2026-12-20
updated: 2026-12-22
tags: [python, path, powershell, install]
---

## Problem
After installing Python with the official installer, `python` and `pip` were
still "not recognized" in the open PowerShell window.

## Solution
1. Close every open terminal and open a new one. The new window picks up the
   updated PATH.
2. If it still fails, check that "Add python.exe to PATH" was ticked in the
   installer, or run `py --version`, which uses the Python launcher instead.
3. Confirm with `where.exe python`.

## Why
Windows only reads environment variables when a process starts, so terminals
opened before the install keep the old PATH.

## Related
- [[set-env-vars-with-setx]]
```

### A sample INDEX.md

```markdown
# Learnings index

## gotchas
- [[fix-path-after-python-install]] (windows): PATH not updated until terminal restart
- [[git-crlf-line-endings]] (any): diffs full of ^M after cloning on another OS

## tools
- [[set-env-vars-with-setx]] (windows): setx persists a variable but not in the current shell
- [[ffmpeg-trim-without-reencode]] (any): use -ss before -i and -c copy for fast cuts

## workflows
- [[new-python-project-with-venv]] (linux): venv, pip install -r, and activate in one go
```

### An example conversation

> **You:** Set up a Python environment for this project and install the requirements.
>
> **Agent:** Checking past learnings first. `INDEX.md` has a Windows note on PATH not updating after a Python install, and this machine is Windows (`ver` says Windows 11), so I'll keep that in mind.
>
> *(the agent installs Python, `pip` isn't found, it opens a new terminal as the note suggests, and the install works)*
>
> **Agent:** Done. The venv is in `.venv` and all requirements are installed.
> I updated `gotchas/fix-path-after-python-install.md` with the `py --version` fallback, since that's what worked this time.

And on a Linux machine, the same agent would skip that note, because its `os` is `windows`.

## License

[MIT](LICENSE)
