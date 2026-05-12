# Architecture

_Living high-level view of the system. Maintained by the Orchestrator._

> Update when a new module, service, data flow, or boundary is introduced.

---

## Overview

`claude-engineering-runtime` is a Claude Code-native runtime distributed as a `.claude/` directory tree plus root-level bridge files. There is no server, no database, and no client application — the runtime itself is stack-agnostic configuration consumed by Claude Code at the project root. The only deployed surface is a static landing page (`index.html`) that presents the runtime publicly.

## Components

### Runtime tree (`.claude/`)
- **Purpose:** Defines agents, commands, contracts, memory, runtime rules, and the vendored Impeccable skill that Claude Code reads on every request.
- **Tech:** Markdown + JSON only. No executables.
- **Talks to:** Claude Code (CLI / IDE extensions). Read by every agent on every run.
- **Key files:** `.claude/agents/`, `.claude/commands/`, `.claude/contracts/`, `.claude/memory/`, `.claude/runtime/`, `.claude/skills/impeccable/`, `.claude/tasks/`, `.claude/reports/`.

### Bridge files (repo root)
- **Purpose:** Thin summaries that satisfy Impeccable's required-context gate (`PRODUCT.md`, `DESIGN.md`) and provide top-level entry to the runtime (`CLAUDE.md`).
- **Tech:** Markdown. Each bridge points to a canonical source inside `.claude/` and stays in sync with it.
- **Talks to:** Impeccable skill (gate check), human readers landing in the repo.
- **Key files:** [CLAUDE.md](../../CLAUDE.md), [PRODUCT.md](../../PRODUCT.md), [DESIGN.md](../../DESIGN.md).

### Landing page (`index.html`)
- **Purpose:** Public-facing single-file landing for the runtime. Deployable to Vercel with zero config.
- **Tech:** Static HTML + Tailwind via Play CDN + Google Fonts (Inter + JetBrains Mono) + inline SVG. No build tool, no framework, no other JS.
- **Talks to:** Tailwind Play CDN, Google Fonts CDN. Static deploy target: Vercel.
- **Key files:** [index.html](../../index.html).

## Data flow

There is no runtime data flow in the traditional sense — no requests, no persistence layer. The "flow" of the runtime is the agent pipeline defined in [.claude/runtime/workflow.md](../runtime/workflow.md): a user request enters Claude Code, the Orchestrator reads required memory + contract files, classifies the work, delegates to specialized workers, validates via QA and UI/UX audit, and the Orchestrator memorializes the result back into `.claude/memory/` and `.claude/reports/`. Task state lives on disk in `.claude/tasks/{queued,active,review,blocked,completed}/`, not in any database.

## Boundaries & contracts

_See `.claude/contracts/` for the canonical surface definitions._

- API: `contracts/api.md`
- Database: `contracts/database.md`
- Frontend: `contracts/frontend.md`
- UI direction: `contracts/ui-direction.md`
- Integrations: `contracts/integrations.md`

## Open architectural questions

_None yet._
