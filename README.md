# coding-mentor

Most coding agents hand you a finished project. coding-mentor builds it with you, one small step at a time, and explains why each step exists.

It's for people who already know how to program and want to understand the logic behind what gets built. While you work, it writes study notes you can read later in Obsidian.

It runs in Claude Code, Antigravity and Grok Build, on Linux, macOS and Windows.

## Watch the intro

[A 45-second intro on YouTube](https://youtu.be/GCc3upcIm6M)

## How a session goes

1. **You talk first.** It asks questions, one at a time, until you both agree what you're building.
2. **It cuts the work into small tasks.** Each one covers a single idea you can hold in your head.
3. **Then it works through the tasks.** For each one, it:
   - says the goal in a line
   - explains the logic, with a diagram when that helps
   - asks what you would do
   - tells you each command and why it's running it
   - writes the code, with docstrings and comments
   - writes a note, then waits until you say "next"

## A sample session

This is roughly how the start of a session reads. It's a short, trimmed example.

> **You:** Use coding-mentor to build a URL shortener with me.
>
> **Agent:** Happy to. Quick setup first. Do you want unit tests, Playwright tests, or note sharing? They're all off unless you say yes.
>
> **You:** Unit tests on, the rest off.
>
> **Agent:** Done. What language do you want to use?
>
> **You:** Python.
>
> **Agent:** Good. Should links be stored in memory, a file, or a database?
>
> **You:** A file is fine.
>
> **Agent:** Here's the plan, in five small tasks: 1) make a short code, 2) save a link, 3) look a link up, 4) handle unknown codes, 5) add a command line. Want to change anything?
>
> **You:** Looks good.
>
> **Agent:** Task 1: make a short code. The goal is to turn any number into a few letters and digits. The idea is base-62, like counting with 62 symbols instead of 10. What would you do to turn the number 125 into letters?
>
> **You:** Divide by 62 and keep the remainders?
>
> **Agent:** Exactly. I'll write the test first. The command is `pytest test_shortener.py`, and it should fail because the function doesn't exist yet. Running it now.
>
> *(it writes the test, watches it fail, writes the function, watches it pass, then saves a note in `.mentor/tasks/01-short-code.md`)*
>
> **You:** next

You end up with working code in your repo, and a note for each task in `.mentor/` to read later.

## Commands

There are no slash commands to learn. It's a single skill, and you start it in plain words.

To start, say something like "Use coding-mentor to build a URL shortener with me."

While it's running, you can say:

| Say | What happens |
|---|---|
| `next` | Moves on to the following task |
| `enable unit tests` / `disable unit tests` | Turns test-first work on or off |
| `enable playwright` / `disable playwright` | Turns browser tests on or off |
| `enable push notes` | Lets it copy your notes somewhere you can share them |
| `skip` | Skips a step and records that in the note |
| `split this task` | Breaks the current task into smaller ones |

Unit tests, Playwright tests and note sharing are all off until you turn them on. It asks once at the start.

## Using it with git

Your notes live in a `.mentor/` folder inside the project, but git never sees it. The skill adds the folder to `.git/info/exclude`, which stays on your machine. It doesn't touch your `.gitignore`, and your project README never mentions the notes.

A typical run on a new project:

```bash
mkdir url-shortener && cd url-shortener
git init
# start your agent here and say:
# "Use coding-mentor to build a URL shortener with me."
```

After a few tasks, `git status` shows only your code:

```bash
git status --short
#  ?? shortener.py
#  ?? test_shortener.py
```

Commit when a task feels done. The skill only commits if you ask, and the message is a short one like `Add slug generator`. Your history looks like you wrote it, because you did.

Want the notes somewhere public, say on a blog? Turn on `enable push notes`. It copies a cleaned version to a folder you pick. It never publishes `.mentor/` itself.

## The notes

Open `.mentor/` as a vault in Obsidian. Inside you'll find:

- a `README` that maps every task with `[[wikilinks]]`
- one note per task, with sections for Goal, Logic, Commands, Code, Try it, Recap and Nav
- Mermaid diagrams and flow charts
- your brainstorm and the decisions you made

## Install

Copy the `coding-mentor/` folder into your tool's skills folder, then start a new session.

| Tool | Skills folder |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Antigravity | `~/.agents/skills/` |
| Grok Build | `~/.agents/skills/` |

> **Tip for Grok Build (and similar tools):** Run `coding-mentor` in normal chat/agent mode rather than clicking an auto-run **Build** button on a full-project plan, so the tool pauses at each step instead of executing every task at once.

```bash
git clone https://github.com/amir-qayyum-khan/coding-mentor.git
cp -r coding-mentor/coding-mentor ~/.claude/skills/
```

On Windows, use `Copy-Item -Recurse` in PowerShell with `$env:USERPROFILE`. [INSTALL.md](coding-mentor/INSTALL.md) has the full steps.

## What's in this repo

- `coding-mentor/` is the skill: `SKILL.md`, the note templates and the install guide
- `docs/superpowers/` has the design spec and build plan

## Links

- Intro video: https://youtu.be/GCc3upcIm6M
- My site: https://site.swiftwf.com/

## License

MIT. See [LICENSE](LICENSE).
