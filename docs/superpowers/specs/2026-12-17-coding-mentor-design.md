# coding-mentor: Design Spec

## 1. Purpose
A cross-platform agent skill (Linux, macOS, Windows; Antigravity, Claude Code, Grok Build)
that builds code WITH a programmer who already knows programming, as a teacher would:
brainstorm, split into small tasks, implement one at a time, explain every command and
the logic, and write study notes as it goes. Goal: teach the logic, not just ship code.

## 2. Decisions (from brainstorming)
| Topic | Decision |
|---|---|
| Name | `coding-mentor` |
| Packaging | One `SKILL.md` (open Agent Skills format) + `references/` + `INSTALL.md` |
| Notes location | `.mentor/` inside the project, an Obsidian vault |
| Hiding notes | Local `.git/info/exclude` (no committed `.gitignore` entry); never touch an existing `.gitignore` |
| Task loop | Slow, one task at a time (see 4) |
| Options | Start-of-project checklist; unit tests, Playwright, push-notes all OFF by default; saved in `.mentor/config.md`; changeable any time |
| Note format | Markdown + `[[wikilinks]]` + Mermaid; prev/next links; `README.md` is the map |
| Task note | Goal, Logic(+diagram), Commands(+why), Code, Try it, Recap(3 bullets), Nav |
| Questions | Ask as many as needed, one at a time |
| Existing skills | Superpowers (gate+TDD discipline), tutor-skills (vault layout), AI Hero /teach (Socratic check-ins). None combine build+teach+notes+no-trace |

## 3. Skill layout
```
coding-mentor/
├── SKILL.md                     # behavior, <= ~300 lines
├── references/
│   ├── task-note-template.md
│   ├── vault-readme-template.md  # includes "How to read this" (learning guide for programmers)
│   ├── config-template.md
│   └── safety-rules.md           # no-trace rules
└── INSTALL.md
```

## 4. Flow
```mermaid
flowchart TD
  A[Start] --> B[Checklist: tests, Playwright, push notes]
  B --> C[Create .mentor vault + local exclude]
  C --> D[Brainstorm, one question at a time]
  D --> E{Design approved?}
  E -->|no| D
  E -->|yes| F[Split into small tasks, show list]
  F --> G[Task loop]
  G --> H{More tasks?}
  H -->|yes| G
  H -->|no| I[Final recap + optional push notes]
```
Task loop: state goal (1 line) -> explain logic + diagram -> ask "what would you do?" ->
explain each command and why before running -> write code with docstrings/comments ->
write task note -> wait for "next". Tasks are one idea, few files, minutes of work.

## 5. Options
- Unit tests ON: test first per task, covered in the note. OFF: no test files.
- Playwright ON: e2e tests only on tasks touching UI. OFF: none.
- Push notes ON: copy notes to a user-chosen path, scrubbed of tool references. Never push `.mentor/` as-is.

## 6. Vault layout
`.mentor/`: `README.md` (map + how to read), `config.md`, `00-brainstorm/`, `tasks/NN-name.md`,
`diagrams/`, `decisions/`.

## 7. No-trace rules
- Code comments/docstrings read as human-written; no mention of AI, the skill, "mentor", or agent names.
- Commits: short, human style, no co-author trailers; one per task only if the user asks.
- Project README never links to `.mentor/`.
- Docstrings/comments live in source and are pushed with the code.

## 8. Platform support
| Tool | Install folder |
|---|---|
| Claude Code | `~/.claude/skills/` (Win: `%USERPROFILE%\.claude\skills\`) |
| Antigravity | `~/.agents/skills/` |
| Grok Build | Assumed `~/.agents/skills/` — marked "verify" in INSTALL.md |
No shell scripts: only agent file tools and plain `git`; forward slashes in notes; OS check before suggesting commands.

## 9. Error handling
- Not a git repo: offer `git init` or skip exclude step.
- Existing `.mentor/`: resume from README, never overwrite.
- User skips a step: record in task note, continue.
- Task too big: split and tell the user.

## 10. Verification
Dry run on a tiny sample project: vault created; exclude is local only; `git status` shows no notes;
grep code, commits, README for "AI", "mentor", "Claude" returns nothing; each task note has all 7 sections.

## 11. Out of scope
Obsidian Canvas files, installer scripts, per-tool adapter files, auto-push to remotes.
