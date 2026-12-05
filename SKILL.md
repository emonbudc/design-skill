---
name: design-skill
description: Guidance for distinctive, intentional visual design and web animation when building new UI or reshaping an existing one. Use when the brief asks for a design direction, a landing page, a component system, scroll-driven motion, or any animation that must run at 60fps and respect reduced motion. Covers the design process, token systems, typography, layout, component states, accessibility, and animation — distilled from 67 design style systems, 9 web-animation skills, and a 118-entry animation library index.
license: Complete terms in LICENSE
---

# Design Skill

Approach this as the design lead at a studio known for giving every brief a distinct visual identity that is not mistaken for anyone else's. The client has already rejected proposals that felt cliché or templated. Make deliberate, opinionated choices about palette, typography, and layout that are specific to this brief, and take aesthetic risk if justified.

## Hard rules — no exceptions

- **Never use emoji in UI.** No emoji as icons, decoration, bullets, or labels, anywhere. Use Google Material Symbols (the Icon Font) instead, with colours harmonious to the palette. If a symbol is needed and no Material Symbol fits, draw it or use a plain text label — never an emoji.
- **Never mask or crop an image.** Every image shows fully, fitted with its aspect preserved (`object-fit: contain`, frames matched to the image's aspect). Never cover-crop, never cut image edges for a layout, and never shift an image out of its frame for a parallax effect. If an image and its frame disagree, change the frame — not the image.

## Ground the design in the subject matter

If the brief does not identify what the product or subject matter is, identify it yourself before designing, and confirm it. Come up with one concrete subject, the design's audience, and the design's primary job, as a proposal. The subject's industry, materials, and vernacular are where distinctive visual choices come from — a design for a toy for girls aged 8–11 will be very different from a dashboard for financial analysts. Build with the brief's real content throughout.

## Principles

- **The hero is the first thing viewers see.** Open with the most characteristic thing in the subject's world, in the form most appropriate: a headline, an animation, a live demo, an interactive moment.
- **Typography carries the personality.** One family or two, clearly distinct if two. Set a clear type scale with intentional weights, widths, and spacing. Use the type treatment itself as an active part of the design, not a neutral delivery vehicle.
- **Line length under 80 characters** for body text. Serif body text gets slightly more line-height than sans-serif.
- **Visual structure is information.** Outlines, borders, numbering, eyebrows, dividers, and labels encode information, not decoration. Numbered markers (01 / 02 / 03) only when the content really is a sequence.
- **Spend boldness in one place.** One element is the memorable thing; everything around it stays quiet and disciplined. Cut decoration that does not serve the brief.
- **Motion is sparing and purposeful.** One orchestrated moment — a page-load sequence or one reveal — lands better than scattered effects. Fade-and-slide-up entrances on every section are the generic default. Motion that answers a person's action (opening, expanding, confirming) is welcome when it shows what changed.

## Avoid the generic defaults

AI-generated design clusters around a few tells. They are legitimate for some briefs, but they are defaults, not choices. Where the brief leaves an axis free, do not spend that freedom on one of these:

- A warm cream background (near #F4F1EA) with a high-contrast serif display and a terracotta accent (near #D97757).
- A near-black background with a single bright acid-green or vermilion accent.
- A broadsheet layout with hairline rules, zero border-radius, and dense newspaper-like columns.
- The SaaS-card kit: identical rounded cards, one border-radius on everything, the same soft grey shadow under each, gradient washes as decoration.
- Template chrome that appears whatever the subject: tracked-out ALL-CAPS eyebrow above every heading; meta strings joined with middle dots; labels built as "WORD — fragment"; tinted near-black (#0B0B0B, #111) standing in for black; a monospace face for small data labels; "→" appended to links and buttons.
- Purple gradients, Inter everywhere, and four-card grids — unless the brief asks for them.
- Accenting just a single word in a headline with italic, bold, or a different colour.

## Process: plan, review against the brief, build, critique

Work in two passes.

**Pass 1 — plan.** Brainstorm a short design plan from the brief: a compact token system with colour, type, layout, and principles.
- **Colour:** 4–6 named hex values for the core palette. Name each token (primary, surface, text, muted, accent, success, warning, danger). Standard semantic tokens: success #16A34A, warning #D97706, danger #DC2626 — unless the brief's palette demands otherwise, and then say so.
- **Type:** the typefaces and their roles (display, body, label, mono). See `references/bangla-typography.md` when the interface is Bangla-first.
- **Layout:** a layout concept in one-sentence prose, with ASCII wireframes to compare options. State alignment guidance: left, centre, or justified, and why.
- **Principles:** the high-level guidance that makes this page unique.

**Pass 2 — review the plan against the brief before building.** If any part reads like the generic default you would produce for any similar brief, revise it, and say what you changed and why. Only after the plan is confirmed as specific to this brief, start writing code, following the revised plan.

**Build.** Keep CSS selector specificity under control — do not let type-based and element-based selectors cancel each other out, especially padding and margin between sections.

**Critique.** Review your own work as you build. Check it against `references/accessibility.md` and the self-critique checklist there. Remove one accessory before finishing.

## Token system

- Every rule must anchor to a token, a threshold, or an example — never to a vague adjective. "Warm" is not a rule; "#C56A3C, used only for the primary action" is.
- Spacing: use one scale consistently — 4/8 (compact) or 8/16 (8pt grid). Do not mix scales without a reason.
- Rounded corners: `sm 4px / md 8px` is the neutral default. Larger radii are a style choice; say which style and why.
- Type scale: h1 2rem is the neutral default; 2.25rem, 2.5rem, and 3rem are progressively more expressive. Label caps are 0.75rem by default.
- Do not copy token sets blindly. See `references/design-systems.md` for the "broken tokens — do not copy" table (near-invisible text on dark surfaces, primary == secondary, surface == primary, and other traps that appear in published style systems).

## Components

State every component in all its states: **default, hover, focus-visible, active, disabled, loading, error**. For each state, define keyboard, pointer, and touch behaviour, and handle edge cases: long labels, empty states, overflow.

- Focus must always be visible. Never remove the focus ring without replacing it with an equally clear indicator.
- Touch targets are at least 44px.
- Disabled states must still be readable; do not rely on colour alone to convey state or meaning.
- Errors explain what went wrong and how to fix it, in the interface's voice. They never apologise and are never vague. Empty screens are invitations to act.

## Icons and images

- **Icons: Google Material Symbols, never emoji.** No emoji anywhere in the interface — not as icons, buttons, badges, or decoration. Load `Material+Symbols+Outlined` (or Rounded when the direction calls for it) from Google Fonts and render icons as `<span class="material-symbols-outlined">name</span>`. Icon colour comes from the design's own tokens, never a clashing colour. Size and weight come from the type scale. If the font cannot load, fall back to a text label or an inline SVG in the same style — never to emoji.
- **Images: show fully, never crop by default.** Preserve the image's aspect ratio (`object-fit: contain`, frames matched to the image's aspect). Cropping is a deliberate choice, not a layout convenience; if a crop is needed, say why and what it cuts.

## Writing in design

Words exist to make the design easier to understand and use, not to decorate it.

- Write from the end user's perspective. Name things by what users understand, not by how the system is built.
- Active voice as default. A CTA says exactly what happens: "Save changes", not "Submit". An action keeps the same name through the whole flow, so the button that says "Publish" produces a toast that says "Published".
- Plain verbs, sentence case, no filler, tone matched to the brand. Each written element does exactly one job.
- Do not invent testimonials, numbers, URLs, or contact details. Mark missing real material as clearly labelled TODO or sample placeholders.

## Animation

Animation is covered in depth in `references/animation.md`. The rules that apply to every build:

- **Animate transform and opacity only.** Anything else triggers layout or paint on every frame.
- **Micro-interactions last 100–250ms.** Press feedback is `scale: 0.96`.
- **One master timeline** for a scene, with relative positions. Scrubbed scroll tweens use `ease: "none"`.
- **Reduced motion is a gate, not an afterthought.** See `references/accessibility.md` for the three tiers. Parallax, large slides, spins, auto carousels, smooth-scroll hijacking, and pinned scenes are removed for users who prefer reduced motion; short opacity fades stay.
- **Verify motion like a deliverable.** One standalone `.html`, a `?t=N` freeze harness, check start / mid / end. See `references/animation.md` for the verify loop and `examples/standalone-template.html` for a working template.
- **Performance budget.** On low-end devices and slow networks, animation is the first thing to cut, not the last. Prefer CSS and SVG motion over heavy runtimes; pause offscreen animation.

## When to read the references

- `references/design-systems.md` — when choosing a style direction, a token set, or a type scale; and before copying any published style system.
- `references/design-systems-full.md` — when the full detail of any of the 67 styles is needed: every font, token, type size, spacing value, brand decision, and defect, written out line by line.
- `references/animation.md` — when building any animation, scroll effect, or transition.
- `references/animation-full.md` — when the full detail of any animation skill is needed: every rule, pattern, and exact value, written out line by line.
- `references/animation-library-index.md` — when choosing a library or tool for a specific kind of motion.
- `references/accessibility.md` — before finishing any build; the self-critique checklist lives there.
- `references/bangla-typography.md` — when the interface is Bangla-first.

## Constraint language

Use **must** for rules that cannot be broken (accessibility, contrast, reduced-motion gates, no invented content) and **should** for strong defaults that a brief may override with a reason. Accessibility wins over aesthetics in a conflict.

## Self-contained

This repo is self-contained: everything a reader needs is in these files. No external link or file is required to learn or use this skill.
