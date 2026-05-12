# UI Direction

_Design system in text form: tokens, patterns, voice. Maintained by the `ui-ux` worker, informed by the vendored Impeccable skill at `.claude/skills/impeccable/`._

> The `frontend` worker reads this before implementing. The `ui-ux` worker updates it before major frontend work and audits compliance after.

---

## Tokens

### Color

_Not defined yet. When defining: use tinted neutrals only (no pure black `#000` or pure gray)._

<!--
- **Background:** `--bg-default`, `--bg-elevated`, `--bg-sunken`
- **Text:** `--text-primary`, `--text-secondary`, `--text-muted`
- **Brand:** `--brand`, `--brand-hover`, `--brand-active`
- **Semantic:** `--success`, `--warning`, `--danger`, `--info`
- **Borders:** `--border-subtle`, `--border-default`, `--border-strong`
-->

### Typography

_Not defined yet._

<!--
- **Sans:** <font stack>
- **Mono:** <font stack>
- **Scale:** 12 / 14 / 16 / 20 / 24 / 32 / 48 px
- **Weights used:** 400, 500, 600
- **Line-height:** body 1.5, headings 1.2
-->

### Spacing

_Not defined yet._

<!--
- **Scale:** 4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 px
- **Use:** padding/gap pulled from scale only
-->

### Radius / shadow / motion

_Not defined yet._

<!--
- **Radius:** 0 / 4 / 8 / 12 / 16 px
- **Shadow:** subtle / default / elevated
- **Motion:** durations 150 / 250 / 400 ms; easing standard / decelerate / accelerate. **No bounce / elastic.**
-->

## Layout

- **Breakpoints:** 320 / 768 / 1024 / 1440 px (mobile-first)
- **Grid:** _not yet defined_
- **Container max-width:** _not yet defined_

## Patterns

_No patterns defined yet._

<!--
Per pattern (button, input, card, modal, table, empty state…):

### Button
- Variants: primary, secondary, ghost, danger
- Sizes: sm / md / lg
- States: default, hover, focus, active, disabled, loading
- Min touch target: 44×44 px
-->

## Voice

_Not defined yet._

<!--
- **Tone:** confident, plain, helpful
- **Error voice:** specific, actionable, no blame
- **Button verbs:** "Save" not "Submit"; "Continue" not "Next" unless multi-step
-->

## Accessibility floor

- WCAG 2.1 AA contrast minimums.
- Keyboard navigation for all interactive elements.
- `prefers-reduced-motion` respected for all transitions.
- Visible focus rings.

## Anti-patterns to avoid

_Pulled from Impeccable. Scope to this project:_

- Pure black (`#000`) or pure gray on backgrounds.
- Gray text on colored backgrounds.
- Nested cards / cards-within-cards.
- Bounce or elastic easing.
- Overused/clichéd fonts (e.g. default Inter without intention).
- Off-grid spacing.
