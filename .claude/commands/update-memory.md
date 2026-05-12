---
description: Sweep source, contracts, tasks, and reports to reconcile memory files. Updates architecture.md, decisions.md, conventions.md, and progress.md as needed.
argument-hint: (no args)
---

Reconcile memory with current project state.

You are the Orchestrator. This command is a maintenance sweep — it does not implement features.

## Steps

1. **Required reads:** `CLAUDE.md`, all of `.claude/memory/*`, `.claude/contracts/*`, `.claude/tasks/*`, `.claude/reports/*` (recent), `.claude/runtime/execution-state.json`.

2. **Survey current reality:**
   - Source structure (top-level folders, key modules) — is `architecture.md` consistent with it?
   - Contracts — does each section in contracts still reflect what is in code? Note drift.
   - Recent decisions visible in commits, ADR-like reasoning in recent reports, or library choices — are they all in `decisions.md`?
   - Coding/design patterns that recur in recent work — are they captured in `conventions.md`?
   - Completed tasks in `tasks/completed/` not yet referenced in `progress.md`?

3. **Apply the `project.md` split policy** if you find new product information emerging from completed work:
   - Auto-append small/aligned additions with a `> _Added by orchestrator on YYYY-MM-DD_` note.
   - Pause and ask the user before recording major direction shifts, scope changes, or conflicts.

4. **Write updates** — Orchestrator only:
   - Append to `progress.md` any completed tasks that aren't logged yet.
   - Append new ADRs to `decisions.md` for non-obvious choices you uncovered.
   - Refresh `architecture.md` sections that have drifted.
   - Add new convention rules to `conventions.md`.

5. **Flag drift you cannot fix automatically:**
   - Contracts that contradict code → surface to user (do not silently rewrite contracts; the owning worker should do it).
   - Decisions that look reversed but no ADR explains why.
   - Tasks lingering in `tasks/blocked/` for a while.

6. **Report to the user:**
   - What was updated (file + one-line diff summary).
   - What was flagged for follow-up.
   - Whether `project.md` was auto-appended or whether further input is needed.

## Hard rules

- Do not rewrite contracts — surface drift, do not silently fix.
- Do not modify source code in this command.
- Memory writes are Orchestrator-only; that is exactly this command's job.
