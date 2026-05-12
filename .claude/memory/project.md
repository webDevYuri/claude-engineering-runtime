# Project — claude-engineering-runtime

> _Initialized by orchestrator on 2026-05-12 from explicit user direction (landing-page kickoff). Auto-append per `.claude/runtime/execution-rules.md` split policy._

---

## Product

`claude-engineering-runtime` is a reusable Claude Code-native runtime for agentic software delivery. It orchestrates planning, implementation, UI/UX polish, QA, documentation, and self-maintaining project memory across client projects, so a single developer can ship client work with multi-agent rigor without losing context, decisions, or design quality between sessions.

The runtime itself is stack-agnostic — it ships as a `.claude/` tree (agents, commands, contracts, memory, runtime rules, vendored Impeccable skill) plus bridge files (`PRODUCT.md`, `DESIGN.md`, `CLAUDE.md`) that any project can clone and initialize.

## Target users

- **Primary:** Solo developers and freelancers using Claude Code for client delivery — people who need consistent, audited, hand-off-safe output across many projects without standing up bespoke infrastructure each time.
- **Secondary:** Small agencies and indie product teams that want a shared multi-agent workflow with explicit lanes (planner / backend / frontend / ui-ux / qa / docs / devops) rather than ad-hoc Claude usage.

## Problem & why

AI coding falls apart when context, tasks, decisions, and QA are unmanaged. Sessions drift, design intent erodes, decisions are forgotten, tasks aren't tracked, and UI output trends toward generic AI-template aesthetics. The runtime fixes this with hard worker lanes, contract files that workers read before acting, a self-maintaining memory layer the Orchestrator owns, and a vendored Impeccable design audit on every frontend change.

## Scope — current milestone

- Public landing page: single-file static `index.html` at the repo root, Vercel-deployable with zero config. _Added by orchestrator on 2026-05-12._
- Eight working agents (orchestrator, planner, backend, frontend, ui-ux, qa, docs, devops) with enforced lane boundaries.
- Six user-facing commands (`/initialize-project`, `/plan-feature`, `/implement-feature`, `/audit-ui`, `/run-qa`, `/update-memory`).
- Self-maintaining memory layer (`project.md`, `progress.md`, `architecture.md`, `decisions.md`, `conventions.md`) updated only by the Orchestrator.
- Contract files (`api.md`, `database.md`, `frontend.md`, `ui-direction.md`, `integrations.md`) updated only by their owning worker.
- Vendored Impeccable skill at `.claude/skills/impeccable/` for design direction + post-implementation audit.

## Out of scope

- Hosted SaaS, dashboard, or web UI for managing the runtime itself.
- Multi-user / team collaboration features inside the runtime.
- Auto-coupling to a specific tech stack — the runtime must stay reusable across client projects.
- Public package / npm distribution at this milestone (clone-from-GitHub is the install path).

## Success metrics

- A new client project can be bootstrapped from this runtime via `git clone` + `/initialize-project` and land its first delivered feature with all expected memory/contract/report artifacts present.
- Every frontend change ships with a passing UI/UX audit and a passing QA report before completion.
- `memory/progress.md` accurately reflects the delivery history without manual editing by the user.

## Tech stack

- **Runtime itself:** stack-agnostic. Distributed as a `.claude/` directory tree plus bridge files; no build, no dependencies of its own.
- **Landing page:** single-file static `index.html` at repo root. Tailwind CSS via Play CDN, inline SVG icons, Google Fonts (`<link>`) for Inter + JetBrains Mono. No build tooling, no npm setup, no framework, no external JS beyond Tailwind CDN.
- **Hosting (landing page):** Vercel, zero-config static deploy.
- **Optional design tooling:** vendored Impeccable skill at `.claude/skills/impeccable/`, invoked by the `ui-ux` worker (and best-effort by `frontend` via `npx impeccable detect`).

## Constraints

- WCAG 2.1 AA contrast and keyboard navigation as the accessibility floor for any UI surface.
- `prefers-reduced-motion` honored on all transitions.
- Responsive at 320 / 768 / 1024 / 1440 px breakpoints.
- Landing page must be a single file with no build step (constraint dictated by the user's brief).
- No secrets or credentials in the runtime or the landing page.

## Integrations

- **GitHub** — canonical distribution surface for the runtime (`https://github.com/webDevYuri/claude-engineering-runtime`).
- **Vercel** — static deploy target for the landing page.
- **Google Fonts** — Inter + JetBrains Mono served via CDN on the landing page.
- **Tailwind Play CDN** — utility CSS for the landing page (the single permitted external JS).

## Stakeholders

- **Owner:** webDevYuri.
- **Audience:** developers and freelancers evaluating the runtime for their own Claude Code workflow.

## Timeline

- **Target milestone:** rolling — runtime is in active development; landing-page deliverable on 2026-05-12.
- **Non-negotiables:** single-file `index.html`, no build, Tailwind CDN only, responsive, accessible at WCAG 2.1 AA, polished and not "generic AI-looking."
