# Motion — fluid interaction layer (v2)

> Distilled and adapted from [emilkowalski/skills](https://github.com/emilkowalski/skills) `apple-design` (MIT © 2026 Emil Kowalski),
> itself distilled from Apple's WWDC talks (*Designing Fluid Interfaces* 2018, *The Details of UI Typography* 2020, *Principles of Great Design* 2026).
> Adapted here to this skill's restraint philosophy, LCP protection, and no-framework CSS-first stack.

**Scope split — the one decision that keeps restraint and protects LCP:**

| Surface | Motion budget |
|---|---|
| **Static content** (articles, lists, panels, async feeds) | Tiny: hover lift, instant pointer-down press (`scale(0.97)`), pulse dot, segmented slide. **Zero entrance `opacity: 0 → 1` animations or keyframes on static prose / async lists** — protects first-paint LCP and prevents stuck-at-0 bugs on re-render. |
| **Interactive layers** (dialog, sheet, popover, drawer, anything the user summons/dismisses) | Full fluid treatment below. This is where "feels like Apple" lives. |

The through-line: **motion starts from the current on-screen value, inherits the user's velocity, and can be grabbed or reversed at any instant.**

---

## 1. Response — zero-latency `pointer-down` feedback

- **Feedback on `pointer-down`, never on release (`click`).** Buttons, pills, segmented controls, and clickable cards compress the instant they are pressed. Waiting for `click`/touch-up feels dead.
- Feedback is **continuous during** the interaction (drag/slider tracks 1:1), never only at the end.
- Audit every latency on the input path: debounces, artificial timers, transition waits, ~300ms tap delays.

```css
/* Unified instant press feedback for buttons, pills, segmented controls, and clickable cards */
.pressable:active,
button:active,
.seg button:active,
.card:active {
  transform: scale(0.97);
  transition: transform 100ms ease-out;
}
```

## 2. Springs (or spring-like easing) — critical damping as default

Apple's two designer parameters: **damping ratio** (`1.0` = critically damped, zero bounce; `~0.8` = slight overshoot) and **response** (time-to-target feel, not a fixed duration).

| Interaction | Damping ratio | Response |
|---|---|---|
| Default UI (menus, dialogs, popovers, sheets without flick) | **`1.0`** (critically damped, no bounce) | `0.3–0.4` |
| Move / reposition (e.g. PiP, card reorder) | **`1.0`** | `0.4` |
| Momentum-driven drawer / sheet / flicked card | **`~0.8`** (slight overshoot) | `0.3` |

**House rule: damping `1.0` (zero bounce) is the default.** Add slight bounce (`~0.8`) **only when the user's gesture itself carried momentum** (a flick, throw, or swipe release). Overshoot on a menu or modal that merely opened from a click feels gimmicky.

**CSS-first approximation** (no JS library needed): a critically damped spring reads as a strong ease-out. Use these two curves from `tokens.css`:

```css
:root {
  --ease-spring:    cubic-bezier(0.32, 0.72, 0, 1); /* enter: fast start, smooth settle (~400ms) */
  --ease-out-quart: cubic-bezier(0.25, 1, 0.5, 1);  /* small moves: hover, segmented slide (~200ms) */
}
/* enter ~350–450ms with --ease-spring; exit ~250–300ms along the same path (§4) */
```

When real gesture physics are needed (drag-to-dismiss with velocity handoff), use a spring library (Motion: `animate(el, {...}, { type: 'spring', bounce: 0, duration: 0.4, velocity })`) or WAAPI starting from the live presentation value.

## 3. Interruptibility — the single most important principle

- **Never lock out input during a transition.** A closing dialog or sheet that the user re-summons mid-flight must smoothly reverse from its current on-screen position — never finish closing first.
- **Animate from the presentation (current) value, never the logical target** — on interrupt, read the live computed transform and start there.
- **Interactive layers use CSS `transition`, never `@keyframes`.** CSS `transition` on `transform` / `opacity` is natively interruptible (re-triggering mid-flight reverses smoothly from the current frame). CSS `@keyframes` cannot be reversed cleanly mid-flight — reserve `@keyframes` only for ambient non-interactive indicators like `pulse-dot`.

## 4. Spatial consistency — same path, anchored origin

- **Enter and exit along the same path.** A sheet that rises from the bottom must dismiss to the bottom; a drawer that slides in from the right must exit to the right.
- **Anchor to the trigger:** set `transform-origin` toward the element that summoned the layer (a popover scales from its button; a sheet rises from the bottom bar). The spatial relationship explains where the UI came from and where it returns.
- Mirror easing on reversible transitions (inverse bézier for the return path).

## 5. Materialize — glass arrives as material, not a plain fade

For liquid-glass overlays (`.glass-sheet`, popovers), **animate blur + scale + opacity together** on enter/exit, paired with the light-catching top rim (`inset 0 1px 0 rgba(255,255,255,0.65)`):

```css
.glass-sheet {
  opacity: 0;
  transform: translateY(12px) scale(0.98);
  transform-origin: 50% 100%;
  background: rgba(245,245,247,0.76);
  backdrop-filter: blur(0px) saturate(180%);
  -webkit-backdrop-filter: blur(0px) saturate(180%);
  box-shadow: var(--sh-glass-edge), var(--sh-overlay);
  transition: opacity 0.4s var(--ease-spring),
              transform 0.4s var(--ease-spring),
              backdrop-filter 0.4s var(--ease-spring),
              -webkit-backdrop-filter 0.4s var(--ease-spring);
}
.glass-sheet.open {
  opacity: 1;
  transform: none;
  backdrop-filter: blur(20px) saturate(180%);
  -webkit-backdrop-filter: blur(20px) saturate(180%);
}
```

Scrim: plain opacity fade (`0.25s ease`), slightly faster than the surface so the surface remains the star.

## 6. Gesture upgrades (only when a surface is truly draggable)

- **1:1 tracking** with Pointer Events + `setPointerCapture`; respect the grab offset; keep a short position/timestamp history for release velocity.
- **Velocity handoff**: the settle animation starts at the finger's release velocity (`velocity` option in Motion; normalized form `v / (target − current)`).
- **Momentum projection** for flicks: `projected = current + (v / 1000) · d / (1 − d)` with `d ≈ 0.998`; snap to the target nearest the *projection*, not the release point.
- **Decide reverse-vs-commit by velocity sign at release**, not by position alone.
- **Rubber-band at boundaries**: `(overshoot · dim · 0.55) / (dim + 0.55 · |overshoot|)` — progressive resistance, never a hard stop.
- Small movement threshold (~10px hysteresis) before committing to a drag direction.

## 7. Frame-level smoothness

- Animate **only `transform` and `opacity`** (compositor-friendly); add `will-change` only when motion is imminent and remove it afterward.
- `requestAnimationFrame` is the display-synced clock for JS-driven motion.

## 8. Gentle accessibility — three independent signals

Reduced motion does **not** mean zero visual feedback — it means a gentler, non-vestibular equivalent. Respond to all three OS accessibility preferences:

```css
/* 1. Reduced motion: strip spatial transforms & looping pulse, KEEP gentle 200ms state fades */
@media (prefers-reduced-motion: reduce) {
  .pressable:active,
  button:active,
  .seg button:active,
  .card:hover,
  .card:active,
  .glass-sheet {
    transform: none !important;
  }
  .glass-sheet {
    transition: opacity 200ms ease, background-color 200ms ease, color 200ms ease;
  }
  .live-dot {
    animation: none !important;
  }
}

/* 2. Reduced transparency: fall back glass to solid ground / surface */
@media (prefers-reduced-transparency: reduce) {
  .glass-nav {
    background: var(--bg);       /* solid #f5f5f7 */
    backdrop-filter: none;
    -webkit-backdrop-filter: none;
  }
  .glass-sheet {
    background: var(--surface);  /* solid #ffffff */
    backdrop-filter: none;
    -webkit-backdrop-filter: none;
  }
}

/* 3. Increased contrast: deepen hairlines & add explicit 1px card/panel borders */
@media (prefers-contrast: more) {
  :root {
    --hairline: rgba(0,0,0,0.22);
  }
  .card,
  .panel,
  .glass-sheet {
    border: 1px solid rgba(0,0,0,0.22);
  }
  .glass-nav {
    background: var(--bg);
    border-bottom-color: rgba(0,0,0,0.22);
  }
}
```

> ❌ **Anti-pattern — never write nuclear reduced-motion overrides:**
> ```css
> /* BAD: destroys gentle opacity/color state cues and makes the UI feel broken */
> @media (prefers-reduced-motion: reduce) {
>   *, *::before, *::after { transition-duration: 0.01ms !important; animation-duration: 0.01ms !important; }
> }
> ```
> Always strip **only** spatial displacement (`transform`) and looping animations, while preserving `opacity / background-color / color 200ms ease` transitions so users still perceive focus, hover, and open/close states.

Also: avoid full-viewport moving backgrounds, slow looping oscillations (near 0.2 Hz / 5s cycle), and abrupt brightness jumps.

## 9. Multimodal feedback (sparingly)

Causality (feedback fires on the causal event), harmony (visual/sound/haptic on the same frame), utility (only meaningful moments: success, error, commit, snap). Over-feedback trains people to ignore all of it — this is the motion version of "restraint is luxury".

---

## Motion self-check (gate for any interactive layer)

- [ ] Press feedback on `pointer-down` (`:active { transform: scale(0.97); transition: transform 100ms ease-out; }`) on buttons, pills, segmented controls, and clickable cards.
- [ ] Static prose and async lists have **zero** `opacity: 0 → 1` entrance animations (LCP protected).
- [ ] Enter/exit on the **same path**; `transform-origin` anchored to the trigger.
- [ ] Easing is `--ease-spring` / `--ease-out-quart` (or a real spring) — no `linear`, no default `ease`.
- [ ] Critically damped (`1.0`, zero bounce) by default; `~0.8` bounce only when the gesture carried momentum.
- [ ] Glass surfaces **materialize** (blur + scale + opacity together) with `inset 0 1px 0 rgba(255,255,255,0.65)` rim; scrim fades slightly faster.
- [ ] Input is **never locked** during transitions; interactive layers use CSS `transition` (not `@keyframes`) so mid-flight re-trigger reverses smoothly.
- [ ] Only `transform` / `opacity` animated.
- [ ] All three a11y media queries present: gentle `prefers-reduced-motion` (no `0.01ms` nuclear wipe), `prefers-reduced-transparency` (solid `#f5f5f7`/`#ffffff`), and `prefers-contrast: more` (`rgba(0,0,0,0.22)` hairline + `1px` card border).
