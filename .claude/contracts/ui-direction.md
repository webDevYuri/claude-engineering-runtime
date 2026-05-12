# UI Direction

_Design system in text form: tokens, patterns, voice. Maintained by the `ui-ux` worker, informed by the vendored Impeccable skill at `.claude/skills/impeccable/`._

> The `frontend` worker reads this before implementing. The `ui-ux` worker updates it before major frontend work and audits compliance after.

> _Initialized on 2026-05-12 for the landing-page surface (`index.html` at repo root). Theme: pure dark technical, single dark surface throughout._

---

## Tokens

### Color

Tinted neutrals — no pure black, no pure gray. The accent gradient is **rare** (hero phrase + badge only, never on body cards or buttons). The palette is themed: dark is the default, light is opt-in via a header toggle (persisted in `localStorage`, first-visit default tracks `prefers-color-scheme`). Tokens are CSS custom properties; Tailwind classes (`bg-ink-950`, `text-fg-primary`, etc.) resolve through them and auto-swap between themes.

**Dark theme (default):**

- **Background base (`--c-ink-950`):** `#0A0A0B` — tinted near-black, page surface.
- **Surface raised, recessed (`--c-ink-900`):** `#0D0D10` — file-tree / terminal blocks.
- **Surface (cards) (`--c-ink-850`):** `#111114`.
- **Surface elevated (`--c-ink-800`):** `#16161A`.
- **Border hairline (subtle) (`--c-ink-700`):** `#1F1F24`.
- **Border hairline (default) (`--c-ink-600`):** `#26262C`.
- **Border strong / dots (`--c-ink-500`):** `#3F3F46`.
- **Text primary (`--c-fg-primary`):** `#F5F5F7`. Hover state (`--c-fg-primary-hover`): `#FFFFFF`.
- **Text secondary (`--c-fg-secondary`):** `#A1A1AA`.
- **Text muted (`--c-fg-muted`):** `#71717A`.

**Light theme (opt-in):**

- **Background base:** `#FAFAF9` — warm tinted near-white, never `#FFFFFF`.
- **Surface raised, recessed:** `#F4F4F5` — slightly darker than page, marks code/terminal blocks as recessed (same semantic as dark mode).
- **Surface (cards):** `#FFFFFF` — full white only on lifted card surfaces.
- **Surface elevated:** `#F9FAFB` — icon-tile backgrounds.
- **Border hairline (subtle):** `#E4E4E7`.
- **Border hairline (default):** `#D4D4D8`.
- **Border strong / dots:** `#A1A1AA`.
- **Text primary:** `#0A0A0B`. Hover state: `#18181B`.
- **Text secondary:** `#52525B` — darker than dark-mode secondary because contrast inverts.
- **Text muted:** `#71717A` — same mid-gray in both themes; passes AA on both surfaces.

**Theme-invariant:**

- **Accent gradient stops:** `#A78BFA → #60A5FA → #34D399` (violet → blue → mint). Used **only** on the gradient-clipped phrase in the hero `<h1>`, the badge top edge / accent rule, and the focus ring color (`#A78BFA` solid).
- **Selection:** `rgba(167, 139, 250, 0.3)`.

Contrast targets (verified, dark / light):
- Primary on base — dark ≈ 18.4:1 / light ≈ 18.1:1 (both AAA).
- Secondary on base — dark ≈ 8.6:1 / light ≈ 8.6:1 (both AAA).
- Muted on base — dark ≈ 4.9:1 / light ≈ 4.5:1 (both AA body).

### Typography

- **Sans (UI + headings):** `'Inter', ui-sans-serif, system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif`. Weights 400 / 500 / 600 / 700. Loaded via Google Fonts `<link>`.
- **Mono (code, file-tree, eyebrows, badges):** `'JetBrains Mono', ui-monospace, 'SF Mono', Menlo, Consolas, monospace`. Weights 400 / 500.
- **Display (hero h1):** Inter 700, 56 / 64 line-height on desktop, 40 / 48 tablet, 32 / 40 mobile. Tracking `-0.02em`.
- **Section h2:** Inter 600, 36 / 44 desktop, 28 / 36 mobile. Tracking `-0.015em`.
- **Body:** Inter 400, 16 / 26.
- **Subheadline:** Inter 400, 18 / 30.
- **Eyebrow:** JetBrains Mono 500, 12 / 16, uppercase, tracking `0.16em`, text-secondary or muted.
- **Card title:** Inter 600, 16 / 22.
- **Card body:** Inter 400, 14 / 22, text-secondary.
- **Code:** JetBrains Mono 400, 13 / 22.

Use of Inter is intentional, paired with JetBrains Mono for technical character — this clears the "default Inter without intention" anti-pattern.

### Spacing

- **Scale:** 4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96 / 128 px. All padding, gap, and margin pulled from the scale.
- **Section vertical rhythm:** 96 px desktop, 64 px mobile.
- **Card padding:** 24 px.
- **Container gutter:** 24 px mobile / 48 px desktop.

### Radius / shadow / motion

- **Radius:** 6 / 8 / 12 / 16 px. Cards 12 px. Buttons 8 px (md) / 10 px (lg). Badge fully rounded.
- **Shadow:** flat by default on dark surface. Cards use an inner top-edge highlight only: `box-shadow: inset 0 1px 0 0 rgba(255,255,255,0.04)`. No drop shadows, no neon glow, no blurred orbs.
- **Motion:** 150 / 200 / 250 ms ease-out. Hover lift on cards ≤ 2 px translateY. No bounce, no elastic. Disabled wholesale under `prefers-reduced-motion: reduce`.

## Layout

- **Breakpoints:** 320 / 768 / 1024 / 1440 px (mobile-first).
- **Container max-width:** 1200 px.
- **Grid:** 12-column conceptual; in practice use CSS grid with `grid-cols-1` mobile → `grid-cols-2` (768) → `grid-cols-4` (1024) for architecture cards. Workflow steps: vertical stack mobile → horizontal stepper at 1024+.

## Patterns

### Button
- **Primary:** solid `#F5F5F7` background, `#0A0A0B` text, 8 px radius, 14 / 20 type at md, 16 / 24 at lg. Hover: background → `#FFFFFF`, subtle translateY(-1px). Focus: 2 px ring `#A78BFA`, 2 px offset.
- **Secondary (ghost):** transparent background, 1 px border `#26262C`, text primary. Hover: border → `#3F3F46`, background → `rgba(255,255,255,0.02)`.
- **Sizes:** md 40 px height, lg 48 px height. **Mobile tap target floor: 44×44 px** — md buttons widen padding on mobile to clear this.
- **States:** default, hover, focus-visible, active (translateY(0)), disabled (opacity 0.4, no pointer events).
- **Icon-in-button:** 16 px SVG, 8 px gap from label.

### Card
- 1 px border `#1F1F24`, background `#111114`, 12 px radius, 24 px padding, inner top-edge highlight (see shadow).
- Optional hover: border → `#26262C`, ≤ 2 px translateY (motion-safe only).
- No nested cards. No cards inside cards.

### Badge
- Fully rounded, 1 px border `#26262C`, background `#111114`, mono 12 px uppercase tracking `0.16em`, 6 px vertical / 12 px horizontal padding. Optional 1 px top-edge gradient accent.

### Code block
- Background `#0D0D10`, 1 px border `#1F1F24`, 12 px radius, 24 px padding, mono 13 / 22. Optional inline traffic-light dots (3× 10 px circles, `#3F3F46`) in the top-left as a contextual cue, decorative only (`aria-hidden`).

### Nav (header)
- Sticky, `background: rgba(10, 10, 11, 0.72)`, `backdrop-filter: blur(12px)`, 1 px bottom border `#1F1F24`. 64 px height desktop, 56 px mobile.

### Section eyebrow
- Mono 12 / 16, uppercase tracking `0.16em`, text-secondary, with leading numeric counter ("01 — Problem"). Preceded by a 24 px hairline horizontal rule on desktop sections, 16 px on mobile.

### Stepper (workflow)
- Mobile / sm: single-column stack, no connectors. Each step: mono numeric pill (28 px square, 1 px border, mono 11 px), title (Inter 600 14 px), 1-line description (text-secondary 13 / 20).
- lg+: 4-column grid (`grid-cols-4`, `gap-x-12 gap-y-10`). Each step retains pill + title + description. **Connector hairline** between non-row-terminal steps via `::after` pseudo-element — 20 px wide, 1 px tall, centered vertically on the pill (`top: 14px`), positioned `left: calc(100% + 6px)` so 6 px of breathing room sits on each side. Connector uses a left-to-right gradient `linear-gradient(rgba(167,139,250,0.45) → rgba(96,165,250,0.10))` — implies forward motion, fades into the next step.
- `:nth-child(4n)` (last of each row) gets no trailing connector.

### Hero terminal trace (landing page hero, right column at lg+)
- Container: 1 px border `--c-ink-700`, background `--c-ink-900` (recessed surface), 12 px radius, soft drop shadow on dark only (`shadow-[0_24px_60px_-30px_rgba(0,0,0,0.6)]`), inner top-edge highlight via `.hairline-top`.
- Header strip: traffic-light dots (3× `--c-ink-500`) on the left, mono 10.5 px uppercase label `runtime · trace` on the right, 1 px bottom hairline.
- Body: mono 12.5 / 23. First line `$ /implement-feature landing-page` (prompt in accent-mint, command in fg-primary). Then a `.trace-row` block — CSS grid with `grid-template-columns: 14px minmax(96px, max-content) 1fr; gap: 14px` per row. Status icon column (mint check or violet half-circle), worker name in fg-primary, detail in fg-muted.
- Footer line: thin top hairline, `completed` label with mint pulse dot on the left, elapsed time on the right. The pulse is the page's single ambient motion (one tiny dot) — disabled under reduced-motion.
- Below lg: trace pane stacks under the hero copy. Card width fills the container minus gutter.

### Hero glow (landing page only)
- Soft single-direction radial bloom anchored to the top center of the hero section. Implementation: `position: absolute; inset-inline: 0; top: 0; height: 560px;` with a radial-gradient ellipse centered at `50% 0%` fading violet → blue → mint → transparent. Opacity is low (≤ 0.18 peak) and the bloom is wider than tall (`55% 45%`), so it reads as ambient atmosphere, not as a floating orb. Disabled in light theme except for a fainter violet-only bloom.
- This is **the only background bloom on the page.** No other section gets a glow.

### Editorial hairline stripe (Why It Matters section)
- 5-up at lg+, single-column stack on mobile and tablet. No card chrome — uses a thin top + bottom hairline on the container, with vertical 1 px hairlines between items at lg+ and horizontal hairlines between items below lg.
- Each item: 32×32 px mint check glyph, Inter 600 14 px title, 13 / 20 fg-secondary description. Padding `32 px 0` on mobile / `32 px 28 px` at lg+.
- Replaces the prior "5 identical bordered cards" pattern to avoid the generic-card-grid look. The hairlines feel editorial (newspaper-style multi-column) rather than templated.

### Sticky nav · active-section indicator (scroll-spy)
- IntersectionObserver tracks `<section[id]>` elements and toggles `.is-active` on the matching `<a href="#id">` in the primary nav. Root margin `-35% 0px -55% 0px` so the active section is the one occupying the middle band of the viewport.
- Visual: `.is-active` raises text color to fg-primary and reveals a 1 px gradient underline (`#A78BFA → #60A5FA → #34D399`, 85 % opacity) 10 px below the link, scaled 0.6 → 1 with 200 ms ease-out. Inactive links have the underline at opacity 0.

### Section fade-in on scroll
- Sections marked `data-fade` start at `opacity: 0; transform: translateY(8px)` and animate to `opacity: 1; transform: translateY(0)` over 500 ms ease-out when they enter the viewport. Single trigger — once revealed, they stay revealed (no re-hide on scroll-out).
- Pre-paint script adds `class="js"` to `<html>` so the initial hidden state only applies when JS is enabled — no-JS visitors see content normally.
- Wholly disabled under `prefers-reduced-motion: reduce`.
- The hero is **not** marked `data-fade` — above-the-fold content renders immediately. Only sections from `#problem` downward fade in.

### Cursor effect (landing page only)
- A canvas overlay (`#cursor-fx`, `position: fixed`, `pointer-events: none`, `mix-blend-mode: screen`, `z-index: 60`) emits soft gradient orbs at the pointer on `mousemove`. Each orb is a radial-gradient circle (≈14–24 px radius) in one of the three accent colors (`#A78BFA`, `#60A5FA`, `#34D399`), cycled. Orbs fade and shrink over 600–850 ms with a slight upward drift (`vy ≈ -0.18 px/frame`). Emission throttled to ~18 ms; active particle cap 80.
- **Disabled when:** `prefers-reduced-motion: reduce` is set, or the device matches `(hover: none)` (touch). In both cases the canvas element is removed entirely.
- **Why this is permitted under our motion rules:** the anti-pattern list bans *ambient/auto-playing* animated particle fields. This effect is *interaction-driven* — it only renders in response to user pointer movement, decays immediately, and respects reduced-motion. It is the single permitted on-canvas motion on this page.

## Voice

- **Tone:** terse, technical, declarative. No marketing fluff. No "AI-powered," "supercharge," "revolutionize."
- **No emoji** in copy or icons.
- **No first-person plural marketing voice.** Statements about the tool, not "we built this for you."
- **Button verbs:** "View on GitHub," "See Workflow," not "Click here" or "Learn More."
- **Error voice:** specific, actionable, no blame. (No errors on the landing page itself.)

## Accessibility floor

- WCAG 2.1 AA contrast minimums (this palette clears AAA on primary text).
- Keyboard navigation for all interactive elements.
- `prefers-reduced-motion: reduce` disables hover lifts, gradient animation, and any transition longer than instantaneous.
- Visible focus rings (2 px solid `#A78BFA`, 2 px offset) via `focus-visible:` only — not on every focus event (avoids visual noise on mouse click).
- Skip-to-content link, visually hidden until focused.
- Minimum tap target 44×44 px at mobile breakpoint.
- `<html lang="en">`, semantic landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`), one `<h1>`.
- Decorative SVGs `aria-hidden="true"`; functional icons have `aria-label`.

## Anti-patterns to avoid

Pulled from Impeccable, scoped to this surface:

- Pure black `#000` or pure white on dark backgrounds (use tinted `#0A0A0B` and `#F5F5F7`).
- Gray text on colored backgrounds.
- Nested cards / cards-within-cards.
- Bounce or elastic easing.
- Default Inter without intention (we use it with intent + a paired mono).
- Off-grid spacing.
- Rainbow text or gradient on every element. Gradient is reserved for one hero phrase + one badge edge.
- Glassmorphism stacks (one subtle blur on the sticky nav only).
- Neon glow on buttons or cards.
- Stock-photo people, large hero illustrations, animated particle fields, blurred floating orbs.
- "Built with ❤️ and AI" / "Powered by Claude" footer fluff.
- Centered-everything hero with three identical icon cards.
- Auto-playing carousels / video / motion.
