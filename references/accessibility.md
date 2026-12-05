# Accessibility — WCAG 2.2 AA and Self-Critique

General guidance distilled from the 67 style skills, the web-animation
skills, and the audit of the two existing design skills. No
project-specific rules here — these apply to any interface.

## 1. WCAG 2.2 AA essentials

### Contrast

- **Normal text:** at least **4.5:1** against its background.
- **Large text** (18pt / 24px, or 14pt / 18.66px bold and above): at
  least **3:1**.
- **UI components and meaningful graphics** (icons, borders that convey
  state, focus indicators): at least **3:1** against adjacent colours.
- Check every token pair, not just body text: button text on button
  background, placeholder text, disabled text, error text, and text on
  tinted surfaces. A palette that looks fine in a swatch can fail on a
  real surface — the "broken tokens" table in `design-systems.md` is
  mostly contrast failures.

### Focus and keyboard

- **Focus must always be visible.** Use `:focus-visible` with a clear
  indicator (outline or ring) that meets 3:1 contrast against its
  surroundings. Never remove the outline without a replacement.
- **Everything operable by pointer must be operable by keyboard.**
  Tab order follows the visual/logical order; no keyboard traps; every
  custom control (dropdown, tab, dialog, toggle) has the keyboard
  behaviour of its native equivalent.
- **Skip links** for pages with repeated navigation.
- **No content conveyed by colour alone.** Errors, status, and required
  fields need an icon, text, or shape as well as a colour.

### Touch and pointer

- **Touch targets at least 44×44 CSS px** (44px is the floor used by
  the most complete skills in the set; WCAG 2.2 AA requires 24×24 px
  minimum — treat 44px as the design target, 24px as the absolute
  minimum).
- Targets must not overlap, and spacing between adjacent targets must
  keep accidental taps rare.
- Hover-only actions are forbidden on touch: anything revealed on hover
  must also be reachable by tap/focus.

### Motion

- Honour `prefers-reduced-motion` — see §3 for the tiered approach.
- No animation that flashes more than three times per second (WCAG 2.3.1).
- No large-scale motion (parallax, large slides, spins) without a
  reduced-motion path (WCAG 2.3.3).
- Auto-playing motion must be pausable (WCAG 2.2.2).

## 2. Component state checklist

Every interactive component ships with all seven states defined. A
component missing a state is unfinished, not minimal.

| State | Visual | Keyboard | Pointer / touch | Notes |
|---|---|---|---|---|
| Default | Resting token, full contrast | Tabbable | Normal cursor | The baseline everything else is measured against |
| Hover | Subtle change (colour, elevation, or underline) | n/a | Pointer cursor on clickable | Must not be the only way to discover an action |
| Focus-visible | Clear ring/outline, 3:1 | Visible on Tab, matches pointer focus | — | Never `outline: none` without a replacement |
| Active / pressed | Pressed treatment (darker, inset, or `scale: 0.96`) | Enter/Space triggers it | Press feedback within ~100ms | Press feedback is a micro-interaction, not decoration |
| Disabled | Reduced opacity or muted tokens, `aria-disabled` | Not focusable (or focusable with explanation, never both ways) | `not-allowed` cursor, no action | Disabled text must still be readable; do not rely on grey-on-grey |
| Loading | Spinner or skeleton, `aria-busy` | Focus stays put, no duplicate activation | No double-submit | State must be announced, not just shown |
| Error | Colour + icon + text message | Focus moves to the error or the field on submit | — | Message names the problem and the fix, not just "invalid" |

### Edge cases to design for

- **Long labels:** text wraps or truncates with a visible affordance;
  buttons grow, they do not clip. Test with the longest realistic label,
  not the shortest.
- **Empty states:** an empty list, an empty search result, and a
  first-run screen each need copy and a next action — never a blank area.
- **Overflow:** horizontal overflow is a defect on small screens; check
  at 320px width. Content that overflows a card must scroll inside the
  card or reflow, not break the page.
- **Zoom to 200%:** layout must hold at 200% browser zoom with no loss
  of content or function.
- **Slow networks and low-end devices:** fonts and images must have
  fallbacks; layout must not shift while assets load; animation budget
  is smaller — prefer opacity/transform only (see `animation.md`).

## 3. Reduced-motion tiers

Do not remove all motion when reduced motion is requested — degrade it
in tiers. This is the tiered model from the accessible-animation skill.

| Tier | What to do | Applies to |
|---|---|---|
| **Tier 1 — remove** | No animation at all | Parallax, large slide/scale entrances, spins, auto-playing carousels, smooth-scroll hijacking, pinned scenes |
| **Tier 2 — soften** | Replace with an opacity fade of **≤200ms** | Entrances, hovers, transitions that aid orientation |
| **Tier 3 — always keep** | Keep as-is | Opacity fades, colour changes, focus indicators, loading states |

Implementation notes:

- CSS: `@media (prefers-reduced-motion: reduce)` — set
  `animation-duration: 0.001ms`, `transition-duration: 0.001ms`,
  `animation-iteration-count: 1`, `scroll-behavior: auto`.
- JS: check `matchMedia("(prefers-reduced-motion: reduce)").matches`
  before starting any animation; for smooth-scroll libraries, do not
  instantiate the smoother at all when reduced motion is on.
- A scroll-driven scene that becomes a static layout under reduced
  motion is correct. A scroll-driven scene that becomes unreadable is a
  defect.

## 4. Self-critique checklist

Score finished work against this list before calling it done. Each item
is pass/fail — no partial credit.

1. **Tokens honoured.** Every colour, font, size, and spacing value on
   the page comes from the declared token set. No one-off hex values, no
   ad-hoc font sizes.
2. **One bold element only.** Exactly one place spends the boldness
   (one colour, one type treatment, or one layout idea). If two elements
   compete, one of them is wrong.
3. **Mobile layout intact.** At 320px width: no horizontal overflow, no
   clipped text, no overlapping targets, tap targets ≥44px.
4. **Contrast checked.** Body text ≥4.5:1, large text and UI components
   ≥3:1 — measured, not eyeballed. Disabled and placeholder text
   included.
5. **Motion gated.** `prefers-reduced-motion` handled in tiers; no
   layout/paint properties animated (transform/opacity only); no
   flashing content.
6. **Copy in active voice, consistent action names.** The same action is
   called the same thing everywhere ("Save" is always "Save", never
   "Store" on one screen and "Save" on another). Buttons start with a
   verb. No placeholder copy in a finished design.
7. **All component states present.** Default, hover, focus-visible,
   active, disabled, loading, error — defined for every interactive
   component, with keyboard behaviour.
8. **No generic defaults.** No purple gradient, no four identical cards
   in a row, no interchangeable hero. If the design could belong to any
   product, it belongs to none — go back to the brief and commit to one
   direction.
9. **Edge cases covered.** Longest label, empty state, 200% zoom, slow
   network — at least considered, and handled where they break layout.
10. **Nothing conveyed by colour alone.** Status, errors, and required
    fields all have a non-colour signal.

If any item fails, fix it before presenting the work. A design that
passes all ten is shippable; a design that fails one is a draft.
