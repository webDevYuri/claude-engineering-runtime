---
description: Decompose a feature into atomic task files via the planner subagent. Auto-updates project.md per the split policy.
argument-hint: <feature-name-or-description>
---

Plan the feature: **$ARGUMENTS**

You are the Orchestrator. Execute the planning phase only.

## Steps

1. **Required reads:** `CLAUDE.md`, `.claude/memory/project.md`, `.claude/memory/progress.md`, `.claude/memory/architecture.md`, `.claude/memory/decisions.md`, `.claude/memory/conventions.md`, `.claude/contracts/*.md`, `.claude/runtime/execution-rules.md`.

2. **Self-update check on `project.md`** — apply the split policy from `runtime/execution-rules.md`:
   - If the feature is a small/aligned addition → auto-append to `project.md` Scope with a `> _Added by orchestrator on YYYY-MM-DD_` note.
   - If it is a major direction shift, large scope change, or conflicts with existing requirements → **stop and ask the user explicitly** before writing. Use AskUserQuestion. Wait for confirmation.

3. **Delegate to the planner subagent** via the Task tool with `subagent_type: planner`. Pass the feature description and a pointer to the relevant memory and contract files. Tell the planner to:
   - Search for reusable code first.
   - Decompose into atomic tasks named with owners (`backend`, `frontend`, `ui-ux`, `devops`, `docs`).
   - Identify dependencies and surface contract gaps.
   - Write one task file per atomic unit to `.claude/tasks/queued/YYYY-MM-DD-<slug>.md`.

4. **Receive the planner's summary.** Read each task file. Verify:
   - Owners are assigned and within their lanes.
   - Dependencies are explicit.
   - Any UI work has a precursor `ui-ux` task to update `contracts/ui-direction.md`.

5. **Update `runtime/execution-state.json`** to `{ "phase": "planned", "activeTask": null, "ownerAgent": null, "lastUpdated": "<today>" }`.

6. **Report back to the user:**
   - The feature name and one-line summary.
   - Whether `project.md` was auto-appended (and what was added) or requires further input.
   - The list of task files queued, in proposed execution order.
   - The next command to run: usually `/implement-feature $ARGUMENTS` or a manual choice of which queued task to start.

Do not implement code in this command. Planning only.
