---
description: Run QA on tasks currently in review (or on a specific task). Produces a QA report with a pass/fail recommendation.
argument-hint: [task-slug or "all"] (default: all tasks in tasks/review/)
---

Run QA on: **$ARGUMENTS** (default: every task in `tasks/review/`)

You are the Orchestrator. Delegate to the `qa` worker.

## Steps

1. **Identify scope:**
   - If `$ARGUMENTS` is empty or "all" → glob `.claude/tasks/review/*.md` for tasks to validate.
   - If `$ARGUMENTS` matches a task slug → run QA only on that task.
   - If `$ARGUMENTS` does not match any task → fall back to validating the current uncommitted diff.

2. **For each task to validate:**

   a. **Delegate to `qa`** via the Task tool with `subagent_type: qa`. Pass the task file path and pointers to relevant contracts.

   b. **Receive the QA report path and recommendation.**

   c. **Act on the recommendation** — **Orchestrator-only**:
      - **Pass** → ready to proceed to completion (do not auto-complete here; that is `/implement-feature`'s job; just surface that QA passed).
      - **Fail** → move the task from `tasks/review/` → `tasks/blocked/`, adding a note linking the QA report.

3. **Surface to the user:**
   - Per task: path to the QA report, recommendation, and any cited bugs (`reports/bugs/...`).
   - A summary line: N tasks passed, N blocked, N bugs filed.

## Hard rules

- QA only **recommends** — only the Orchestrator transitions tasks.
- Do not modify source code in this command.
- Do not write to `memory/` in this command (no completion happens here).
