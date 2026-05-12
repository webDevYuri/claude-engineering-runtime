# UI Audit — Landing page (index.html)

- Date: 2026-05-12
- Task: .claude/tasks/completed/landing-page.md
- Standard: .claude/contracts/ui-direction.md
- Mode: post-implementation audit (Impeccable)

## Summary
Implementation hews tightly to the contract: tokens, gradient restraint, voice, accessibility, and density all land. Recommendation: **PASS**.

## Impeccable tooling
`npx impeccable detect index.html --fast --json` ran cleanly. Two findings, both reviewed and dismissed:
- `overused-font` (Inter) — explicitly addressed in the contract: Inter is paired with JetBrains Mono with intent.
- `single-font` — false positive. The detector scanned only the Google Fonts `<link>` and missed that JetBrains Mono is requested in the same href (`...family=Inter:...&family=JetBrains+Mono:...`) and used 29 times across the page (eyebrows, badges, code, file tree, terminal).

## Contract compliance

1. **Gradient hierarchy / restraint** — **PASS.** Gradient appears exactly twice: the hero phrase "without the chaos" (line 194) and a 1 px top-edge accent on the single Impeccable card (line 366). Matches the contract verbatim. No leakage onto buttons, icons, borders, or other cards.
2. **Anti-pattern check** — **PASS.** No `#000`, no untinted grays, no nested cards, no bounce easing, no rainbow text, no neon glow, no orbs, no particle fields, no stock illustrations, no "Built with ❤️ / Powered by Claude" footer fluff, no auto-playing motion. Only one glassmorphism instance: the sticky nav `backdrop-blur-md` — within budget. Inter usage is intentional and paired with JetBrains Mono.
3. **Token compliance** — **PASS.** Every hex literal in the file resolves to a declared token (`ink-950/900/850/800/700/600/500`, `fg-primary/secondary/muted`, `accent-violet/blue/mint`). The Tailwind config (lines 30–50) wires them as utilities; the markup uses those utilities exclusively. No ad-hoc hex escapes.
4. **Card density & breathing room** — **PASS.** Architecture cards: `border-ink-700 bg-ink-850 p-6 rounded-xl hairline-top` (24 px padding, 12 px radius, 1 px hairline, inner top highlight). "Why" cards use `p-5` (20 px) — slightly tighter and off the documented 24 px card padding (see Issue 1). No nested cards anywhere.
5. **Workflow stepper** — **PASS with note.** Markup uses `grid-cols-1 sm:grid-cols-2 lg:grid-cols-4` (line 395), which yields vertical → 2-up → horizontal 4-up at the 1024 px breakpoint as documented. However, the `.step-connector::after` CSS rule defined at lines 115–126 is never applied to any `<li>` — connectors are absent. Functional but the documented visual cue is missing (see Issue 2).
6. **Type scale** — **PASS.** Hero `lg:text-[64px] lg:leading-[1.05]` (line 192). Section h2 `sm:text-4xl` ≈ 36 px (lines 247, 270, 390, 462, 529). Body 16 / 26 via `text-base leading-relaxed`. Mono 13 / 22 in pre/code. All within tolerance.
7. **Focus visibility** — **PASS.** The `.focus-ring:focus-visible` rule (2 px solid `#A78BFA`, 2 px offset) is applied 15 times across every link and button. Skip link present and animated in on focus.
8. **Generic-AI-template smell test** — **PASS.** No "trusted by 1000+ teams" strip, no three-identical-icon hero grid, no decorative orbs, no vague "build better software faster" headline. Hero is left-aligned (not centered-everything). Section eyebrows carry numeric counters ("01 — Problem"). Architecture is a 7-up asymmetric grid where the 7th card explicitly differentiates via the gradient edge — the page reads like an opinionated tool, not a template.

## Issues found

1. **`p-5` on "Why it matters" cards** (lines 468, 478, 488, 498, 508). Contract says card padding is 24 px (`p-6`); these are 20 px. 20 px is on-scale (4/8/12/16/24…? — 20 is **off-grid**). Minor but it both breaks token compliance and creates two card densities on one page. Recommend `p-6`.
2. **Stepper connectors defined but not applied.** The `.step-connector` CSS at lines 115–126 has no corresponding class in the markup (`<li>` elements at lines 396–451 use no connector class). Either apply `step-connector` to the first three steps in each desktop row, or remove the dead CSS.

## Subjective polish notes

- The hero stat block ("8 / 6 / 5 / None") works well, but "None" reads a little flat next to numerics. Consider `0` for visual consistency, or lean into the deliberate contrast — current choice is defensible.
- The "Impeccable" card is the only differentiated tile in the architecture grid. Strong move — clear hierarchy without leaning on color.

## Recommendation

**PASS.** Both issues are cosmetic and non-blocking; ship the page and queue them as a follow-up polish task.
