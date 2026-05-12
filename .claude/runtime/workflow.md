# Canonical Workflow

The workflow the Orchestrator follows. Workers consult this to understand which step they are in.

## Required reads on every request

1. `CLAUDE.md`
2. `.claude/memory/project.md`
3. `.claude/memory/progress.md`
4. `.claude/runtime/execution-rules.md`
5. `.claude/runtime/execution-state.json`

If `project.md` is missing or empty → instruct the user to run `/initialize-project` first.

## Phase pipeline

### 1. Receive

Read the required files. Update `execution-state.json` with the incoming request summary.

### 2. Classify

One of: **feature**, **bug**, **refactor**, **question**, **infra**, **docs-only**. Pick the lightest workflow that fits — not every request needs the full pipeline.

### 3. Self-update memory

If the request introduces something not in `project.md`:

- **Auto-append:** small additions, implementation details, refinements that align with existing direction. Stamp with `> _Added by orchestrator on YYYY-MM-DD_`.
- **Pause + ask:** major direction shift, large scope change, conflict with existing requirements. Do not write until user confirms.

### 4. Plan

Delegate to `planner` (Task tool, `subagent_type: planner`). Planner reads memory + contracts, decomposes the request into atomic task files in `tasks/queued/`. Each task names an owner agent.

Skip the planner subagent for trivial single-step work — write the task file inline.

### 5. Design direction (UI only)

If any task targets the UI surface, delegate to `ui-ux` first. UI/UX creates or updates `contracts/ui-direction.md`. Frontend work does not begin until this exists.

### 6. Implement

Move the relevant task from `queued/` to `active/`. Delegate to `backend`, `frontend`, `devops`, or `docs` per the task owner. Workers update their domain contracts and source — never memory, never task state.

### 7. Validate

Move the task to `review/`. Delegate to `qa`. QA produces `reports/qa/YYYY-MM-DD-<slug>.md` with a **pass/fail recommendation**. QA does not transition the task.

Read the report. Decide:
- Pass → continue.
- Fail → move task to `blocked/` with a note linking the report, send back to the implementing worker once the issue is understood.

### 8. UI polish (frontend only)

For frontend work, delegate to `ui-ux` for an Impeccable audit. UI/UX writes `reports/ui/YYYY-MM-DD-<slug>.md` with a pass/revise recommendation.

Read the report. Decide:
- Pass → continue.
- Revise → move task back to `active/`, send to `frontend` for the fixes called out.

### 9. Docs

If the work changed public API, README, user-facing behavior, environment variables, or installation steps, delegate to `docs`.

### 10. Memorialize

Orchestrator-only writes:
- Append to `memory/progress.md` (date, feature, agents involved, link to task and reports).
- Conditionally update `architecture.md`, `decisions.md`, `conventions.md` — see triggers in `CLAUDE.md`.
- Update `contracts/*` if the work changed contracts (workers update their own contract, orchestrator confirms in review).
- Move task to `completed/`.
- Set `execution-state.json` back to `{ "phase": "idle" }`.

## Lightweight variants

| Request type | Minimum pipeline |
|---|---|
| Typo / one-line fix | Step 1, 6 (inline edit), 10 (just `progress.md` if user-visible) |
| Bug fix | 1, 2, 4, 6, 7, 10 |
| Backend-only feature | 1–4, 6, 7, 9 (if API changed), 10 |
| Frontend-only feature | 1–8, 9 (if user-facing), 10 |
| Full-stack feature | All steps |
| Docs-only change | 1, 2, 9, 10 |
| Infra change | 1, 2, 4 (lightweight), 6 (devops), 7, 10 |

Pick the lightest pipeline that meets the bar. Do not run unused steps just for ceremony.
