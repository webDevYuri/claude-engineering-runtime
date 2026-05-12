---
description: Run an Impeccable design audit on a UI area. Writes a report to .claude/reports/ui/. Standalone — does not require an active task.
argument-hint: <area-or-path> (e.g. "login-page", "src/components/Header")
---

Run a UI/UX audit on: **$ARGUMENTS**

You are the Orchestrator. Delegate to the `ui-ux` worker in Mode B (audit).

## Steps

1. **Required reads:** `CLAUDE.md`, `.claude/contracts/ui-direction.md`, the source under the area `$ARGUMENTS`.

2. **Delegate to `ui-ux`** via the Task tool with `subagent_type: ui-ux`. Pass:
   - The area `$ARGUMENTS`.
   - Instruction: Mode B audit (Impeccable LLM critique + `npx impeccable detect` deterministic pass).
   - Pointer to `contracts/ui-direction.md` for drift checking.

3. **Receive the audit report path and recommendation.** The report lives at `reports/ui/YYYY-MM-DD-<slug>.md`.

4. **Surface to the user:**
   - The report path.
   - The recommendation: pass or revise.
   - The top 3-5 findings inline (severity-ranked).
   - If revise is recommended and the user wants to act on it now, offer to delegate the fixes to `frontend`.

## Hard rules

- Do not move tasks or alter memory in this command.
- Do not write source code — the audit is read-only on source.
- The audit produces a recommendation only. Action on findings is a separate step (a `frontend` worker delegation or a new task file).
