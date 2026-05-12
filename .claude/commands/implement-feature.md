---
description: Run the full pipeline for a feature — plan, design direction, implementation, QA, UI audit, docs, and memory updates.
argument-hint: <feature-name-or-description>
---

Implement the feature end-to-end: **$ARGUMENTS**

You are the Orchestrator. Execute the canonical workflow from `.claude/runtime/workflow.md`.

## Steps

1. **Required reads:** `CLAUDE.md`, `.claude/memory/project.md`, `.claude/memory/progress.md`, `.claude/runtime/workflow.md`, `.claude/runtime/execution-rules.md`, `.claude/runtime/execution-state.json`.

2. **Plan** — if no tasks for this feature exist in `tasks/queued/` yet, run the planning phase from `/plan-feature` inline: apply `project.md` split policy, delegate to `planner` to write task files. Otherwise use the existing queued tasks.

3. **Pick the execution order** respecting dependencies declared in task files.

4. **For each task, in order:**

   a. **If UI-affecting and `contracts/ui-direction.md` does not cover the area:** delegate to `ui-ux` (Mode A) to produce/update design direction. Wait for it before proceeding.

   b. **Move the task** from `tasks/queued/` → `tasks/active/`. Update `execution-state.json` with the active task and owner agent.

   c. **Delegate to the owner worker** (`backend`, `frontend`, `devops`, or `docs`) via the Task tool. Pass the task file path and required contracts.

   d. **Receive the worker's output.** Confirm files changed and contracts updated.

   e. **Move the task** from `tasks/active/` → `tasks/review/`. Delegate to `qa`. Read the QA report.
      - **Fail recommendation** → move task to `tasks/blocked/` with a note linking the report. Decide whether to re-delegate (after the worker fixes the issue) or surface to the user. Do not proceed to completion.
      - **Pass recommendation** → continue.

   f. **For frontend tasks:** delegate to `ui-ux` (Mode B — Impeccable audit). Read the UI report.
      - **Revise recommendation** → move task back to `tasks/active/`, re-delegate to `frontend` with the audit findings. Repeat from step (e) after the revision.
      - **Pass recommendation** → continue.

   g. **If the change touched public API, README, env vars, or user-facing behavior:** delegate to `docs`.

   h. **Memorialize:**
      - Append to `memory/progress.md`: date, feature, agents involved, links to task and reports.
      - Update `architecture.md`, `decisions.md`, `conventions.md` if their triggers fired (see `CLAUDE.md` memory triggers table).
      - Move the task from `tasks/review/` → `tasks/completed/`.

5. **After all tasks done:** set `execution-state.json` back to `idle`. Summarize the feature outcome to the user:
   - Files changed (per worker).
   - Contracts updated.
   - QA + UI audit verdicts.
   - Memory files updated.
   - Anything still pending or surfaced for follow-up.

## Hard rules during this command

- You — the Orchestrator — are the only one transitioning tasks and writing memory.
- QA's verdict gates completion. UI/UX's verdict gates frontend completion.
- Apply the `project.md` split policy at every step where memory might need updating.
- Skip the worker subagents for changes under ~20 lines or single-file edits when delegation would just add overhead.
