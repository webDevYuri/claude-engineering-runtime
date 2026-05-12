# Design

> **This is a bridge file.** It exists at the project root so the [Impeccable](https://github.com/pbakaus/impeccable) design skill can satisfy its required-context gate (DESIGN.md must exist and contain real design context — not placeholders).
>
> **The canonical design direction lives inside `.claude/`** and is what every agent and human should treat as authoritative.

## Summary

> _Initialized on 2026-05-12 alongside `.claude/contracts/ui-direction.md` for the landing-page surface._

- **Theme:** pure dark technical — single dark surface throughout. Tinted near-blacks, no pure black, no pure gray.
- **Color:** background `#0A0A0B`, surface `#111114`, hairlines `#1F1F24` / `#26262C`, text primary `#F5F5F7`, secondary `#A1A1AA`, muted `#71717A`. Accent gradient `#A78BFA → #60A5FA → #34D399` used **only** on the hero phrase and a single badge edge.
- **Typography:** Inter (400/500/600/700) for UI and headings; JetBrains Mono (400/500) for code, eyebrows, badges. Display 56/64, body 16/26. Inter is paired with mono intentionally — clears the "Inter without intention" anti-pattern.
- **Spacing & layout:** scale 4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96 / 128. Container max 1200 px. Breakpoints 320 / 768 / 1024 / 1440 (mobile-first). Section rhythm 96 px desktop / 64 px mobile.
- **Motion:** 150–250 ms ease-out, ≤ 2 px hover lift. No bounce / elastic. Disabled wholesale under `prefers-reduced-motion: reduce`.
- **Voice:** terse, technical, declarative. No marketing fluff, no emoji, no "AI-powered" phrasing.
- **Accessibility floor:** WCAG 2.1 AA contrast (palette clears AAA on primary text), keyboard nav, visible focus rings (2 px violet, 2 px offset, focus-visible only), skip-link, semantic landmarks, 44×44 px tap targets at mobile.
- **Anti-patterns avoided:** pure black, nested cards, glassmorphism stacks, neon glow, rainbow text, gradient on every element, stock illustrations, particle fields, auto-playing motion, "Built with ❤️ and AI" footers.

## Canonical source

**[.claude/contracts/ui-direction.md](.claude/contracts/ui-direction.md)** is the canonical design document. It is maintained by the UI/UX worker, informed by the vendored Impeccable skill at `.claude/skills/impeccable/`.

If anything in this bridge file disagrees with `.claude/contracts/ui-direction.md`, **the canonical source wins**.

## Sync rule

This file and `.claude/contracts/ui-direction.md` must stay consistent.

- The UI/UX worker updates **both** files in the same change whenever design direction changes (new token, new pattern, voice shift, accessibility update, anti-pattern decision, etc.).
- The bridge file holds a **short summary only**. New material goes into the canonical source first, then the summary here is refreshed.
- The Frontend worker reads the canonical source (not this bridge) when implementing — the bridge is for Impeccable's context gate, not for implementation reference.
- Other workers never write to either file. They surface design observations to the Orchestrator, who delegates to UI/UX.
