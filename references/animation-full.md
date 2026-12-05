# Web Animation — Complete Reference

Coverage: 9 skill files, 11 reference files, 3 scripts plus a scripts guide, a root guide, a license, 2 plugin files, a showcase page, a demo recording, and 2 GSAP examples — all written out here in full. The 9 per-skill guide files are empty (size 0, verified) and contain nothing to learn. The demo recording (5.7 MB) is only a rendered recording of the showcase animation, not text.

A reader needs no other file to learn the material. Nothing here is a suggestion for any specific project, site, or brand — it is general animation knowledge.

## The pattern shared by all 9 skills

- One standalone `.html` file per scene, with a `?t=N` freeze/seek harness, verified at start, mid, and end frames.
- Animate `transform` and `opacity` only. Everything else is a performance or correctness problem.
- `prefers-reduced-motion` is honoured everywhere, in tiers (see §4).

## 1. gsap-web — code-driven web motion with GSAP

GSAP 3.12+. All plugins are free. Covers timelines, ScrollTrigger, SplitText, Flip, and Lenis/Locomotive smooth-scroll sync.

### Basics

- Register plugins before use: `gsap.registerPlugin(ScrollTrigger)`. An unregistered plugin fails silently.
- One master timeline per scene. Use relative positions (`"-=0.3"`, `"<"`) instead of absolute times where the sequence is relative.
- Use `autoAlpha` (opacity + visibility) instead of `opacity` alone, so hidden elements are neither focusable nor clickable.
- Use `quickTo` for pointer-driven updates.
- Scrubbed tweens use `ease: "none"` — the scroll position is the easing. `scrub: true` locks the animation exactly to scroll; `scrub: <n>` adds lag.
- SplitText only after `document.fonts.ready`. Call `split.revert()` on teardown so the DOM returns to clean markup. GSAP 3.13+ re-splits on resize and font swap when `autoSplit: true`.
### Flip (layout transitions)

Flip records an element's state, lets the DOM change instantly, then animates the visual difference — ideal for grid-to-list switches, expanding cards, and reparenting. The pattern is three steps: capture the state first with `Flip.getState(".item")`, mutate the DOM or CSS instantly (for example, toggle a class that changes the layout), then animate the delta with `Flip.from(state, { duration: 0.6, ease: "power2.inOut", stagger: 0.05, absolute: true })`. The `absolute: true` option takes items out of flow during the move, which prevents reflow jitter.

Position-parameter cheat sheet for timelines: `"+=0.5"` / `"-=0.3"` are relative to the end of the timeline (a gap or an overlap); `"<"` is the previous tween's start and `">"` its end; `"<0.2"` is 0.2s after the previous tween's start; `"myLabel"` jumps to a named label added with `tl.addLabel("myLabel")`. Use `.from()` for entrances, `.to()` for exits, and `.fromTo()` when both ends must be explicit (most robust against re-runs).

Easing quick guide: `power2/3.out` for entrances (fast, then settles); `power2.inOut` for moves between two on-screen states; `back.out(1.7)` for overshoot and pop (the number is the overshoot amount); `elastic.out(1, 0.3)` for bounce, used sparingly; `none` for scrubbed scroll tweens; `steps(n)` for sprite or stepped motion; a custom cubic-bezier equivalent via `CustomEase.create("x", "M0,0 C0.2,0 0,1 1,1")` (CustomEase is free).

### ScrollTrigger cookbook — 8 patterns

1. **Pin + scrub timeline** — scrollytelling: hold a section fixed and drive multi-step changes with scroll. Settings: `trigger: ".story"`, `start: "top top"`, `end: "+=3000"`, `pin: true`, `scrub: 1`, `anticipatePin: 1` (reduces a 1-frame jump on fast scroll). Steps use `.from(..., { autoAlpha: 0, y: 60 })`; a background tween such as `.to(".story .bg", { scale: 1.2, ease: "none" }, 0)` runs across the whole timeline. `pinSpacing: true` is the default; set it to `false` only when overlaying. Pinning breaks inside a transformed or `overflow` ancestor — pin a top-level element, or use `pinReparent: true`.
2. **Horizontal scroll** — panels move sideways as the page scrolls vertically. Markup: `.h-wrap` containing a flex `.track` with `width: max-content`; each `.panel` is `100vw` wide and `flex: 0 0 100vw`. Settings: `x: () => -(track.scrollWidth - window.innerWidth)`, `ease: "none"`, `pin: true`, `scrub: 1`, `end: () => "+=" + (track.scrollWidth - window.innerWidth)`, `invalidateOnRefresh: true`. Function-based values plus `invalidateOnRefresh: true` is the correct way to stay responsive.
3. **Snap to sections** — pinned scroll should land on section stops. Settings: `end: "+=4000"`, `snap: { snapTo: 1/4, duration: { min: 0.2, max: 0.6 }, delay: 0.05, ease: "power1.inOut" }` (1/4 means 5 evenly spaced points). To snap to timeline labels, use `snap: "labelsDirectional"`.
4. **Batch reveals** — many elements fade in (cards). Settings: `ScrollTrigger.batch(".card", { start: "top 85%", onEnter: els => gsap.from(els, { autoAlpha: 0, y: 40, stagger: 0.12, overwrite: true }), onLeaveBack: els => gsap.to(els, { autoAlpha: 0, y: 40, stagger: 0.12, overwrite: true }) })`. Prevent a flash before JS runs: `gsap.set(".card", { autoAlpha: 0 })`. Rule: one trigger for many elements, not one trigger per element.
5. **Parallax layers** — depth layers moving at different rates. Each layer carries `data-depth` (0 = static, 1 = scrolls with the page, default 0.3). Settings: `gsap.to(layer, { yPercent: -depth * 100, ease: "none", scrollTrigger: { trigger: layer.parentElement, scrub: true, start: "top bottom", end: "bottom top" } })`.
6. **containerAnimation** — triggers inside a horizontal scroller. Pass the horizontal tween as `containerAnimation: scrollTween`; the inner trigger uses horizontal keywords, e.g. `start: "left center"`.
7. **Refresh after dynamic content** — when images or lazy content change layout after triggers are computed. Call `ScrollTrigger.refresh()` on `window` load, or via `imagesLoaded(document.body, () => ScrollTrigger.refresh())` if that library is used; also refresh after accordions or tabs settle.
8. **Cleanup (mandatory)** — orphaned triggers cause ghost pins, leaks, and stacking bugs. In React, `useGSAP(() => { ... }, { scope: root })` auto-reverts on unmount. In plain code, wrap in a context and revert on teardown: `const ctx = gsap.context(() => { ... }, rootEl)` then `ctx.revert()`. Nuclear option: `ScrollTrigger.getAll().forEach(t => t.kill())`.

### Debugging checklist

- Triggers fire at the wrong position → they were created before images loaded; call `ScrollTrigger.refresh()`.
- Pinned element jumps to the top-left → a transformed, `will-change`, or `overflow: hidden` ancestor; pin higher up.
- Animation plays once and never resets → set `toggleActions` or use `scrub`.
- Horizontal scroll is not responsive → use function-based `x`/`end` plus `invalidateOnRefresh: true`.
- Markers misaligned → leftover triggers from a previous render; make sure cleanup runs.

### Lenis / Locomotive wiring

Two animation loops running independently is the root cause of jitter, marker drift, broken pins, and animations a frame behind: Lenis on its own `requestAnimationFrame` loop while ScrollTrigger reads scroll on GSAP's ticker, so ScrollTrigger samples a stale position.

**Canonical Lenis wiring (three lines):**

```js
const lenis = new Lenis({ duration: 1.2, smoothWheel: true }); // no own rAF
lenis.on("scroll", ScrollTrigger.update);
gsap.ticker.add((time) => { lenis.raf(time * 1000); });
gsap.ticker.lagSmoothing(0);
```

Why `* 1000`: GSAP ticker time is in seconds, Lenis expects milliseconds. Missing it makes scroll barely move. `lagSmoothing(0)` disables GSAP's catch-up behaviour that causes jitter on heavy frames. Never add a standalone `requestAnimationFrame` loop for Lenis — delete any tutorial code shaped like `function raf(time) { lenis.raf(time); requestAnimationFrame(raf); }`. Pins work without a scroller proxy under Lenis, because Lenis scrolls the document body.

**Locomotive variant** — Locomotive scrolls an inner element, not `window`, so it needs a `scrollerProxy`:

```js
const locoScroll = new LocomotiveScroll({
  el: document.querySelector("[data-scroll-container]"),
  smooth: true,
});
locoScroll.on("scroll", ScrollTrigger.update);
ScrollTrigger.scrollerProxy("[data-scroll-container]", {
  scrollTop(value) {
    return arguments.length
      ? locoScroll.scrollTo(value, { duration: 0, disableLerp: true })
      : locoScroll.scroll.instance.scroll.y;
  },
  getBoundingClientRect() {
    return { top: 0, left: 0, width: innerWidth, height: innerHeight };
  },
  pinType: document.querySelector("[data-scroll-container]").style.transform
    ? "transform"
    : "fixed",
});
ScrollTrigger.addEventListener("refresh", () => locoScroll.update());
ScrollTrigger.refresh();
```

Every ScrollTrigger then needs `scroller: "[data-scroll-container]"`. Under Lenis, do not set a scroller proxy.

**Pins, refresh, resize:** on dynamic content or resize, call `ScrollTrigger.refresh()` after layout settles, plus `lenis.resize()` if container size changes. Elements that must not be smoothed (e.g. a modal) get `data-lenis-prevent`.

**Anchor links:** native `<a href="#section">` bypasses Lenis — an instant jump, then Lenis fights it. Route through Lenis instead: `lenis.scrollTo(id, { offset: 0 })` (accepts a selector, an element, or a number); a sticky header needs a negative offset, e.g. `lenis.scrollTo(targetEl, { offset: -80 })`.

**Reduced-motion gate:** if `matchMedia("(prefers-reduced-motion: reduce)").matches`, do not instantiate Lenis (or stop it). ScrollTrigger animations are defined normally and work with or without Lenis.

**Cleanup (SPA / React / route changes):** use a named `update` function, `gsap.ticker.remove(update)`, `lenis.destroy()`, and `ScrollTrigger.getAll().forEach(t => t.kill())` on unmount — otherwise stacked loops accumulate. Complete React integration uses `'use client'`, `gsap.registerPlugin(ScrollTrigger, useGSAP)`, and `useGSAP(() => { ... }, { scope: root })`; inside it, the reduced-motion check, the Lenis setup above, and e.g. `gsap.to('.panel', { xPercent: -100, ease: 'none', scrollTrigger: { trigger: '.panel', start: 'top top', end: '+=1500', scrub: true, pin: true } })`. A plain `useEffect` equivalent uses `gsap.context()` plus `ctx.revert()`.

**Debugging checklist (in order):** 1. A rogue `requestAnimationFrame` loop? Search for `requestAnimationFrame` near `lenis.raf`. 2. Unit conversion present? `lenis.raf(time * 1000)`. 3. `ScrollTrigger.update` subscribed via `lenis.on('scroll', ...)`. 4. `lagSmoothing(0)` set. 5. Markers on — if markers sit at the native scroll position but content moves with smoothed scroll, the update subscription or proxy is missing. 6. Pins jumping? No proxy under Lenis, correct `pinType`/`scroller` under Locomotive. 7. `ScrollTrigger.refresh()` after dynamic content, fonts, or images. 8. Nested scroll areas → `data-lenis-prevent`. 9. Cleanup on route change (ticker remove, destroy, kill triggers).

**Symptom → cause:** general jitter/stutter → a standalone rAF loop plus the ticker both driving Lenis; scroll stuck or barely moving → missing `* 1000`; markers offset → `ScrollTrigger.update` not bound; jitter only on heavy frames → `lagSmoothing(0)` not set; pins jump or break → proxy wrongly set under Lenis or wrong `pinType` under Locomotive; animations a frame behind → two loops out of order; anchor links jump then snap back → native `#hash` not routed via `lenis.scrollTo`; triggers fire at the wrong position → missing `refresh()`; worse after each route change → no cleanup; inner scroll container will not scroll → Lenis intercepting, add `data-lenis-prevent`.

### hero-timeline.js — the worked hero example (124 lines)

A complete, runnable GSAP hero entrance. Install with `npm i gsap @gsap/react`. Expected markup: `.hero` containing `.hero__eyebrow`, `h1.hero__title`, `.hero__sub`, `.hero__actions` (`.btn`, `.btn--ghost`), and `img.hero__art`. CSS prerequisite: `.hero__title .line { overflow: hidden; }` for the mask reveal.

Exact sequence in the exported `playHeroIntro(root = document)`:

- Reduced motion first: `matchMedia("(prefers-reduced-motion: reduce)")` → `gsap.set` everything to `autoAlpha: 1`, return a resolved promise, no animation.
- Otherwise wait for `document.fonts.ready`, then `new SplitText(titleEl, { type: "lines", linesClass: "line", autoSplit: true })` (GSAP 3.13+ re-splits on resize and font swap).
- Hidden start state to prevent a flash of unstyled content: `gsap.set` eyebrow/sub/actions/art to `autoAlpha: 0`, title to `autoAlpha: 1`.
- Master timeline, `defaults: { ease: "power3.out", duration: 0.8 }`, `onComplete: () => split.revert()` (restores clean DOM).
- `tl.from(".hero__eyebrow", { y: 16, autoAlpha: 0, duration: 0.5 })`
- `.from(split.lines, { yPercent: 110, stagger: 0.12, duration: 0.9, ease: "power4.out" }, "-=0.2")`
- `.from(".hero__sub", { y: 20, autoAlpha: 0 }, "-=0.6")`
- `.from(".hero__actions .btn", { y: 12, autoAlpha: 0, stagger: 0.1, duration: 0.5 }, "-=0.4")`
- `.from(".hero__art", { scale: 0.92, autoAlpha: 0, ease: "back.out(1.4)", duration: 1.1 }, "<0.1")`
- Returns the timeline; auto-runs on DOM ready when imported directly and `.hero` exists.

## 2. 60fps-animation — hitting 60/120fps

Rule: animate only `transform` and `opacity`. Everything else re-triggers layout or paint on every frame.

### Property cost table

| Property | Pipeline cost | Verdict |
|---|---|---|
| `transform` | Composite only | Cheap — animate freely |
| `opacity` | Composite only | Cheap — animate freely |
| `filter` | Paint (+ composite) | Expensive — avoid animating radius |
| `box-shadow` | Paint (large area) | Expensive — use a pseudo-element + opacity |
| `width`, `height` | Layout + Paint | Avoid — use scale / FLIP |
| `top`, `left`, `right`, `bottom` | Layout + Paint | Avoid — use translate |
| `margin`, `padding` | Layout + Paint | Avoid |
| `border-width` | Layout + Paint | Avoid |
| `color`, `background-color` | Paint | Acceptable in moderation |
| `background-position` | Paint | Prefer translate on a child |
| `clip-path` | Paint | Moderate — cheaper than filter |

### Cheap replacements

- `width` / `height` → animate `scaleX` / `scaleY`, and use FLIP for layout changes.
- `top` / `left` → animate `translate`.
- `box-shadow` → put the shadow on a `::after` pseudo-element and animate that element's `opacity`.
- `blur` → cross-fade two layers with `opacity`; never animate a blur radius.
- Height-auto animation: `interpolate-size: allow-keywords` or `calc-size()`, with the grid `0fr → 1fr` fallback.

### Batch reads and writes separately

Never read layout and write style in the same loop. Read all rects first, then mutate, then read again only if needed. Interleaved read/write forces a synchronous layout on every iteration — that is layout thrashing, and it is the usual cause of jank.

### Just-in-time will-change

`will-change` promotes an element to its own compositor layer, which costs memory. Apply it only on intent, and remove it when the motion ends:

```js
el.addEventListener("pointerenter", () => { el.style.willChange = "transform"; });
el.addEventListener("transitionend", () => { el.style.willChange = "auto"; });
```

Never set `will-change` on many elements at once (blanket use), and never leave it on.

### FLIP reorder — exact steps

1. **First:** read all rects before mutating — `const firsts = new Map(items.map(el => [el, el.getBoundingClientRect()]))`.
2. **Mutate** (e.g. sort or reinsert children).
3. **Last:** read each new rect.
4. **Invert:** `dx = first.left - last.left`, `dy = first.top - last.top`; if either is non-zero, `el.animate([{ transform: `translate(${dx}px, ${dy}px)` }, { transform: 'none' }], { duration: 300, easing: 'cubic-bezier(0.2,0,0,1)' })`.

Reading every rect before mutating and using the compositor `animate()` keeps even a 50-item reorder smooth.

### Grid accordion (height without JS measurement)

Markup: `<button class="acc-trigger" aria-expanded="false">` plus `<div class="acc-wrap"><div class="acc-content">`. CSS: `.acc-wrap { display: grid; grid-template-rows: 0fr; transition: grid-template-rows 280ms cubic-bezier(0.2,0,0,1); }`, `.acc-wrap.open { grid-template-rows: 1fr; }`, `.acc-content { overflow: hidden; min-height: 0; }`. JS: a click toggles `.open` and sets `aria-expanded`. Under reduced motion: `.acc-wrap { transition: none; }`.

### Parallax without scroll jank

Drive parallax with `transform: translate3d()` inside a single `requestAnimationFrame` loop that reads `scrollY` once per frame — never read layout per element per frame. Exact shape: a `ticking` flag, `addEventListener('scroll', …, { passive: true })`, inside the frame `const y = window.scrollY` (single read), then writes only: `l.style.transform = `translate3d(0, ${y * (0.1 * (i + 1))}px, 0)`` per layer. `{ passive: true }` lets the browser scroll without waiting on the handler.

### Profiling checklist

1. DevTools → Performance, record while the animation runs.
2. Inspect flame-chart frames: purple "Layout" or green "Paint" bars on every frame mean the animation still hits layout/paint — find the offending property. Only "Composite Layers" / GPU work per frame is success.
3. Rendering tab: Paint flashing — green flashes show repainted regions; a good transform/opacity animation flashes nothing. Layer borders — confirm which elements are on their own compositor layer, and watch for too many from over-using `will-change`. Frame Rendering Stats / FPS meter — confirm stable 60/120fps.
4. Layers panel — layer count and memory; excessive layers indicate `will-change` overuse.

### Reduced-motion gate

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.001ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.001ms !important;
    scroll-behavior: auto !important;
  }
}
```

JS: `const reduce = matchMedia('(prefers-reduced-motion: reduce)').matches;` and skip or shorten when true.

## 3. page-transition-animation — enter/exit page transitions

Scope: Next.js App Router, with Framer Motion `AnimatePresence` (the exit-never-fires fix), or the View Transitions API as an alternative. This skill is framework-specific; the transferable rules are the durations and the reduced-motion rule below.

### The exit fix — three conditions

An exit animation needs all three, or it never plays:

1. The wrapper must not itself unmount.
2. The key must change on navigation (e.g. `key={pathname}`).
3. The old content must still be present during the exit (a frozen router).

### App Router structure

- `template.tsx` remounts on every navigation (so enter animations replay); `layout.tsx` does not.
- Duration **0.2–0.4s**. Enter with ease-out, exit with ease-in.
- Under reduced motion, a transition becomes a plain crossfade.

### Worked examples — folder layout and variants

Working folder layout: `app/layout.tsx` is the persistent shell (html/body, providers); `app/template.tsx` remounts per route and hosts `AnimatePresence`; `app/page-transition.tsx` is the motion wrapper with enter/exit variants; `app/frozen-router.tsx` holds the FrozenRouter (a snapshot of the LayoutRouterContext); plus `page.tsx`, `about/page.tsx`, and `globals.css`.

**Directional slide transitions.** Track direction by comparing route depth or a route-order map, then feed it to the variants. With an order list such as `['/', '/about', '/work', '/contact']`, direction is +1 when the new route is later in the list and −1 otherwise. The variants: initial `{ opacity: 0, x: 40 * dir }`, animate `{ opacity: 1, x: 0 }`, exit `{ opacity: 0, x: -40 * dir }`, with `transition: { duration: 0.3, ease: [0.22, 1, 0.36, 1] }` and `custom={dir}` on the motion element.

**Crossfade variant (no `mode="wait"`).** Omit `mode="wait"` so the old and new pages overlap instead of sequencing. Stack them absolutely to avoid a layout jump: put both in a one-cell grid parent (`display: grid`, each child `gridArea: '1 / 1'`), use `<AnimatePresence initial={false}>`, key the motion element by pathname, and animate opacity 0 → 1 → 0 with `transition: { duration: 0.35 }`, wrapping the children in the FrozenRouter.

**Shared-element transition (View Transitions API).** Give the same logical element the same `view-transition-name` on both pages (e.g. `cover-${id}` on a cover image); the browser morphs it between positions. Style the root pseudo-elements with `::view-transition-old(root), ::view-transition-new(root) { animation-duration: 0.3s; }` — the named element then animates automatically. With the `next-view-transitions` package, use its `<Link>` and the morph happens on navigation. Each `view-transition-name` must be unique on the page at a time.

**loading.tsx + transitions.** `loading.tsx` shows an instant Suspense fallback during server work. To animate it, make the fallback a motion component (e.g. a fading "Loading…" element); it mounts and unmounts inside the same template-driven AnimatePresence flow.

**Reduced motion.** Gate with the reduced-motion hook: `initial={reduce ? false : { opacity: 0, y: 12 }}`, `animate={{ opacity: 1, y: 0 }}`, `exit={reduce ? { opacity: 1 } : { opacity: 0, y: -12 }}`, `transition={{ duration: reduce ? 0 : 0.3 }}`. For the View Transitions API, gate with CSS: under `prefers-reduced-motion: reduce`, set `animation: none` on `::view-transition-old(root)` and `::view-transition-new(root)`.

**FrozenRouter import note across versions.** The internal context import has shifted across Next versions; the common path is `next/dist/shared/lib/app-router-context.shared-runtime` (`LayoutRouterContext`). If an upgrade breaks the import, search `node_modules/next/dist/shared/lib/` for `app-router-context` and update the path — and pin awareness of this in any upgrade checklist, because it is an internal API.

**Framer Motion vs View Transitions — decision table.** Browser support: broad for Framer Motion (a JS library), uneven for View Transitions (needs a fallback). Orchestration and stagger: excellent in Framer Motion, limited in View Transitions. Interruptible exits: yes in Framer Motion, limited in View Transitions. Shared-element morph: manual (`layoutId`) in Framer Motion, native and simple in View Transitions. Bundle cost: adds a library vs minimal/native. Setup complexity: medium (FrozenRouter) vs low (`next-view-transitions`).

## 4. accessible-animation — tiered reduced-motion handling

Treat `prefers-reduced-motion: reduce` as tiered degradation, not as removing all motion.

### The three tiers

| Tier | What to do | Applies to |
|---|---|---|
| **Tier 1 — remove** | No animation at all | Parallax, large slide/scale entrances, 3D spin, auto-playing carousels/marquees, smooth-scroll hijacking (Lenis/Locomotive), pinned scenes, motion paths |
| **Tier 2 — soften** | Replace with an opacity fade of **≤200ms** | Entrances, hovers, transitions that aid orientation (e.g. a 600ms slide becomes a 150ms cross-fade) |
| **Tier 3 — always keep** | Keep as-is | Opacity fades, colour transitions, focus rings, loading indicators |

### CSS rules

Use `0.01ms`, not `0s`, so `transitionend` still fires:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

### JS rules

- `matchMedia("(prefers-reduced-motion: reduce)")` plus a live `change` listener, so a preference change mid-session is honoured.
- GSAP: `gsap.matchMedia()` to gate animation definitions.
- Lenis: do not instantiate it at all under reduced motion.
- A scroll-driven scene that becomes a static layout under reduced motion is correct. One that becomes unreadable is a defect.

### WCAG rules

- **WCAG 2.3.3 (AAA):** no large-scale motion without a reduced-motion path.
- **WCAG 2.2.2 Pause/Stop/Hide:** autoplay longer than 5 seconds must have a pause control.
### Detailed patterns

**Reusable motion controller.** One helper picks a "full" or "reduced" variant and stays live-reactive: it wraps `window.matchMedia('(prefers-reduced-motion: reduce)')`, keeps a set of listener functions, fires them on the media query's `change` event, and exposes `reduced` (the current match), `subscribe(fn)` (calls the function immediately with the current value and returns an unsubscribe function), and `pick({ full, reduced })` (returns the reduced variant when the query matches). Example: full `{ translateY: ['40px', '0'], opacity: [0, 1], duration: 500 }` vs reduced `{ opacity: [0, 1], duration: 150 }`.

**GSAP full matchMedia with teardown.** `gsap.matchMedia()` automatically reverts (kills tweens, restores inline styles) when a condition stops matching, so toggling the OS setting cleans up correctly. Define two conditions — `motionOK: '(prefers-reduced-motion: no-preference)'` and `motionReduce: '(prefers-reduced-motion: reduce)'` — and branch inside: under `motionOK`, run Tier 1 parallax (e.g. `yPercent: -30`, `ease: 'none'`, scrubbed) and card entrances (`y: 60, opacity: 0, stagger: 0.1`); under reduced, no parallax at all and cards cross-fade in place (`opacity: 0, duration: 0.15, stagger: 0.03`). The callback may return a cleanup function, and `mm.revert()` tears everything down (e.g. on an SPA route change).

**Framer Motion app-wide reduction.** Wrap the app once at the root in `<MotionConfig reducedMotion="user">` — every descendant motion component then automatically drops transform and layout animations while keeping opacity. For per-component control, use the `useReducedMotion` hook and choose variants: reduced `{ hidden: { opacity: 0 }, show: { opacity: 1, transition: { duration: 0.15 } } }` vs full `{ hidden: { opacity: 0, scale: 0.9 }, show: { opacity: 1, scale: 1, transition: { duration: 0.8 } } }`.

**Lenis start/stop on live toggle.** Lenis hijacks scroll (Tier 1), so destroy it when reduced motion turns on and recreate it when it turns off. Keep a `lenis` reference and a `requestAnimationFrame` id; starting creates `new Lenis({ smoothWheel: true })` and a loop that calls `lenis.raf(t)`; stopping cancels the frame, calls `lenis.destroy()`, clears the reference, and restores native scroll by removing the `scroll-behavior` property from the document element. A `sync()` function reads the media query and starts or stops accordingly, runs once at load, and is wired to the query's `change` event.

**Auto-carousel / marquee with a pause control (WCAG 2.2.2).** Auto-playing motion longer than 5 seconds needs a pause/stop control regardless of the media query; reduced-motion users get it stopped by default and everyone gets the control. Structure: a wrapper with `data-playing="true"`, a toggle button with `aria-pressed="false"` reading "Pause", and a track element. CSS: the track animates `scroll-left 20s linear infinite` (keyframe `to { transform: translateX(-50%); }`); when `data-playing="false"` the track's `animation-play-state` is `paused`; under `prefers-reduced-motion: reduce` the track is paused by default. JS: if the OS setting is reduced, set `data-playing` to `"false"`, the button text to "Play", and `aria-pressed` to `"true"`; on click, flip the playing state, the button text, and `aria-pressed` together.

**Tier classification audit checklist.** For each animation in the codebase, ask in order: (1) Is it essential to meaning (e.g. a progress bar, a diagram step)? → Tier 3, keep. (2) Does a large area move, scale, spin, or imply depth or self-motion (parallax, zoom hero, slide-over)? → Tier 1, remove under reduce. (3) Is it a small entrance with displacement (pop-in, slide-up)? → Tier 2, replace displacement with a ≤200ms opacity fade. (4) Is it only opacity, colour, or focus? → Tier 3, keep (shorten if longer than 300ms). (5) Does it auto-play for more than 5s (carousel, marquee, looping video background)? → Add a pause control (2.2.2) on top of any tier handling.

**Testing.** macOS: System Settings → Accessibility → Display → Reduce motion. Windows 11: Settings → Accessibility → Visual effects → Animation effects (off). Chrome DevTools: Rendering panel → "Emulate CSS media feature prefers-reduced-motion". Verify the `change` listener by toggling the OS setting with the page open and confirming motion stops without a reload. Confirm that `transitionend` / `animationend`-dependent flows still complete (the `0.01ms` rule).

## 5. micro-interaction — small functional motion

Motion for feedback, not decoration: hover/press feedback, toggles, toasts, drawers, and list/layout motion, with Framer Motion and CSS.

### Rules and exact values

- Duration **100–250ms**. Longer than about 400ms feels laggy.
- Animate only `transform` / `opacity`. Never `width`, `height`, `top`, or `left`.
- Press: `whileTap scale: 0.96`, spring stiffness **400**, damping **30**.
- Entrance easing: `cubic-bezier(0.16, 1, 0.3, 1)`.
- Overshoot easing: `cubic-bezier(0.34, 1.56, 0.64, 1)`.
- State changes (loading → success → error) are one continuous morph of the same element — keep it mounted; do not swap elements.
- Pure CSS: `@starting-style` for enter transitions, `transition-behavior: allow-discrete` for discrete properties, `interpolate-size: allow-keywords` for height animation, with the grid `0fr → 1fr` fallback.

### CSS recipes

Modern CSS handles most UI motion with zero JavaScript, including enter/exit and `display` toggles. Baseline-available in current Chrome, Edge, Safari, and Firefox (verify `@starting-style` and `allow-discrete` for your support floor; degrade to instant show/hide otherwise).

- **Enter animation on first render — `@starting-style`.** It supplies the values an element transitions *from* the first time it renders (or becomes shown). Without it there is no previous state to transition from, so newly inserted elements snap in. Example: a menu at `opacity: 1; transform: translateY(0)` with `transition: opacity 0.2s ease, transform 0.2s ease`, and an `@starting-style` block setting `opacity: 0; transform: translateY(-8px)`.
- **Animating to/from `display: none` — `transition-behavior: allow-discrete`.** `display` and `content-visibility` are discrete properties that normally flip instantly, killing exit animations. `allow-discrete` lets them flip at the correct moment (kept visible during the exit, swapped at the end). Example: a drawer with `transition: transform 0.25s ease, opacity 0.25s ease, display 0.25s allow-discrete`; its closed state (`[hidden]`) is `opacity: 0; transform: translateX(100%); display: none`; an `@starting-style` block for the open state starts at `opacity: 0; transform: translateX(100%)`. Shorthand alternative: `transition-behavior: allow-discrete;` applies to all discrete properties in the transition list.
- **Popover / dialog exit animation (top layer).** Native `popover` and `<dialog>` live in the top layer via the `overlay` property, which is also discrete — animate it too: `[popover] { opacity: 0; transform: scale(0.95); transition: opacity 0.2s, transform 0.2s, overlay 0.2s allow-discrete, display 0.2s allow-discrete; }`, `[popover]:popover-open { opacity: 1; transform: scale(1); }`, with a matching `@starting-style`. This gives a fully CSS-driven open *and* close animation for popovers with no JS.
- **Press / hover / focus feedback.** Button transition: `transform 0.12s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.2s ease`; hover `translateY(-1px)` with `box-shadow: 0 4px 12px rgba(0,0,0,.15)`; active `translateY(0) scale(0.97)` with `transition-duration: 0.06s` for a snappy press; `:focus-visible` outline `2px solid #3b82f6` with `outline-offset: 2px`. Use `:focus-visible` (not `:focus`) so keyboard users get a ring but mouse clicks do not.
- **Animated toggle / switch.** Track 44×24px, `border-radius: 999px`, background `#cbd5e1` → `#22c55e` when `aria-checked="true"`, `transition: background 0.2s ease`. Knob: 20px circle, white, `transform: translateX(2px)` → `translateX(22px)` when checked, `transition: transform 0.22s cubic-bezier(0.34, 1.56, 0.64, 1)` — the overshoot gives the knob a satisfying snap.
- **Loading spinner and pulse.** Spinner: `@keyframes spin { to { transform: rotate(360deg); } }`, `.spinner { animation: spin 0.8s linear infinite; }`. Skeleton: pulse keyframes between opacity 1 and 0.5, `animation: pulse 1.5s ease-in-out infinite`.
- **Animatable custom properties with `@property`.** Plain CSS variables animate discretely; registering them with `@property` gives them a type so they interpolate smoothly, enabling gradient angles, number counters, and themed motion. Example: `@property --angle { syntax: "<angle>"; inherits: false; initial-value: 0deg; }`, a conic-gradient border using `from var(--angle)`, `transition: --angle 0.4s ease`, hover setting `--angle: 360deg`.
- **Accordion height (modern: `interpolate-size`).** Animating `height: auto` historically required JS measurement. With `interpolate-size: allow-keywords` on `:root`, transitions to and from intrinsic sizes work: panel `height: 0; overflow: hidden; transition: height 0.3s ease`, and `height: auto` when open. Fallback for unsupported browsers: animate `grid-template-rows: 0fr → 1fr` on a wrapper.
- **Reduced motion (always include).** The `0.01ms` media-query block (see §2), then selectively re-enable essential, low-motion feedback (e.g. opacity-only fades) inside the same query if needed. The principle: never remove feedback entirely, just remove large or spatial motion.

### Framer Motion recipes

Import from `motion/react` (v11+). All examples are React + Framer Motion.

- **Variants and staggered children.** Variants are named animation states a parent can propagate to children, enabling orchestration like staggering without per-child timing math. Example: a list variant `hidden: { opacity: 0 }` / `show: { opacity: 1, transition: { staggerChildren: 0.06, delayChildren: 0.1 } }`, and an item variant `hidden: { opacity: 0, y: 12 }` / `show: { opacity: 1, y: 0, transition: { type: "spring", stiffness: 500, damping: 30 } }`. `staggerDirection: -1` staggers from last to first; `when: "beforeChildren"` / `"afterChildren"` sequences the parent against the children.
- **AnimatePresence modes.** Default (`"sync"`): incoming and outgoing animate simultaneously. `"wait"`: finish the exit before the enter (single-element swaps like tabs or pages). `"popLayout"`: exiting items are popped out of the layout flow so siblings re-flow immediately (toast stacks, removing list items); children must be capable of `layout`. Require a unique, stable `key` on each child. To suppress the enter animation on first render, set `<AnimatePresence initial={false}>`.
- **Toast stack (`popLayout` + `layout`).** Each toast is a `motion.div` with `layout`, `initial={{ opacity: 0, y: 24, scale: 0.9 }}`, `animate={{ opacity: 1, y: 0, scale: 1 }}`, `exit={{ opacity: 0, scale: 0.9, transition: { duration: 0.15 } }}`, `transition={{ type: "spring", stiffness: 500, damping: 40 }}`. The `layout` prop makes the remaining toasts slide up smoothly when one is dismissed.
- **Magic-move / shared-element layout.** Give the thumbnail and the lightbox image the same `layoutId` (e.g. `photo-${id}`); the matching id makes the thumbnail visually fly to the lightbox and back.
- **Drag-to-reorder list.** `Reorder` handles pointer drag, axis locking, and live reordering with layout animation built in: `<Reorder.Group axis="y" values={items} onReorder={setItems}>` with `<Reorder.Item>` children; `whileDrag={{ scale: 1.03, boxShadow: "0 8px 24px rgba(0,0,0,.18)" }}`. For a dedicated drag handle, use `useDragControls`: set `dragListener={false}` and `dragControls={controls}` on the item, and start the drag from the handle's `onPointerDown`.
- **Drag with constraints and elastic.** Constrain dragging to a referenced bounds element with `drag` + `dragConstraints={ref}`; `dragElastic` (0–1) controls how far past the constraints it can be pulled; `dragTransition={{ bounceStiffness: 600, bounceDamping: 20 }}`; `dragSnapToOrigin` returns it on release.
- **Gesture composition (like button).** Combine `whileTap={{ scale: 0.85 }}` with an inner element animated by state: when liked, `animate={{ scale: [1, 1.4, 1], color: "#ef4444" }}` vs `{ scale: 1, color: "#9ca3af" }` with `transition={{ duration: 0.35, ease: "easeOut" }}`. Arrays of values are keyframes; control their spacing with `times: [0, 0.6, 1]`.
- **Respecting reduced motion.** Use the `useReducedMotion` hook: `initial={reduce ? false : { opacity: 0, y: 12 }}` with `animate={{ opacity: 1, y: 0 }}`. Wrap an app in `<MotionConfig reducedMotion="user">` to globally strip transform and layout animations for users who prefer reduced motion while keeping opacity.
- **Performance notes.** Prefer `transform`/`opacity`; Framer Motion already uses transforms for `x`/`y`/`scale`/`rotate`. For frequently updated values (cursor follow, scroll), use `useMotionValue` + `useSpring` instead of React state to avoid re-renders. `layout` is powerful but measure-heavy — avoid putting it on hundreds of simultaneously animating nodes.

## 6. glassmorphism — frosted glass and Liquid Glass

Frosted-glass UI (backdrop-filter panels, edge highlights, refraction, animated specular sweeps), including Apple's "Liquid Glass" variant. Reduced-transparency fallbacks are part of the skill.

### Rules and exact values

- **Frost tiers:** light blur **8–12px**; heavy modal blur **24–40px**.
- Fill alpha **0.08–0.18**, plus a hairline edge and layered shadow.
- Liquid Glass uses `feDisplacementMap` + `feTurbulence` (SVG filters).
- Glass only reads as glass over a **busy backdrop** — over a flat colour there is nothing to blur.
- `backdrop-filter` is expensive: about a dozen glass panels can drop scroll FPS. Never nest glass panels, and never animate blur radius.
- `prefers-reduced-transparency: reduce` → replace glass with a solid panel.
- Text contrast must be **≥ 4.5:1** measured against the brightest backdrop the glass can sit over, not against the panel colour.

### Glass recipes

All recipes are standalone CSS plus optional inline SVG — no build step.

**1. The base glass card.** Four ingredients make believable glass: blur (frost), translucency (you see through it), an edge highlight (light catches the rim), and a layered shadow (it floats) — plus a touch of `saturate()` so the backdrop reads vivid through the frost. The base recipe: `background: rgba(255, 255, 255, 0.12)`; `backdrop-filter: blur(16px) saturate(160%)` with the `-webkit-` prefix (Safari still needs it); `border-radius: 20px`; a hairline border `1px solid rgba(255, 255, 255, 0.25)` slightly brighter than the fill; and a three-part shadow — ambient drop `0 8px 32px rgba(0, 0, 0, 0.25)`, a top inner highlight `inset 0 1px 0 rgba(255, 255, 255, 0.35)`, and a bottom inner shade `inset 0 -1px 0 rgba(0, 0, 0, 0.12)`. Tuning by tier: light frost (UI chrome over content) `blur(8–12px)`, alpha `0.08–0.14`; heavy frost (modal scrim, login card) `blur(24–40px)`, alpha `0.10–0.18`; dark glass swaps the fill to `rgba(0,0,0,0.3)` and softens the top highlight. `backdrop-filter` only has anything to blur if there is content *behind* the element — it must overlap a busy background (image, gradient, video); on a flat colour it looks like a plain translucent box.

**2. The specular edge highlight (the rim of light).** A single border is flat; real glass catches a bright sweep along the top-left edge and falls off. Layer a soft highlight via a pseudo-element with a masked border: the panel gets `position: relative` and `isolation: isolate` (keeps the highlight blend local); `::before` is absolutely positioned over the whole panel with `border-radius: inherit`, `padding: 1px` (the border thickness), a `linear-gradient(135deg, rgba(255,255,255,0.7), transparent 40%, transparent 60%, rgba(255,255,255,0.25))` background, and a mask that shows only the 1px ring and punches out the interior (`-webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0); -webkit-mask-composite: xor; mask-composite: exclude; pointer-events: none`). The result is a lit top-left corner and a dim bottom-right — the cue the brain reads as curved glass under a light.

**3. Kill banding with grain.** Heavy `blur()` over a smooth gradient produces visible colour banding (stepped contour lines). A faint noise overlay dithers it away: a `::after` pseudo-element covering the panel (`border-radius: inherit`, `pointer-events: none`, `opacity: 0.04`, `mix-blend-mode: overlay`) whose background is an inline SVG `feTurbulence` noise tile (fractal noise, base frequency 0.9, 2 octaves, 120×120 tile, embedded as a data URI — no asset file). Keep opacity at or below 0.06, or it reads as texture rather than dither.

**4. Motion — animate the glass on hover, enter, and scroll.** Animate the *qualities* of the glass, not its geometry: frost deepening and the highlight brightening on hover reads as the panel leaning into the light. Hover transition (0.4s): `backdrop-filter` from `blur(16px) saturate(160%)` to `blur(24px) saturate(180%)`, background from `rgba(255,255,255,0.12)` to `0.18`, `transform: translateY(-4px)` with `cubic-bezier(0.16, 1, 0.3, 1)`, and a deeper shadow (`0 16px 48px rgba(0,0,0,0.3)` plus a stronger top inset). Caveat: animating `backdrop-filter` itself is the most expensive part — the backdrop is re-sampled and re-blurred every frame. If hover feels janky, animate only `transform` + `box-shadow` + `background` (cheaper) and snap the blur, or keep the blur change small. Entrance (frost resolving in) reads beautifully with `@starting-style`: a `[data-enter]` glass panel transitions `opacity 0.5s ease, backdrop-filter 0.6s ease, transform 0.5s ease` from `opacity: 0; backdrop-filter: blur(0px) saturate(100%); transform: translateY(16px) scale(0.98)`. Specular sweep — a moving glint across the surface on hover or as an ambient loop: a `.sweep` child (absolute, full size, `overflow: hidden`, `pointer-events: none`) whose `::before` is a 50%-wide band at `left: -60%` with a `linear-gradient(105deg, transparent, rgba(255,255,255,0.35), transparent)`, `skewX(-15deg)`, animated by `@keyframes sweep { 0%,100% { left: -60%; } 50% { left: 110%; } }` running `4s ease-in-out infinite`.

**5. Liquid glass — SVG refraction.** Apple-style liquid glass bends the background as if seen through a thick, wobbling lens. Drive a `feDisplacementMap` from animated `feTurbulence` and apply it via `filter` (note: `filter`, not `backdrop-filter` — it distorts the element's own rendered content; layer it over a `backdrop-filter` frost for the full effect). The filter: an SVG `<filter id="liquid-glass">` with `<feTurbulence type="fractalNoise" baseFrequency="0.008 0.012" numOctaves="2" seed="3">` whose `baseFrequency` is animated (`dur="18s"`, values `0.008 0.012; 0.012 0.008; 0.008 0.012`, indefinite repeat) so the refraction slowly churns, and `<feDisplacementMap in="SourceGraphic" in2="noise" scale="22" xChannelSelector="R" yChannelSelector="G"/>`. Applied as `.liquid { backdrop-filter: blur(6px) saturate(150%); filter: url(#liquid-glass); }`. Knobs: `scale` on the displacement map is the refraction strength — 8–14 is a subtle ripple, 20–30 a pronounced lens, over 40 molten. Lower `baseFrequency` means larger, slower waves (more liquid); higher means tight, busy ripples. Animate `baseFrequency` or `scale` for a living surface, keeping the duration long (12–20s) so it breathes rather than shimmers. Cost warning: SVG displacement filters are heavy and force off-GPU paths in some browsers — use on **one** hero element, not a grid of cards; test on a mid-range laptop and drop to plain `backdrop-filter` if frames stutter.

**6. Performance — backdrop-filter is expensive.** Each `backdrop-filter` element re-samples and blurs everything behind it, so limit the count — about a dozen glass cards on screen will tank scroll FPS. Promote heavy glass to its own compositor layer with `transform: translateZ(0)` or `will-change: transform` (and remove `will-change` after the animation; leaving it on wastes memory). Avoid stacking `backdrop-filter` elements over each other — nested blur re-blurs the blur, which is quadratic cost. Prefer animating `transform` / `opacity` / `box-shadow` over animating the blur radius; if blur must animate, keep the radius delta small. Big blur radii (over 40px) over large areas are the single worst case — cap the radius and the panel size.

**7. Accessibility — non-negotiable.** Glass is decorative; the content on it must stay legible and the effect must be defeatable. Honour reduced transparency and reduced motion by falling back to a solid, opaque panel: under `prefers-reduced-transparency: reduce`, the glass gets `background: #1a1a2e`, `backdrop-filter: none` (plus the `-webkit-` prefix), a softer border, and its grain `::after` is hidden; under `prefers-reduced-motion: reduce`, the glass and its sweep get `transition: none; animation: none`, and liquid glass gets `filter: none` to stop the churning refraction. Contrast over busy backgrounds: translucent panels over photos can drop text below WCAG contrast, so put a contrast floor *under* the text (a semi-opaque scrim or a darkening gradient inside the panel), add `text-shadow: 0 1px 2px rgba(0,0,0,0.4)` to body text on glass, and target ≥ 4.5:1 for body text and ≥ 3:1 for large text, verified against the *brightest* region of the backdrop, not the average. Feature fallback for browsers without `backdrop-filter`: `@supports not (backdrop-filter: blur(1px)) { .glass { background: rgba(30, 30, 50, 0.85); } }`.

**8. Standalone freeze harness.** Glass demos verify by *state* (rest / hover / enter) and *time* (the sweep and refraction loop), so wire both for deterministic screenshots: read `?state=` from the URL and set it as a `data-state` attribute on the document element (`?state=hover` forces the hover look, driven by CSS such as `:root[data-state="hover"] .glass { ... }`); read `?t=` and freeze CSS animations at that many seconds by setting every animation's `currentTime` to `t * 1000` and pausing it, and pin the SVG SMIL refraction frame too with `pauseAnimations()` and `setCurrentTime(t)` on the SVG. Signal readiness with `window.__ready = true`.

## 7. svg-animation — stroke, morph, and motion along a path

Crisp, lightweight, infinitely scalable vector motion for icons, illustrations, logos, and data marks. Three drivers: CSS (declarative, simple), SMIL (`<animate>` inside the SVG), and JS/GSAP/Web Animations (control).

### Rules and exact values

- **Stroke draw-on:** set `stroke-dasharray` to the path length and animate `stroke-dashoffset` from the length to 0. Use `pathLength="1"` to normalize any path to length 1, then animate the dasharray from 1 to 0 without measuring.
- **Morph:** the two paths need the same number and type of `d` commands. When they do not match, use GSAP MorphSVG (free from GSAP 3.12) or Flubber to interpolate.
- **Motion along a path:** GSAP MotionPath, CSS `offset-path`, or SMIL `<animateMotion>`.
- Use inline SVG in the DOM, not `<img>` — animation needs access to the SVG elements. Keep the `viewBox`. When optimizing with SVGO, be careful with `viewBox` removal and `cleanupIds`.
- Draw-on works on strokes, not fills.

### SVG technique details

**1. Stroke draw-on — the math.** `stroke-dasharray` defines a dash pattern and `stroke-dashoffset` shifts where the pattern starts. Set the dash equal to the whole path length and offset it by that same length, and the visible dash is pushed entirely off the path (invisible); animating the offset to 0 slides the dash into view, revealing the stroke progressively. The visible fraction is `1 - (dashoffset / pathLength)`: offset equal to the length means 0% drawn, offset 0 means 100% drawn, and offset half the length means 50% drawn — useful for scroll mapping as `offset = length * (1 - progress)`. `getTotalLength()` gotchas: it measures the path's own coordinate system, ignoring CSS transforms and scaling (which is what you want for dasharray); it only works on geometry elements (`path`, `line`, `polyline`, `polygon`, `circle`, `ellipse`, `rect`) — for `<text>` draw-on, convert the text to paths first; browsers can clip the last sub-pixel, so pad slightly (`len + 1`) if the end never fully closes; compound paths (multiple `M` subpaths in one `d`) draw all subpaths simultaneously, so split them into separate `<path>` elements with staggered `animation-delay` for sequential drawing. Set the dash and offset from JS (`path.style.strokeDasharray = len; path.style.strokeDashoffset = len;`), then in the next animation frame set a transition (`stroke-dashoffset 1.6s ease`) and the offset to `0`, so the transition has a start value. No-JS normalization with `pathLength`: `pathLength="1"` tells the browser to treat the path's length as exactly 1 regardless of real geometry, so dash math becomes unit-free (`stroke-dasharray: 1; stroke-dashoffset: 1; animation: draw 1.4s ease forwards` with `@keyframes draw { to { stroke-dashoffset: 0; } }`); use `pathLength="100"` if you prefer thinking in percentages. This is the cleanest pure-CSS draw-on and avoids hardcoded measured lengths that break when the path is edited. Scroll-driven draw-on without a library: set the dasharray to the measured length once, then on scroll (passive listener) set `stroke-dashoffset = len * (1 - p)` where `p` is the clamped scroll progress 0–1.

**2. Morphing.** Naive morphs break because path interpolation walks the `d` command lists of both shapes in lockstep: if shape A has 4 cubic curves and shape B has 7, or A uses `L` where B uses `C`, the animator either refuses or produces garbage. Fixes: match the commands by hand, or use a library that resamples. GSAP MorphSVG (best for arbitrary shapes): register the plugin, convert any shape to a path with `MorphSVGPlugin.convertToPath("#circ, #star")`, then tween with `morphSVG: { shape: "#star", shapeIndex: "auto", type: "rotational" }` (duration 0.9, `power2.inOut`); `shapeIndex` rotates the starting-point mapping to minimize twisting (`"auto"` lets GSAP pick, or pass a number to tune); `type: "rotational"` interpolates angles and lengths instead of raw coordinates, usually smoother for organic morphs; `map: "size" | "position" | "complexity"` changes how sub-paths in compound shapes are matched. Flubber (standalone, framework-friendly): `interpolate(pathA, pathB, { maxSegmentLength: 2 })` for one-to-one shapes, and `separate(oneShape, [shape1, shape2, shape3], { single: true })` for splitting one shape into many (or vice versa); drive the returned function with any tween or `requestAnimationFrame`, or inside Framer Motion via `useMotionValue` + `useTransform` feeding a `motion.path`'s `d`. Use Flubber when GSAP cannot be added or React-native value plumbing is needed; use MorphSVG for the highest-quality mapping and convenience. Hand-authored icon toggle (hamburger ↔ close) with no morph library: when you control both shapes, give them identical structure and animate transforms instead of `d` — three horizontal lines (y 6, 12, 18) that, when open, move the top line down 6px and rotate 45°, hide the middle line (opacity 0), and move the bottom line up 6px and rotate −45°, over 0.25s. `transform-box: fill-box` makes `transform-origin: center` resolve to the element's own bounding box — essential for SVG rotation; without it the origin is the SVG viewport origin.

**3. Motion along a path — details.** GSAP MotionPath: `gsap.to("#dot", { duration: 5, repeat: -1, ease: "none", motionPath: { path: "#route", align: "#route", alignOrigin: [0.5, 0.5], autoRotate: true, start: 0, end: 1 } })` — `align` makes coordinates relative to the path element, `alignOrigin: [0.5, 0.5]` pins the object's centre to the path, `autoRotate: true` faces the direction of travel (or pass a number to add a constant offset angle), and `start`/`end` animate a sub-segment (e.g. 0.2–0.8). Convert a series of points into a smooth path with `MotionPathPlugin.convertToPath(...)`, or pass an array of points as `motionPath` and GSAP draws a curve through them. CSS `offset-path` (declarative, modern): `offset-path: path("M10,80 C40,10 120,10 150,80")` with `offset-rotate: auto` and an animation driving `offset-distance` from 0 to 100% (e.g. `travel 3s linear infinite`); newer syntax also accepts `offset-path: url(#route)` referencing a `<path>` id, and shapes like `ray()`. Good support in evergreen browsers, no JS needed. SMIL `<animateMotion>`: self-contained inside the SVG — use `rotate="auto"` and `<mpath href="#id"/>`; best for portable icon assets where no external CSS or JS is wanted, and avoided when scroll-sync or broad legacy support is needed.

**4. SMIL vs CSS vs JS — tradeoffs.** Bundle cost: none for SMIL (inline) and CSS, a library for JS (GSAP). Works in `<img>` SVG: yes for SMIL, yes (internal) for CSS, no for JS. Reach (legacy IE/Edge): no for SMIL, partial for CSS, yes for JS. Scroll/scrub sync: hard for SMIL and CSS, easy for JS. Morphing mismatched paths: no for SMIL and CSS, yes for JS (MorphSVG/Flubber). Timeline orchestration: limited for SMIL and CSS, full for JS. Animating `d`, gradients, and filters: yes for SMIL, partial for CSS, yes for JS. Default: CSS for simple declarative effects, GSAP for anything coordinated, scrubbable, or morphing, SMIL only for portable self-animating assets in evergreen targets.

**5. SVGO config tuned for animation.** Aggressive SVGO defaults strip the very things you animate, so use a config like: `multipass: true`, with `preset-default` overrides — `removeViewBox: false` (keep responsive scaling), `cleanupIds: false` (do not rename ids referenced by CSS, JS, SMIL, or gradients), `mergePaths: false` (keep sub-paths separate for staggered draw-on), `convertShapeToPath: false` (keep `<circle>`/`<rect>` if SMIL or CSS targets them), `removeHiddenElems: false` (keep elements you toggle visible via animation), `inlineStyles: false` (preserve class hooks) — plus `removeDimensions` (drop width/height, keep the viewBox for fluid scaling) and `prefixIds` (namespace ids when inlining many SVGs to avoid collisions). If multiple inlined SVGs share gradient or filter ids, id collisions make the *last* definition win for everyone — `prefixIds` (or unique authoring) prevents this classic bug.

**6. Reduced motion.** Under `prefers-reduced-motion: reduce`, set `.path { animation: none; stroke-dashoffset: 0; }` so the final drawn state shows instantly. For looping decorative SVG (spinners, ambient gradients), pause or hide them under reduced motion; for functional icon toggles, keep the state change but drop the easing duration.

## 8. lottie-animation — After Effects to the web

After Effects → JSON (`.json`) or `.lottie` (60–80% smaller) → a runtime plays it on web, iOS, Android, and React Native.

### Rules and exact values

- Prefer `.lottie` / dotLottie over `.json` — 60–80% smaller. Use `@lottiefiles/dotlottie-web` (canvas + WASM) for new work; `lottie-web` is legacy only.
- Ship `.lottie` files, not `.json`.
- Pause offscreen with `IntersectionObserver` — a Lottie animation keeps running and costing frames otherwise.
- Segment state machine: a looping loading segment, then a success burst segment.
- Scroll-driven: map scroll progress 0–1 to `setFrame(p * (totalFrames - 1))`.
- After Effects expressions are **not** supported — bake them before export; that is the most common failure. 3D, effects, and audio are not supported either.

### Integration and export details

**1. dotLottie-web full setup.** Install with `npm i @lottiefiles/dotlottie-web`, then construct with a real `<canvas>` element (the canvas *must* be a real canvas element): `new DotLottie({ canvas, src: "/assets/onboarding.lottie", autoplay: true, loop: true, speed: 1, mode: "forward", useFrameInterpolation: true, renderConfig: { autoResize: true, devicePixelRatio: window.devicePixelRatio } })`. The `src` accepts a `.lottie` or `.json` file (URL or same-origin path); `mode` is `forward | reverse | bounce | reverse-bounce`; `useFrameInterpolation: true` renders smoother than the source frame rate; `autoResize: true` keeps the canvas crisp on resize and DPR changes (size the canvas via CSS and let the runtime handle the backing store). Lifecycle and events: listen for `load` (only then are `totalFrames`, `duration`, and segment data valid — read them there, not synchronously after construction), `loadError`, `play`, `pause`, `complete` (fires when a non-looping play finishes), `loop` (with `loopCount`), and `frame` (with `currentFrame`). Always clean up on SPA unmount with `dotLottie.destroy()`. Multi-animation `.lottie` files: a single file can hold several animations — after load, `dotLottie.manifest.animations` lists their ids, and `dotLottie.loadAnimation("success")` switches by id without re-fetching.

**2. React wrapper.** Install with `npm i @lottiefiles/dotlottie-react` and use `<DotLottieReact src="/play.lottie" autoplay loop={false} dotLottieRefCallback={setDl} onClick={...} style={{ width: 200, height: 200 }} />`. Capture the instance with `dotLottieRefCallback` for imperative control (e.g. toggling play/pause on click and tracking `playing` state), and listen for `complete` in an effect (removing the listener on cleanup). Props mirror the constructor: `src, autoplay, loop, speed, mode, useFrameInterpolation, renderConfig, themeId, segment`.

**3. Segments and state machines.** Loop only the "loading" portion (frames 30–90) with `dotLottie.setSegment(30, 90); dotLottie.setLoop(true); dotLottie.play();`, then jump to a success segment with `dotLottie.setLoop(false); dotLottie.setSegment(91, 140); dotLottie.play();`. Pattern for icon toggles (e.g. a like button): keep distinct frame ranges for each state in one file, and `setSegment` + `play` per interaction, listening for `complete` to settle into an idle range. dotLottie also supports embedded **state machines** (a `.lottie` with a `state-machine` definition): `dotLottie.stateMachineLoad("sm_id"); dotLottie.stateMachineStart();` then fire inputs/events — useful for complex interactive icons authored in LottieFiles without writing JS state logic.

**4. lottie-interactivity (declarative).** Install with `npm i @lottiefiles/lottie-interactivity`; it works with a `lottie-web` or dotLottie player instance (commonly the `<dotlottie-player>` / `<lottie-player>` web component). Create an interaction with `LottieInteractivity.create({ player: "#firstLottie", mode: "scroll", actions: [...] })`. Modes: `scroll` (tie frames to scroll position and element visibility — the canonical scrolly use), `cursor` (drive frames from cursor position over the element — hover scrub), `hover` (play on hover, control `loop`/`reset` on leave), `click` (advance to the next sync state on each click), `chain` (sequence multiple animations). Actions use `type: "seek"` to scrub frames and `"loop"` / `"play"` / `"stop"` for segment behaviours — e.g. `visibility: [0, 0.3], type: "stop", frames: [0]` then `visibility: [0.3, 1.0], type: "seek", frames: [0, 120]` maps scroll to frames 0–120.

**5. Manual scroll mapping (full control, no extra lib).** Clamp a value, read `total = dotLottie.totalFrames - 1` on `load`, then on scroll compute the section's rect, `scrollable = r.height - window.innerHeight`, `p = clamp(-r.top / scrollable, 0, 1)`, and call `dotLottie.setFrame(p * total)`. Wire the update to `scroll` (passive) and `resize`. Pause when offscreen to save CPU: `new IntersectionObserver(([e]) => e.isIntersecting ? dotLottie.unfreeze() : dotLottie.freeze()).observe(canvas)`.

**6. Runtime theming.** Embedded themes (recommended): a `.lottie` authored with named colour themes — after load, `dotLottie.manifest.themes` lists the available theme ids, and `dotLottie.setTheme("dark")` swaps colours with no re-fetch or re-export (or `dotLottie.setThemeData({ ... })` per slot). Manual colour patching (last resort): fetch the JSON, walk its layers, and rewrite colour values — Lottie colours are normalized 0–1 `[r, g, b, a]` arrays at `shapes[].it[].c.k` for fill (`ty: "fl"`) and stroke (`ty: "st"`) items, recursing into precomps (`layer.layers`) — then construct a new DotLottie from the patched JSON string. This depends on the exact layer/shape structure and breaks if the file changes, so prefer embedded themes, or use the `lottie-web` SVG renderer and target paths with CSS where the markup is stable.

**7. After Effects → Bodymovin export checklist.** Plugin: **Bodymovin** (or the LottieFiles plugin), via `Window → Extensions → Bodymovin`; select the comp, set the destination, configure, and render. Pre-export checklist: (1) comp set to a sensible size and frame rate (24/30/60); avoid huge resolutions — Lottie is vector and the canvas scales. (2) Name layers and comps clearly — names survive into the JSON and aid runtime theming and targeting. (3) Convert text you want crisp or animated-by-path to shapes if it uses unsupported text features; otherwise enable "Glyphs"/"Fonts" in Bodymovin settings for live text. (4) Trim the work area to exactly the frames you ship; trailing frames bloat the file. (5) In Bodymovin settings, enable **Compress assets / .lottie** output for the zipped format; enable "Glyphs" if using text; toggle "Standalone"/"Demo" only as needed. (6) Replace embedded raster images with vectors where possible; if rasters are required, they inflate `.json` (consider `.lottie`, which bundles them). (7) Test the exported file in the LottieFiles preview *and* your target runtime before handoff — renderers differ. Unsupported or partially supported AE features to avoid or rework: **expressions** (not evaluated by runtimes — bake expression-driven motion to keyframes; Bodymovin can pre-render some; heavy-expression rigs are the #1 source of "looks wrong in product"); **effects** (most AE effects — blurs, glows, distort, particle systems, CC effects — are not supported; only a small set such as some Gaussian blur, drop shadow, tint, and fill survive, inconsistently across platforms; recreate looks with shape layers, gradients, and mattes); **3D layers / camera** (not supported — fake depth with 2D scaling and position); **time remapping / nested time stretch** (flaky — pre-compose and bake); **auto-orient, certain merge-paths modes, some matte combinations** (test explicitly); **audio** (not part of Lottie); **adjustment layers, layer styles** (bevel/emboss/inner shadow — largely unsupported; convert to shapes and gradients); **track mattes** (alpha/luma mattes generally work but increase cost — flatten when possible); **gradients on strokes / complex gradient feathering** (limited — verify). Workarounds summary: bake expressions to keyframes, replace effects with native shape/gradient/matte equivalents, flatten precomps, drop rasters, and verify on every target runtime (web, iOS, and Android render slightly differently). Keep layer and keyframe counts low for performance and file size.

## 9. ascii-animation — motion made of text characters

Generative ASCII fields and image/video/3D-to-ASCII for terminals, canvas, and Three.js. Very light, retro.

### Rules and exact values

- Map pixel luminance to a character ramp, e.g. `" .:-=+*#%@"` — darker pixels get denser characters. (A 70-level Bourke ramp exists for finer gradients.)
- A monospace cell is about twice as tall as it is wide, so correct the aspect: **cell aspect 0.5** (rows = columns × height/width × 0.5). Getting this wrong is the most common mistake — the image comes out squashed.
- Use `<pre>` for small grids; use canvas for large grids or 60fps. Three.js has an `AsciiEffect` for 3D-to-ASCII.
- ASCII cannot render scripts whose characters are not in the ramp, and resampling an image to a grid loses fidelity — treat it as a novelty or loader effect, not a content renderer.

### img-to-ascii.mjs — the exact CLI (121 lines, read as text only)

Node CLI converting a PNG/JPG image to ASCII text. Dependency: `sharp` (`npm i sharp` — decodes PNG/JPG/WebP, resizes).

- Usage: `node img-to-ascii.mjs <image> [--cols 120] [--invert] [--ramp " .:-=+*#%@"]`; a missing file prints usage and exits 1.
- Defaults: `cols: 120`, `invert: false`, `ramp: ' .:-=+*#%@'`; `CELL_ASPECT = 0.5`; `rows = max(1, round(cols * (imgH/imgW) * 0.5))`.
- Sharp pipeline: `.resize(cols, rows, { fit: 'fill' }).removeAlpha().raw().toBuffer({ resolveWithObject: true })`.
- Per pixel: `lum = (0.2126*r + 0.7152*g + 0.0722*b)/255`; if `invert`, `lum = 1 - lum`; character = `ramp[round(lum * (ramp.length - 1))]`; lines are joined with `\n` and printed to stdout.

### Rendering details — ramps, sampling, renderers

**Brightness ramp tables.** Index into a ramp with `Math.round(lum * (ramp.length - 1))` where `lum` is 0–1, ordered dark → light. The 10-level compact ramp (` .:-=+*#%@`) is good for low-resolution generative fields and terminals, with distinct steps and low banding. The 70-level Paul Bourke ramp (`$@B%8&WM#*oahkbdpqwmZO0QLCJUYXzcvunxrjft/\|()1{}[]?-_+~<>i!lI;:,"^`'. `) is ordered **light → dark** (densest first), so for luminance mapping either reverse the string or use `index = Math.round((1 - lum) * (len - 1))`; it gives the best results for grayscale photos, with whitespace at the end representing black/empty. The 16-level extended ramp (` .'`,^:";~-_+<>i!lI?/\|()1{}[]rcvunxzjftLCJUYXZO0Qoahkbdpqwm*WMB8&%$#@`) can be truncated or downsampled to taste; for UI and loaders a hand-picked 8–12 character ramp usually looks cleaner than a 70-character one because the steps are visually distinct. Block and shade characters (Unicode, smoother gradient): ` ░▒▓█`, or the 1/8 block fills `▁▂▃▄▅▆▇█` for vertical bars — they render as a near-continuous gradient in monospace fonts and are great for waveforms, meters, and smooth fades, but need a font with box-drawing glyphs (most monospace fonts have them).

**Luminance computation.** Perceptual, sRGB-weighted (recommended): `lum = (0.2126 * r + 0.7152 * g + 0.0722 * b) / 255`. Fast average (acceptable for stylized output): `lum = (r + g + b) / (3 * 255)`. Invert for dark-on-light surfaces with `lum = 1 - lum`; apply gamma to spread midtones with `lum = Math.pow(lum, 0.8)` (a lower exponent brightens).

**Pixel sampling and cell aspect correction.** Monospace cells are about twice as tall as wide; the real cell aspect depends on the font, so measure it once: create a canvas, set its font to e.g. `16px monospace`, measure the width of `'M'` with `measureText`, and divide by the font size (with `line-height: 1`) — about 0.5 for most fonts. Compute the character grid for a source image, correcting the aspect so the picture is not vertically stretched: `rows = Math.round(cols * (imgH / imgW) * cellAspect)`. Draw the source into an offscreen canvas at exactly `cols × rows`, then read all pixels once with `getImageData(0, 0, cols, rows)` — one call per frame is far cheaper than per-pixel reads.

**`<pre>` vs canvas.** Setup: trivial (one string) for `<pre>`, a per-cell draw loop for canvas. Colour: single colour (or per-span, slow) for `<pre>`, per-character colour cheap for canvas. Max size: about 120×60 at 30fps for `<pre>`, thousands of cells at 60fps for canvas. Selectable text: yes for `<pre>`, no for canvas. Best for: generative fields and loaders (`<pre>`), video, per-character colour, and large grids (canvas). `<pre>` styling that avoids gaps and stretching: `font-family: ui-monospace, monospace; line-height: 1; letter-spacing: 0; margin: 0; white-space: pre`. Canvas per-character colour renderer: clear the rect, set `textBaseline: 'top'` and `font` to the cell height in monospace, then loop rows and columns, setting `fillStyle` to each cell's colour (e.g. `rgb(r,g,b)`) and drawing the character with `fillText` at `x * cellW, y * cellH`.

**ANSI terminal frame loop (Node).** Hide the cursor (`ESC[?25l`), clear the screen once (`ESC[2J`), then on an interval (`1000 / fps`, default 20) write home (`ESC[H`) and overwrite with the rendered frame for the current time and terminal size (`out.columns` / `out.rows`, default 80×24). Writing home and overwriting is much smoother than clearing the screen every frame, which causes flicker; avoid printing a trailing newline on the last row or the terminal scrolls. Truecolor per character uses foreground `\x1b[38;2;R;G;Bm` with reset `\x1b[0m`. Recompute the grid on terminal resize (`process.stdout.on('resize', ...)`). On stop (SIGINT): clear the interval, write reset + show cursor + clear + home, and exit. Example field: a plasma built from summed sines of x, y, and time, mapped through the 10-level ramp.

**Three.js AsciiEffect — complete wiring.** Import `three`, `AsciiEffect` from `three/addons/effects/AsciiEffect.js`, and `OrbitControls` from `three/addons/controls/OrbitControls.js`. Create the WebGL renderer, size it, then create the effect with `new AsciiEffect(renderer, ' .:-=+*#%@', { invert: true, resolution: 0.2 })`, size it, style its DOM element (white text on black), and append **the effect's DOM element** to the page — not the renderer's canvas. Build the scene (e.g. a torus knot with flat shading, a point light and an ambient light), attach OrbitControls to the effect's DOM element, and in the animation loop rotate the mesh and call `effect.render(scene, camera)` (not `renderer.render`). On resize, update the camera aspect and projection matrix and call `effect.setSize`. Key gotchas: append `effect.domElement` and call `effect.render`; `resolution` (default about 0.15) controls character density — lower means fewer, larger characters; lighting matters because ASCII reads luminance, so use strong directional contrast and `flatShading` for crisp edges.

## 10. The verify loop — deliver and prove it

From `scripts/README.md` (76 lines) and the three scripts. The rule behind them: renders lie; the encoded file does not. Freeze a moment, see start / mid / end at a glance, and assert the encoded file's real spec.

### The three scripts, tier-matched

| Script | Tier | Job |
|---|---|---|
| `seek-shot.sh` | Light (standalone HTML) | Drives the page's `?t=N` seek harness and screenshots each frozen moment |
| `contact-sheet.sh` | Any tier | Tiles frames side-by-side into one image |
| `probe-mp4.sh` | Heavy (Remotion / Manim) | Reads and asserts an MP4's resolution / codec / fps / duration |

### Light tier

```
scripts/seek-shot.sh anim.html 0 1.5 3
# → frame-0.png, frame-1.5.png, frame-3.png
scripts/contact-sheet.sh sheet.png frame-*.png
```

Inspect the sheet for clipped text, off-canvas content, and flash of unstyled content.

### Heavy tier

- **Remotion:** `npx remotion still Short out/f-hook.png --frame=10 --props='{...}'`, mid and end stills, tile them, then `npx remotion render Short out/short.mp4 --props='{...}'`, then `scripts/probe-mp4.sh out/short.mp4 1080x1920 30` (the vertical short contract).
- **Manim:** `manim -s -ql scene.py MyScene` (last frame) or `-n a,b` (a range), then probe the MP4.

### seek-shot.sh (42 lines)

- Usage: `seek-shot.sh <file.html> [t1 t2 ...]`; defaults to `0 1.5 3` when no times are given.
- Resolves the HTML to an absolute path; per time `t` runs `npx -y playwright screenshot --wait-for-timeout=600 "file://${abs}?t=${t}" "frame-${t}.png"`.
- Prints `✓ t=${t}s → $out`, then reminds you to tile with `contact-sheet.sh`.
- Requirements: `npx` plus Playwright Chromium (`npx playwright install chromium` once). All three scripts are POSIX `bash`, run from the project where the deliverable lives.

### contact-sheet.sh (34 lines)

- Usage: `contact-sheet.sh <out.png> <frame.png> [frame.png ...]`; requires at least 1 frame; all inputs must share the same height (frames from the same render do); needs `ffmpeg`.
- Single input → plain `cp` to the output. Multiple inputs → `ffmpeg -y -i … -filter_complex "hstack=inputs=$#" "$out" -loglevel error`.
- Prints `✓ contact sheet (N frame(s)) → $out`.

### probe-mp4.sh (48 lines)

- Prints and asserts an MP4's real spec from the encoded file.
- Reads `ffprobe -v error -select_streams v:0 -show_entries stream=width|height|codec_name|r_frame_rate -of csv=p=0`, plus `format=duration`; fps is computed from `r_frame_rate` as `a[1]/a[2]`; prints `name: WxH codec fps duration` (duration to 2 decimals).
- Assertions: the expected resolution must match exactly (`${w}x${h} != $exp_res` → fail); the expected fps must be within **±0.5**; a codec other than `h264` is a warning, not a failure ("confirm player/platform compatibility"). Exits 1 on failure, prints `✓ spec OK` otherwise.
- Usage: `probe-mp4.sh out.mp4` (print only) or `probe-mp4.sh out.mp4 1080x1920 30` (assert).

### The seek harness

On load, if `?t=N` is present, `tl.pause()` then `tl.seek(N)` — a deterministic frozen frame. Signal readiness with `window.__ready = true` so headless checks know when to shoot. A master timeline for a standalone scene gives one playhead the harness can seek.

## 11. showcase.html — the full scene breakdown (22,449 bytes)

One 7.8-second GSAP master timeline, 6 scenes, 5 transitions, in a single standalone HTML file (GSAP 3.12.5 from CDN).

### Tokens and fonts

- Tokens: bg `#0a0e16`, bg2 `#0e1422`, ink `#eef3ff`, muted `#7d89a6`, line `#1c2940`, cyan `#38e1d6`, violet `#8b6cff`, pink `#ff5fb0`, lime `#b8ff5f`, amber `#ffcb5f`, glass `rgba(255,255,255,0.06)`.
- Fonts: Space Grotesk (body), Sora (display, weight 800), JetBrains Mono (labels, weight 700), loaded from Google Fonts with a print-media preload trick and a `<noscript>` fallback.
- Stage: `perspective: 1300px`, a radial gradient background, a subtle tech grid (46px squares, masked radially), and a film-grain overlay (SVG turbulence, opacity 0.05, `mix-blend-mode: overlay`).

### The 6 scenes

1. **"BUILT in code" (0.0–1.4s)** — kicker "Motion · Craft · GSAP" plus the words "BUILT" and "in code" (the word "code" in cyan, "in" as an outline stroke). Characters split into spans and enter with `yPercent: 120, rotateX: -90, opacity: 0`, stagger 0.03 each, duration 0.6s. Exit is an implode: characters scale to 0, rotate 120°, blur 6px, stagger 0.02 from the edges, 0.45s, `power3.in`.
2. **Browser window builds (1.4–3.0s)** — a browser window frame (traffic-light dots, URL bar reading `iart.ai/web-animation`, four code lines) enters from a 3D tilt (`scale: 0.6, rotateX: 22`, `back.out(1.4)`) to flat. Dots pop in with stagger 0.06 and `back.out(2.5)`; the URL bar scales in on X; code lines scale in on X with stagger 0.09. A cursor flies in, clicks a code line (scale press 0.82, a click ring expanding to scale 1.4 and fading), then flies out as the window blurs away.
3. **"SMOOTH 60FPS" + toggle (3.3–4.6s)** — the words enter with `yPercent: 130, skewY: 8`, stagger 0.03. Below them a toggle switch flips: the knob slides `x: 44` with `back.out(2)`, the toggle turns cyan, the label changes to "ON" with a scale pop, and a cyan flash fires (opacity 0.22 for 0.05s, then out over 0.3s). The scene exits with opacity 0, scale 0.85, blur 6px.
4. **Glass card (4.8–5.9s)** — a frosted card (`backdrop-filter: blur(16px)`, border `rgba(255,255,255,0.14)`, inset highlight) enters from `y: 60, rotateY: 24, opacity: 0, scale: 0.9` over 0.6s, `power3.out`, then settles to `rotateY: 0`. Inside: eyebrow "// micro-interaction", title "Glass & Light", and three pills — "ease.inOut", "will-change", "60fps" — staggering in with `back.out(2)`. The card breathes to scale 1.04, then exits downward with `rotateX: 30` and blur 8px.
5. **"CRAFT" bridge (5.95–6.5s)** — the single word enters with `yPercent: 110, rotateX: -80`, stagger 0.045 from the centre, `back.out(1.7)`, then exits upward with blur 10px, stagger 0.025 from the edges.
6. **Brand finale (6.7–7.8s)** — kickers "Web · Animation" and "Animate the Interface" around the brandmark "iart.ai" (the dot in cyan). Brand characters enter with `yPercent: 115, rotateX: -85`, stagger 0.06, `back.out(1.8)`; the dot pops in with `back.out(3)`, then pulses to scale 1.3 (yoyo, once). The whole brandmark breathes to scale 1.03, and a cyan flash fires on entry.

### The 5 transitions

1. **Implode** — scene 1 characters collapse (scale 0, rotation 120°, blur 6px).
2. **Venetian shutter** — 4 horizontal panels (colours bg2, violet, cyan, bg2) scale in on Y with stagger 0.05, then out from the bottom.
3. **Color-band wipe** — 3 skewed bands (violet, bg2, cyan, `skewY: -6`) sweep vertically with stagger 0.08, `power3.inOut`.
4. **Whip-pan blur** — the whole stage shifts `x: -90` with blur 7px in 0.16s, jumps to `x: 100`, then returns to `x: 0` with blur 0 over 0.34s.
5. **Iris open** — a 300vmax circle (background colour) scales from 1 to 0 over 0.5s, `power3.inOut`, revealing the finale.

### Ambient motion and chrome

- Three blurred blobs (violet, cyan, pink; blur 70px) drift with `sine.inOut` yoyo loops of 8–12 seconds; the grid drifts 2% on a 12-second yoyo. Two giant brackets (`</` and `>`, violet, opacity 0.16) breathe and drift ±14px across the whole piece.
- A progress bar at the bottom scales from 0 to 1 over the full 7.8 seconds (`ease: "none"`), in a cyan-to-violet gradient.
- A "Replay" button restarts the master timeline (`master.restart()`); a brand label ("◆ iart.ai") sits top-left.

## 12. standalone-template.html — the template structure (2,714 bytes)

A standalone, screenshot-verifiable GSAP scene. GSAP 3.13.0 from CDN, no build step. Dark radial background `#1b1f3b → #0a0a12`; title "Ship it." at `clamp(2.5rem, 9vw, 6rem)`, weight 800, letter-spacing `-0.03em`; sub "A standalone, screenshot-verifiable GSAP scene."; CTA pill `#5b6cff` reading "Get started".

- One master timeline, defaults `power3.out`, 0.7s: title `yPercent: 110, opacity: 0, power4.out, 0.9s` → sub `y: 24, opacity: 0`, offset `-=0.45` → CTA `scale: 0.9, opacity: 0, back.out(1.7)`, offset `-=0.3`.
- Seek harness: `?t=N` present → `tl.pause(); tl.seek(N)`; without it, the scene plays normally on load.
- Ready signals: `window.__ready = true`, `document.title = "ready"`, and `console.log("duration", tl.duration())` so the end time is known for the `?t=<dur>` shot.
- Reduced motion: only the final state is shown (`gsap.set` all elements to `opacity: 1, y: 0`), no movement.

## 13. Activation, prompts, packaging

- **When each skill activates:** you ask for scroll-driven, hero, or text-reveal animations on the web; a CSS, hover, or scroll animation feels janky and you want smooth 60fps; you need animated page/route transitions in Next.js; you want UI micro-interactions, SVG motion, Lottie playback, or ASCII effects; you need animation that respects reduced motion and WCAG.
- **The 5 example prompts:** "Build a pinned hero section that scrubs a timeline to scroll with GSAP." / "My CSS animation is janky — make it run at 60fps." / "Add page transitions in my Next.js App Router app; the exit animation never fires." / "Make my animations respect prefers-reduced-motion without removing everything." / "Animate this SVG logo to draw itself on."
- **Plugin files:** `.claude-plugin/plugin.json` version **0.1.0**, description "Web animation skills for AI coding agents — GSAP, SVG, Lottie, micro-interactions, page transitions, and 60fps performance, installed straight into your agent." Keywords: web-animation, gsap, glassmorphism, svg-animation, lottie, micro-interactions, css-animation, page-transitions, accessibility, claude-skill. `.claude-plugin/marketplace.json`: one plugin, source `./`.
- **License:** MIT, standard MIT text.

## 14. Coverage gaps — what this file does not contain

- The 9 per-skill `README.md` files are empty (size 0, verified via the GitHub API); there is nothing to learn from them.
- `showcase.gif` is a rendered demo recording only; it has no text content.
- All 11 per-skill reference files (patterns-and-profiling, patterns, rendering, glass-recipes, scrolltrigger-cookbook, scrolltrigger-lenis, integration-and-export, css-recipes, framer-motion-recipes, full-examples, svg-techniques) are covered in full above, in this file's own words — no detail from them is left out.
