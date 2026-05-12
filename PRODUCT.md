# Product

> **This is a bridge file.** It exists at the project root so the [Impeccable](https://github.com/pbakaus/impeccable) design skill can satisfy its required-context gate (PRODUCT.md must exist, be non-empty, and contain real product context — not placeholders).
>
> **The canonical product context lives inside `.claude/`** and is what every agent and human should treat as authoritative.

## Summary

_The project has not been initialized yet. Run `/initialize-project` to populate the canonical source and refresh this summary._

Until then: this runtime is a reusable Claude Code multi-agent software engineering harness. The product context for any specific project copied into this runtime is captured in the canonical source below.

After `/initialize-project` runs, the Orchestrator will keep a short readable summary here covering:

- **What the product is** (one-sentence pitch)
- **Target users** (primary + secondary persona)
- **Current milestone scope** (3–5 outcomes)
- **Tech stack** (language / framework / database / hosting)
- **Key constraints** (compliance, performance, accessibility, browser support)

The summary stays short. Detail lives in the canonical source.

## Canonical source

**[.claude/memory/project.md](.claude/memory/project.md)** is the canonical product document. It is human-initiated (you create or bootstrap it) and AI-maintained (the Orchestrator updates it under the split policy in `.claude/runtime/execution-rules.md`).

If anything in this bridge file disagrees with `.claude/memory/project.md`, **the canonical source wins**.

## Sync rule

This file and `.claude/memory/project.md` must stay consistent.

- The Orchestrator updates **both** files in the same change whenever product context changes (new feature, scope shift, stack change, constraint added, etc.).
- The bridge file holds a **short summary only**. New material goes into the canonical source first, then the summary here is refreshed.
- Workers never write to either file directly — they surface findings to the Orchestrator, who is the single source of truth for product memory.
- The `project.md` split policy applies here too: small/aligned additions auto-append; major direction shifts, large scope changes, or conflicts require explicit user approval before either file is written.
