<p align="center"><img src="assets/logo.webp" width="120" alt="design-skill logo"></p>

![design-skill — a design skill for AI coding agents](assets/banner.webp)

# design-skill

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/emonbudc/design-skill.svg)](https://github.com/emonbudc/design-skill/stargazers)

A design skill for AI coding agents — distinctive, intentional visual design and web animation, distilled from three public sources into one self-contained repo.

## What it is

One main skill file (`SKILL.md`) plus five reference files and a working animation template. An agent that reads this repo learns:

- **A design process** — two-pass planning (tokens, type, layout, principles), review against the brief, build, self-critique.
- **67 design style systems, in full** — every style written out line by line with fonts, tokens, type sizes, spacing, brand decisions, and defects, plus their shared template and the broken tokens not to copy.
- **Web animation, in full** — all 9 animation skills written out with every rule, pattern, and exact value: GSAP/ScrollTrigger/Lenis patterns, the 60fps rule, micro-interactions, SVG, Lottie, page transitions, glassmorphism, and a verify loop.
- **A 118-entry animation library index** — SVG, general engines, CSS, canvas, scroll, text, React, GUI tools, books, videos.
- **Accessibility** — WCAG 2.2 AA essentials, reduced-motion tiers, component states, and a self-critique checklist.
- **Bangla typography** — font roles, line-height, conjunct care, and Latin pairing.
- **Two hard rules** — never use emoji in UI (Google Material Symbols instead), and never mask or crop an image (show every image fully, aspect preserved).

## How an agent uses it

1. Read `SKILL.md` first — it is the whole skill in one file.
2. Read the reference file for the task at hand (the skill file says which one, when).
3. Use `examples/standalone-template.html` as the starting point for a verifiable GSAP scene.

No installation, no build step, no dependencies. The repo is plain Markdown plus one HTML example.

## Files

```
design-skill/
├── README.md
├── LICENSE
├── SKILL.md
├── assets/
│   ├── logo.webp
│   └── banner.webp
├── references/
│   ├── design-systems.md
│   ├── design-systems-full.md
│   ├── animation.md
│   ├── animation-full.md
│   ├── animation-library-index.md
│   ├── accessibility.md
│   └── bangla-typography.md
└── examples/
    └── standalone-template.html
```

## Self-contained

This repo is self-contained: everything a reader needs is in these files. No external link or file is required to learn or use this skill. The example template follows the standalone GSAP scene pattern with a `?t=N` freeze harness.

## License

MIT — see `LICENSE`.
