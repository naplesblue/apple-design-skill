# Components — open-canvas primitives & copy-paste library (v3)

All snippets use `tokens.css` custom properties (`var(--…)`), standard 4-tier weights (`400 / 500 / 600 / 700`), and instant `pointer-down` `:active` feedback. **Start with Sections 1–5 (the open-canvas / anti-card primitives).** Elevated `.panel` and `.card` boxes are downgraded to Sections 11–12 with strict boundaries. See these rendered together in `reference.html`.

> Building a long-form publication, product comparison, or media site? Also see `editorial.md` for the `720px + 300px` editorial grid, open-canvas hairline Apple Compare spec matrix, CLS=0 sponsored slots, and Newsroom masthead.

---

## Part A — The 5 Anti-Card / Asymmetric Primitives (default choices)

### 1. Full-Bleed Band Shell (`.band` / `.band--alt` / `.band--dark`) ⭐

Replaces stacking white cards on a grey page. Alternate full-width surface polarity (`#ffffff` ↔ `#f5f5f7` ↔ `#1d1d1f`) with generous `--space-section: clamp(56px, 8vw, 96px)` breathing room.

```html
<!-- Open pure-white band (default) -->
<section class="band">
  <div class="band-inner">
    <!-- L1 Hero or Open Hairline List -->
  </div>
</section>

<!-- Full-bleed cool light-grey band -->
<section class="band band--alt">
  <div class="band-inner">
    <!-- Naked Stat Strip or Asymmetric Lead Grid -->
  </div>
</section>

<!-- Full-bleed dark closing / focal band -->
<section class="band band--dark">
  <div class="band-inner">
    <!-- High-contrast dark focal showcase or restrained CTA -->
  </div>
</section>
```
```css
/* Included in tokens.css */
.band { width: 100%; background: var(--canvas); color: var(--text); padding: var(--space-section) 0; }
.band--alt { background: var(--band-alt); }
.band--dark { background: var(--band-dark); color: var(--text-on-dark); }
.band-inner { max-width: var(--max-grid); margin: 0 auto; padding: 0 var(--pad-x); }
.band-inner--read { max-width: var(--max-read); }
.band-inner--editorial { max-width: var(--max-editorial); }
```

### 2. Naked Stat Strip (`.stat-strip`) ⭐

Replaces 4 boxed KPI cards. Large `tabular-nums` figures separated only by `1px` vertical hairlines — zero background box, zero border-radius, zero shadow.

```html
<div class="stat-strip" aria-label="Key benchmarks">
  <div class="stat-item">
    <div class="stat-val">18.4 hrs</div>
    <div class="stat-label">Continuous video playback</div>
  </div>
  <div class="stat-item">
    <div class="stat-val">−6.4 °C</div>
    <div class="stat-label">Sustained load thermal drop</div>
  </div>
  <div class="stat-item">
    <div class="stat-val">120 Hz</div>
    <div class="stat-label">Adaptive LTPO refresh</div>
  </div>
  <div class="stat-item">
    <div class="stat-val">0.00</div>
    <div class="stat-label">Measured Cumulative Layout Shift</div>
  </div>
</div>
```
```css
/* Included in tokens.css — collapses cleanly to 2×2 below 760px */
.stat-strip {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
  border-top: 1px solid var(--hairline-strong);
  border-bottom: 1px solid var(--hairline);
}
.stat-item { padding: 22px 24px 22px 0; }
.stat-item + .stat-item { padding-left: 24px; border-left: 1px solid var(--hairline); }
.stat-val {
  font-size: clamp(1.75rem, 3.6vw, 2.5rem); font-weight: 700;
  letter-spacing: -0.03em; line-height: 1.05;
  font-variant-numeric: tabular-nums; color: var(--text);
}
.stat-label { margin-top: 8px; font-size: 0.8125rem; font-weight: 500; color: var(--text-2); line-height: 1.45; }
```

### 3. Asymmetric Lead Grid (`.lead-grid`) ⭐

Replaces equal-width 3-column card walls. One dominant `1.35fr` visual lead on the left paired with 2 stacked, hairline-separated secondary items (`1fr`) on the right — unmistakable L2 hierarchy without boxing anything.

```html
<div class="lead-grid">
  <!-- Dominant lead (1.35fr) -->
  <article class="lead-primary">
    <div style="border-radius:var(--r-thumb); overflow:hidden; aspect-ratio:16/10; background:var(--grad-blue);">
      <!-- Real 16:10 photography or focal artwork -->
    </div>
    <div style="margin-top:16px; font-size:11.5px; font-weight:600; letter-spacing:0.06em; color:var(--text-3);">DEEP DIVE · HARDWARE</div>
    <h2 style="margin-top:8px; font-size:clamp(1.375rem,3vw,1.875rem); font-weight:700; letter-spacing:-0.022em; line-height:1.2;">
      Vapor-chamber thermals under 45W sustained load
    </h2>
    <p style="margin-top:10px; font-size:0.9375rem; color:var(--text-2); line-height:1.6;">
      One dominant visual focal story carries the section; supporting stories stay compact and borderless beside it.
    </p>
  </article>

  <!-- Secondary stack (1fr, hairline-separated, zero cards) -->
  <div class="lead-stack">
    <a class="lead-item" href="#">
      <div style="font-size:11px; font-weight:600; letter-spacing:0.06em; color:var(--text-3);">BENCHMARK · 2 HRS AGO</div>
      <h3 style="margin-top:6px; font-size:1.125rem; font-weight:600; letter-spacing:-0.012em; line-height:1.38;">
        Single-core efficiency curve across 3 nm revisions
      </h3>
      <p style="margin-top:6px; font-size:0.875rem; color:var(--text-2); line-height:1.55;">
        Power draw flattens above 18W where clock scaling hits thermal headroom.
      </p>
    </a>
    <a class="lead-item" href="#">
      <div style="font-size:11px; font-weight:600; letter-spacing:0.06em; color:var(--text-3);">TEARDOWN · YESTERDAY</div>
      <h3 style="margin-top:6px; font-size:1.125rem; font-weight:600; letter-spacing:-0.012em; line-height:1.38;">
        Modular USB-C board and serviceable battery pull tabs
      </h3>
      <p style="margin-top:6px; font-size:0.875rem; color:var(--text-2); line-height:1.55;">
        Zero proprietary adhesives on the daughterboard; replacement takes 11 minutes.
      </p>
    </a>
  </div>
</div>
```
```css
/* Included in tokens.css — collapses to 1fr below 760px */
.lead-grid {
  display: grid;
  grid-template-columns: minmax(0, 1.35fr) minmax(0, 1fr);
  gap: clamp(28px, 4.5vw, 56px);
  align-items: start;
}
.lead-stack { display: flex; flex-direction: column; border-top: 1px solid var(--hairline-strong); }
.lead-item {
  display: block; padding: 22px 0; color: inherit; text-decoration: none;
  border-bottom: 1px solid var(--hairline); transition: opacity 0.15s ease;
}
.lead-item:hover { opacity: 0.78; }
```

### 4. Open Hairline List (`.open-list` / `.open-row`) ⭐

Replaces boxed list panels for L3 indexes, news briefs, FAQs, and feeds. Sits directly on `--canvas` or `.band--alt` with a `2px solid var(--text)` top anchor rule, `1px solid var(--hairline)` row dividers, zero outer radius, zero shadow, and an optional right-side `16:10` real photo.

```html
<div class="open-list">
  <!-- Text-only row: clean typography, zero box, zero fake placeholder -->
  <a class="open-row" href="#">
    <div style="font-size:11px; font-weight:600; letter-spacing:0.04em; color:var(--text-3); font-variant-numeric:tabular-nums;">BRIEF · 14 MIN AGO</div>
    <h3 style="margin-top:6px; font-size:1.0625rem; font-weight:600; letter-spacing:-0.01em; line-height:1.4;">
      Firmware 2.4 rolls out charge-limit controls across desktop docks
    </h3>
    <p style="margin-top:4px; font-size:0.875rem; color:var(--text-2); line-height:1.55;">
      Direct canvas placement keeps scan speed high and eliminates redundant container chrome.
    </p>
  </a>

  <!-- Optional media row: real 16:10 photo on the right -->
  <a class="open-row open-row--media" href="#">
    <div>
      <div style="font-size:11px; font-weight:600; letter-spacing:0.04em; color:var(--text-3); font-variant-numeric:tabular-nums;">TEARDOWN · 3 HRS AGO</div>
      <h3 style="margin-top:6px; font-size:1.0625rem; font-weight:600; letter-spacing:-0.01em; line-height:1.4;">
        Inside the machined aluminum acoustic chamber
      </h3>
      <p style="margin-top:4px; font-size:0.875rem; color:var(--text-2); line-height:1.55;">
        Dual force-cancelling woofers extend low-end response without chassis resonance.
      </p>
    </div>
    <div style="border-radius:var(--r-thumb); overflow:hidden; aspect-ratio:16/10; background:var(--band-alt);">
      <img src="/photo.jpg" width="352" height="220" alt="Acoustic chamber close-up" style="width:100%; height:100%; object-fit:cover; display:block;" loading="lazy">
    </div>
  </a>
</div>
```
```css
/* Included in tokens.css — .open-row--media collapses to 1fr below 760px */
.open-list { border-top: 2px solid var(--text); }
.open-row {
  display: block; padding: 20px 0; color: var(--text); text-decoration: none;
  border-bottom: 1px solid var(--hairline); transition: background-color 0.15s ease;
}
.open-row:hover { background: var(--hover); }
.open-row--media { display: grid; grid-template-columns: minmax(0, 1fr) 176px; gap: 24px; align-items: center; }
```

### 5. Editorial Split (`.ed-split`) ⭐

Asymmetric `4fr 7fr` narrative layout: left column anchors the section title and restrained lede; right column flows open prose, FAQ rows, or a borderless hairline spec table — zero outer box.

```html
<div class="ed-split">
  <div class="ed-split-aside">
    <div style="font-size:11.5px; font-weight:600; letter-spacing:0.08em; color:var(--text-3);">ARCHITECTURE</div>
    <h2 style="margin-top:10px; font-size:clamp(1.5rem,3.4vw,2rem); font-weight:700; letter-spacing:-0.022em; line-height:1.2;">
      Why open bands beat card walls
    </h2>
    <p style="margin-top:12px; font-size:0.9375rem; color:var(--text-2); line-height:1.6;">
      When every item wears a white box and drop shadow, nothing leads the eye. Scale and whitespace do the real work.
    </p>
  </div>
  <div class="ed-split-main">
    <!-- Open prose, hairline FAQ, or borderless .cmp-table directly here -->
    <p style="font-size:1.0625rem; color:var(--text-body); line-height:var(--lh-body);">
      Place continuous reading copy or hairline-delimited specifications straight on the open canvas.
    </p>
  </div>
</div>
```
```css
/* Included in tokens.css — collapses to 1fr below 760px */
.ed-split {
  display: grid;
  grid-template-columns: minmax(0, 4fr) minmax(0, 7fr);
  gap: clamp(24px, 4.5vw, 56px);
  align-items: start;
}
```

---

## Part B — Core Chrome, Focal Hero & Interactive Controls

### 6. Sticky glass nav (light-catching rim + scroll-edge hairline)

The one place glass is mandatory (it overlaps scrolling content). Notice the top inner highlight (`--sh-glass-edge`) and scroll-triggered bottom hairline (`.scrolled`). Over glass, keep secondary text at `--text-2` / `--text` (`font-weight: 500–600`) for Vibrancy legibility.

```html
<header class="glass-nav" id="siteNav" style="position:sticky; top:0; z-index:50;">
  <div style="max-width:var(--max-grid); margin:0 auto; padding:0 var(--pad-x); height:54px;
              display:flex; align-items:center; justify-content:space-between; gap:16px;">
    <a href="/" style="display:flex; align-items:center; gap:9px; text-decoration:none; color:var(--text);">
      <span style="font-size:15px; font-weight:700; letter-spacing:-0.02em;">Brand</span>
    </a>
    <a class="pressable" href="/search" style="display:inline-flex; align-items:center; height:36px; padding:0 14px;
       border-radius:var(--r-pill); background:rgba(0,0,0,0.06); color:var(--text); font-size:13px;
       font-weight:500; text-decoration:none;">Search Specs</a>
  </div>
</header>
```
```js
const nav = document.getElementById('siteNav');
addEventListener('scroll', () => nav.classList.toggle('scrolled', scrollY > 8), { passive: true });
```

### 7. L1 Focal Hero (open canvas, `H1 / Body ≥ 2.5×`)

Always the **sole L1 focal point** on the page — sits directly on `.band` (`#ffffff`) with `--size-display: clamp(2.25rem, 5.5vw, 3.75rem)` and generous top/bottom air.

```html
<section class="band" style="padding:clamp(56px,9vw,108px) 0 clamp(44px,7vw,76px);">
  <div class="band-inner">
    <div style="display:flex; align-items:center; gap:9px; font-size:12px; font-weight:600;
                letter-spacing:0.1em; color:var(--text-3);">
      <span class="live-dot" style="width:7px; height:7px; border-radius:50%; background:var(--live); animation:pulse-dot 2.2s infinite;"></span>
      EYEBROW · LIVE
    </div>
    <h1 style="margin-top:1rem; font-size:var(--size-display); font-weight:700; letter-spacing:var(--track-h1); line-height:var(--lh-h1); max-width:820px;">
      One unmistakable focal headline
    </h1>
    <p style="margin-top:1.25rem; font-size:clamp(1.0625rem,2.2vw,1.25rem); color:var(--text-2); line-height:1.6; max-width:600px;">
      One restrained sub-line. No filler, no card wrapper, no competing hero blocks.
    </p>
  </div>
</section>
```

### 8. Segmented pill control (apple.com style)

```html
<div class="seg" style="display:inline-flex; background:rgba(0,0,0,0.05); border-radius:var(--r-pill); padding:3px; gap:2px;">
  <button data-seg="a">Open List</button>
  <button data-seg="b">Compare</button>
  <button data-seg="c">Focus</button>
</div>
```
```css
.seg {
  display:inline-flex; flex-wrap:nowrap; max-width:100%; overflow-x:auto; scrollbar-width:none;
  background:rgba(0,0,0,0.05); border-radius:var(--r-pill); padding:3px; gap:2px;
}
.seg::-webkit-scrollbar { display:none; }
.seg button {
  flex-shrink:0; white-space:nowrap;
  border:none; cursor:pointer; font-size:13px; font-weight:500; padding:7px 15px;
  border-radius:var(--r-pill); background:transparent; color:var(--text-2);
  transition:background 0.22s var(--ease-out-quart), color 0.22s var(--ease-out-quart), box-shadow 0.22s var(--ease-out-quart), transform 100ms ease-out;
}
.seg button:active { transform: scale(0.97); }
.seg button.active {
  background:var(--surface); color:var(--text); font-weight:600; box-shadow:0 1px 3px rgba(0,0,0,0.12);
}
.seg button.active--black {
  background:var(--text); color:#fff; font-weight:600;
  box-shadow:0 1px 2px rgba(0,0,0,0.22), inset 0 1px 0 rgba(255,255,255,0.16);
}
```

### 9. Tags / chips & Buttons (specific labels + `:active` press)

```html
<!-- Tags -->
<span style="font-family:var(--mono); font-size:10.5px; font-weight:700; letter-spacing:0.02em; color:#fff; background:var(--x-blue); padding:2px 7px; border-radius:var(--r-chip);">X</span>
<span style="font-size:11.5px; font-weight:500; letter-spacing:var(--track-micro); color:var(--text-2); background:rgba(0,0,0,0.05); padding:3px 10px; border-radius:var(--r-pill);">Plain tag</span>
<span style="font-size:11.5px; font-weight:500; letter-spacing:var(--track-micro); color:var(--accent-link); background:rgba(0,113,227,0.08); padding:3px 10px; border-radius:var(--r-pill);">Accent tag</span>
<span style="font-size:11.5px; font-weight:600; letter-spacing:var(--track-micro); color:var(--heat); background:var(--heat-bg); padding:3px 10px; border-radius:var(--r-pill);">🔥 Hottest</span>

<!-- Primary & Secondary buttons (>= 44px touch target) -->
<a class="pressable" href="#" style="display:inline-flex; align-items:center; height:44px; padding:0 22px; border-radius:var(--r-pill);
   background:var(--accent); color:#fff; font-size:15px; font-weight:600; text-decoration:none;">Compare Specs →</a>
<a class="pressable" href="#" style="display:inline-flex; align-items:center; height:44px; padding:0 19px; border-radius:var(--r-pill);
   background:rgba(0,0,0,0.05); color:var(--text); font-size:14px; font-weight:500; text-decoration:none;">Read Teardown</a>
```

### 10. Colored CTA with liquid-glass

Glass needs *something to refract* — put blurred light orbs behind the glass elements.

```html
<section style="position:relative; overflow:hidden; border-radius:var(--r-hero); padding:clamp(28px,4.5vw,44px);
                background:var(--grad-cta); box-shadow:var(--sh-cta);">
  <div style="position:absolute; width:260px; height:260px; border-radius:50%; background:rgba(255,255,255,0.18); filter:blur(46px); top:-80px; right:-40px;"></div>
  <div style="position:absolute; width:200px; height:200px; border-radius:50%; background:rgba(120,80,255,0.5); filter:blur(50px); bottom:-90px; left:12%;"></div>
  <div style="position:relative;">
    <h2 style="font-size:clamp(1.25rem,3vw,1.625rem); font-weight:700; color:#fff; letter-spacing:-0.02em;">CTA headline</h2>
    <p style="margin-top:0.625rem; font-size:0.9375rem; color:rgba(255,255,255,0.86); line-height:1.6; max-width:480px;">Supporting line.</p>
    <div style="display:flex; gap:10px; margin-top:22px; flex-wrap:wrap;">
      <a class="glass-chip pressable" href="#" style="display:inline-flex; align-items:center; height:44px; padding:0 18px; border-radius:var(--r-pill); color:#fff; font-size:13.5px; font-weight:500; text-decoration:none;">Explore Benchmarks</a>
    </div>
  </div>
</section>
```

---

## Part C — Strictly Scoped Legacy Containers (Downgraded in v3)

> **Warning (Container Budget `< 30%`):** Do **not** use `.panel` or `.card` as default Web content wrappers. Reach for them **only** in the exact scenarios below.

### 11. `.panel` — Restricted to App Settings Groups, Forms & Overlays

Use **only** on `--bg: #f5f5f7` App/iOS settings screens (`app.md`), form groups, or floating overlay sheets. Never wrap Web news briefs, editorial sections, or spec tables in `.panel` (use `.open-list` or `.band--alt` instead). Elevated by `--sh-panel` alone (no redundant `1px` outer border).

```html
<div class="panel" style="background:var(--surface); border-radius:var(--r-panel); box-shadow:var(--sh-panel); overflow:hidden;">
  <div class="row" style="display:flex; align-items:center; justify-content:space-between; padding:14px 20px; min-height:48px;">
    <span style="font-size:15px; font-weight:500; color:var(--text);">Notifications</span>
    <span style="font-size:14px; color:var(--text-2);">Enabled</span>
  </div>
  <div class="row" style="display:flex; align-items:center; justify-content:space-between; padding:14px 20px; min-height:48px;">
    <span style="font-size:15px; font-weight:500; color:var(--text);">Display &amp; Brightness</span>
    <span style="font-size:14px; color:var(--text-2);">Auto</span>
  </div>
</div>
```
```css
.row + .row { border-top: 1px solid var(--hairline); }
```

### 12. `.card` Grid — Restricted to Real-Photo Pickable Objects (≤ 1 Grid Per Page)

Use **only** for genuinely independent physical products or gallery items where **every card carries real photography**. **Strictly forbidden** for plain text, KPIs, FAQs, briefs, or feature blurbs. Max **1** equal-width `.card` grid per page, and total elevated boxes must stay `< 30%` of the page.
- Elevated by `--sh-card` alone (never stack a `1px` outer border on light ground).
- Inner media obeys **Concentric Radii**: $R_{\text{inner}} = \max(6\text{px}, R_{\text{outer}} - \text{padding})$ (below: `18px - 8px = 10px`).

```html
<div style="display:grid; grid-template-columns:repeat(auto-fill, minmax(290px, 1fr)); gap:16px;">
  <a class="card" href="#" style="background:var(--surface); border-radius:var(--r-card); box-shadow:var(--sh-card);
     padding:8px; color:var(--text); text-decoration:none; display:block;">
    <div style="border-radius:10px; overflow:hidden; aspect-ratio:16/10; background:var(--band-alt);">
      <img src="/photo.jpg" width="640" height="400" alt="Product hardware photo" style="width:100%; height:100%; object-fit:cover; display:block;">
    </div>
    <div style="padding:12px 10px 10px;">
      <h3 style="font-size:1.0625rem; font-weight:600; letter-spacing:-0.01em; line-height:1.4;">Hardware model name</h3>
      <p style="margin-top:0.375rem; font-size:0.84375rem; color:var(--text-2); line-height:1.55;">One concise spec line.</p>
    </div>
  </a>
</div>
```
```css
.card { transition: transform 0.2s var(--ease-out-quart), box-shadow 0.2s var(--ease-out-quart); }
.card:hover  { transform: translateY(-3px); box-shadow: var(--sh-lift); }
.card:active { transform: scale(0.97); transition: transform 100ms ease-out; }
```
