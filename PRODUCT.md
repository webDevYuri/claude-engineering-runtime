# Product

> **This is a bridge file.** It exists at the project root so the [Impeccable](https://github.com/pbakaus/impeccable) design skill can satisfy its required-context gate (PRODUCT.md must exist, be non-empty, and contain real product context — not placeholders).
>
> **The canonical product context lives inside `.claude/`** and is what every agent and human should treat as authoritative.

## Summary

> _Refreshed by orchestrator on 2026-05-12 alongside `.claude/memory/project.md`._

- **What it is:** `claude-engineering-runtime` — a reusable Claude Code-native runtime for agentic software delivery. Orchestrates planning, implementation, UI/UX polish, QA, documentation, and self-maintaining project memory across client projects.
- **Target users:** solo developers and freelancers using Claude Code for client delivery; secondarily, small agencies and indie product teams.
- **Current milestone scope:** single-file static landing page (`index.html`, Vercel-deployable); eight working agents with enforced lane boundaries; six user-facing commands; self-maintaining memory + contracts layer; vendored Impeccable skill for design direction and post-implementation audit.
- **Tech stack:** runtime itself is stack-agnostic (a `.claude/` tree plus bridge files, no build); the landing page is a single static `index.html` using Tailwind via Play CDN, inline SVG, and Google Fonts (Inter + JetBrains Mono), hosted on Vercel.
- **Key constraints:** WCAG 2.1 AA contrast + keyboard nav; `prefers-reduced-motion` honored; responsive at 320 / 768 / 1024 / 1440; landing page must be a single file with no build step; no secrets in source.

## Canonical source

**[.claude/memory/project.md](.claude/memory/project.md)** is the canonical product document. It is human-initiated (you create or bootstrap it) and AI-maintained (the Orchestrator updates it under the split policy in `.claude/runtime/execution-rules.md`).

If anything in this bridge file disagrees with `.claude/memory/project.md`, **the canonical source wins**.

## Sync rule

This file and `.claude/memory/project.md` must stay consistent.

- The Orchestrator updates **both** files in the same change whenever product context changes (new feature, scope shift, stack change, constraint added, etc.).
- The bridge file holds a **short summary only**. New material goes into the canonical source first, then the summary here is refreshed.
- Workers never write to either file directly — they surface findings to the Orchestrator, who is the single source of truth for product memory.
- The `project.md` split policy applies here too: small/aligned additions auto-append; major direction shifts, large scope changes, or conflicts require explicit user approval before either file is written.
