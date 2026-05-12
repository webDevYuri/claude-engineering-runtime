# Task — Landing page (single-file static `index.html`)

- **ID:** landing-page
- **Owner agent:** frontend (implementation), ui-ux (direction + audit), qa (validation)
- **Status:** completed
- **Opened:** 2026-05-12
- **Closed:** 2026-05-12

## Goal

Ship a single-file static landing page at the repo root so the runtime itself is presentable and Vercel-deployable with zero config.

## Constraints (from user brief)

- One file: `index.html` at repo root.
- Tailwind CSS via Play CDN only.
- Inline SVG icons only.
- No build tools, no npm setup, no framework.
- No external JS beyond the Tailwind CDN script.
- Responsive at 320 / 768 / 1024 / 1440 px.
- Polished, modern, premium, not generic-AI-looking.
- Dark technical theme (confirmed: pure dark, single surface).
- Google Fonts (Inter + JetBrains Mono) via `<link>` is permitted (CSS, not JS).

## Required reads

- `.claude/memory/project.md` — product context.
- `.claude/contracts/ui-direction.md` — dark-theme tokens, anti-patterns, accessibility floor.

## Sections delivered

1. Sticky header with anchor nav + GitHub icon button.
2. Hero — badge "Claude Code Native Runtime", headline with gradient phrase "without the chaos", subheadline, primary "View on GitHub" + secondary "See Workflow" CTAs, 4-metric stat strip, dot-grid backdrop.
3. Problem — eyebrow `01`, heading "AI coding falls apart at scale", two-column body.
4. Architecture — eyebrow `02`, 7 cards (Orchestrator, Workers, Memory, Contracts, Tasks, Reports, Impeccable UI/UX Skill). Each with inline SVG icon, title, two-line description. Impeccable card carries a 1 px gradient top edge as the sole repeat of the hero accent.
5. Workflow — eyebrow `03`, 8 numbered steps (Request → Plan → Contract → Implement → Audit → QA → Document → Update Memory) in a 4-col / 2-col / 1-col responsive grid.
6. Why It Matters — eyebrow `04`, 5 items (Consistent delivery, Less context drift, Better UI output, Safer handoffs, Reusable across projects) with check glyphs.
7. File structure preview — eyebrow `05`, `pre/code` block with traffic-light dots and color-tagged tree.
8. Final CTA — terminal-styled block with `git clone` + `/initialize-project`, "View on GitHub" + "Back to top" buttons.
9. Footer — mono wordmark, year, footer nav.

## Accessibility

- `<html lang="en">`, semantic landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`).
- One `<h1>`; section `<h2>` and card `<h3>` in order.
- Skip-to-content link (visually hidden until focused).
- 2 px violet focus rings via `focus-visible` only (not on mouse click).
- Decorative SVGs `aria-hidden="true"`; functional icons have `aria-label`.
- Tap targets 44×44 px on mobile CTAs.
- `prefers-reduced-motion: reduce` zeros all transitions/animations and scroll-behavior.
- AAA contrast on primary text (`#F5F5F7` on `#0A0A0B` ≈ 18.4:1).

## Files touched

- **Created:** `index.html` at repo root.
- **Memory / contracts updated by orchestrator and ui-ux for this task:**
  - `.claude/memory/project.md`
  - `PRODUCT.md` (bridge)
  - `.claude/contracts/ui-direction.md`
  - `DESIGN.md` (bridge)

No application source other than `index.html` was created or modified.

## Verification

See `.claude/reports/qa/2026-05-12-landing-page.md` and `.claude/reports/ui/2026-05-12-landing-page.md`.

## Hand-off

Deployable to Vercel with zero config — drop the repo into a Vercel project, no framework preset needed. The page renders from `file://` as well as any static server.
