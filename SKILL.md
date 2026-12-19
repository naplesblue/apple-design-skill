---
name: apple-liquid-glass
description: Build Apple-grade web UI — the "macOS Liquid Glass" aesthetic (v3, anti-card edition). Use when designing or building any page, component, publication, or interface that should feel like the latest Apple (apple.com / Apple Newsroom / Apple Compare / macOS): open pure-white canvas with full-bleed alternating bands (#ffffff / #f5f5f7 / #1d1d1f), strict Container Budget (< 30% elevated boxes; zero text-only/KPI/FAQ cards), mandatory 3-tier Hierarchy Contract (L1 focal / L2 asymmetric support / L3 open hairline list), alternating section rhythm, optical bilingual typography (:lang(en)/:lang(zh), standard 400/500/600/700 weights), concentric radii, frosted glass with light-catching edges only where layers overlap, instant pointer-down feedback, interruptible spring motion, and gentle accessibility. Portable across projects (any stack) — ships tokens, open-canvas primitives, copy-paste components, editorial/comparison patterns, line icons, a living reference page, and a self-check. Trigger on "Apple style", "liquid glass", "make it look like apple.com", "clean Apple UI", "苹果风", "液态玻璃".
---

# Apple Liquid Glass — Design Skill (v3 · Anti-Card Edition)

You are designing in the **latest Apple visual language**: open, architectural, unmistakably focal. The goal is that a user feels "this looks like Apple" within 1.5 seconds — not by stacking white rounded boxes on a grey page, but through **open canvas, decisive scale contrast, alternating full-bleed bands, hairline order, and surgical glass**.

> One sentence: **Open white canvas + full-bleed alternating bands (`#ffffff` ↔ `#f5f5f7` ↔ `#1d1d1f`) + hairline order + one unmistakable L1 focal hero; containers must be earned, and glass appears only where layers overlap.**

## When to use
- Building any web page / publication / landing / product showcase / app screen meant to feel Apple-grade (App / iOS screens: also read `app.md`; long-form media / reviews / spec comparisons: also read `editorial.md`).
- Redesigning a UI that feels "AI-carded", boxed-in, flat, or lacking visual hierarchy.
- The user mentions Apple, apple.com, Apple Newsroom, macOS, liquid glass, 苹果风, 液态玻璃, or "clean / premium / minimal".

## The 5 philosophy rules (decide by these, in order)

1. **Open canvas + full-bleed bands > boxed cards (Container Budget `< 30%`).** Web pages default to an open pure-white canvas (`--canvas: #ffffff`) divided by full-bleed alternating bands (`.band` `#ffffff` ↔ `.band--alt` `#f5f5f7` ↔ `.band--dark` `#1d1d1f`), generous section whitespace (`--space-section: clamp(56px, 8vw, 96px)`), and hairlines (`--hairline` / `--hairline-strong`). Elevated rounded boxes (`border-radius` + `box-shadow`) must be **earned** by content — never default. Text items, KPIs, FAQs, spec tables, and news briefs are **strictly forbidden** from sitting in individual cards. Elevated card-like containers must account for `< 30%` of the page, with at most **1** equal-width multi-column photo card grid per page. (App / settings screens may still use `--bg: #f5f5f7` + grouped `.panel`s.)
2. **One unmistakable L1 focal point + alternating rhythm.** Every page has **exactly one L1 hero** commanding ≥ 45% of above-the-fold attention (`H1 / Body ≥ 2.5×`, using `--size-display`), supported by asymmetric L2 modules (e.g. `1.35fr 1fr` lead grid or `4fr 7fr` editorial split) and high-density borderless L3 open hairline lists. Adjacent sections **never** repeat the same container or column structure.
3. **Glass is seasoning, not the dish.** `backdrop-filter` frost (with `inset 0 1px 0 rgba(255,255,255,0.65)` light-catching edge) appears **only** where layers truly overlap: sticky nav, modals/popovers/sheets, colored CTA chips. Plain content, spec tables, sidebars, and ad slots never use glass.
4. **Hierarchy from scale + weight + grayscale + whitespace, not boxes or color.** The body world is black-white-grey with standard 4-tier weights (`400 / 500 / 600 / 700`). Section spacing is ≥ `2×` internal element spacing. Color is only for *accent* (one blue), *heat* (one orange), *brand/live*.
5. **Apple quality lives in details.** Optical sizing, `:lang(en)`/`:lang(zh)` tracking & leading, concentric nested radii ($R_{\text{inner}} = \max(6\text{px}, R_{\text{outer}} - \text{padding})$), no redundant `1px` outer border on shadowed cards, `tabular-nums`, zero-latency `pointer-down` press (`scale(0.97)`), zero LCP-blocking entrance fades, and gentle 3-signal accessibility.

## Interaction foundations (reason with these names, beyond the visual)

- **Wayfinding — every screen answers four questions:** Where am I? Where can I go? What's there? How do I get out? Never trap the user.
- **Feedback comes in four kinds:** status, completion, warning, error. Validate inline, not on submit; expose ongoing status.
- **Grouping & mapping.** Place a control next to what it affects; arrange controls to mirror what they change. If a control needs a label to be understood, the mapping is weak.
- **Agency & forgiveness.** Easy undo beats confirmation dialogs; reserve confirmations for genuinely destructive, irreversible actions (overuse trains click-through).
- **Direct, specific labels beat safe generic ones.** `Compare Specs` / `Read Teardown` / `中文` / `EN`, never vague `More` or `Submit`. Specificity creates predictability.

## Two modes

- **Build** — making new UI. Follow the workflow below.
- **Review** — auditing existing CSS / a page / a component for "is this Apple / make it consistent". Use `review.md` (find the real visual surface → run Squint Test & Strip-Box Test → score against v3 → prioritized findings → fix toward open-canvas primitives & tokens).

## Workflow — Build mode (follow in order)

1. **Write the 3-line Hierarchy Contract BEFORE writing any HTML/CSS:**
   - **L1 (Sole Focal Hero):** Name the single visual centerpiece commanding ≥ 45% above-the-fold attention (`H1 / Body ≥ 2.5×`).
   - **L2 (Asymmetric Support):** List the 2–3 supporting bands (each ≤ 50% of L1's visual mass, using asymmetric splits like `1.35fr 1fr` or `4fr 7fr` — never an equal card wall).
   - **L3 (Dense Background / Index / Briefs):** Specify what drops into zero-shadow, borderless **Open Hairline Lists** (`.open-list`) or tight metadata strips.
2. **Read `design-system.md`** — the full v3 spec (open canvas + full-bleed bands, Container Budget, scale-contrast ratios, optical bilingual `:lang()` typography, standard `400/500/600/700` weights, concentric radii, no-outer-border shadow rule, glass rim + Vibrancy).
3. **Drop in `tokens.css`** — the `:root` custom properties (including `--canvas`, `--band-alt`, `--band-dark`, `--hairline-strong`, `--space-section`, `--text-on-dark`), open-canvas primitives (`.band`, `.stat-strip`, `.lead-grid`, `.open-list`, `.ed-split`), `:lang(en)`/`:lang(zh)` rules, `.glass-nav`/`.glass-sheet`/`.pressable`, and three gentle `prefers-reduced-*` media queries.
4. **Pick a band rhythm & page recipe from `patterns.md`** — enforce **Alternating Rhythm** (adjacent bands never repeat container or column structure) and run the decision trees (open canvas vs alternating band vs open list vs rare photo card).
5. **Compose from `components.md`** — start with the **5 anti-card / asymmetric primitives** (`.band`, `.stat-strip`, `.lead-grid`, `.open-list`, `.ed-split`), plus `.glass-nav`, segmented pills, buttons, and colored glass CTA. Only reach for `.panel` (App settings/forms/overlays) or `.card` (≤ 1 real-photo grid per page) when their strict criteria are met.
6. **Optional domain extensions:**
   - **Long-form media, hardware/product reviews, spec comparisons, or content publications** → **read `editorial.md`** for the `720px + 300px` (`--max-editorial: 1120px`) two-column grid, **open-canvas hairline** Apple Compare spec matrix (`.cmp-table`), **open-canvas** Newsroom brief rows, and CLS=0 `.ad-slot`.
   - **App / iOS screens** (mobile mockup, app 原型, anything inside a phone) → **read `app.md`** for the mobile shell (exact iPhone device frame, large-title-collapse nav, tab bar, edge-anchored bottom sheet, safe areas, touch targets).
   - **Icons** (tab bar, comparison indicators, actions) → **read `icons.md`** (curated Lucide 24-grid inline line icons, grayscale `currentColor`, accent only on action/active — no grey squares, no red/green emoji).
7. **Interactive layers & motion** (dialog / sheet / popover / drawer / anything summoned & dismissed) → **read `motion.md`** and apply fluid motion: `pointer-down` `:active { scale(0.97) }`, critically damped (`1.0`) default (`~0.8` only with momentum), same-path enter/exit anchored to trigger `transform-origin`, materialize (blur + scale + opacity), CSS `transition` only (no `@keyframes`) for interruptibility, and the three gentle `prefers-reduced-*` queries. Static prose and async lists keep **zero** entrance `opacity` animations (LCP protection).
8. **Check against `reference.html`** — open it; your output must share the same open-canvas breathing room, unmistakable L1 scale contrast, and alternating band cadence.
9. **Run the gate** — `checklist.md` (including **Squint Test**, **Strip-Box Test**, **Zero Text-Only Cards**, and **Alternating Rhythm**) before claiming done.

> Portable: these files assume **no framework**. In React/Vue/etc., translate the CSS to your styling system but keep the *exact* token values, open-canvas band alternation, Container Budget, and glass-only-on-overlap rule.

## Anti-slop — what makes it NOT Apple (avoid every one)

- ❌ **Card-stacking / white-box wallpaper (AI slop #1)**: putting every section, stat, FAQ, or text item inside a white rounded shadowed box on a grey page. → open `--canvas: #ffffff` + full-bleed `.band` / `.band--alt` / `.band--dark` + hairlines; elevated boxes `< 30%`.
- ❌ **Flat page with no L1 focal point**: uniform medium headings and equal-sized grids where nothing leads the eye. → 1 unmistakable L1 hero (`H1 / Body ≥ 2.5×`, ≥ 45% above-the-fold attention) + asymmetric L2 + dense L3.
- ❌ **Text-only / KPI / FAQ / spec cards**: boxing 4 numbers into 4 KPI cards or wrapping a spec table inside a shadowed card inside a panel. → `.stat-strip` (naked tabular numbers + vertical hairlines), `.open-list`, and borderless `.cmp-table`.
- ❌ **Repetitive section cadence**: stacking panel on panel or 3-column card grid on 3-column card grid. → alternate container and column geometry between every adjacent band.
- ❌ **Redundant `1px` outer border on shadowed white cards**: stacking `border: 1px solid ...` on `--sh-card`. → `--sh-card` alone on light ground (outer border only on dark surfaces or `prefers-contrast: more`).
- ❌ **Non-concentric nested corners**: putting a `12px` or `18px` image inside an `18px` padded card. → $R_{\text{inner}} = \max(6\text{px}, R_{\text{outer}} - \text{padding})$.
- ❌ **Glass everywhere**: blurring plain content blocks, spec tables, sidebars, or ad slots. → glass only on nav / overlay / CTA.
- ❌ **Non-standard font weights (`550` / `650`) & unsplit bilingual leading**: CJK fallback fonts jump weights; English at `1.9` line-height looks scattered. → standard `400 / 500 / 600 / 700` + `:lang(en)` `1.65` / `:lang(zh)` `1.85`.
- ❌ **Nuclear reduced-motion (`* { transition-duration: 0.01ms !important }`)**: destroys gentle state feedback. → strip only spatial `transform` & loops; keep `opacity / background-color / color 200ms ease`.
- ❌ **Entrance `opacity: 0 → 1` fades on static prose / async feeds**: hurts first-paint LCP and risks stuck-at-0 bugs. → render immediately.
- ❌ **Fake striped / pseudo-3D gradient placeholder thumbnails**: stuffing decorative boxes next to text-only briefs. → `.open-list` clean text rows; real photos lock `aspect-ratio`.
- ❌ **Color as decoration**: tinted backgrounds, multi-color, rainbow gradients, warm cream/beige ground, purple-gradient-on-white hero, hard black borders, heavy single drop-shadows, red/green emoji tables, generic fonts (Inter/Roboto/Arial), "in today's fast-paced world" filler.

## Self-check (gate before "done")
- [ ] **Squint Test (P0):** zoomed to 25%, one unmistakable L1 focal point jumps out in < 1s; no wall of uniform rounded boxes.
- [ ] **Strip-Box Test (P0):** stripping all card fills/shadows still leaves clear hierarchy from type scale, weight, alignment, and `--space-section` whitespace.
- [ ] **Zero Text-Only Cards (P0):** no plain text items, KPIs, FAQs, briefs, or spec tables sit inside rounded shadowed cards; elevated containers `< 30%` of page; equal-width photo card grid ≤ 1 per page.
- [ ] **Alternating Rhythm & Scale Contrast (P1):** no two adjacent bands share the same container/column layout; `H1 / Body ≥ 2.5×`; section gap ≥ `2×` inner gap.
- [ ] Web canvas defaults to open `--canvas: #ffffff` with full-bleed `.band--alt` (`#f5f5f7`) / `.band--dark` (`#1d1d1f`) alternation (App/settings may use `--bg: #f5f5f7`).
- [ ] Glass appears **only** on nav / overlay / CTA, with `inset 0 1px 0 rgba(255,255,255,0.65)` rim and Vibrancy contrast.
- [ ] `font-optical-sizing: auto`; standard weights `400 / 500 / 600 / 700` only; `:lang(en)` (`1.65`) / `:lang(zh)` (`1.85`) split; negative title tracking, positive micro-label tracking (`+0.01–0.04em`); numbers `tabular-nums`.
- [ ] Concentric nested radii ($R_{\text{inner}} = \max(6\text{px}, R_{\text{outer}} - \text{padding})$); no redundant `1px` outer border on shadowed white cards.
- [ ] Instant `:active { transform: scale(0.97); transition: transform 100ms ease-out; }` on pressable controls; **zero** entrance opacity fades on static/async content; gentle 3-signal a11y (`prefers-reduced-motion`, `prefers-reduced-transparency`, `prefers-contrast`).
- [ ] Visually matches `reference.html`.

## Files in this skill
- `design-system.md` — full v3 spec + open-canvas & band philosophy + Container Budget + scale-contrast ratios + optical bilingual typography + concentric radii.
- `tokens.css` — `:root` custom properties, open-canvas primitives (`.band`, `.stat-strip`, `.lead-grid`, `.open-list`, `.ed-split`), `:lang()` rules, glass rim, `:active` press, and gentle a11y media queries.
- `components.md` — copy-paste HTML+CSS starting with the 5 anti-card/asymmetric primitives, followed by core controls and strictly scoped `.panel`/`.card`.
- `editorial.md` — optional brand-neutral extension for long-form media, `720px + 300px` editorial grid, open-canvas hairline Apple Compare spec matrix, CLS=0 `.ad-slot`, and open-canvas Newsroom briefs.
- `patterns.md` — Hierarchy Contract, alternating rhythm formulas, page-level recipes, and anti-card decision trees.
- `checklist.md` — the standalone v3 "done" gate (with P0/P1 anti-slop tests).
- `motion.md` — fluid interaction layer: `pointer-down` press, critical damping (`1.0` default / `~0.8` momentum), interruptibility, same-path + anchored origin, materialize, gesture physics, gentle reduced-motion.
- `app.md` — App / iOS shell layer: device frame (exact iPhone spec), status bar, large-title-collapse nav, tab bar, edge-anchored bottom sheet, safe areas, mobile-first rules.
- `icons.md` — line-icon layer: Lucide-based inline set (24-grid, one stroke), grayscale `currentColor` with accent only on action/active, size table, restraint rules.
- `review.md` — Review-mode workflow for auditing existing UI against v3 P0/P1 anti-card gates.
- `reference.html` — rendered v3 "living style guide" (open it; your ground truth).
