# Apple Liquid Glass — design system spec (v3 · Anti-Card Edition)

The full reference. `SKILL.md` is the workflow + philosophy; this is the detailed ground truth. Values and open-canvas primitives live in `tokens.css`; paste-ready blocks in `components.md`; editorial/publication layouts in `editorial.md`; the rendered showcase in `reference.html`.

---

## 0. Philosophy (priority order when deciding)
1. **Open canvas + full-bleed bands > boxed cards.** Web pages default to an open pure-white canvas (`--canvas: #ffffff`) structured by full-bleed alternating bands (`.band` `#ffffff` ↔ `.band--alt` `#f5f5f7` ↔ `.band--dark` `#1d1d1f`), generous macro whitespace (`--space-section`), and hairline rules. Elevated rounded boxes must be **earned** — never default.
2. **Decisive 3-tier hierarchy + alternating rhythm.** Every page has **1** unmistakable L1 focal hero (`H1 / Body ≥ 2.5×`, ≥ 45% above-the-fold attention), asymmetric L2 supporting bands, and borderless L3 open hairline lists. Adjacent sections never repeat the same container or column geometry.
3. **Glass is seasoning.** `backdrop-filter` only where layers overlap (nav / overlay / colored CTA).
4. **Hierarchy from scale + weight + grayscale + whitespace**, not boxes or color. Color = accent only.
5. **Quality is in the details.** Optical sizing, `:lang()`-tuned tracking & leading, strict `400/500/600/700` weights, concentric radii, no redundant `1px` outer border on shadowed cards, `tabular-nums`, hairlines, light-catching glass edges, instant pointer-down feedback, and gentle 3-signal a11y.

---

## 1. Open Canvas, Full-Bleed Bands & Container Budget

### Canvas & Band Polarity
- **Web pages (editorial, landing, showcase, index, comparison):** default to **open pure white** `--canvas: #ffffff`. Create macro separation with **full-bleed alternating bands** (`100%` viewport width) and `--space-section: clamp(56px, 8vw, 96px)` vertical padding — **not** by placing white rounded boxes onto a grey page.
  - `.band` — `--canvas: #ffffff` (primary reading, L1 hero, open hairline lists, borderless spec tables).
  - `.band--alt` — `--band-alt: #f5f5f7` (cool Apple light-grey band for naked stat strips, asymmetric lead grids, secondary modules).
  - `.band--dark` — `--band-dark: #1d1d1f` with `--text-on-dark: #f5f5f7` (high-contrast closing band, focal hardware showcase, or restrained dark CTA).
- **App / iOS / Settings screens (`app.md`):** may still use `--bg: #f5f5f7` with grouped white `.panel`s, matching iOS Settings / macOS System Settings conventions.

### Container Budget (hard ceiling)
Elevated rounded containers (`border-radius` + `box-shadow`, i.e. `.card` / `.panel`) are a scarce resource:
- **Hard forbidden inside cards:** plain text list items, KPI / metric numbers, FAQs, spec/comparison tables, news briefs, and article prose. Use `.stat-strip`, `.open-list`, `.ed-split`, and open `.cmp-table` directly on the canvas or band.
- **Page-level ceiling:** elevated card-like containers must cover **`< 30%`** of total page content area.
- **Equal-width grid ceiling:** an equal-width multi-column `.card` grid may appear **at most once per page**, and **only** when every card carries a real photograph representing an independent pickable object (product, gallery item, physical hardware).

---

## 2. Color

### Neutrals (skeleton)
| Role | Token | Value |
|---|---|---|
| Open Web canvas | `--canvas` | `#ffffff` |
| Full-bleed alt band / App ground | `--band-alt` / `--bg` | `#f5f5f7` (cool — never warm/cream) |
| Full-bleed dark band | `--band-dark` | `#1d1d1f` |
| Elevated surface (earned only) | `--surface` | `#ffffff` |
| Row hover / native ad slot | `--hover` | `#fbfbfd` |
| Text primary | `--text` | `#1d1d1f` |
| Text body / secondary | `--text-body` / `--text-2` | `#424245` (long body) / `#6e6e73` (summary, meta) |
| Text tertiary / quaternary | `--text-3` / `--text-4` | `#86868b` / `#aeaeb2` |
| Faint (numbers, arrows) | `--faint` | `#d2d2d7` |
| Text on dark band | `--text-on-dark` / `--text-on-dark-2` | `#f5f5f7` / `#a1a1a6` |
| Hairline divider (internal) | `--hairline` | `rgba(0,0,0,0.07)` (`0.22` under `prefers-contrast: more`) |
| Strong hairline (section / table head) | `--hairline-strong` | `rgba(0,0,0,0.16)` (`0.45` under `prefers-contrast: more`) |
| Dark-band hairline | `--hairline-dark` | `rgba(255,255,255,0.14)` |

### Accents (emphasis ONLY)
| Role | Token | Value |
|---|---|---|
| Apple blue (action/link/focus) | `--accent` / `--accent-link` | `#0071e3` (on tint: `#0066cc`; on dark: `#2997ff`) |
| Indigo (gradient 2nd stop) | `--indigo` | `#5e5ce6` |
| Platform/brand (e.g. X) | `--x-blue` | `#1d9bf0` |
| Heat (hottest) | `--heat` / `--heat-bg` | `#ff6b00` / `rgba(255,107,0,0.1)` |
| Live / online | `--live` | `#30d158` (pulsing) |

### Signature gradients (hero / CTA / focal art ONLY)
- blue-purple `linear-gradient(135deg,#0a84ff,#5e5ce6)` · warm `#ff9f0a→#ff375f` · green-blue `#30d158→#0a84ff` · CTA `#0071e3→#5e5ce6`

> **Forbidden:** full-bleed gradient washes, inventing new hues, warm cream/beige ground, multiple accent colors competing in one view.

---

## 3. Type & Scale Contrast — optical sizing, bilingual `:lang()` split & standard weights

### System stacks (never Inter / Roboto / Arial as the brand face)
```css
--font:    -apple-system, BlinkMacSystemFont, 'SF Pro Text', 'SF Pro Display',
           'Helvetica Neue', 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', sans-serif;
--font-en: -apple-system, BlinkMacSystemFont, 'SF Pro Text', 'SF Pro Display', 'Helvetica Neue', sans-serif;
--font-zh: -apple-system, BlinkMacSystemFont, 'PingFang SC', 'Hiragino Sans GB', 'SF Pro Text', 'Microsoft YaHei', sans-serif;
```
Always enable on root: `font-optical-sizing: auto; -webkit-font-smoothing: antialiased;`

### Standard 4-tier font weights (strict)
Use **only** `400 / 500 / 600 / 700`. **Never use non-standard `550` or `650`** — CJK fallback fonts (PingFang SC, Microsoft YaHei) round intermediate weights unpredictably, causing visible weight jumps between Latin and Chinese characters.

### Scale Contrast Table (anti-flatness law)
Flat AI pages fail because headings are barely larger than body copy (`1.4×–1.6×`) and section gaps match inner gaps. Enforce decisive contrast:

| Role | Size | Ratio vs. Body (`16px`) | Weight | Tracking | Line-height |
|---|---|---|---|---|---|
| **L1 Display / Hero H1** | `clamp(2.25rem, 5.5vw, 3.75rem)` (`36–60px`) | **`≥ 2.5×`** (`3.5×` desktop) | `700` | `:lang(en)` `-0.028em` / `:lang(zh)` `-0.018em` | `:lang(en)` `1.08` / `:lang(zh)` `1.18` |
| **L2 Band / Section H2** | `clamp(1.5rem, 3.4vw, 2.125rem)` (`24–34px`) | `1.5×–2.1×` | `700` | `-0.022em` | `1.2` |
| **L2/L3 Item Title H3** | `1.0625rem–1.1875rem` (`17–19px`) | `1.06×–1.18×` | `600` | `-0.012em` | `1.38–1.45` |
| **Naked Stat Value** | `clamp(1.75rem, 3.6vw, 2.5rem)` (`28–40px`) | `1.75×–2.5×` | `700` | `-0.03em` | `1.05` (`tabular-nums`) |
| **Long Body** | `clamp(1rem, 2vw, 1.0625rem)` (`16–17px`) | `1.0×` (baseline) | `400` | `:lang(en)` `0` / `:lang(zh)` `0.005em` | `:lang(en)` **`1.65`** / `:lang(zh)` **`1.85`** |
| **Summary / Lede** | `1.0625rem–1.25rem` (`17–20px`) | `1.06×–1.25×` | `400` | `0` | `1.55–1.65` |
| **Meta / Byline** | `0.75rem–0.84375rem` (`12–13.5px`) | `0.75×–0.84×` | `400` / `500` | `0` | `1.55` |
| **Micro-label / Kicker** | `0.6875rem–0.75rem` (`11–12px`) | `0.69×–0.75×` | `500` / `600` | **`+0.01em` ~ `+0.04em`** (all-caps up to `0.10em`) | `1.3` |

### Bilingual `:lang()` split & optical rules
- **Inverse tracking & leading law**: large display text wants negative tracking and tight leading; small micro-labels (`11–12px`) want slight positive tracking (`+0.01em` ~ `+0.04em`) for legibility.
- **`:lang(en)` vs `:lang(zh)`**: split via `:lang(en)` (`line-height: 1.65`, H1 `-0.028em / 1.08`) and `:lang(zh)` (`line-height: 1.85`, H1 `-0.018em / 1.18`).
- **Dynamic Type & zoom**: prefer `rem` / `em` for type sizes and text-coupled spacing.
- **Numbers & truncation**: all metrics, prices, counts, and spec tables use `font-variant-numeric: tabular-nums`; multiline clamp via `-webkit-line-clamp`.

---

## 4. Spacing Rhythm · Concentric Radii · Shadow

### Macro vs. Micro Spacing Law
- **Macro band padding:** `--space-section: clamp(56px, 8vw, 96px)` — must be **`≥ 2×`** the spacing between sibling elements inside a band (`--space-inner: clamp(20px, 3vw, 32px)`). Whitespace replaces card borders.
- **Layout widths (three tiers):**
  - `--max-read: 720px` — single-column reading, detail pages, forms/settings.
  - `--max-grid: 1080px` — open-canvas bands, asymmetric lead grids, naked stat strips.
  - `--max-editorial: 1120px` — desktop deep-reading two-column layout (`720px` main prose + `56px` gap + `300px` sticky auxiliary rail; see `editorial.md`).
- Side padding `--pad-x: 22px`. Always flex/grid + `gap` (never inline + margin).

### Radius tiers & Concentric Radii formula
Named tiers (for earned containers, media, pills, and overlays):
`pill 999px` · `chip 6px` · `thumb 12px` · `sheet button 16px` · `card 18px` · `panel 22px` · `hero/CTA 26px`.

**Concentric Radii (nested corners):** whenever a rounded element sits inside a padded rounded container, compute the inner radius so the corner arcs stay parallel:

$$R_{\text{inner}} = \max(6\text{px}, R_{\text{outer}} - \text{padding})$$

- Outer `--r-card: 18px` with `padding: 8px` → inner photo radius = `10px`.
- Outer `--r-panel: 22px` with `padding: 10px` → inner sub-block radius = `12px` (`--r-thumb`).

### Shadow & the "no redundant outer border" iron rule
Always two-layer (tight contact + soft spread); never one hard drop-shadow:
- **card** `0 1px 2px rgba(0,0,0,.04), 0 8px 24px rgba(0,0,0,.05)`
- **panel** `0 1px 3px rgba(0,0,0,.05), 0 14px 40px rgba(0,0,0,.05)`
- **hover lift** `0 12px 32px rgba(0,0,0,.1)` (with `translateY(-3px)`)
- **colored CTA** `0 20px 54px rgba(0,113,227,.24)` (tinted)
- **overlay (modal/sheet/popover)** `0 2px 8px rgba(0,0,0,.10), 0 30px 80px rgba(0,0,0,.24)`

**No redundant outer border:** elevated white cards/panels on `#f5f5f7` separate via `--sh-card` / `--sh-panel` alone — **never stack a `1px` solid outer border on top of a shadowed white card**. Reserve outer `1px` strokes for dark surfaces or `@media (prefers-contrast: more)`. On open white `#ffffff` canvas, prefer **zero shadow + hairline dividers** (`.open-list`, `.stat-strip`, `.cmp-table`).

### Component greys & touch targets
- **Component greys**: `--track: #e8e8ed` for progress/meter tracks and toggle-off fills; toggle-on fill = the view's one accent.
- **Touch targets**: controls need `≥44px` hit area even when the visual is smaller.

---

## 5. Liquid-glass recipe (only where layers overlap)

**Sticky nav (light-catching top edge + scroll-triggered bottom hairline):**
```css
.glass-nav {
  background: rgba(255,255,255,0.78);
  backdrop-filter: saturate(180%) blur(20px);
  -webkit-backdrop-filter: saturate(180%) blur(20px);
  border-bottom: 1px solid transparent;
  box-shadow: var(--sh-glass-edge);
  transition: border-color 0.3s var(--ease-out-quart), box-shadow 0.3s var(--ease-out-quart);
}
.glass-nav.scrolled {
  border-bottom-color: var(--hairline);
  box-shadow: var(--sh-glass-edge), 0 1px 12px rgba(0,0,0,0.04);
}
```
```js
addEventListener('scroll', () => nav.classList.toggle('scrolled', scrollY > 8), { passive: true });
```

**Floating sheet / overlay:**
```css
.glass-sheet {
  background: rgba(245,245,247,0.8);
  backdrop-filter: saturate(180%) blur(20px);
  -webkit-backdrop-filter: saturate(180%) blur(20px);
  box-shadow: var(--sh-glass-edge), var(--sh-overlay);
}
```

**Glass element on a colored ground (CTA):**
```css
.glass-chip {
  background: rgba(255,255,255,0.16);
  border: 1px solid rgba(255,255,255,0.22);
  box-shadow: inset 0 1px 0 rgba(255,255,255,0.28);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
}
```
Glass needs **something to refract**: place blurred light orbs (`filter:blur(46–50px)` translucent circles) behind glass elements on colored CTAs.

✅ Glass: nav, modal/popover/sheet, labels inside a colored CTA, source badge on hero art.
❌ Not glass: plain content blocks, list rows, spec tables, sidebars, ad slots.

### Material depth & Vibrancy grammar
- **Light-catching edge**: `inset 0 1px 0 rgba(255,255,255,0.65)` gives translucent chrome a physical top rim.
- **Vibrancy for text on glass**: over blurred surfaces, promote secondary labels to `--text-2` or `--text` with `font-weight: 500–600` so scrolled content underneath doesn't wash out legibility.
- **Never stack a light translucent surface on another**.

---

## 6. Motion & gentle accessibility
- **Static content — zero entrance fades**: hover lift (`translateY(-2~-3px)` + `--sh-lift` on earned photo cards), instant `:active { transform: scale(0.97); transition: transform 100ms ease-out; }` on pointer-down, pulse dot, segmented slide. **Never put `opacity: 0 → 1` entrance keyframes on static prose or async lists** (protects LCP).
- **Interactive layers (dialog/sheet/popover/drawer)**: full fluid treatment in `motion.md` — critically damped (`1.0`) default, `~0.8` only with momentum, same-path enter/exit anchored to trigger `transform-origin`, materialize (blur+scale+opacity), CSS `transition` only (no `@keyframes`) for mid-flight interruptibility.
- **Three gentle a11y signals**: `prefers-reduced-motion: reduce` strips spatial transforms and loops while preserving `opacity/background-color/color 200ms ease` (never `* { transition-duration: 0.01ms !important }`); `prefers-reduced-transparency: reduce` falls back glass to solid `--canvas`/`--surface`; `prefers-contrast: more` deepens `--hairline` (`0.22`) and `--hairline-strong` (`0.45`) and adds `1px` borders to elevated cards/panels.

## 7. Responsive & Copy
- Mobile-first; fluid sizes via `clamp()` and `rem`/`em`. One design adapts PC↔mobile.
- Editorial two-column (`--max-editorial: 1120px`) collapses to single column below `1120px`.
- Breakpoint `760px` / `680px`: `.lead-grid`, `.ed-split`, `.open-row--media` collapse to 1 column; `.stat-strip` collapses to 2×2; hide secondary info (`.hide-sm`); touch targets ≥ 44px.
- CJK + Latin: half-width space between them ("iPhone 17 Pro 号称…"). Specific verb/noun button labels (`Compare Specs`, `Read Teardown`, `中文` / `EN`) — never vague `More` or `Submit`.

## 8. Token quick-ref (v3)
```
canvas #ffffff · band-alt/bg #f5f5f7 · band-dark #1d1d1f · hover #fbfbfd · track #e8e8ed
text #1d1d1f #424245 #6e6e73 #86868b #aeaeb2 #d2d2d7 · on-dark #f5f5f7 #a1a1a6
hairline rgba(0,0,0,.07) · hairline-strong rgba(0,0,0,.16) · hairline-dark rgba(255,255,255,.14)
accent #0071e3 (dark #2997ff) · indigo #5e5ce6 · X #1d9bf0 · heat #ff6b00 · live #30d158
weights 400 / 500 / 600 / 700 (no 550 / 650) · optical-sizing: auto · display clamp(2.25rem,5.5vw,3.75rem)
:lang(en) body lh 1.65, H1 -0.028em/1.08 · :lang(zh) body lh 1.85, H1 -0.018em/1.18 · micro +0.01~0.04em
radius pill 999 · chip 6 · thumb 12 · sheet 16 · card 18 · panel 22 · hero 26
concentric inner: max(6px, R_outer - padding) · elevated boxes < 30% of page
container 720 read / 1080 grid / 1120 editorial · pad 22 · space-section clamp(56px,8vw,96px)
glass(nav) rgba(255,255,255,.78)+blur20 saturate180 + inset 0 1px 0 rgba(255,255,255,.65)
```
