# Install

Copy the whole `coding-mentor/` folder into your tool's skills folder. Start a new session afterwards.

| Tool | Skills folder |
|---|---|
| Claude Code | `~/.claude/skills/` (Windows: `%USERPROFILE%\.claude\skills\`) |
| Antigravity | `~/.agents/skills/` (Windows: `%USERPROFILE%\.agents\skills\`) |
| Grok Build | `~/.agents/skills/` |

## Linux and macOS
```bash
cp -r coding-mentor ~/.claude/skills/
cp -r coding-mentor ~/.agents/skills/
```

## Windows (PowerShell)
```powershell
Copy-Item -Recurse coding-mentor "$env:USERPROFILE\.claude\skills\"
Copy-Item -Recurse coding-mentor "$env:USERPROFILE\.agents\skills\"
```

## Use it
Ask the agent: "Use coding-mentor to build X with me."

If your tool has an auto-executing **Plan → Build** mode (such as Grok Build), run `coding-mentor` in normal chat/agent mode rather than clicking an auto-run Build button on a full-project plan.
