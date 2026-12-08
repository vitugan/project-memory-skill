Project: {{PROJECT_ONE_LINE_GOAL}}

START OF EVERY BRANCH / SESSION
1. Read `AGENTS.md`, `docs/index.md`, `docs/PLAN.md`, and `docs/MEMORY.md` in the project directory. (Do NOT read `docs/archive/history.md` unless searching historical context.)
2. Briefly state what stage we are at and what the next step is.
3. If any of these files do not exist, state this and offer to create them.

STYLE
- Respond concisely, without unnecessary details.
- Language: English for chat, code comments, and documentation (`docs/`).

RULES
- Before destructive operations, mass external runs, or using paid services/APIs: present a short plan and wait for explicit confirmation.
- Source of truth: `code & DB > docs/architecture/* > docs/MEMORY.md > AGENTS.md`. If you spot drift, fix the stale doc immediately.
- Wiki maintenance: After each stage or architectural decision, update `docs/PLAN.md` (status), `docs/MEMORY.md` (active decisions, rejected alternatives, and gotchas), and compile finalized specs/insights into `docs/architecture/`, `docs/playbooks/`, or `docs/findings/`, keeping `docs/index.md` updated with 1-line summaries and `[[wiki-links]]`.
- Memory hygiene (anti-pollution):
  - `AGENTS.md` holds only invariant rules and high-level stack choices — never mutable CLI flags, table schemas, or transient config.
  - `docs/MEMORY.md` stores **active** decisions, constraints, rejected alternatives ("why we did NOT do X"), and non-obvious gotchas only. When a decision changes, **replace** the old entry instead of appending a contradiction. Do not log routine bugfixes or code-review patches (those belong in `git log`).
  - **Compaction trigger:** At the end of each stage — or whenever `docs/MEMORY.md` exceeds ~100 lines or `docs/PLAN.md` keeps detailed checklists for finished stages — compact both: collapse completed stages in `PLAN.md` to 1-line summaries, prune compiled/superseded items from `MEMORY.md`, and append trimmed history to `docs/archive/history.md`.

CORE STACK (invariant; details live in `docs/architecture/`)
- OS / Runtime: {{OS_AND_RUNTIME}}
- Language / Frameworks: {{LANGUAGES_AND_FRAMEWORKS}}
- Storage / Infra: {{STORAGE_AND_INFRA}}
