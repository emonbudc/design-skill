![design-skill — a design skill for AI coding agents](assets/banner.webp)

# design-skill

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/emonbudc/design-skill.svg)](https://github.com/emonbudc/design-skill/stargazers)

A design skill for AI coding agents — distinctive, intentional visual design and web animation, distilled from three public sources into one self-contained repo.

## What it is

One main skill file (`SKILL.md`) plus five reference files and a working animation template. An agent that reads this repo learns:

- **A design process** — two-pass planning (tokens, type, layout, principles), review against the brief, build, self-critique.
- **67 design style systems** — their shared template, the few that truly break it, token conventions, and the broken tokens not to copy.
- **Web animation** — GSAP/ScrollTrigger/Lenis patterns, the 60fps rule, micro-interactions, SVG, Lottie, page transitions, glassmorphism, and a verify loop.
- **A 118-entry animation library index** — SVG, general engines, CSS, canvas, scroll, text, React, GUI tools, books, videos.
- **Accessibility** — WCAG 2.2 AA essentials, reduced-motion tiers, component states, and a self-critique checklist.
- **Bangla typography** — font roles, line-height, conjunct care, and Latin pairing.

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
│   └── banner.webp
├── references/
│   ├── design-systems.md
│   ├── animation.md
│   ├── animation-library-index.md
│   ├── accessibility.md
│   └── bangla-typography.md
└── examples/
    └── standalone-template.html
```

## Sources

Written in our own words, synthesised from:

- **Anthropic's frontend-design skill** — the design process, generic-default tells, restraint and self-critique.
- **bergside/awesome-design-skills** (MIT) — 67 design skills, each with `SKILL.md` + `DESIGN.md`. Read fully, 2026-12-05.
- **iart-ai/web-animation-skills** (MIT) — 9 animation skills (GSAP, 60fps, page transitions, accessible animation, micro-interactions, glassmorphism, SVG, Lottie, ASCII). Read 100%, all 40 files, 2026-12-05.
- **sergey-pimenov/awesome-web-animation** (CC0) — 118-entry curated list of animation libraries, tools, books, and videos. Read A–Z, 2026-12-05.

No source files were copied into this repo. The example template is adapted from the MIT-licensed GSAP standalone template in iart-ai/web-animation-skills.

## License

MIT — see `LICENSE`.
