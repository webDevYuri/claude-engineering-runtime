# Design

> **This is a bridge file.** It exists at the project root so the [Impeccable](https://github.com/pbakaus/impeccable) design skill can satisfy its required-context gate (DESIGN.md must exist and contain real design context — not placeholders).
>
> **The canonical design direction lives inside `.claude/`** and is what every agent and human should treat as authoritative.

## Summary

_The project has not defined a design direction yet. The UI/UX worker (`subagent_type: ui-ux`, Mode A) will populate the canonical source before any major frontend work. This summary is refreshed at the same time._

After design direction is defined, the UI/UX worker will keep a short readable summary here covering:

- **Color** — the tinted-neutrals palette and brand accents (no pure black / pure gray)
- **Typography** — font stack and scale
- **Spacing & layout** — the spacing scale and breakpoints (mobile-first)
- **Motion** — durations and easing (no bounce / elastic)
- **Voice** — tone, error voice, button verbs
- **Accessibility floor** — WCAG 2.1 AA minimums, keyboard nav, reduced-motion support

The summary stays short. Detail lives in the canonical source.

## Canonical source

**[.claude/contracts/ui-direction.md](.claude/contracts/ui-direction.md)** is the canonical design document. It is maintained by the UI/UX worker, informed by the vendored Impeccable skill at `.claude/skills/impeccable/`.

If anything in this bridge file disagrees with `.claude/contracts/ui-direction.md`, **the canonical source wins**.

## Sync rule

This file and `.claude/contracts/ui-direction.md` must stay consistent.

- The UI/UX worker updates **both** files in the same change whenever design direction changes (new token, new pattern, voice shift, accessibility update, anti-pattern decision, etc.).
- The bridge file holds a **short summary only**. New material goes into the canonical source first, then the summary here is refreshed.
- The Frontend worker reads the canonical source (not this bridge) when implementing — the bridge is for Impeccable's context gate, not for implementation reference.
- Other workers never write to either file. They surface design observations to the Orchestrator, who delegates to UI/UX.
