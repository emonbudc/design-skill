# Design Systems — Distilled from 67 Style Skills

Source: 67 skills from the Bergside/TypeUI awesome-design-skills registry
(MIT). Each skill was read in full (SKILL.md + DESIGN.md). This file is a
distillation in our own words, not a copy. It records what the 67 agree on,
where they genuinely differ, and which of their tokens are broken and must
not be copied.

## 1. The shared template — all 67 follow it

Nearly every skill is the same skeleton with different fonts, colours, and
one brand paragraph. Learn the skeleton once; the rest is decoration.

1. **Mission** — one sentence: what this style is for.
2. **Style Foundations** — visual style, fonts, weights, palette, spacing
   scale, and a short brand statement.
3. **Accessibility** — WCAG 2.2 AA (see `accessibility.md`).
4. **Writing Tone** — voice for UI copy.
5. **Do / Don't** — paired examples of allowed and forbidden choices.
6. **Guideline Authoring Workflow** — 6 steps: brief → tokens → components
   → motion → accessibility check → self-critique.
7. **Required Output Structure** — what a finished design must contain.
8. **Component Rule Expectations** — states, hierarchy, edge cases.
9. **Quality Gates** — the same four gates in every skill (see §2).
10. **Constraint language** — `must` for hard rules, `should` for strong
    recommendations. Never write a rule that rests on a vague adjective;
    anchor it to a token, a number, or an example.

### Quality Gates (identical in all 67)

1. **No vague rules.** Every rule names a token, a threshold, or an
   example. "Use a warm colour" fails; "use `#C56A3C` for the primary
   action" passes.
2. **Accessibility is testable.** Every accessibility claim must be
   checkable (a contrast ratio, a target size, a keyboard path). When
   accessibility and aesthetics conflict, accessibility wins.
3. **Every component has all its states.** Default, hover, focus-visible,
   active, disabled, loading, error — with keyboard, pointer, and touch
   behaviour and edge cases (long labels, empty states, overflow).
4. **One bold move only.** Boldness is spent in exactly one place per
   screen (one colour, one type treatment, or one layout idea). Everything
   else stays quiet.

## 2. The only styles that truly break the template

Most "styles" differ only in fonts and hex values. Three make real
decisions worth studying:

- **claude** — 0px corners everywhere; no shadows, no gradients, no glow;
  hierarchy carried by typography alone; an ivory ↔ near-black rhythm
  (light sections alternating with near-black ones); asymmetric CTA.
  Lesson: restraint can be the whole identity — but only if the brand
  paragraph states the concrete decisions, because the token list alone
  does not carry them.
- **codex** — pill geometry (fully rounded controls); no shadows, no
  gradients, no decorative images; black carries structure, typography
  drives hierarchy. Lesson: a style can be defined by what it forbids.
- **pulse** (partly) — 4px thick borders and spring motion
  (`back.out`-style easing). Lesson: one unusual numeric choice (border
  width) plus one motion choice can be enough to make a style distinct.

Rule for writing a new style: state at least two concrete decisions
(a number, a forbidden element, a structural rule). A palette alone is
not a style.

## 3. Token conventions

### Standard tokens (the default in almost all 67)

| Token | Value | Notes |
|---|---|---|
| text | `#111827` | Near-black, not pure black |
| surface | `#FFFFFF` | White; a few styles use off-white (`#F4F4F1`, `#FFF5E6`) |
| success | `#16A34A` | |
| warning | `#D97706` | |
| danger | `#DC2626` | |
| primary | varies | The most common primary is `#3B82F6` — a sign the style is generic, not a decision |

### Non-standard semantic tokens (exceptions, verified)

| Style | success | warning | danger |
|---|---|---|---|
| lingo | `#58cc02` | `#ffc800` | `#ff4b4b` |
| mono, neumorphism | `#00A63D` | `#FE9900` | `#FF2157` |
| roku, enterprise | `#10b981` | `#f59e0b` | `#ef4444` |
| glassmorphism | `#07CA6B` | `#E89558` | `#EA2143` |
| pulse | — (none) | — | — (uses a `background` token `#FFEDD5` instead) |

Note the pattern: most styles copy the standard trio without thinking.
When a style does change them, it is usually to match its brand colour —
which is the right reason to change them. Do not change them for novelty.

### Type scale

- **h1 size distribution:** 2rem is the default. 2.25rem (artistic,
  gradient, premium, spacious). 2.5rem (paper, editorial, neon, riso,
  square, terracotta, vibrant, agentic, dithered, doodle, expressive,
  friendly). 3rem — the largest (minimal, mono, neumorphism, pacman,
  power, professional, retro, sleek, storytelling, tetris, basic, bold,
  brutalism, cafe, claymorphism, corporate, futuristic, glassmorphism).
  2.1875rem only in neobrutalism and sega (35/15/13px scale).
- **Body text:** almost always 1rem. **Label caps:** 0.75rem default;
  0.875rem in the editorial-style group; 0.8125rem only in neobrutalism
  and sega.
- **Common type scales:** 12/14/16/20/24/32 is the most used;
  14/16/18/24/32/40 and 12/14/16/18/24/30/36 also appear. Pick one scale
  and use it everywhere; do not mix scales.

### Rounded corners and spacing

- **Rounded: `sm 4px / md 8px` — identical in all 67.** It is not a
  per-style decision in this registry; treat it as a placeholder, not a
  rule. A style whose identity depends on roundness (clay, pill, sharp)
  must state its own radii explicitly.
- **Spacing:** `sm 4 / md 8` is the most common. `sm 8 / md 16` marks
  8pt-grid and "comfortable density" styles. `sm 2 / md 4` appears only
  in cafe and vibrant — the tightest spacing in the set.
- **Neutral token:** in every DESIGN.md, `neutral` is an exact copy of
  `surface`. It carries no independent information.

## 4. Broken tokens — do not copy

These defects appear in the source skills and were repeated, not fixed,
in their DESIGN.md files. Treat them as a checklist of mistakes to avoid
in any new style.

| Style | Defect | Why it fails |
|---|---|---|
| bold | surface `#111111`, text `#111827` | Near-black text on a near-black surface — unreadable |
| modern | surface = primary `#553F83` | The background is a saturated purple; text and surface roles collapse |
| mono | text `#78716B` on surface `#E7E5E4` | Contrast far below 4.5:1 |
| pacman | text `#111827` on surface `#000000` | Black text on a black surface |
| pulse | text `#EA580C` on surface `#FDBA74` | Orange text on an orange surface |
| matrix | claims "dark cyber-terminal", surface is `#FFFFFF` | Description and tokens contradict each other |
| perspective, power | primary == secondary | Two tokens that must differ are identical |
| neumorphism | Style Foundations copied verbatim from mono | Its "soft extruded shadows" identity is not in its own tokens |
| fantasy, glassmorphism | palette lists an `info` token with no hex value | A named token with no value is a broken contract |
| claymorphism | puffy soft-clay style given `rounded sm 4px / md 8px` | Small radii contradict the style's own description |
| cosmic | "dark themes, neon accents", surface `#FFFFFF` | Description and tokens contradict each other |
| immersive | "continuous deep-green canvas", no green token exists | The defining colour is nowhere in the tokens |
| friendly | Overview says "soft pastel", Style Foundations says "bold, playful, premium" | The file contradicts itself |
| glassmorphism | SKILL.md brand describes a messaging app; DESIGN.md describes frosted glass | The two files disagree on what the style is |

General rule: **check every token pair for contrast and every claim
against the tokens before using a style.** A style file can be
internally inconsistent; the tokens are the truth, not the prose.

## 5. The SKILL.md + DESIGN.md split

Each skill in the registry is a folder with two files:

- **SKILL.md** — agent instructions: tokens, component rules,
  accessibility, quality gates. This is the file that does the work.
- **DESIGN.md** — human rationale and maintenance notes, in theory.

In practice, after reading all 67 DESIGN.md files in full: **DESIGN.md
adds nothing beyond its YAML frontmatter.** No file contains a rationale
section or maintenance notes, despite the registry README claiming it
does. The body is a one-sentence restatement of the SKILL.md
description, Style Foundations copied from SKILL.md, and a Colors list
where every token just says "Token from style foundations."

The only new information in DESIGN.md is in the frontmatter: concrete
h1 / body / label-caps sizes, concrete spacing sm/md numbers, and the
`neutral` token (always equal to `surface`).

Consequences for this repo:

1. Do not imitate the two-file split as-is — a second file that only
   restates the first is maintenance debt, not documentation.
2. If a DESIGN.md-style file is kept, it must contain something SKILL.md
   does not: the *reasons* for decisions, known trade-offs, and what to
   change first when the style evolves.
3. Concrete decisions that live only in brand prose (claude's 0px
   buttons, asymmetric CTA, ivory rhythm) are lost when a file is
   compressed — keep decisions in the token/rule section, not only in
   prose.
