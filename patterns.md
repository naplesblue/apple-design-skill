# Patterns — Hierarchy Contract, alternating rhythm & decision trees (v3)

Open-canvas primitives (`components.md`) and editorial blocks (`editorial.md`) are the bricks; this is how you compose a page that looks genuinely Apple instead of a flat wall of rounded cards.

---

## 1. Mandatory 3-Line Hierarchy Contract (write BEFORE coding)

Before writing a single line of HTML/CSS, declare the page's three visual tiers in 3 lines:

1. **L1 — Sole Focal Hero:** Exactly **1** visual centerpiece per page, commanding **≥ 45%** of above-the-fold attention. Headline uses `--size-display` (`clamp(2.25rem, 5.5vw, 3.75rem)`) so `H1 / Body ≥ 2.5×`.
2. **L2 — Asymmetric Support (2–3 bands):** Visual weight clearly smaller than L1 (≤ 50% of L1). Use asymmetric geometry (`.lead-grid` `1.35fr 1fr`, `.ed-split` `4fr 7fr`, or `.stat-strip`) — **never** an equal-sized card wall.
3. **L3 — Dense Background / Index / Briefs:** High-density, zero-shadow, borderless **Open Hairline Lists** (`.open-list`) or tight metadata rows directly on the canvas/band.

---

## 2. Alternating Rhythm Law (adjacent bands never repeat)

**Iron rule:** Two adjacent sections **must not** share the same container type or column structure.
- ❌ Never stack `.panel` on `.panel`, or 3-col `.card` grid on 3-col `.card` grid, or white band on white band with identical layout.
- ✅ Alternate **band polarity** (`#ffffff` ↔ `#f5f5f7` ↔ `#1d1d1f`) **and** **spatial geometry** (full-width Display → 4-col naked stat strip → `1.35fr 1fr` asymmetric lead → `4fr 7fr` editorial split → 1-col open hairline list → dark closing band).

### Classic Apple 4-Band Cadence Template
```
[Sticky .glass-nav (rgba(255,255,255,0.78) + scroll-edge hairline)]

Band 1 · .band (#ffffff)        → L1 Sole Focal Hero (Display H1 >= 2.5x body, lede, primary CTA)
Band 2 · .band--alt (#f5f5f7)   → L2 Naked Stat Strip (.stat-strip) + Asymmetric Lead Grid (.lead-grid 1.35fr 1fr)
Band 3 · .band (#ffffff)        → L2 Editorial Split (.ed-split 4fr 7fr) or Open Hairline List (.open-list) / Open .cmp-table
Band 4 · .band--dark (#1d1d1f)  → Restrained dark focal closing band or Colored Liquid-Glass CTA + quiet footer
```

---

## 3. Container Choice
- **Reading column `--max-read: 720px`** (`.band-inner--read`) — single-column article, detail page, form/settings.
- **Open-canvas showcase `--max-grid: 1080px`** (`.band-inner`) — home, landing, index, stat strips, asymmetric lead grids.
- **Editorial two-column `--max-editorial: 1120px`** (`.band-inner--editorial`) — desktop deep-reading publications (`720px` prose + `56px` gap + `300px` sticky rail; collapses below `1120px`; see `editorial.md`).
- Macro band padding: `--space-section: clamp(56px, 8vw, 96px)` — always `≥ 2×` inner element spacing (`--space-inner`).

---

## 4. Page Archetypes

### A. Showcase / Home / Landing
```
[.glass-nav · brand + <=5 links + primary utility pill]
[.band (#fff)      · L1 Hero: live eyebrow · Display H1 · lede · primary/secondary pills]
[.band--alt (#f5)  · .stat-strip (naked tabular metrics) + .lead-grid (1.35fr 1fr)]
[.band (#fff)      · .open-list (L3 briefs/index with 2px top anchor rule, zero cards)]
[.band--dark (#1d) · Colored glass CTA (with blur orbs) or restrained dark closing band]
```

### B. Detail / Long-Form Reading (`--max-read` or `--max-editorial`)
```
[.glass-nav · back pill]
[.band (#fff) · Hero: eyebrow · H1 · lede · flat continuous prose (NO card wrapper)]
[.band (#fff) · Open .cmp-table (2px top rule, zero shadow box) if comparing specs]
[.band--alt   · Meta/source row + related .open-list]
```

### C. Index / Archive / Briefs
```
[.glass-nav]
[.band (#fff)     · L1 section headline + 1-line scope + segmented filter pill]
[.band--alt (#f5) · Optional .lead-grid (1 featured + 2 secondary)]
[.band (#fff)     · .open-list grouped by date/cluster with hairline rows (zero cards)]
```

### D. Form / App Settings (the ONE place `--bg: #f5f5f7` + `.panel` stays default)
```
[body background: var(--bg) (#f5f5f7)]
[grouped .panel blocks — label left, control right; hairline between rows; >= 44px touch height]
```

---

## 5. Anti-Card Decision Trees

**Open canvas vs. band vs. elevated container (Container Budget `< 30%`)**
- Plain text list, news briefs, FAQs, archives → **`.open-list`** directly on `.band` or `.band--alt`. Zero boxes.
- KPI numbers, benchmarks, headline stats → **`.stat-strip`** (naked tabular-nums + vertical hairlines). Never 4 KPI cards.
- Feature stories / supporting highlights → **`.lead-grid`** (`1.35fr 1fr`) or **`.ed-split`** (`4fr 7fr`). Never equal 3-column text cards.
- Spec / comparison table → open **`.cmp-table`** (`2px solid var(--text)` top rule, hairline rows, zero box).
- App settings group or form → **`.panel`** on `--bg: #f5f5f7`.
- Independent physical products/gallery items, **each with real photography** → **`.card`** grid (`--sh-card`, no `1px` outer border, concentric inner radius) — **max 1 grid per page**.
- When unsure → **strip the box**. Open canvas + hairline is always cleaner than an unearned card.

**Glass vs. solid**
- Do layers overlap here? (sticky nav over scroll, modal/sheet over page, chip over colored CTA) → **glass** (`inset 0 1px 0 rgba(255,255,255,0.65)` rim + Vibrancy contrast).
- Flat content, spec table, sidebar, ad slot → **open canvas / band** (or `#fbfbfd` for `.ad-slot`). Never glass.

**Color vs. grayscale**
- Accent (primary action/link), heat (hottest), brand/platform, or live? → use that one token.
- Everything else → grayscale + scale contrast + `--space-section` whitespace.

## 6. Responsive Recipe
- Build once with `clamp()` and `rem`/`em`; never two designs.
- `< 1120px`: editorial two-column (`720px + 300px`) → single `720px` reading column.
- `< 760px`: `.lead-grid`, `.ed-split`, `.open-row--media` → `1fr`; `.stat-strip` → `2×2` hairline grid; `.hide-sm` hidden; touch targets `≥ 44px`.
