# QA Report — Landing page (index.html)

- Date: 2026-05-12
- Task: .claude/tasks/completed/landing-page.md
- Artifact: index.html

## Summary

Single-file static landing page meets every constraint in the task brief, the ui-direction contract, and the Vercel zero-config deploy target. **PASS**.

## Checks

1. **File presence & shape — PASS.** `index.html` exists at repo root, `<!doctype html>` (line 1), `<html lang="en">` (line 2), `<title>` (line 8), `<meta name="description">` (line 9), full OG (`og:type`, `og:title`, `og:description`, `og:url`, `og:locale`) and Twitter card meta (lines 11-18), plus `color-scheme` and `theme-color` for the dark surface.

2. **External requests — PASS.** Only three external hosts referenced: `cdn.tailwindcss.com` (line 24), `fonts.googleapis.com` (lines 20, 22), `fonts.gstatic.com` (line 21, preconnect with `crossorigin`). The remaining `https://` occurrences are all `github.com/webDevYuri/claude-engineering-runtime` link destinations (lines 14, 167, 203, 580, 587, 625). No trackers, analytics, or other CDNs.

3. **No external JS beyond Tailwind — PASS.** Only two `<script>` tags exist: the Tailwind Play CDN (line 24) and the inline `tailwind.config` block (line 25). No other JS files referenced.

4. **Links resolve — PASS.** Every `href="#…"` (`#main`, `#top`, `#problem`, `#architecture`, `#workflow`, `#why`, `#structure`) has a matching `id` in the document. No orphaned anchors. GitHub URL is exactly `https://github.com/webDevYuri/claude-engineering-runtime` in all five places — no `your-org` or `#` placeholders. All `target="_blank"` external links carry `rel="noopener noreferrer"`.

5. **Responsive markup — PASS.** Hero scales `text-4xl sm:text-5xl lg:text-[64px]` (line 192). Architecture grid `grid-cols-1 sm:grid-cols-2 lg:grid-cols-4` (line 276). Workflow grid same pattern (line 395). "Why" grid `grid-cols-1 md:grid-cols-2 lg:grid-cols-5` (line 467) — reflows reasonably. Header link row `hidden md:flex` (line 159) — on mobile only the logo and GitHub button remain (acceptable per brief). Both `<pre>` blocks carry `overflow-x-auto` (lines 543, 580), preventing 320 px horizontal page scroll.

6. **Accessibility — PASS with note.** Exactly one `<h1>` (line 192). Heading order h1 → h2 → h3 with no skipped levels. Landmarks `<header>`, `<nav aria-label="Primary">`, `<main id="main">`, `<section>` x7, `<footer>` with `<nav aria-label="Footer">` all present. Skip-link is the first focusable element pointing to `#main` (line 141). All decorative SVGs carry `aria-hidden="true"`; icon-only header GitHub link has `aria-label` (line 169) and the logo home link has `aria-label` (line 148). `.focus-ring:focus-visible` style defined (lines 101-105) and applied to every interactive element. `prefers-reduced-motion: reduce` media query disables animations, transitions, and scroll-behavior wholesale (lines 128-135). Contrast: primary `#F5F5F7`/`#0A0A0B` ≈ 18.4:1 (AAA), secondary ≈ 8.6:1 (AAA), muted `#71717A` ≈ 4.9:1 — AA for body, used appropriately for eyebrows/captions only.

7. **Deploy safety (Vercel static) — PASS.** File at repo root, no `<base href>`, no absolute `/path` references, no `http://` mixed-content references. Vercel will auto-detect as static.

8. **Anti-patterns — PASS.** No pure `#000` or `#fff` (palette uses `#0A0A0B` / `#F5F5F7`). No nested cards. No bounce/elastic easing. No `<img>` stock illustration. No "Built with ❤️" / "Powered by Claude" footer fluff. Gradient applied only to the hero phrase "without the chaos" (line 194) and the single Impeccable card top edge (line 366) — exactly as the contract specifies. One subtle blur on the sticky nav only (line 146). No emoji in copy.

## Issues found

None.

## Notes / observations

- Mobile (under 768 px) has no in-page nav — only the logo + GitHub button. Brief explicitly permits this. Anchors remain reachable via the on-page CTA "See Workflow" and via the footer nav, so no real navigation regression.
- `#71717A` muted text is used only for eyebrows, captions, file-tree comments, and footer wordmark — all are 11-13 px supporting copy. It passes AA at that role but would not pass AAA; not a fail, just calling it out.
- Tailwind Play CDN injects a console warning that it should not be used in production. Acceptable per the task's explicit constraint to use the Play CDN; flag for future hardening if the page ever moves off marketing-grade.
- Selection color uses `bg-accent-violet/30` (line 139) — matches the `rgba(167, 139, 250, 0.3)` token in the contract.

## Recommendation

**PASS** — every acceptance criterion in the task brief and every token/anti-pattern rule in `ui-direction.md` is honored, with no blocking issues.
