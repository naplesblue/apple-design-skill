# Checklist — the v3 gate before "done" (Anti-Card Edition)

Run this on any page/component before claiming it's finished. Every P0/P1 gate must pass — never waive anti-card red lines. Pair it with a visual compare against `reference.html`.

## Anti-slop & Macro Composition Gates (P0 / P1 — run FIRST)
- [ ] **Squint Test (P0):** zoom out to 25% (or blur your eyes) — can you point to **one** unmistakable L1 focal centerpiece within 1 second? A screen of uniform rounded white blocks fails immediately.
- [ ] **Strip-Box Test (P0):** mentally strip every card background and drop-shadow — is the visual hierarchy still crystal clear from type scale, weight, alignment, hairlines, and `--space-section` whitespace alone?
- [ ] **Zero Text-Only Cards (P0):** zero plain text items, KPI numbers, FAQs, news briefs, or spec tables sit inside rounded shadowed cards. Elevated card-like containers cover `< 30%` of the page, and equal-width multi-column photo `.card` grids appear at most **1** time per page (real photography only).
- [ ] **Alternating Rhythm & Scale Contrast (P1):** no two adjacent bands repeat the same container type or column structure; `H1 / Body ≥ 2.5×` (Display H1 uses `--size-display`); macro band spacing (`--space-section`) is `≥ 2×` internal element spacing (`--space-inner`).

## Open Canvas, Bands & Layout
- [ ] Web page ground defaults to open pure white `--canvas: #ffffff` (App/settings screens may use `--bg: #f5f5f7`), alternating full-bleed `.band` (`#ffffff`) ↔ `.band--alt` (`#f5f5f7`) ↔ `.band--dark` (`#1d1d1f`).
- [ ] Container centered (`--max-read: 720px` / `--max-grid: 1080px` / `--max-editorial: 1120px`), side padding `--pad-x: 22px`.
- [ ] Supporting L2 bands use asymmetric or open-canvas primitives (`.stat-strip`, `.lead-grid` `1.35fr 1fr`, `.ed-split` `4fr 7fr`); L3 indexes/briefs use `.open-list` (`2px solid var(--text)` top rule + `1px solid var(--hairline)` rows).
- [ ] Layout is flex/grid + `gap` — not inline elements + margin.

## Glass
- [ ] `backdrop-filter` appears **only** on sticky nav / overlay / colored CTA.
- [ ] No glass on plain content blocks, list rows, spec tables, sidebars, or ad slots.
- [ ] Sticky nav (`rgba(255,255,255,0.78)`) and floating sheets include the light-catching top rim (`inset 0 1px 0 rgba(255,255,255,0.65)`) and Vibrancy-safe secondary text contrast.
- [ ] Glass-on-color has blurred light orbs behind it (something to refract).

## Type
- [ ] System font stack (SF / PingFang) with `font-optical-sizing: auto` — no Inter/Roboto/Arial as the brand face.
- [ ] Font weights strictly use standard 4 tiers (`400 / 500 / 600 / 700`) — zero `550` or `650`.
- [ ] Bilingual `:lang()` split applied: `:lang(en)` body `line-height: 1.65`, H1 `-0.028em / 1.08`; `:lang(zh)` body `line-height: 1.85`, H1 `-0.018em / 1.18`.
- [ ] Micro-labels (`11–12px`) use slight positive tracking (`+0.01em` ~ `+0.04em`); type sizes & text-coupled spacing prefer `rem`/`em`.
- [ ] Numbers use `tabular-nums`; CJK↔Latin have a half-width space between them.

## Color
- [ ] Body world is grayscale (or `--text-on-dark` on `.band--dark`); color appears only as accent (one blue) / heat (one orange) / brand / live.
- [ ] No tinted backgrounds, colored left-bars, multi-color, or gradient washes on plain content.
- [ ] At most one accent color competing in a single view.

## Radius & Shadow (for earned containers only)
- [ ] Top-level radii taken from named tiers (`pill 999` / `chip 6` / `thumb 12` / `sheet 16` / `card 18` / `panel 22` / `hero 26`).
- [ ] Nested corners obey **Concentric Radii**: $R_{\text{inner}} = \max(6\text{px}, R_{\text{outer}} - \text{padding})$.
- [ ] Shadows are two-layer (tight contact + soft spread); elevated white cards/panels rely on `--sh-card`/`--sh-panel` alone with **no redundant `1px` outer border** (outer stroke only on dark surfaces or `prefers-contrast: more`).

## Motion & Gentle A11y
- [ ] Interactive controls (buttons, pills, segmented controls, clickable cards) respond on `pointer-down` with `:active { transform: scale(0.97); transition: transform 100ms ease-out; }`.
- [ ] Hover = gentle lift (`translateY(-2~-3px)`) on rare photo cards or subtle row tint, `0.15–0.25s`.
- [ ] **Zero** `opacity: 0 → 1` entrance keyframes on static prose or async-rendered lists (protects LCP).
- [ ] `prefers-reduced-motion: reduce` strips only spatial transforms and loops while keeping `opacity / background-color / color 200ms ease` (never `* { transition-duration: 0.01ms !important }`).
- [ ] `prefers-reduced-transparency: reduce` (solid `--canvas`/`--surface`) and `prefers-contrast: more` (`rgba(0,0,0,0.22)` hairline, `rgba(0,0,0,0.45)` hairline-strong, `1px` border on cards/panels) handled.
- [ ] Touch targets `≥44px`; mobile collapses cleanly (`< 760px`: `.lead-grid`/`.ed-split` → `1fr`, `.stat-strip` → `2×2`).

## Restraint
- [ ] Removed avoidable noise: extra icons, stat padding, decorative emoji, fake striped/gradient placeholder thumbnails, "in today's world" filler.
- [ ] Every element carries meaning; buttons use specific verb/noun labels (`Compare Specs`, `Read Teardown`) rather than generic `More` / `Submit`.

## Interactive layers (if applicable — full list in `motion.md`)
- [ ] Enter/exit on the same path; `transform-origin` anchored to the trigger.
- [ ] `--ease-spring` / `--ease-out-quart` (no `linear` / default `ease`); critically damped (`1.0`, zero bounce) unless the gesture carried momentum (`~0.8`).
- [ ] Glass materializes (blur + scale + opacity together); interactive layers use CSS `transition` (not `@keyframes`) so mid-flight interruption reverses smoothly.

## Editorial / publication (if using `editorial.md`)
- [ ] Desktop deep-reading uses `--max-editorial: 1120px` (`720px` prose + `56px` gap + `300px` sticky rail), collapsing cleanly below `1120px`.
- [ ] Spec comparisons (`.cmp-table`) and news briefs (`.nr-briefs`) sit directly on the open canvas with `2px solid var(--text)` top anchor rules, hairline rows, `tabular-nums`, and 16px SVG line icons — zero outer white box/shadow.
- [ ] `.ad-slot` uses `#fbfbfd`, `10.5px` uppercase disclosure label, hard-locked `min-height` (`CLS = 0`), and hides cleanly when unfilled.
- [ ] Real photos lock `aspect-ratio` + explicit `width`/`height`; text-only briefs have zero fake thumbnails.

## Interaction Foundations & Final
- [ ] Every screen answers: where am I / where can I go / what's there / how out.
- [ ] Controls sit next to what they affect; inline validation; undo over confirmation dialogs (confirm only irreversible).
- [ ] Sticky chrome uses scroll-edge (hairline appears only when content scrolls beneath), not a permanent border.
- [ ] Side-by-side, it looks like it belongs on the same page as `reference.html`.
