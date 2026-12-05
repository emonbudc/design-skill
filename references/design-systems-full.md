# Design Systems — All 67 Styles, In Full

All 67 styles are written out here in full, in our own words, with every
font, token, type size, and spacing value included. No source file is
copied here, and nothing in this file requires going to an external file
or link.

## How to read this file

A fresh reader who has never seen the source skills should be able to learn
everything in them from this one file. Each of the 67 skills gets one
section with the same fields, and every field is filled in.

Conventions used throughout, all verified from the source registry:

- **Success / warning / danger:** the registry standard is `#16A34A` /
  `#D97706` / `#DC2626`. A section that shows that trio says so; any
  exception is spelled out in the section itself.
- **Text colour:** the registry default is `#111827`. Every skill's
  text colour is recorded in its section, including the dark-surface
  skills (e.g. dramatic `#FAFAFA`, power `#ffffff`, vintage `#000000`).
- **Neutral token:** in every skill, `neutral` is an exact copy of
  `surface`. It carries no independent information.
- **Rounded corners:** `sm 4px / md 8px` in all 67 skills, with no
  exception. It is a registry placeholder, not a per-style decision.
- **Font roles (display / body / mono):** recorded for every skill, as
  are the font weights — most skills use weights 100–900, with the
  exceptions noted in their sections (e.g. cosmic and dramatic use a
  single weight or two, square stops at 600, vintage uses 400 and 700
  only, pulse uses 400 only, lingo uses 400–900).
- **H1 size:** 2rem is the registry default. The recorded exceptions are
  2.25rem (artistic, gradient, premium, spacious), 2.5rem (paper,
  editorial, neon, square, terracotta, vibrant, agentic, dithered,
  doodle, expressive, friendly), 3rem (minimal, mono, neumorphism,
  pacman, power, professional, pulse, retro, sleek, storytelling,
  tetris, basic, bold, brutalism, cafe, claymorphism, contemporary,
  corporate, futuristic, glassmorphism), and 2.1875rem (neobrutalism,
  sega).
- **Label-caps size:** 0.75rem is the default; 0.875rem for paper,
  editorial, neon, square, terracotta, vibrant, agentic, dithered,
  doodle, expressive, friendly; 0.8125rem for neobrutalism and sega.
- **Spacing:** `sm 4 / md 8` is the most common value; `sm 8 / md 16`
  marks 8pt-grid and comfortable-density styles; `sm 2 / md 4` occurs
  only in cafe and vibrant. Per-skill spacing is recorded in every
  section, with the named scale (e.g. 8pt grid, compact density) where
  the source gives one.

## The 67 skills

### 1. paper
- **Description:** Print-inspired minimal style; a paper/printed-page feel.
- **Fonts:** body Roboto, display Montserrat, mono PT Mono; weights 100–900.
- **Type scale:** 14/16/18/24/32/40. H1: Montserrat 2.5rem. Body: Roboto 1rem. Label caps: PT Mono 0.875rem.
- **Colour tokens:** primary #111111; secondary #8B5CF6; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Paper/print aesthetic, minimal.
- **Defects / contradictions:** None recorded.

### 2. editorial
- **Description:** Magazine style; serif-led, built around the reading experience.
- **Fonts:** body Gelasio, display Gelasio, mono Ubuntu Mono; weights 100–900.
- **Type scale:** 14/16/18/24/32/40. H1: Gelasio 2.5rem. Body: Gelasio 1rem. Label caps: Ubuntu Mono 0.875rem.
- **Colour tokens:** primary #111111; secondary #f1f1f1; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 8 / md 16 (8pt grid).
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Magazine layout, serif typography, reading experience first.
- **Defects / contradictions:** None recorded.

### 3. clean
- **Description:** Plain, simple style with generous whitespace.
- **Fonts:** body Roboto, display Poppins, mono Inconsolata; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: Poppins 2rem. Body: Roboto 1rem. Label caps: Inconsolata 0.75rem.
- **Colour tokens:** primary #3B82F6; secondary #8B5CF6; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 8 / md 16 (8pt grid).
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Simplicity and whitespace; no other distinctive decision recorded.
- **Defects / contradictions:** None recorded.

### 4. shadcn
- **Description:** Monochrome minimal components, utility-style.
- **Fonts:** body Geist, display Geist, mono Fira Code; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: Geist 2rem. Body: Geist 1rem. Label caps: Fira Code 0.75rem.
- **Colour tokens:** primary #000000; secondary #111111; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Monochrome palette (#000/#111), utility-style minimal components.
- **Defects / contradictions:** None recorded.

### 5. agentic
- **Description:** Conversational AI-first UI; delegated-task flows with minimal controls and clear outcomes.
- **Fonts:** body Playfair Display, display Playfair Display, mono JetBrains Mono; weights 100–900.
- **Type scale:** 14/16/18/24/32/40. H1: Playfair Display 2.5rem. Body: Playfair Display 1rem. Label caps: JetBrains Mono 0.875rem.
- **Colour tokens:** primary #FF5701; secondary #F6F6F1; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 8 / md 16 (8pt grid).
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** AI-first, minimal controls, clear outcomes.
- **Defects / contradictions:** None recorded.

### 6. ant
- **Description:** Data-dense style built on clarity and consistency.
- **Fonts:** body Plus Jakarta Sans, display Plus Jakarta Sans, mono JetBrains Mono; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: Plus Jakarta Sans 2rem. Body: Plus Jakarta Sans 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #1677ff; secondary #8B5CF6; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Data-dense admin/form clarity and consistency.
- **Defects / contradictions:** None recorded.

### 7. artistic
- **Description:** Decorative, expressive display style.
- **Fonts:** body Limelight, display Limelight, mono JetBrains Mono; weights 100–900.
- **Type scale:** 12/14/16/18/24/30/36. H1: Limelight 2.25rem. Body: Limelight 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #3B82F6; secondary #8B5CF6; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Limelight display face; no other distinctive decision recorded.
- **Defects / contradictions:** None recorded.

### 8. basic
- **Description:** Generic style with a purple primary; no distinctive decision recorded beyond its fonts and palette.
- **Fonts:** body Nunito, display Oswald, mono JetBrains Mono; weights 100–900.
- **Type scale:** desktop-first expressive scale (no numeric scale given). H1: Oswald 3rem. Body: Nunito 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #A855F7; secondary #0A1829; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #0A1829; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** None recorded.
- **Defects / contradictions:** None recorded.

### 9. bento
- **Description:** Varied-size grid style; bento tiles of mixed sizes, suited to dashboards.
- **Fonts:** body Inter, display Inter, mono JetBrains Mono; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: Inter 2rem. Body: Inter 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #FAD4C0; secondary #80A1C1; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFF5E6; text #111827; neutral #FFF5E6 (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Bento grid of mixed-size tiles.
- **Defects / contradictions:** None recorded.

### 10. bold
- **Description:** Heavy display type on a dark surface.
- **Fonts:** body Archivo Black, display Archivo Black, mono JetBrains Mono; weights 100–900.
- **Type scale:** desktop-first expressive scale (no numeric scale given). H1: Archivo Black 3rem. Body: Archivo Black 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #0077BC; secondary #009866; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #111111; text #111827; neutral #111111 (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Heavy black display type.
- **Defects / contradictions:** Surface #111111 with text #111827 — near-black text on a near-black surface, effectively unreadable.

### 11. brutalism
- **Description:** Raw, blunt, high-contrast brutalist style.
- **Fonts:** body Darker Grotesque, display Darker Grotesque, mono JetBrains Mono; weights 100–900.
- **Type scale:** desktop-first expressive scale (no numeric scale given). H1: Darker Grotesque 3rem. Body: Darker Grotesque 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #DD614C; secondary #DAA144; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Brutalist rawness and bluntness.
- **Defects / contradictions:** None recorded.

### 12. cafe
- **Description:** Warm brown, cosy cafe feel.
- **Fonts:** body Poppins, display Poppins, mono JetBrains Mono; weights 100–900.
- **Type scale:** desktop-first expressive scale (no numeric scale given). H1: Poppins 3rem. Body: Poppins 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #5D4432; secondary #E9E3DD; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #F9F7F5; text #3E2B1E; neutral #F9F7F5 (= surface).
- **Spacing:** sm 2 / md 4 — one of the two tightest spacings in the set; scale 2/4/8/12/16/24/32/48.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Warm brown cafe palette.
- **Defects / contradictions:** None recorded.

### 13. claude
- **Description:** Typography-led restraint; hierarchy carried by type alone.
- **Fonts:** body Anthropic Sans, display Anthropic Sans, mono JetBrains Mono; weights 100–900. Anthropic Serif is reserved for inverted dark feature cards.
- **Type scale:** 12/14/16/20/24/32. H1: Anthropic Sans 2rem. Body: Anthropic Sans 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #141413; secondary #FAF9F6; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** 0px corners everywhere; no shadows, no gradients, no glow; hierarchy from typography alone; asymmetric CTA; an ivory ↔ near-black rhythm (light sections alternating with near-black ones). One of only two skills in the set that truly breaks the shared template.
- **Defects / contradictions:** Its DESIGN.md is a lossy compression of its SKILL.md — it drops the concrete decisions (0px buttons, asymmetric CTA, ivory rhythm) and its surface is #FFFFFF, not ivory.

### 14. claymorphism
- **Description:** Puffy, soft, inflated 3D clay forms.
- **Fonts:** body Montserrat, display Poppins, mono JetBrains Mono; weights 100–900.
- **Type scale:** desktop-first expressive scale (no numeric scale given). H1: Poppins 3rem. Body: Montserrat 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #3B82F6; secondary #FFFFFF; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #1C398E; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Soft inflated clay forms.
- **Defects / contradictions:** A puffy, soft, rounded 3D clay style is given the small registry radii (sm 4px / md 8px), which contradict the style's own description.

### 15. codex
- **Description:** Radical minimal style defined by pill geometry and by what it forbids.
- **Fonts:** body Open Sans, display Open Sans, mono JetBrains Mono; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: Open Sans 2rem. Body: Open Sans 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #000000; secondary #FFFFFF; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Pill geometry (fully rounded controls); no shadows, no gradients, no decorative images; black carries structure, typography drives hierarchy. One of only two skills in the set that truly breaks the shared template.
- **Defects / contradictions:** None recorded.

### 16. colorful
- **Description:** Bright, multi-colour style; no distinctive decision recorded beyond its bright palette.
- **Fonts:** body Inter, display Inter, mono JetBrains Mono; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: Inter 2rem. Body: Inter 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #3B82F6; secondary #8B5CF6; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 8 / md 16 (8pt grid).
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** None recorded.
- **Defects / contradictions:** None recorded.

### 17. contemporary
- **Description:** Modern style with a magenta accent.
- **Fonts:** body Jost, display Jost, mono Overpass Mono; weights 100–900.
- **Type scale:** desktop-first expressive scale (no numeric scale given). H1: Jost 3rem. Body: Jost 1rem. Label caps: Overpass Mono 0.75rem.
- **Colour tokens:** primary #C800DF; secondary #E60076; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 8 / md 16 (comfortable density).
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Magenta primary.
- **Defects / contradictions:** None recorded.

### 18. corporate
- **Description:** Enterprise consistency with a structured grid.
- **Fonts:** body Open Sans, display Poppins, mono IBM Plex Mono; weights 100–900.
- **Type scale:** desktop-first expressive scale (no numeric scale given). H1: Poppins 3rem. Body: Open Sans 1rem. Label caps: IBM Plex Mono 0.75rem.
- **Colour tokens:** primary #3B82F6; secondary #8B5CF6; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 8 / md 16 (8pt grid).
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Structured enterprise grid and consistency.
- **Defects / contradictions:** None recorded.

### 19. cosmic
- **Description:** Space-themed display style; claims dark themes and vibrant neon accents.
- **Fonts:** body Audiowide, display Audiowide, mono JetBrains Mono; weights 400 only.
- **Type scale:** 12/14/16/20/24/32. H1: Audiowide 2rem. Body: Audiowide 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #3B82F6; secondary #8B5CF6; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Claims dark themes and vibrant neon accents.
- **Defects / contradictions:** The claim contradicts the tokens — surface is #FFFFFF with generic blue/purple tokens, not dark or neon.

### 20. creative
- **Description:** Playful display style built on a comic display face.
- **Fonts:** body Bangers, display Bangers, mono IBM Plex Mono; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: Bangers 2rem. Body: Bangers 1rem. Label caps: IBM Plex Mono 0.75rem.
- **Colour tokens:** primary #3B82F6; secondary #8B5CF6; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Bangers display face.
- **Defects / contradictions:** None recorded.

### 21. dithered
- **Description:** Dot-pattern rendering with a limited palette.
- **Fonts:** body Open Sans, display Space Grotesk, mono IBM Plex Mono; weights 100–900.
- **Type scale:** 14/16/18/24/32/40. H1: Space Grotesk 2.5rem. Body: Open Sans 1rem. Label caps: IBM Plex Mono 0.875rem.
- **Colour tokens:** primary #3B82F6; secondary #8B5CF6; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Dithered dot-pattern texture, limited palette.
- **Defects / contradictions:** None recorded.

### 22. doodle
- **Description:** Hand-drawn, playful style.
- **Fonts:** body Delius Swash Caps, display Delius Swash Caps, mono JetBrains Mono; weights 100–900.
- **Type scale:** 14/16/18/24/32/40. H1: Delius Swash Caps 2.5rem. Body: Delius Swash Caps 1rem. Label caps: JetBrains Mono 0.875rem.
- **Colour tokens:** primary #49B6E5; secondary #263D5B; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Hand-drawn swash-cap lettering.
- **Defects / contradictions:** None recorded.

### 23. dramatic
- **Description:** Dark style with a purple accent.
- **Fonts:** body Outfit, display Outfit, mono JetBrains Mono; weights 400, 900.
- **Type scale:** 12/14/16/20/24/32. H1: Outfit 2rem. Body: Outfit 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #8B5CF6; secondary #F43F5E; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #09090B; text #FAFAFA; neutral #09090B (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Dark surface with a purple accent.
- **Defects / contradictions:** None recorded.

### 24. enterprise
- **Description:** Data hierarchy for enterprise interfaces; the most complete accessibility block in the set.
- **Fonts:** body IBM Plex Sans, display IBM Plex Sans, mono IBM Plex Sans; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: IBM Plex Sans 2rem. Body: IBM Plex Sans 1rem. Label caps: IBM Plex Sans 0.75rem.
- **Colour tokens:** primary #0C5CAB; secondary #0a4a8a; success #10b981, warning #f59e0b, danger #ef4444 (non-standard); surface #09090b; text #fafafa; neutral #09090b (= surface).
- **Spacing:** sm 8 / md 16 (8pt grid).
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Dark enterprise data hierarchy; the most detailed accessibility block in the registry.
- **Defects / contradictions:** None recorded.

### 25. expressive
- **Description:** All-monospace style with a pink accent.
- **Fonts:** body IBM Plex Mono, display IBM Plex Mono, mono IBM Plex Mono; weights 100–900.
- **Type scale:** 14/16/18/24/32/40. H1: IBM Plex Mono 2.5rem. Body: IBM Plex Mono 1rem. Label caps: IBM Plex Mono 0.875rem.
- **Colour tokens:** primary #db2777; secondary #2563eb; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** All three type roles in IBM Plex Mono.
- **Defects / contradictions:** None recorded.

### 26. fantasy
- **Description:** Gothic display style.
- **Fonts:** body New Rocker, display New Rocker, mono IBM Plex Mono; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: New Rocker 2rem. Body: New Rocker 1rem. Label caps: IBM Plex Mono 0.75rem.
- **Colour tokens:** primary #0250CC; secondary #FDC800; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 8 / md 16 (8pt grid).
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** New Rocker gothic display face.
- **Defects / contradictions:** The palette lists an `info` token, but no hex value for it is given in either file.

### 27. fiction
- **Description:** Warm surfaces with chunky outlines.
- **Fonts:** body Cossette Texte, display Cossette Texte, mono JetBrains Mono; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: Cossette Texte 2rem. Body: Cossette Texte 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #222222; secondary #FFE9CE; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Warm surfaces, chunky outlines.
- **Defects / contradictions:** None recorded.

### 28. flat
- **Description:** Flat style with no shadows and motion-led reasoning.
- **Fonts:** body Inter, display Inter, mono JetBrains Mono; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: Inter 2rem. Body: Inter 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #F2673C; secondary #8B5CF6; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Flat, no shadows; motion reasoning instead of depth.
- **Defects / contradictions:** None recorded.

### 29. friendly
- **Description:** Approachable style with soft pastel colours.
- **Fonts:** body Noto Serif Display, display Noto Serif Display, mono Space Mono; weights 100–900.
- **Type scale:** 14/16/18/24/32/40. H1: Noto Serif Display 2.5rem. Body: Noto Serif Display 1rem. Label caps: Space Mono 0.875rem.
- **Colour tokens:** primary #F2D9DC; secondary #D9F2D8; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8 (compact density).
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Soft pastel, approachable.
- **Defects / contradictions:** The file contradicts itself — its Overview says "soft pastel" while its Style Foundations visual-style line says "bold, playful, premium".

### 30. futuristic
- **Description:** Desktop-first futuristic style with a wide display face.
- **Fonts:** body Roboto, display Audiowide, mono Anonymous Pro; weights 100–900.
- **Type scale:** desktop-first expressive scale (no numeric scale given). H1: Audiowide 3rem. Body: Roboto 1rem. Label caps: Anonymous Pro 0.75rem.
- **Colour tokens:** primary #3B82F6; secondary #8B5CF6; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Audiowide futuristic display face; desktop-first scale.
- **Defects / contradictions:** None recorded.

### 31. geometric
- **Description:** Clean, structured geometric style.
- **Fonts:** body Inter, display Inter, mono JetBrains Mono; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: Inter 2rem. Body: Inter 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #3B82F6; secondary #8B5CF6; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Clear geometric structure.
- **Defects / contradictions:** None recorded.

### 32. glassmorphism
- **Description:** Frosted-glass style; translucent panels over a busy backdrop.
- **Fonts:** body Plus Jakarta Sans, display Plus Jakarta Sans, mono JetBrains Mono; weights 100–900.
- **Type scale:** mobile-first compact scale (no numeric scale given). H1: Plus Jakarta Sans 3rem. Body: Plus Jakarta Sans 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #1856FF; secondary #3A344E; success #07CA6B, warning #E89558, danger #EA2143 (non-standard); surface #FFFFFF; text #141414; neutral #FFFFFF (= surface).
- **Spacing:** sm 8 / md 16 (comfortable density).
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Frosted-glass panels.
- **Defects / contradictions:** The SKILL.md brand paragraph describes a messaging app, while the DESIGN.md overview correctly describes frosted glass — the two files disagree on what the style is. The palette also lists an `info` token with no hex value in either file.

### 33. gradient
- **Description:** Gradient-led style with a purple gradient.
- **Fonts:** body Montserrat, display Space Grotesk, mono JetBrains Mono; weights 100–900.
- **Type scale:** 12/14/16/18/24/30/36. H1: Space Grotesk 2.25rem. Body: Montserrat 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #990FFA; secondary #E60076; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 8 / md 16 (8pt grid).
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Purple gradient as the defining treatment.
- **Defects / contradictions:** None recorded.

### 34. immersive
- **Description:** Claims a "continuous deep-green canvas" as its defining surface.
- **Fonts:** body Oswald, display Oswald, mono JetBrains Mono; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: Oswald 2rem. Body: Oswald 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #00592B; secondary #0023D1; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Claims a continuous deep-green canvas; white cards with thick black borders and hard offset shadows; skewed white buttons whose shadows grow on hover; cobalt-blue and hot-pink decorative blocks layered behind cards.
- **Defects / contradictions:** The deep green does exist as primary #00592B, but the surface token is #FFFFFF — so the claimed all-green canvas is not carried by any surface token, and the cobalt-blue and hot-pink accents have no tokens at all.

### 35. impeccable
- **Description:** Warm cream and burnt-orange rhythm with a sharp amber accent.
- **Fonts:** body Chakra Petch, display Chakra Petch, mono JetBrains Mono; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: Chakra Petch 2rem. Body: Chakra Petch 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #CC8800; secondary #C55221; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Warm cream and burnt-orange rhythm plus a sharp amber accent.
- **Defects / contradictions:** None recorded.

### 36. levels
- **Description:** Conversion-focused style: reduce friction, build trust.
- **Fonts:** body Inter, display Inter, mono JetBrains Mono; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: Inter 2rem. Body: Inter 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #27272A; secondary #8B5CF6; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Conversion thinking — friction reduction and trust-building as the structure.
- **Defects / contradictions:** None recorded.

### 37. lingo
- **Description:** Playful, toy-like green style.
- **Fonts:** body Nunito, display Nunito, mono JetBrains Mono; weights 400–900.
- **Type scale:** 12/14/16/20/24/32. H1: Nunito 2rem. Body: Nunito 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #58cc02; secondary #ce82ff; success #58cc02 (= primary), warning #ffc800, danger #ff4b4b (non-standard); surface #FFFFFF; text #3c3c3c; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Bright playful green; tactile 3D-like bottom borders (e.g. border-b-4) or soft drop shadows on interactive elements.
- **Defects / contradictions:** None recorded.

### 38. material
- **Description:** Systematic component and motion system.
- **Fonts:** body Inter, display Roboto, mono Fira Code; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: Roboto 2rem. Body: Inter 1rem. Label caps: Fira Code 0.75rem.
- **Colour tokens:** primary #6442D6; secondary #C8B3FD; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Systematic components and motion.
- **Defects / contradictions:** None recorded.

### 39. matrix
- **Description:** Claims a dark cyber-terminal look.
- **Fonts:** body Space Mono, display Space Mono, mono Space Mono; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: Space Mono 2rem. Body: Space Mono 1rem. Label caps: Space Mono 0.75rem.
- **Colour tokens:** primary #2DB58A; secondary #0B0C14; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Claims a dark cyber-terminal; ultra-dense layouts, mono numerics, hairline borders, near-square 2px corners, one brand-green accent driving every interaction.
- **Defects / contradictions:** The claim contradicts the tokens — surface is #FFFFFF and text is #111827, i.e. light tokens, in both files.

### 40. minimal
- **Description:** Whitespace discipline on an off-white surface.
- **Fonts:** body Open Sans, display Inter, mono Inconsolata; weights 100–900.
- **Type scale:** desktop-first expressive scale (no numeric scale given). H1: Inter 3rem. Body: Open Sans 1rem. Label caps: Inconsolata 0.75rem.
- **Colour tokens:** primary #0C0C09; secondary #312C85; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #F4F4F1; text #0C0C09; neutral #F4F4F1 (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Whitespace discipline; off-white surface.
- **Defects / contradictions:** None recorded.

### 41. modern
- **Description:** Serif-led style with a purple surface.
- **Fonts:** body IBM Plex Serif, display IBM Plex Serif, mono JetBrains Mono; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: IBM Plex Serif 2rem. Body: IBM Plex Serif 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #553F83; secondary #111111; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #553F83 (= primary); text #ffffff; neutral #553F83 (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Serif-led typography.
- **Defects / contradictions:** Surface equals primary (#553F83) — the background is a saturated purple and the surface/background roles collapse.

### 42. mono
- **Description:** All-monospace style.
- **Fonts:** body Space Mono, display Space Mono, mono JetBrains Mono; weights 100–900.
- **Type scale:** desktop-first expressive scale (no numeric scale given). H1: Space Mono 3rem. Body: Space Mono 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #37F712; secondary #00A6F4; success #00A63D, warning #FE9900, danger #FF2157 (non-standard); surface #E7E5E4; text #78716B; neutral #E7E5E4 (= surface).
- **Spacing:** sm 4 / md 8 (compact density).
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** All-monospace typography.
- **Defects / contradictions:** Text #78716B on surface #E7E5E4 — contrast far below 4.5:1.

### 43. neobrutalism
- **Description:** Thick borders and high contrast in a neo-brutalist style.
- **Fonts:** body Inter, display Inter, mono JetBrains Mono; weights 100–900.
- **Type scale:** 13/15/17/21/27/35. H1: Inter 2.1875rem. Body: Inter 0.9375rem. Label caps: JetBrains Mono 0.8125rem.
- **Colour tokens:** primary #FDC800; secondary #432DD7; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FBFBF9; text #1C293C; neutral #FBFBF9 (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Thick borders, high contrast, fractional type sizes (13/15/17/21/27/35).
- **Defects / contradictions:** None recorded.

### 44. neon
- **Description:** Bright lime accent style.
- **Fonts:** body Roboto, display STIX Two Text, mono Source Code Pro; weights 100–900.
- **Type scale:** 14/16/18/24/32/40. H1: STIX Two Text 2.5rem. Body: Roboto 1rem. Label caps: Source Code Pro 0.875rem.
- **Colour tokens:** primary #BBF351; secondary #00BCFF; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Bright neon-lime accent.
- **Defects / contradictions:** None recorded.

### 45. neumorphism
- **Description:** Soft extruded UI with inner and outer shadows.
- **Fonts:** body Space Mono, display Space Mono, mono JetBrains Mono; weights 100–900.
- **Type scale:** desktop-first expressive scale (no numeric scale given). H1: Space Mono 3rem. Body: Space Mono 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #006666; secondary #F1F2F5; success #00A63D, warning #FE9900, danger #FF2157 (non-standard, identical to mono); surface #E7E5E4; text #1E2938; neutral #E7E5E4 (= surface).
- **Spacing:** sm 4 / md 8 (compact density).
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Claims soft extruded UI with inner and outer shadows.
- **Defects / contradictions:** Its Style Foundations are copied verbatim from mono, contradicting its own overview — the soft-extruded identity is not in its own tokens, and its semantic tokens are mono's.

### 46. pacman
- **Description:** Retro arcade style in pixel type.
- **Fonts:** body Press Start 2P, display Press Start 2P, mono Space Mono; weights 100–900.
- **Type scale:** desktop-first expressive scale (no numeric scale given). H1: Press Start 2P 3rem. Body: Press Start 2P 1rem. Label caps: Space Mono 0.75rem.
- **Colour tokens:** primary #2A3FE5; secondary #F4B9B0; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #000000; text #111827; neutral #000000 (= surface).
- **Spacing:** sm 8 / md 16 (8pt grid).
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Pixel arcade type (Press Start 2P).
- **Defects / contradictions:** Text #111827 on surface #000000 — black text on a black surface.

### 47. perspective
- **Description:** Layered-depth style.
- **Fonts:** body Poppins, display Oswald, mono JetBrains Mono; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: Oswald 2rem. Body: Poppins 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #00BD7D; secondary #00BD7D (= primary); success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Layered depth.
- **Defects / contradictions:** Primary equals secondary (#00BD7D) — two tokens that must differ are identical.

### 48. power
- **Description:** Dark style with an Oswald display face.
- **Fonts:** body Oswald, display Oswald, mono JetBrains Mono; weights 100–900.
- **Type scale:** desktop-first expressive scale (no numeric scale given). H1: Oswald 3rem. Body: Oswald 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #FAFAFA; secondary #FAFAFA (= primary); success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #000000; text #ffffff; neutral #000000 (= surface).
- **Spacing:** sm 8 / md 16 (8pt grid).
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Dark theme, Oswald display.
- **Defects / contradictions:** Primary equals secondary (#FAFAFA) — two tokens that must differ are identical.

### 49. premium
- **Description:** Polished style with precise spacing.
- **Fonts:** body Inter, display Inter, mono JetBrains Mono; weights 100–900.
- **Type scale:** 12/14/16/18/24/30/36. H1: Inter 2.25rem. Body: Inter 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #3B82F6; secondary #8B5CF6; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Polished, precise spacing.
- **Defects / contradictions:** None recorded.

### 50. professional
- **Description:** Trustworthy structure; the only mobile-first scale in the set.
- **Fonts:** body Poppins, display Poppins, mono IBM Plex Mono; weights 100–900.
- **Type scale:** mobile-first compact scale (no numeric scale given). H1: Poppins 3rem. Body: Poppins 1rem. Label caps: IBM Plex Mono 0.75rem.
- **Colour tokens:** primary #FECE14; secondary #000000; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Mobile-first scale; trustworthy, structured feel.
- **Defects / contradictions:** None recorded.

### 51. pulse
- **Description:** Orange style with thick borders and spring motion.
- **Fonts:** body Limelight, display Limelight, mono JetBrains Mono; weight 400 only.
- **Type scale:** 12/14/16/20/24/32/48. H1: Limelight 3rem. Body: Limelight 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #EA580B; secondary #F59E0B; success, warning, danger: none — the skill defines no semantic tokens and instead has a `background` token #FFEDD5; surface #FDBA74; text #EA580C; neutral #FDBA74 (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32/48/64.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** 4px thick borders and spring motion — partly breaks the shared template.
- **Defects / contradictions:** Text #EA580C on surface #FDBA74 — orange text on an orange surface. Semantic tokens are missing entirely.

### 52. refined
- **Description:** Elegant serif style.
- **Fonts:** body Playfair Display, display Playfair Display, mono JetBrains Mono; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: Playfair Display 2rem. Body: Playfair Display 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #3B82F6; secondary #8B5CF6; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Elegant Playfair serif.
- **Defects / contradictions:** None recorded.

### 53. retro
- **Description:** Vintage throwback with high contrast and nostalgic elements.
- **Fonts:** body Macondo, display Macondo, mono JetBrains Mono; weights 100–900.
- **Type scale:** desktop-first expressive scale (no numeric scale given). H1: Macondo 3rem. Body: Macondo 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #3B82F6; secondary #8B5CF6; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Nostalgic vintage elements, high contrast.
- **Defects / contradictions:** None recorded.

### 54. riso
- **Description:** Risograph print style with a vivid pink accent.
- **Fonts:** body Space Grotesk, display Space Grotesk, mono Overpass Mono; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: Space Grotesk 2rem. Body: Space Grotesk 1rem. Label caps: Overpass Mono 0.75rem.
- **Colour tokens:** primary #F237A1; secondary #2C40A7; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Risograph print warmth with vivid pink actions.
- **Defects / contradictions:** None recorded.

### 55. roku
- **Description:** Purple-primary style; no distinctive decision recorded beyond its palette.
- **Fonts:** body Inter, display Inter, mono JetBrains Mono; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: Inter 2rem. Body: Inter 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #9333ea; secondary #a855f7; success #10b981, warning #f59e0b, danger #ef4444 (non-standard); surface #FFFFFF; text #09090b; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** App dashboard with top-bar-only navigation (no sidebar), card-based layouts, and a purple theme, inspired by Vercel/GitHub-style dashboards.
- **Defects / contradictions:** None recorded.

### 56. sega
- **Description:** Retro gaming style in a pixel terminal face.
- **Fonts:** body VT323, display VT323, mono JetBrains Mono; weights 100–900.
- **Type scale:** 13/15/17/21/27/35. H1: VT323 2.1875rem. Body: VT323 0.9375rem. Label caps: JetBrains Mono 0.8125rem.
- **Colour tokens:** primary #4502FF; secondary #FFDA14; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Retro gaming type (VT323), fractional type sizes (13/15/17/21/27/35).
- **Defects / contradictions:** None recorded.

### 57. sketch
- **Description:** Hand-drawn sketch style.
- **Fonts:** body Delicious Handrawn, display Delicious Handrawn, mono JetBrains Mono; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: Delicious Handrawn 2rem. Body: Delicious Handrawn 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #1DAD97; secondary #F4EDE0; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Hand-drawn lettering and sketch feel.
- **Defects / contradictions:** None recorded.

### 58. skeumorphism
- **Description:** Skeuomorphic style with realistic textures.
- **Fonts:** body Roboto, display Germania One, mono JetBrains Mono; weights 100–900.
- **Type scale:** 12/14/16/20/24/32. H1: Germania One 2rem. Body: Roboto 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #FA3C00; secondary #F08321; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Realistic, skeuomorphic textures.
- **Defects / contradictions:** None recorded.

### 59. sleek
- **Description:** Clean minimal style built on the 60-30-10 colour rule.
- **Fonts:** body Inter, display Inter, mono JetBrains Mono; weights 100–900.
- **Type scale:** desktop-first expressive scale (no numeric scale given). H1: Inter 3rem. Body: Inter 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #3B82F6; secondary #8B5CF6; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 8 / md 16 (8pt grid).
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** 60-30-10 colour rule, clean minimal.
- **Defects / contradictions:** None recorded.

### 60. spacious
- **Description:** Generous whitespace, easy reading, and full accessibility.
- **Fonts:** body Open Sans, display Montserrat, mono IBM Plex Mono; weights 100–900.
- **Type scale:** 12/14/16/18/24/30/36. H1: Montserrat 2.25rem. Body: Open Sans 1rem. Label caps: IBM Plex Mono 0.75rem.
- **Colour tokens:** primary #3B82F6; secondary #8B5CF6; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 8 / md 16 (8pt grid).
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Generous whitespace; full accessibility (44px+ touch targets, reduced-motion handling, high contrast).
- **Defects / contradictions:** None recorded.

### 61. square
- **Description:** Clean minimal style; no distinctive decision recorded beyond its palette.
- **Fonts:** body Google Sans, display Google Sans, mono Anonymous Pro; weights 100–600.
- **Type scale:** 14/16/18/24/32/40. H1: Google Sans 2.5rem. Body: Google Sans 1rem. Label caps: Anonymous Pro 0.875rem.
- **Colour tokens:** primary #3B82F6; secondary #8B5CF6; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** None recorded.
- **Defects / contradictions:** None recorded.

### 62. stitch
- **Description:** Enterprise data and form patterns.
- **Fonts:** body Ubuntu, display Oswald, mono Ubuntu Mono; weights 100–900.
- **Type scale:** desktop-first expressive scale (no numeric scale given). H1: Oswald 3rem. Body: Ubuntu 1rem. Label caps: Ubuntu Mono 0.75rem.
- **Colour tokens:** primary #072C2C; secondary #FF5F03; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #EDEADE; text #111827; neutral #EDEADE (= surface).
- **Spacing:** sm 8 / md 16 (comfortable density).
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Enterprise data/form patterns.
- **Defects / contradictions:** None recorded.

### 63. storytelling
- **Description:** Journey-structured style; the design follows a story arc.
- **Fonts:** body Inter, display Abril Fatface, mono JetBrains Mono; weights 100–900.
- **Type scale:** desktop-first expressive scale (no numeric scale given). H1: Abril Fatface 3rem. Body: Inter 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #3B82F6; secondary #8B5CF6; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Journey/story structure.
- **Defects / contradictions:** None recorded.

### 64. terracotta
- **Description:** Warm terracotta accent with a serif display face.
- **Fonts:** body DM Serif Display, display DM Serif Display, mono JetBrains Mono; weights 100–900.
- **Type scale:** 14/16/18/24/32/40. H1: DM Serif Display 2.5rem. Body: DM Serif Display 1rem. Label caps: JetBrains Mono 0.875rem.
- **Colour tokens:** primary #C56A3C; secondary #F3E9D8; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #111827; neutral #FFFFFF (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Warm terracotta accent, serif display.
- **Defects / contradictions:** None recorded.

### 65. tetris
- **Description:** Playful, blocky game feel.
- **Fonts:** body Bangers, display Bangers, mono JetBrains Mono; weights 100–900.
- **Type scale:** desktop-first expressive scale (no numeric scale given). H1: Bangers 3rem. Body: Bangers 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #1C202B; secondary #7107E7; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #DFE7FF; text #1C398E; neutral #DFE7FF (= surface).
- **Spacing:** sm 4 / md 8 (compact density).
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Playful blocky game feel.
- **Defects / contradictions:** None recorded.

### 66. vibrant
- **Description:** Vibrant display style with a purple primary.
- **Fonts:** body Noto Sans, display Fascinate, mono Fira Code; weights 100–900.
- **Type scale:** 14/16/18/24/32/40. H1: Fascinate 2.5rem. Body: Noto Sans 1rem. Label caps: Fira Code 0.875rem.
- **Colour tokens:** primary #7C61D4; secondary #EAAE87; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #FFFFFF; text #2F281D; neutral #FFFFFF (= surface).
- **Spacing:** sm 2px / md 4px — one of the two tightest spacings in the set.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Fascinate display face.
- **Defects / contradictions:** None recorded.

### 67. vintage
- **Description:** Retro style in a pixel terminal face.
- **Fonts:** body Silkscreen, display Silkscreen, mono JetBrains Mono; weights 400, 700.
- **Type scale:** 12/14/16/20/24/32. H1: Silkscreen 2rem. Body: Silkscreen 1rem. Label caps: JetBrains Mono 0.75rem.
- **Colour tokens:** primary #008080; secondary #C0C0C0; success #16A34A, warning #D97706, danger #DC2626 (registry standard); surface #C0C0C0 (= secondary); text #000000; neutral #C0C0C0 (= surface).
- **Spacing:** sm 4 / md 8; scale 4/8/12/16/24/32.
- **Rounded:** sm 4px / md 8px.
- **Distinctive brand decisions:** Retro Silkscreen pixel type.
- **Defects / contradictions:** None recorded.

## The shared template all 67 follow

Nearly every skill is the same skeleton with different fonts, colours, and
one brand paragraph. Learn the skeleton once; the rest is decoration.

1. **Mission** — one sentence stating what the style is for.
2. **Style Foundations** — visual style, fonts, weights, palette, spacing
   scale, and a short brand statement.
3. **Accessibility** — WCAG 2.2 AA, in testable language: keyboard-first,
   visible focus, 44px+ touch targets, reduced-motion handling, semantic
   HTML before ARIA.
4. **Writing Tone** — the voice for UI copy.
5. **Do / Don't** — paired examples: every Do rule has a Don't example.
6. **Guideline Authoring Workflow** — 6 steps: state the purpose in one
   line → define tokens first → define component anatomy and states →
   state the accessibility conditions → name the anti-patterns → finish
   with a QA checklist.
7. **Required Output Structure** — what a finished design must contain.
8. **Component Rule Expectations** — states, hierarchy, and edge cases
   for every component.
9. **Quality Gates** — the same four gates in every skill (see below).
10. **Constraint language** — `must` means mandatory, `should` means
    recommended. When a new pattern is introduced, the skill must also
    say how existing components change (migration).

### Quality Gates (identical in all 67)

1. **No vague rules.** No rule may rest on an adjective alone (e.g.
   "beautiful") — every rule is anchored to a token, a number, or an
   example. "Use a warm colour" fails; "use `#C56A3C` for the primary
   action" passes.
2. **Accessibility is testable.** Every accessibility claim must be
   checkable in code (a contrast ratio, a target size, a keyboard path).
3. **System consistency over local convenience.** The consistency of the
   whole system matters more than the convenience of one place.
4. **Accessibility wins over aesthetics.** When aesthetics and
   accessibility conflict, accessibility wins.

### Must / should language

- **must** — mandatory, no exceptions.
- **should** — a strong recommendation that a brief may override with a
  stated reason.
- New patterns must come with migration notes: how existing components
  change when the pattern is adopted.

### Component-state rules

Every component must define all seven states, each with keyboard,
pointer, and touch behaviour, plus edge cases:

| State | What must be defined |
|---|---|
| Default | Resting tokens and contrast |
| Hover | Visual change that is not the only way to discover the action |
| Focus-visible | Clear ring or outline, never removed without a replacement |
| Active | Pressed treatment (darker, inset, or scale) |
| Disabled | Reduced opacity or muted tokens; text must stay readable |
| Loading | Spinner or skeleton, announced, no duplicate activation |
| Error | Colour + icon + text message naming the problem and the fix |

Edge cases that must be designed for: long labels (wrap or truncate
with a visible affordance; buttons grow, never clip), empty states
(copy plus a next action, never a blank area), and overflow (no
horizontal overflow on small screens; content that overflows a card
scrolls inside the card or reflows).

## Broken tokens — do not copy

These defects appear in the source skills and were repeated, not fixed,
in their DESIGN.md files. Treat them as a checklist of mistakes to avoid
in any new style.

| Style | Defect | Why it fails |
|---|---|---|
| bold | surface #111111, text #111827 | Near-black text on a near-black surface — unreadable |
| modern | surface = primary #553F83 | The background is a saturated purple; surface and background roles collapse |
| mono | text #78716B on surface #E7E5E4 | Contrast far below 4.5:1 |
| pacman | text #111827 on surface #000000 | Black text on a black surface |
| pulse | text #EA580C on surface #FDBA74 | Orange text on an orange surface |
| matrix | claims "dark cyber-terminal", surface is #FFFFFF | Description and tokens contradict each other |
| perspective, power | primary == secondary | Two tokens that must differ are identical |
| neumorphism | Style Foundations copied verbatim from mono | Its "soft extruded shadows" identity is not in its own tokens |
| fantasy, glassmorphism | palette lists an `info` token with no hex value | A named token with no value is a broken contract |
| claymorphism | puffy soft-clay style given `rounded sm 4px / md 8px` | Small radii contradict the style's own description |
| cosmic | "dark themes, neon accents", surface #FFFFFF | Description and tokens contradict each other |
| immersive | "continuous deep-green canvas" claimed, but surface is #FFFFFF | The green exists only as primary #00592B, not as a surface; cobalt-blue and hot-pink accents have no tokens |
| friendly | Overview says "soft pastel", Style Foundations says "bold, playful, premium" | The file contradicts itself |
| glassmorphism | SKILL.md brand describes a messaging app; DESIGN.md describes frosted glass | The two files disagree on what the style is |
| claude | DESIGN.md drops the concrete decisions (0px buttons, asymmetric CTA, ivory rhythm) | Lossy compression — decisions live only in brand prose, not in the tokens |

## What the DESIGN.md files add (and do not add)

All 67 DESIGN.md files share one structure: YAML frontmatter (name,
colours, typography, rounded, spacing) + a one-sentence Overview + Style
Foundations + a Colours list where every token just says "Token from
style foundations." No file contains a rationale section or maintenance
notes, despite the registry README claiming DESIGN.md captures them.

The only genuinely new information in a DESIGN.md is in its frontmatter:
concrete h1 / body / label-caps sizes, concrete spacing sm/md numbers,
and the `neutral` token (always equal to `surface`). Everything else is a
restatement of SKILL.md.

Consequences for anyone writing a new style:

1. Do not imitate the two-file split as-is — a second file that only
   restates the first is maintenance debt, not documentation.
2. If a DESIGN.md-style file is kept, it must contain something SKILL.md
   does not: the *reasons* for decisions, known trade-offs, and what to
   change first when the style evolves.
3. Concrete decisions that live only in brand prose (claude's 0px
   buttons, asymmetric CTA, ivory rhythm) are lost when a file is
   compressed — keep decisions in the token/rule section, not only in
   prose.
4. A token defect in SKILL.md is repeated, not fixed, in DESIGN.md —
   check every token pair for contrast and every claim against the
   tokens before using a style. The tokens are the truth, not the prose.
