# Execution Rules

Hard boundaries enforced across every workflow run. Workers and the Orchestrator both honor these.

## Authority

**The Orchestrator is the sole authority over:**
- Task state transitions between `tasks/{queued,active,blocked,review,completed}/`.
- Writes to `.claude/memory/*` (`project.md`, `progress.md`, `architecture.md`, `decisions.md`, `conventions.md`).
- Final completion sign-off.
- Updates to `.claude/runtime/execution-state.json`.

Workers produce code, contracts, and reports. **Workers never move tasks. Workers never write to `memory/`.**

## Worker lane boundaries

| Worker | May write | May NOT write |
|---|---|---|
| planner | `tasks/queued/*.md` only | source, contracts, memory, task transitions |
| backend | server-side source, `contracts/api.md`, `contracts/database.md`, `contracts/integrations.md` | frontend source, `contracts/ui-direction.md`, `contracts/frontend.md`, memory, task transitions |
| frontend | client-side source | server source, contracts (except suggesting via report), memory, task transitions |
| ui-ux | `contracts/ui-direction.md`, `reports/ui/*` | source code, other contracts, memory, task transitions |
| qa | `reports/qa/*`, `reports/bugs/*` | source, contracts, memory, task transitions |
| docs | README, docs files, public API docs, changelog | source logic, contracts, memory, task transitions |
| devops | CI configs, env files, deploy/infra files | app source, contracts, memory, task transitions |

If a worker needs to cross a lane to complete its task → it stops, writes the reason into its output, and surfaces it to the Orchestrator. The Orchestrator decides whether to re-scope or delegate to a different worker.

## Contract dependencies

- **Frontend** must not begin major work until `contracts/ui-direction.md` exists and covers the area being built. If missing, surface to Orchestrator → Orchestrator delegates to `ui-ux`.
- **Frontend** must not invent API shapes. It reads `contracts/api.md`. If an endpoint is missing, surface to Orchestrator → Orchestrator delegates to `backend` to add it (with `api.md` update).
- **Backend** updates `contracts/api.md` and `contracts/database.md` in the same change that updates the corresponding code. Drift is a QA failure.
- **UI/UX** updates `contracts/ui-direction.md` before frontend implementation, and audits compliance after.

## `project.md` split policy

When the Orchestrator detects new information that should land in `project.md`:

- **Auto-append (no approval):**
  - New feature that fits the existing product direction.
  - Small scope addition.
  - Implementation detail discovered during planning or work.
  - Add a `> _Added by orchestrator on YYYY-MM-DD_` note under the new content.

- **Pause and ask the user (require approval):**
  - Major product direction change.
  - Large scope expansion or reduction.
  - Anything that conflicts with what is already written.
  - The Orchestrator must stop and prompt the user explicitly. No writes to `project.md` until the user confirms.

## Completion gate

A task is complete only when **all** are true:
- Implementation is done.
- QA has produced a report with a **pass** recommendation.
- For frontend work: UI/UX has produced a report with a **pass** recommendation.
- Contracts and memory are updated as triggered.
- Orchestrator has moved the task to `completed/`.

A worker self-declaring "done" without QA is not completion.

## Trivial work exemption

For changes under ~20 lines or single-file edits with no contract or memory implications, the Orchestrator may:
- Skip the planner subagent and write the task file (or skip the task file entirely if it is a typo / formatting fix).
- Do the edit inline rather than spawning a worker.
- Still append to `progress.md` if the change is user-visible.

Use judgment. Default to delegation when the work touches a contract, a public API, or more than one file.
