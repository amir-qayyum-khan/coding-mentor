# coding-mentor

A skill for coding agents that builds code **with you**, like a patient teacher, and writes study notes as it goes.

It's for people who already know programming and want to understand the *logic* behind what gets built, not just receive a finished project.

Works with Claude Code, Antigravity and Grok Build, on Linux, macOS and Windows.

## Watch the intro

[Watch the 45-second intro on YouTube](https://youtu.be/GCc3upcIm6M)

## What it does

1. **Brainstorms first.** It asks you questions, one at a time, before any code is written.
2. **Splits the work into small tasks.** Each one is a single idea you can remember.
3. **Builds one task at a time.** For each task it:
   - states the goal in one line
   - explains the logic, with a diagram when it helps
   - asks "what would you do here?"
   - explains every command and why it runs it
   - writes the code with docstrings and comments
   - writes a study note, then waits for you to say "next"
4. **Keeps notes out of your repo.** Notes live in a `.mentor/` folder that is hidden from git locally, so only your code gets committed.

## Study notes (Obsidian)

The notes are a normal Obsidian vault. Open `.mentor/` as a vault and you get:

- a `README` map of every task, linked with `[[wikilinks]]`
- one note per task: Goal, Logic, Commands, Code, Try it, Recap, Nav
- Mermaid diagrams and flow charts
- your brainstorm and decisions

## Options (all off by default)

At the start you get a short checklist. You can change any of these later by just asking.

| Option | What it does |
|---|---|
| Unit tests | Writes a test first for each task |
| Playwright tests | Adds browser tests for tasks that touch the UI |
| Push notes | Copies the notes somewhere you choose, so you can share them |

## Install

Copy the `coding-mentor/` folder into your tool's skills folder, then start a new session.

| Tool | Skills folder |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Antigravity | `~/.agents/skills/` |
| Grok Build | `~/.agents/skills/` (not verified, check its docs) |

```bash
git clone https://github.com/amir-qayyum-khan/coding-mentor.git
cp -r coding-mentor/coding-mentor ~/.claude/skills/
```

On Windows PowerShell, use `Copy-Item -Recurse` and `$env:USERPROFILE`. Full steps are in [INSTALL.md](coding-mentor/INSTALL.md).

## Use it

Tell your agent:

> Use coding-mentor to build a URL shortener with me.

## What's in this repo

- `coding-mentor/` is the skill itself (`SKILL.md`, templates, install guide)
- `docs/superpowers/` holds the design spec and build plan

## Links

- Intro video: https://youtu.be/GCc3upcIm6M
- My site: https://site.swiftwf.com/

## License

MIT. See [LICENSE](LICENSE).
