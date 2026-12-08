# project-memory-skill

A reusable agent skill for bootstrapping, maintaining, auditing, and compacting a structured project memory and documentation wiki (`AGENTS.md` + `docs/`).

## Structure

```text
project-memory-skill/
├── SKILL.md              # Skill instructions (init, update, audit, compact)
├── README.md
└── resources/            # Markdown templates used by `init`
    ├── AGENTS.md
    ├── index.md
    ├── PLAN.md
    ├── MEMORY.md
    └── history.md
```

## Installation (Global Skill via Symlink)

Link this repository into `~/.agents/skills/project-memory`:

### Windows (PowerShell)

```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.agents\skills\project-memory" -Target "C:\folders\projects\MYSKILLS\project-memory-skill"
```

### Linux / macOS (Shell)

Run from the repository root:

```sh
mkdir -p "$HOME/.agents/skills"
ln -sfn "$(pwd)" "$HOME/.agents/skills/project-memory"
```

## Usage

In any project conversation, ask the agent to use the `project-memory` skill:
- **"Initialize project memory"** (`init`) — scaffolds `AGENTS.md` and `docs/`.
- **"Update project memory"** (`update`) — records a finished stage or decision.
- **"Audit project memory"** (`audit`) — checks docs for drift against the codebase.
- **"Compact project memory"** (`compact`) — trims `MEMORY.md` and `PLAN.md`, archiving removed history to `docs/archive/history.md`.
