# Animation

Practical motion rules for the web. Values are exact where the sources
state them; everything else is a rule, not a suggestion.

This file covers: GSAP web motion, 60fps performance, page
transitions, accessible animation, micro-interactions, glassmorphism,
SVG animation, Lottie, and ASCII animation.

## 1. The 60fps rule: animate transform and opacity only

A frame is 16.7ms at 60fps. Layout and paint do not fit in that budget
when they run every frame. `transform` and `opacity` are composited —
the browser moves pixels it already painted. Everything else repaints
or relayouts.

### Property cost table

| Cost | Properties |
|---|---|
| Cheap — composite only | `transform`, `opacity` |
| Moderate — paint | `color`, `background-color`, `clip-path` |
| Expensive — paint, or layout + paint | `filter`, `box-shadow`, `width`, `height`, `top`, `left`, `right`, `bottom`, `margin`, `padding`, `border-width` |

### Cheap replacements

- `width` / `height` → animate `scaleX` / `scaleY`, and use FLIP for
  layout changes (see below).
- `top` / `left` → animate `translate`.
- `box-shadow` → put the shadow on a `::after` pseudo-element and
  animate that element's `opacity`.
- `blur` → cross-fade two layers with `opacity`; never animate a blur
  radius.

### Batch reads and writes separately

Never read layout and write style in the same loop. Read all rects
first, then mutate, then read again only if needed. Interleaved
read/write forces a synchronous layout on every iteration — that is
layout thrashing, and it is the usual cause of jank.

### Just-in-time will-change

`will-change` promotes an element to its own compositor layer, which
costs memory. Apply it only on intent, and remove it when the motion
ends:

```js
el.addEventListener("pointerenter", () => { el.style.willChange = "transform"; });
el.addEventListener("transitionend", () => { el.style.willChange = "auto"; });
```

Never set `will-change` on many elements at once, and never leave it on.

### FLIP (First, Last, Invert, Play)

For reorders and layout moves:

1. **First:** read all element rects before mutating.
2. **Last:** mutate, then read the new rects.
3. **Invert:** compute `dx = first.left - last.left`,
   `dy = first.top - last.top`, and apply the inverse transform.
4. **Play:** animate back to no transform:

```js
el.animate(
  [{ transform: `translate(${dx}px, ${dy}px)` }, { transform: "none" }],
  { duration: 300, easing: "cubic-bezier(0.2,0,0,1)" }
);
```

Reading every rect before mutating and using the compositor
`animate()` keeps even a 50-item reorder smooth.

### Grid accordion (height without JS measurement)

```css
.acc-wrap { display: grid; grid-template-rows: 0fr;
  transition: grid-template-rows 280ms cubic-bezier(0.2,0,0,1); }
.acc-wrap.open { grid-template-rows: 1fr; }
.acc-content { overflow: hidden; min-height: 0; }
```

Toggle `.open` and set `aria-expanded`. Under reduced motion, remove
the transition.

### Parallax without scroll jank

One `requestAnimationFrame` loop, one `scrollY` read per frame, writes
only, `translate3d()`:

```js
let ticking = false;
addEventListener("scroll", () => {
  if (!ticking) {
    requestAnimationFrame(() => {
      const y = window.scrollY; // single read
      layers.forEach((l, i) => {
        l.style.transform = `translate3d(0, ${y * (0.1 * (i + 1))}px, 0)`;
      });
      ticking = false;
    });
    ticking = true;
  }
}, { passive: true });
```

Never read layout per element per frame. `{ passive: true }` lets the
browser scroll without waiting on the handler.

### Profiling checklist

1. DevTools → Performance, record while the animation runs.
2. Flame chart: purple "Layout" or green "Paint" bars on every frame
   mean the animation still hits layout/paint — find the offending
   property. Only "Composite Layers" / GPU work per frame is success.
3. Rendering tab: Paint flashing — a good transform/opacity animation
   flashes nothing. Layer borders — confirm which elements have their
   own compositor layer; too many means `will-change` overuse. FPS
   meter — confirm stable 60/120fps.
4. Layers panel — layer count and memory; excess layers mean
   `will-change` overuse.

## 2. GSAP rules

### Basics

- Register plugins before use: `gsap.registerPlugin(ScrollTrigger)`.
  Unregistered plugins fail silently.
- One master timeline per scene. Use relative positions (`"-=0.3"`,
  `"<"`) instead of absolute times where the sequence is relative.
- Use `autoAlpha` (opacity + visibility) instead of `opacity` alone,
  so hidden elements are not focusable or clickable.
- Split text only after `document.fonts.ready`, and call
  `split.revert()` on teardown so the DOM returns to clean markup.
- Scrubbed tweens use `ease: "none"` — the scroll position is the
  easing. `scrub: true` locks exactly to scroll; `scrub: <n>` adds lag.

### Pin + scrub

For scrollytelling: hold a section fixed and drive multi-step changes
with scroll.

```js
gsap.timeline({
  scrollTrigger: {
    trigger: ".story",
    start: "top top",
    end: "+=3000",
    pin: true,
    scrub: 1,
    anticipatePin: 1, // reduces a 1-frame jump on fast scroll
  },
});
```

`pinSpacing: true` is the default; set it to `false` only when
overlaying. Pinning breaks inside a transformed or `overflow` ancestor
— pin a top-level element, or use `pinReparent: true`.

### Horizontal scroll

Markup: a `.h-wrap` containing a flex `.track` with `width: max-content`;
each `.panel` is `100vw` wide and `flex: 0 0 100vw`.

```js
gsap.to(track, {
  x: () => -(track.scrollWidth - window.innerWidth),
  ease: "none",
  scrollTrigger: {
    trigger: ".h-wrap",
    pin: true,
    scrub: 1,
    end: () => "+=" + (track.scrollWidth - window.innerWidth),
    invalidateOnRefresh: true,
  },
});
```

Function-based values plus `invalidateOnRefresh: true` is the correct
way to stay responsive.

### Snap to sections

```js
scrollTrigger: {
  end: "+=4000",
  snap: {
    snapTo: 1 / 4, // 5 evenly spaced points
    duration: { min: 0.2, max: 0.6 },
    delay: 0.05,
    ease: "power1.inOut",
  },
}
```

To snap to timeline labels, use `snap: "labelsDirectional"`.

### Batch reveals

One trigger for many elements, not one trigger per element:

```js
ScrollTrigger.batch(".card", {
  start: "top 85%",
  onEnter: (els) =>
    gsap.from(els, { autoAlpha: 0, y: 40, stagger: 0.12, overwrite: true }),
  onLeaveBack: (els) =>
    gsap.to(els, { autoAlpha: 0, y: 40, stagger: 0.12, overwrite: true }),
});
```

Prevent a flash before JS runs: `gsap.set(".card", { autoAlpha: 0 })`.

### Parallax layers

```js
// data-depth: 0 = static, 1 = scrolls with the page, default 0.3
gsap.to(layer, {
  yPercent: -depth * 100,
  ease: "none",
  scrollTrigger: {
    trigger: layer.parentElement,
    scrub: true,
    start: "top bottom",
    end: "bottom top",
  },
});
```

### containerAnimation

For triggers inside a horizontal scroller, pass the horizontal tween
as `containerAnimation: scrollTween`, and use horizontal keywords in
the inner trigger, e.g. `start: "left center"`.

### Refresh after dynamic content

Triggers are computed from layout at creation time. After images,
lazy content, accordions, or tabs change layout, call
`ScrollTrigger.refresh()` — on `window` load, or via `imagesLoaded`
if that library is used.

### Cleanup (mandatory)

Orphaned triggers cause ghost pins, leaks, and stacking bugs. In
React, `useGSAP(() => { ... }, { scope: root })` auto-reverts on
unmount. In plain code, wrap in a context and revert on teardown:

```js
const ctx = gsap.context(() => { /* tweens and triggers */ }, rootEl);
ctx.revert(); // on teardown
```

Nuclear option: `ScrollTrigger.getAll().forEach((t) => t.kill())`.

### Debugging

- Triggers fire at the wrong position → created before images loaded;
  call `ScrollTrigger.refresh()`.
- Pinned element jumps to the top-left → transformed / `will-change` /
  `overflow: hidden` ancestor; pin higher up.
- Animation plays once and never resets → set `toggleActions` or use
  `scrub`.
- Horizontal scroll not responsive → function-based `x` / `end` plus
  `invalidateOnRefresh: true`.
- Markers misaligned → leftover triggers from a previous render;
  ensure cleanup runs.

## 3. Lenis / Locomotive wiring

### Canonical Lenis wiring (three lines)

```js
const lenis = new Lenis({ duration: 1.2, smoothWheel: true }); // no own rAF
lenis.on("scroll", ScrollTrigger.update);
gsap.ticker.add((time) => { lenis.raf(time * 1000); });
gsap.ticker.lagSmoothing(0);
```

Why `* 1000`: GSAP ticker time is in seconds, Lenis expects
milliseconds. Missing it makes scroll barely move. `lagSmoothing(0)`
disables GSAP's catch-up behaviour that causes jitter on heavy frames.

Never add a standalone `requestAnimationFrame` loop for Lenis. Two
loops driving Lenis independently is the root cause of jitter, marker
drift, broken pins, and animations a frame behind. Delete any tutorial
code shaped like `function raf(time) { lenis.raf(time); requestAnimationFrame(raf); }`.

Pins work without a scroller proxy under Lenis, because Lenis scrolls
the document body.

### Locomotive variant

Locomotive scrolls an inner element, not `window`, so it needs a
`scrollerProxy`:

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

Every ScrollTrigger then needs `scroller: "[data-scroll-container]"`.
Under Lenis, do not set a scroller proxy.

### Anchor links

Native `<a href="#section">` bypasses Lenis — an instant jump, then
Lenis fights it. Route through Lenis instead:

```js
lenis.scrollTo(targetEl, { offset: -80 }); // negative offset for a sticky header
```

`lenis.scrollTo` accepts a selector, an element, or a number.

### Excluding regions

Elements that must not be smoothed (e.g. a modal or a code block) get
`data-lenis-prevent` — Lenis ignores wheel/touch there and inner
scrolling works normally.

### Reduced-motion gate

If `matchMedia("(prefers-reduced-motion: reduce)").matches`, do not
instantiate Lenis (or stop it). ScrollTrigger animations are defined
normally and work with or without Lenis.

### Cleanup

On route change or unmount, remove the ticker listener, destroy
Lenis, and kill triggers — otherwise stacked loops accumulate:

```js
gsap.ticker.remove(update);
lenis.destroy();
ScrollTrigger.getAll().forEach((t) => t.kill());
```

## 4. Micro-interactions

Small functional motion — feedback, not decoration. Rules:

- Duration **100–250ms**. Longer than ~400ms feels laggy.
- Animate only `transform` / `opacity`. Never `width`, `height`,
  `top`, or `left`.
- Press: `scale: 0.96`, spring stiffness **400**, damping **30**.
- Entrance easing: `cubic-bezier(0.16, 1, 0.3, 1)`.
- Overshoot easing: `cubic-bezier(0.34, 1.56, 0.64, 1)`.
- State changes (loading → success → error) are one continuous morph
  of the same element — keep it mounted; do not swap elements.
- Pure CSS: `@starting-style` for enter transitions,
  `transition-behavior: allow-discrete` for discrete properties,
  `interpolate-size: allow-keywords` for height animation, with the
  grid `0fr → 1fr` fallback.

## 5. SVG animation

- **Stroke draw-on:** set `stroke-dasharray` to the path length and
  animate `stroke-dashoffset` from the length to 0. Use
  `pathLength="1"` to normalize any path to length 1, then animate
  dasharray from 1 to 0 without measuring.
- **Morph:** the two paths need the same number and type of `d`
  commands. When they do not match, use GSAP MorphSVG or Flubber to
  interpolate.
- **Motion along a path:** GSAP MotionPath, CSS `offset-path`, or SMIL
  `<animateMotion>`.
- Use inline SVG in the DOM, not `<img>` — animation needs access to
  the SVG elements. Keep the `viewBox`. When optimizing with SVGO,
  be careful with `viewBox` removal and `cleanupIds`.

## 6. Lottie

- Prefer `.lottie` / dotLottie over `.json` — 60–80% smaller.
  Use `@lottiefiles/dotlottie-web` (canvas + WASM) for new work;
  `lottie-web` is legacy only.
- Pause offscreen with `IntersectionObserver` — a Lottie animation
  keeps running and costing frames otherwise.
- Segment state machine: a looping loading segment, then a success
  burst segment.
- Scroll-driven: map scroll progress 0–1 to
  `setFrame(p * (totalFrames - 1))`.
- After Effects expressions are not supported — bake them before
  export; that is the most common failure. 3D, effects, and audio are
  not supported either.

## 7. Page transitions

- Duration **0.2–0.4s**. Enter with ease-out, exit with ease-in.
- An exit animation needs three conditions: a wrapper that does not
  itself unmount, a key that changes on navigation (e.g.
  `key={pathname}`), and the old content still present during the exit
  (a frozen router). If any one is missing, the exit never plays.
- A per-navigation remount (e.g. `template.tsx` in Next.js App Router)
  replays enter animations; a persistent layout does not.

## 8. Glassmorphism

- **Frost tiers:** light blur **8–12px**; heavy modal blur
  **24–40px**. Fill alpha **0.08–0.18**, plus a hairline edge and
  layered shadow.
- Glass only reads as glass over a busy backdrop — over a flat colour
  there is nothing to blur.
- `backdrop-filter` is expensive: a dozen glass panels can drop scroll
  FPS. Never nest glass panels, and never animate blur radius.
- `prefers-reduced-transparency: reduce` → replace glass with a solid
  panel.
- Text contrast must be **≥ 4.5:1** measured against the brightest
  backdrop the glass can sit over, not against the panel colour.

## 9. Verify loop

Deliver one standalone `.html` file with a `?t=N` freeze harness, and
verify start, mid, and end frames — never trust the live playback
alone.

- **Light tier:** `scripts/seek-shot.sh anim.html 0 1.5 3` captures
  `frame-0.png`, `frame-1.5.png`, `frame-3.png` (600ms wait per shot,
  Playwright Chromium), then `scripts/contact-sheet.sh sheet.png
  frame-*.png` tiles them side by side with `ffmpeg hstack` for one
  glance: clipped text, off-canvas content, flash of unstyled content.
- **Heavy tier (Remotion / Manim):** capture stills at hook, mid, and
  end, tile them, render the video, then assert the encoded file:
  `scripts/probe-mp4.sh out.mp4 1080x1920 30` — resolution must match
  exactly, fps within **±0.5**, and a non-`h264` codec is a warning,
  not a failure.
- The seek harness: on load, if `?t=N` is present, `tl.pause()` then
  `tl.seek(N)` — a deterministic frozen frame. Signal readiness with
  `window.__ready = true` so headless checks know when to shoot.
- A master timeline for a standalone scene: one playhead the harness
  can seek. Example shape — defaults `power3.out`, 0.7s; title
  `yPercent: 110`, `power4.out`, 0.9s; sub `y: 24`, offset `-=0.45`;
  CTA `scale: 0.9`, `back.out(1.7)`, offset `-=0.3`. Under reduced
  motion, show only the final state.

## 10. ASCII animation

- Map pixel luminance to a character ramp, e.g.
  `" .:-=+*#%@"` — darker pixels get denser characters.
- A monospace cell is about twice as tall as it is wide, so correct
  the aspect: `cell aspect 0.5` (rows = columns × height/width × 0.5).
  Getting this wrong is the most common mistake — the image comes out
  squashed.
- Use `<pre>` for small grids; use canvas for large grids or 60fps.
  Three.js has an `AsciiEffect` for 3D-to-ASCII.
- ASCII cannot render scripts whose characters are not in the ramp,
  and resampling an image to a grid loses fidelity — treat it as a
  novelty or loader effect, not a content renderer.

## 11. Parallax libraries — which one, when

Parallax is on by default for landing pages and web home pages: include it without asking, unless the brief says "no parallax" for that page. Honour `prefers-reduced-motion` and WCAG AA throughout. Choose by the job, and install the library as part of the build if it is not already in that project:

| Library | Version | Use it when |
| --- | --- | --- |
| locomotive-scroll | 5.1.1 | Vanilla pages — the default first choice for smooth scroll and parallax |
| react-scroll-parallax | 3.5.0 | React pages |
| simple-parallax-js | 7.0.1 | Image-only parallax |
| gsap (ScrollTrigger) | 3.15.1 | Complex, cinematic, or pinned sections |
| rellax | 1.12.1 | Very light vanilla parallax |

Install: `npm install gsap locomotive-scroll react-scroll-parallax rellax simple-parallax-js` — then use only the one the page needs. Never crop or shift an image out of its frame for a parallax effect (see the hard rules in `SKILL.md`).

To reproduce the exact installed set, use this `package.json` (pinned versions):

```json
{
  "name": "parallax-tools",
  "private": true,
  "dependencies": {
    "gsap": "3.15.1",
    "locomotive-scroll": "5.1.1",
    "react-scroll-parallax": "3.5.0",
    "rellax": "1.12.1",
    "simple-parallax-js": "7.0.1"
  }
}
```

How to install, step by step:

1. Install Node.js (it includes npm) if it is not on the machine. Check with `node -v` and `npm -v` — both must print a version.
2. Open a terminal in the project folder.
3. Save the `package.json` above in that folder (or run `npm init -y` first to create one), then run `npm install` — npm reads the file and installs the exact pinned versions into `node_modules/`. Or install in one line without the file: `npm install gsap locomotive-scroll react-scroll-parallax rellax simple-parallax-js`.
4. Import only the library the page needs, e.g. `import LocomotiveScroll from 'locomotive-scroll'`, or for GSAP `import gsap from 'gsap'` plus `import { ScrollTrigger } from 'gsap/ScrollTrigger'` and `gsap.registerPlugin(ScrollTrigger)`.
5. Do not install all five if the page needs only one — install the one the job needs, nothing more.
