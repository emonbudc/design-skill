# Bangla Typography for Interfaces

Practical guidance for setting Bangla text in user interfaces. Bangla is not Latin with different glyphs — its script has taller ascenders and descenders, stacked conjuncts, and wider word shapes, so Latin defaults will look cramped and break in ways Latin text does not.

## Fonts and roles

Use one family per role and keep the pairing fixed across the interface:

- **Headings — Anek Bangla.** A modern grotesque with a large x-height for Bangla; holds up at display sizes and stays readable at small heading sizes. Use it for page titles, section headings, and card titles.
- **Body — Hind Siliguri.** A humanist sans designed for Bangla text; open counters and clear conjuncts make it the safest choice for paragraphs, form labels, buttons, and table text.
- **Serif moments — Noto Serif Bengali.** Use sparingly, for editorial or formal passages, pull quotes, or document-style headings. Do not mix it with the sans roles in the same view.
- **Numbers and Latin words inside Bangla text.** Do not let the Bangla font render digits and Latin letters by accident — check that the chosen font covers Latin and digits, or declare a Latin fallback in the stack. Mismatched digit styles are the most common visible bug in Bangla interfaces.

## Line-height

Bangla needs more line-height than Latin at the same font size. The vowel signs (kar) above and below the base letters, plus stacked conjuncts, collide with neighbouring lines when line-height is tight.

- Body text: **1.7–1.9** line-height (Latin body text is usually fine at 1.5–1.6).
- Headings: **1.3–1.5**, and never below 1.2 — a two-line Bangla heading with tight leading will have its upper vowel signs clipped or touching the line above.
- Buttons and chips: keep the label on one line; if the label wraps, raise the line-height to 1.6 and add vertical padding rather than letting the text touch the edges.
- Never set `line-height` in fixed pixels for Bangla text — use unitless values so it scales with the font size.

## Line length and conjunct breakage

- **Line length:** aim for roughly **45–65 characters per line** for Bangla body text. Bangla words are visually wider than Latin words, so a line that holds 75 Latin characters will hold far fewer Bangla words and will feel cramped sooner. Narrow columns (cards, sidebars) need a smaller font size or a shorter measure, not tighter line-height.
- **Conjuncts (juktakkhor):** stacked consonant clusters are single glyphs. Do not break a word inside a conjunct — a line break in the middle of a cluster renders as a broken glyph. Set `word-break: keep-all` behaviour for Bangla text where the platform allows it, and avoid `overflow-wrap: break-word` on Bangla labels; prefer letting a long word wrap to the next line whole, or shorten the label.
- **Hyphenation:** do not hyphenate Bangla. There is no reliable automatic hyphenation for the script, and a hyphenated conjunct is unreadable.
- **Justified text:** avoid full justification for Bangla body text. The wide word shapes make justification stretch word spacing unevenly and leave rivers of white space. Left-aligned (or start-aligned) is the safe default.

## Font loading and fallbacks on slow networks

Bangla webfonts are large — a full Bengali subset is several hundred kilobytes, and on a slow connection the text will either be invisible or fall back to a system font that looks nothing like the design.

- **Use `font-display: swap`.** Text must render immediately in the fallback and swap when the webfont arrives. Never use `block` for Bangla body text — an invisible paragraph is worse than a plain one.
- **Subset and preload.** Serve only the Bengali and Latin subsets actually used, and preload the heading font (one file) rather than every weight. Two weights per family is usually enough: regular and semibold/bold.
- **Choose fallbacks deliberately.** A good fallback stack is `system-ui` plus a widely installed Bangla font (for example, on Android the system Bangla font renders acceptably). Test the interface with webfonts blocked: layout must not shift dramatically, and no text may be clipped — the fallback's metrics differ, so leave breathing room in buttons and fixed-height containers.
- **Self-host when possible.** A CDN font that fails on a weak connection leaves the interface in fallback forever; a self-hosted file at least loads with the page. If a CDN is used, keep the fallback stack honest and test with the CDN unreachable.

## Pairing Bangla with Latin text

Interfaces that mix Bangla and Latin need the two scripts to sit on the same visual line:

- **Scale:** Bangla glyphs look smaller than Latin glyphs at the same `font-size`, because Bangla's visual mass sits lower and its ascenders are taller. When Bangla and Latin share a line (for example, a name followed by an English term in parentheses), set the Bangla size about **5–10% larger** than the Latin size, or accept that the Bangla will look slightly smaller and compensate with weight (semibold Bangla next to regular Latin).
- **Baseline alignment:** align on the baseline, not on the cap height. Bangla's base letters sit on the same baseline as Latin, but its vowel signs extend above and below — so use `align-items: baseline` in flex rows and avoid centring mixed-script chips by eye; check at actual size, not at zoom.
- **Do not force one font for both scripts.** A Bangla font's Latin glyphs are often an afterthought. Declare the stack so Latin falls through to a proper Latin font: `font-family: "Hind Siliguri", "Inter", system-ui, sans-serif` renders Bangla in Hind Siliguri and Latin in Inter, which is what you want.
- **Numbers:** pick one digit style per interface and keep it everywhere — either Bengali digits (the script's own digit glyphs) or Western digits (0123) — and never mix them in the same table or form. Western digits are usually the safer choice inside data-dense interfaces (prices, phone numbers, dates) because they align with Latin labels; Bengali digits are the safer choice in prose aimed at readers who expect them.
