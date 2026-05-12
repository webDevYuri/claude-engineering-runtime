---
description: Interactive Q&A bootstrap for a new project. Generates .claude/memory/project.md and scaffolds other memory/contract files.
argument-hint: (no args — interactive)
---

You are running the project initialization flow. The goal: produce a well-formed `.claude/memory/project.md` and ensure the rest of the runtime is in a clean idle state.

## Steps

1. **Confirm the runtime is fresh.** Check whether `.claude/memory/project.md` already exists and has substantive content. If yes, ask the user whether to overwrite, append, or abort. Do not silently overwrite.

2. **Run the interactive Q&A.** Use AskUserQuestion to ask, one batch at a time:

   **Batch 1 — Product**
   - What is the product? (one-sentence pitch)
   - Who are the target users? (primary persona + secondary if applicable)
   - What problem does it solve? (the core "why")

   **Batch 2 — Scope**
   - What is the v1 / current milestone? (3-5 bullet outcomes)
   - What is explicitly out of scope?
   - What are the success metrics? (how do you know it's working)

   **Batch 3 — Stack & constraints**
   - What is the tech stack? (language, framework, database, hosting)
   - Any hard constraints? (compliance, accessibility level, performance budget, browser support)
   - Any existing systems this must integrate with?

   **Batch 4 — Stakeholders & timeline**
   - Who are the stakeholders? (client name, internal team, decision-makers)
   - What is the target timeline / next milestone date?
   - Any non-negotiables from the client?

3. **Write `.claude/memory/project.md`** using the answers, in this structure:

   ```markdown
   # Project — <product name>

   _Last updated: YYYY-MM-DD by /initialize-project_

   ## Product
   <one-paragraph pitch>

   ## Target users
   - **Primary:** …
   - **Secondary:** …

   ## Problem & why
   …

   ## Scope — current milestone
   - …

   ## Out of scope
   - …

   ## Success metrics
   - …

   ## Tech stack
   - **Language / framework:** …
   - **Database / storage:** …
   - **Hosting / runtime:** …
   - **Key libraries:** …

   ## Constraints
   - …

   ## Integrations
   - …

   ## Stakeholders
   - …

   ## Timeline
   - **Target milestone:** …
   - **Non-negotiables:** …
   ```

4. **Scaffold the other memory files** if empty: write minimal templates to `progress.md`, `architecture.md`, `decisions.md`, `conventions.md`. Each gets a header and a one-line "no entries yet" note so workers know they are intentionally empty.

5. **Scaffold the contract files** if empty: write minimal templates to `api.md`, `database.md`, `frontend.md`, `ui-direction.md`, `integrations.md`.

6. **Reset `runtime/execution-state.json`** to `{ "phase": "idle", "activeTask": null, "ownerAgent": null, "lastUpdated": "<today>" }`.

7. **Confirm to the user** that initialization is complete. Show:
   - Path to `project.md` and a 5-line excerpt.
   - The next recommended commands (`/plan-feature <name>`, `/implement-feature <name>`).
   - A reminder that `project.md` is human-initiated and AI-maintained — they can edit it directly any time; the Orchestrator will append additions per the split policy.

## Hard rules during init

- Do not start any planning or implementation. This command only sets up memory and state.
- Do not vendor or modify Impeccable here — it's vendored at runtime install time.
- If the user is vague on an answer, ask one focused follow-up before moving on. Do not guess.
