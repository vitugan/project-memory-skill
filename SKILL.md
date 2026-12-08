---
name: project-memory
description: >-
  Initialize, maintain, audit, and compact a structured, low-noise project
  memory and documentation wiki (AGENTS.md + docs/index.md, PLAN.md, MEMORY.md,
  architecture/, playbooks/, findings/, archive/history.md). Use when the user
  asks to set up project memory, update project docs after a stage or decision,
  audit docs for drift against the codebase, or compact/clean up MEMORY.md and
  PLAN.md.
---

# Project Memory Skill

Manages a lean, Obsidian-friendly project memory system that gives every new
agent session fast, contradiction-free context while preserving full history in
cold storage.

## Memory Layout

```text
<repo-root>/
├── AGENTS.md                 # Invariant rules, session bootstrap, core stack
└── docs/
    ├── index.md              # Map of all docs with 1-line summaries & [[wiki-links]]
    ├── PLAN.md               # Current stage + active checklist (completed stages collapsed)
    ├── MEMORY.md             # Active decisions, invariants, rejected alternatives, gotchas
    ├── architecture/         # Compiled technical specs (schemas, system design)
    ├── playbooks/            # Step-by-step operational runbooks
    ├── findings/             # Data anomalies, benchmarks, metrics, experiments
    └── archive/
        └── history.md        # Cold storage for compacted history (NOT read at session start)
```

## Source of Truth Hierarchy

Always resolve conflicts in this order:
`code & DB > docs/architecture/* > docs/MEMORY.md > AGENTS.md`

When drift is found, update the stale document immediately.

## Modes

Determine which mode the user wants (`init`, `update`, `audit`, or `compact`).
If unclear, ask before making edits.

### 1. `init` — Bootstrap Memory in a Repository

1. Inspect the repository root (`README`, manifests like `go.mod`/`package.json`/`pyproject.toml`, existing `AGENTS.md` or `docs/`).
2. Read the templates in [resources/](./resources/):
   - [AGENTS.md](./resources/AGENTS.md)
   - [index.md](./resources/index.md)
   - [PLAN.md](./resources/PLAN.md)
   - [MEMORY.md](./resources/MEMORY.md)
   - [history.md](./resources/history.md)
3. If `AGENTS.md` or any `docs/` files already exist, **do not overwrite them blindly** — propose a merge or ask before replacing.
4. Create `AGENTS.md`, `docs/index.md`, `docs/PLAN.md`, `docs/MEMORY.md`, `docs/archive/history.md`, and empty placeholder directories (`docs/architecture/`, `docs/playbooks/`, `docs/findings/`).
5. Fill in the detected project goal, invariant stack, and initial plan stage — leave no unfilled `{{PLACEHOLDER}}` tokens behind.
6. Verify: confirm every `[[wiki-link]]` in `docs/index.md` resolves to an existing file and `AGENTS.md` contains no mutable flags or table schemas.

### 2. `update` — Record a Stage or Architectural Decision

1. Update `docs/PLAN.md` status and next concrete step.
2. Update `docs/MEMORY.md`:
   - Add only **active decisions, constraints, rejected alternatives ("why we did NOT do X"), and non-obvious gotchas**.
   - If a decision changes, **replace** the old bullet — never append a contradiction.
   - Do **not** log routine bugfixes or code-review patches (those belong in `git log`).
3. If a spec, runbook, or experiment is finalized, compile it into `docs/architecture/`, `docs/playbooks/`, or `docs/findings/`, and add a 1-line `[[wiki-link]]` entry to `docs/index.md`.
4. Check compaction triggers: if a stage just finished or `docs/MEMORY.md` exceeds ~100 lines, run `compact`.

### 3. `audit` — Check Drift and Hygiene

1. Read `AGENTS.md`, `docs/index.md`, `docs/PLAN.md`, and `docs/MEMORY.md`.
2. Scan `docs/architecture/`, `docs/playbooks/`, and `docs/findings/` and spot-check key claims against the actual codebase (CLI flags, paths, schemas, defaults).
3. Report and fix:
   - Stale or contradictory facts between `AGENTS.md`, `MEMORY.md`, and code.
   - Broken or missing `[[wiki-links]]` in `docs/index.md`.
   - Empty stub sections that have been superseded by real progress.
   - Bloat: `MEMORY.md` > ~100 lines or finished stages in `PLAN.md` still carrying detailed sub-checklists.

### 4. `compact` — Prune Bloat Without Losing History

1. **`docs/PLAN.md`:** Collapse every completed stage into a 1-line summary with `[[wiki-links]]` to compiled docs. Keep detailed checklists only for the current active stage and explicit deferred items.
2. **`docs/MEMORY.md`:**
   - Remove entries already compiled into `docs/architecture/` or `docs/playbooks/`, superseded decisions, and routine bugfix/review changelogs.
   - **Preserve** active scope/product decisions, technical invariants, non-obvious gotchas, and **1-line rejected alternatives** (so future sessions do not repeat rejected paths).
   - Update the `Last compacted: YYYY-MM-DD` line.
3. **`docs/archive/history.md` (Cold Storage):**
   - Append the trimmed historical blocks under a `## YYYY-MM-DD — Compacted from MEMORY.md / PLAN.md` heading.
   - Never add `docs/archive/history.md` to the session-start read list in `AGENTS.md`.
4. Verify: `docs/MEMORY.md` is concise (<100 lines), zero contradictions remain, and all active decisions are still present.
