# coding-mentor Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the `coding-mentor` agent skill: a teacher-style, step-by-step coding partner that writes Obsidian study notes and leaves no AI trace in code or git.

**Architecture:** One `SKILL.md` holds behavior (phases + task loop). Templates and rules load on demand from `references/`. No scripts; only agent file tools and plain `git`. "Tests" are content checks (grep/line counts) plus one dry run on a sample project.

**Tech Stack:** Markdown, Mermaid, Obsidian wikilinks, git.

**Spec:** `docs/superpowers/specs/2026-12-17-coding-mentor-design.md`

## Global Constraints
- Skill name: `coding-mentor` (frontmatter `name` matches folder).
- `SKILL.md` <= 300 lines; templates referenced by relative path `references/…`.
- Options unit tests, Playwright, push-notes default OFF; stored in `.mentor/config.md`.
- Hide notes via `.git/info/exclude` only; never edit an existing `.gitignore`.
- Ask questions one at a time. Task loop: goal → logic+diagram → "what would you do?" → commands+why → code → task note → wait for "next".
- Task note sections in order: Goal, Logic, Commands, Code, Try it, Recap (3 bullets), Nav.
- Notes: markdown + `[[wikilinks]]` + Mermaid; vault README says it is a learning guide for people who already know programming.
- No-trace: no "AI", "Claude", "mentor", skill name in code comments, commits, project README; no co-author trailers; project README never links `.mentor/`.
- Platforms: Linux/macOS/Windows; Claude `~/.claude/skills/`, Antigravity `~/.agents/skills/`, Grok Build assumed `~/.agents/skills/` marked "verify".

## Review Focus
- Project has no git repo → skill offers `git init` or skips exclude.
- `.mentor/` already exists → resume from README, no overwrite.
- Project already has `.gitignore` → left untouched.
- User says "skip" on a step → recorded in the task note, loop continues.
- Task turns out too big → split and tell the user.
(Each is covered by a check in Task 1's verification and Task 4's dry run.)

---

### Task 1: SKILL.md

**Files:**
- Create: `coding-mentor/SKILL.md`

**Interfaces:**
- Produces: references to `references/task-note-template.md`, `references/vault-readme-template.md`, `references/config-template.md`, `references/safety-rules.md` (Tasks 2–3 create them).

- [ ] **Step 1: Define the content check** — inline `grep` (no script file). Required strings in `SKILL.md`: `name: coding-mentor`, `.git/info/exclude`, `one question at a time`, `wait for "next"`, `default OFF`, each of the four reference paths, and each Review Focus case.
- [ ] **Step 2: Run the check to verify it fails**

Run: `grep -c "coding-mentor" coding-mentor/SKILL.md`
Expected: FAIL (file not found)

- [ ] **Step 3: Write `coding-mentor/SKILL.md`** with frontmatter (`name`, a "Use when…" description) and sections: Overview/audience, Setup checklist (3 options, all OFF), Vault creation + local exclude, Brainstorm phase, Task split rules, Task loop (the 7 steps above), Option behavior (tests/Playwright/push-notes), Error handling (the 5 Review Focus cases), Pointers to references. Use the spec §4–§9 values verbatim.
- [ ] **Step 4: Run the checks**

Run: `grep -cE "name: coding-mentor|\.git/info/exclude|one question at a time|default OFF|references/" coding-mentor/SKILL.md; wc -l coding-mentor/SKILL.md`
Expected: every required string matches; line count <= 300.
- [ ] **Step 5: Commit** — `git add coding-mentor/SKILL.md && git commit -m "Add SKILL.md"`

### Task 2: Templates

**Files:**
- Create: `coding-mentor/references/task-note-template.md`
- Create: `coding-mentor/references/vault-readme-template.md`
- Create: `coding-mentor/references/config-template.md`

**Interfaces:**
- Produces: placeholders `{{task_number}}`, `{{task_title}}`, `{{prev}}`, `{{next}}`, `{{project}}` used by SKILL.md.

- [ ] **Step 1: Check (fails first)** — `grep -c "## Recap" coding-mentor/references/task-note-template.md` → FAIL (no file).
- [ ] **Step 2: Write `task-note-template.md`** — the 7 sections in order, a Mermaid block under Logic, Recap with exactly 3 bullets, Nav with `[[{{prev}}]] · [[README]] · [[{{next}}]]`.
- [ ] **Step 3: Write `vault-readme-template.md`** — "How to read this" paragraph stating it is a learning guide for people who already know programming; task map as a `[[wikilink]]` list; a Mermaid overview.
- [ ] **Step 4: Write `config-template.md`** — keys `unit_tests: off`, `playwright: off`, `push_notes: off`, `push_notes_path:` (empty).
- [ ] **Step 5: Run checks**

Run: `grep -E "^## (Goal|Logic|Commands|Code|Try it|Recap|Nav)" coding-mentor/references/task-note-template.md | wc -l; grep -c "already know programming" coding-mentor/references/vault-readme-template.md; grep -c ": off" coding-mentor/references/config-template.md`
Expected: `7`, `1`, `3`.
- [ ] **Step 6: Commit** — `git commit -m "Add note templates"`

### Task 3: Safety rules and install guide

**Files:**
- Create: `coding-mentor/references/safety-rules.md`
- Create: `coding-mentor/INSTALL.md`

- [ ] **Step 1: Check (fails first)** — `test -f coding-mentor/INSTALL.md` → exit 1.
- [ ] **Step 2: Write `safety-rules.md`** — the no-trace rules (spec §7) and the local-exclude procedure, including the opt-in push scrub step (strip "AI/Claude/mentor/skill" references from copied notes).
- [ ] **Step 3: Write `INSTALL.md`** — the platform table (spec §8) with Linux/macOS `cp -r` and Windows PowerShell `Copy-Item -Recurse` lines; Grok Build row marked "verify".
- [ ] **Step 4: Run checks**

Run: `grep -c "verify" coding-mentor/INSTALL.md; grep -c "Copy-Item" coding-mentor/INSTALL.md; grep -c "co-author" coding-mentor/references/safety-rules.md`
Expected: each `>= 1`.
- [ ] **Step 5: Commit** — `git commit -m "Add safety rules and install guide"`

### Task 4: Dry run and no-trace audit

**Files:**
- Create (temp, not committed): `/tmp/mentor-dryrun/` sample project

- [ ] **Step 1: Create a sample repo** — `mkdir /tmp/mentor-dryrun && cd /tmp/mentor-dryrun && git init`.
- [ ] **Step 2: Follow SKILL.md by hand** — create `.mentor/` from the templates, add the exclude line, add one small code task (e.g. a `slugify` function) with a task note.
- [ ] **Step 3: Verify**

Run: `cd /tmp/mentor-dryrun && git status --short; cat .git/info/exclude | grep .mentor; ls .gitignore 2>&1`
Expected: `.mentor` not in `git status`; exclude contains `.mentor`; no `.gitignore` created.
- [ ] **Step 4: No-trace grep**

Run: `cd /tmp/mentor-dryrun && git add -A && git commit -qm "Add slugify" && grep -riE "\bAI\b|claude|mentor|co-authored" --exclude-dir=.mentor --exclude-dir=.git . ; git log --format=%B | grep -iE "claude|mentor|co-authored"`
Expected: no output from either command.
- [ ] **Step 5: Fix any gaps found in SKILL.md/templates, re-run, then commit** — `git commit -m "Fix gaps found in dry run"` (skip if none).
