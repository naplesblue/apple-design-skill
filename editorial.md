# Editorial — publication, review & comparison extension (v3 · Open-Canvas Edition)

Brand-neutral extension module for **long-form media, hardware/product reviews, spec comparisons, and content publications**. Builds directly on `tokens.css`, `design-system.md`, and `components.md`: open pure-white canvas (`--canvas: #ffffff`), borderless hairline matrices and news briefs (eliminating box-in-box nesting), `tabular-nums`, zero entrance fades (LCP protection), and `CLS = 0`.

> Only load this module when building editorial, review, comparison, or newsroom layouts. Core landing/showcase pages only need `design-system.md` + `components.md`.

---

## 1. Editorial `720px + 300px` two-column grid (`--max-editorial: 1120px`)

Desktop deep-reading layout: `720px` uninterrupted prose column + `56px` breathing gutter + `300px` sticky auxiliary rail (open hairline table of contents, quick verdict summary, or `CLS = 0` sponsored slot). Collapses cleanly to a single `720px` reading column below `1120px` — never squeezes the main prose.

```html
<div class="ed-shell">
  <article class="ed-main">
    <h1 class="ed-title">Long-Form Review Headline</h1>
    <p class="ed-lede">Restrained one-sentence summary setting up the test scope.</p>
    <div class="ed-prose">
      <p>Continuous flat prose directly on the open white canvas — never boxed inside a card wrapper. Respects :lang(en) 1.65 and :lang(zh) 1.85 line-height automatically.</p>
    </div>
  </article>

  <aside class="ed-rail" aria-label="Article navigation and context">
    <div class="ed-sticky">
      <nav class="ed-toc" aria-label="On this page">
        <div class="ed-toc-label">ON THIS PAGE</div>
        <a class="ed-toc-link is-active" href="#overview">Overview</a>
        <a class="ed-toc-link" href="#benchmarks">Benchmarks</a>
        <a class="ed-toc-link" href="#verdict">Buying Verdict</a>
      </nav>
    </div>
  </aside>
</div>
```

```css
.ed-shell {
  max-width: var(--max-editorial); /* 1120px */
  margin: 0 auto;
  padding: clamp(32px, 5vw, 56px) var(--pad-x) 72px;
  display: grid;
  grid-template-columns: minmax(0, 720px) 300px;
  gap: 56px;
  align-items: start;
}
.ed-title {
  font-size: clamp(2rem, 4.8vw, 3rem);
  font-weight: 700;
  letter-spacing: var(--track-h1);
  line-height: var(--lh-h1);
  color: var(--text);
}
.ed-lede {
  margin-top: 1rem;
  font-size: clamp(1rem, 2.2vw, 1.1875rem);
  color: var(--text-2);
  line-height: 1.6;
}
.ed-prose {
  margin-top: 2rem;
  font-size: clamp(1rem, 2vw, 1.0625rem);
  color: var(--text-body);
  line-height: var(--lh-body);
  letter-spacing: var(--track-body);
}
.ed-prose p + p { margin-top: 1.25em; }

.ed-sticky {
  position: sticky;
  top: 76px; /* 54px sticky glass nav + 22px breathing room */
  display: flex;
  flex-direction: column;
  gap: 24px;
}
/* Open-canvas hairline TOC — zero card shadow */
.ed-toc {
  border-top: 2px solid var(--text);
}
.ed-toc-label {
  padding: 12px 0 10px;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.08em;
  color: var(--text-3);
  border-bottom: 1px solid var(--hairline);
}
.ed-toc-link {
  display: block;
  padding: 11px 0;
  font-size: 13.5px;
  font-weight: 500;
  color: var(--text-2);
  text-decoration: none;
  border-bottom: 1px solid var(--hairline);
  transition: color 0.15s ease;
}
.ed-toc-link:hover { color: var(--text); }
.ed-toc-link.is-active { color: var(--accent); font-weight: 600; }

/* Collapse cleanly to single reading column below 1120px */
@media (max-width: 1119px) {
  .ed-shell {
    max-width: var(--max-read); /* 720px */
    grid-template-columns: minmax(0, 1fr);
    gap: 32px;
  }
  .ed-sticky { position: static; }
}
```

---

## 2. Apple Compare style spec comparison matrix (Open-Canvas Hairline `.cmp-table`)

**v3 default:** directly on `--canvas` (`#ffffff`) or `.band--alt` (`#f5f5f7`) — **no outer white box, no border-radius, no drop shadow** (eliminates box-in-box nesting). Anchored at top by `2px solid var(--text)`, separated internally by `1px solid var(--hairline)` and `1px solid var(--hairline-strong)`. Uses `tabular-nums`, one restrained status badge, uniform `16px` inline SVG line icons (`stroke="currentColor"`, `stroke-width="1.75"` — never red/green emoji), and a quiet disclosure footnote.

```html
<section class="cmp-table" aria-label="Product specification and compatibility comparison">
  <div class="cmp-head">
    <div>
      <span class="cmp-badge">In Stock · Global</span>
      <h2 class="cmp-title">Model A vs. Model B</h2>
    </div>
    <div class="cmp-price" aria-label="Reference pricing">
      <span class="cmp-price-main">$999</span>
      <span class="cmp-price-sub">≈ ¥7,299</span>
    </div>
  </div>

  <div class="cmp-grid">
    <div class="cmp-row cmp-row--head">
      <div class="cmp-k">Specification</div>
      <div class="cmp-v">Model A</div>
      <div class="cmp-v">Model B</div>
    </div>
    <div class="cmp-row">
      <div class="cmp-k">Processor</div>
      <div class="cmp-v">12-core SoC · 3 nm</div>
      <div class="cmp-v">10-core SoC · 3 nm</div>
    </div>
    <div class="cmp-row">
      <div class="cmp-k">Battery Test</div>
      <div class="cmp-v cmp-num">18.4 hrs</div>
      <div class="cmp-v cmp-num">15.2 hrs</div>
    </div>
    <div class="cmp-row">
      <div class="cmp-k">Global 5G Bands</div>
      <div class="cmp-v cmp-status">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 6 9 17l-5-5"/></svg>
        <span>Full sub-6 + eSIM</span>
      </div>
      <div class="cmp-v cmp-status cmp-status--muted">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 12h14"/></svg>
        <span>Regional bands only</span>
      </div>
    </div>
  </div>

  <div class="cmp-foot">
    <div class="cmp-actions">
      <a class="pressable cmp-btn" href="#">Compare Full Specs →</a>
    </div>
    <p class="cmp-disclosure">Disclosure: Pricing reflects MSRP at publication; links may earn a modest commission at no extra cost to readers.</p>
  </div>
</section>
```

```css
/* Open-canvas hairline comparison matrix — zero box, zero shadow */
.cmp-table {
  border-top: 2px solid var(--text);
}
.cmp-head {
  padding: 20px 0 18px;
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 16px;
  flex-wrap: wrap;
  border-bottom: 1px solid var(--hairline-strong);
}
.cmp-badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.03em;
  color: var(--accent-link);
  background: rgba(0,113,227,0.08);
  padding: 3px 10px;
  border-radius: var(--r-pill);
}
.cmp-title {
  margin-top: 8px;
  font-size: clamp(1.25rem, 2.6vw, 1.5rem);
  font-weight: 700;
  letter-spacing: -0.02em;
  color: var(--text);
}
.cmp-price {
  text-align: right;
  font-variant-numeric: tabular-nums;
}
.cmp-price-main {
  font-size: 1.375rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  color: var(--text);
}
.cmp-price-sub {
  display: block;
  font-size: 12px;
  color: var(--text-3);
  margin-top: 2px;
}

.cmp-row {
  display: grid;
  grid-template-columns: minmax(110px, 0.9fr) 1fr 1fr;
  gap: 12px;
  padding: 14px 0;
  align-items: center;
  border-bottom: 1px solid var(--hairline);
}
.cmp-row--head {
  padding: 11px 0;
  border-bottom-color: var(--hairline-strong);
  font-size: 11.5px;
  font-weight: 600;
  letter-spacing: var(--track-micro);
  color: var(--text-3);
}
.cmp-k { font-size: 13px; font-weight: 500; color: var(--text-2); }
.cmp-v { font-size: 13.5px; font-weight: 500; color: var(--text); }
.cmp-num { font-variant-numeric: tabular-nums; font-weight: 600; }
.cmp-status {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  color: var(--text);
}
.cmp-status--muted { color: var(--text-3); }

.cmp-foot {
  padding: 18px 0 4px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.cmp-btn {
  display: inline-flex;
  align-items: center;
  height: 44px;
  padding: 0 20px;
  border-radius: var(--r-pill);
  background: var(--accent);
  color: #fff;
  font-size: 14px;
  font-weight: 600;
  text-decoration: none;
}
.cmp-disclosure {
  font-size: 11.5px;
  line-height: 1.5;
  color: var(--text-3);
}

@media (max-width: 680px) {
  .cmp-row { grid-template-columns: 1fr 1fr; }
  .cmp-k { grid-column: 1 / -1; font-size: 11.5px; color: var(--text-3); }
  .cmp-row--head .cmp-k { display: none; }
}
```

---

## 3. CLS=0 native restrained sponsor / ad slot (`.ad-slot`)

Monetization without breaking Apple calm or Core Web Vitals (`CLS = 0`):
- Subtle `--hover` (`#fbfbfd`) surface with hairline border — clearly separated from editorial prose, never flashy, zero drop shadow.
- Explicit `10.5px` uppercase `ADVERTISEMENT` or `SPONSORED` micro-label (`letter-spacing: 0.08em`, `--text-3`).
- Hard-locked `min-height` matched to the slot's expected creative (`280px` inline lead / `600px` sticky rail) so late-loading ads never shift surrounding text.
- **Graceful unfilled rule:** if ads are disabled or unfilled (`data-ad-state="empty"` or server flag off), omit the element from the DOM or swap to a native editorial newsletter block — **never render a blank grey box**.

```html
<!-- Inline lead slot (min-height locked to 280px for CLS = 0) -->
<aside class="ad-slot ad-slot--lead" aria-label="Advertisement">
  <span class="ad-slot-label">ADVERTISEMENT</span>
  <div class="ad-slot-body">
    <!-- Third-party creative or native house sponsor block mounts here -->
  </div>
</aside>
```

```css
.ad-slot {
  background: var(--hover); /* #fbfbfd */
  border: 1px solid var(--hairline);
  border-radius: var(--r-thumb);
  padding: 12px 16px 16px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-start;
  contain: layout style;
}
.ad-slot--lead { min-height: 280px; }
.ad-slot--rail { min-height: 600px; }
.ad-slot[data-ad-state="empty"] { display: none; }

.ad-slot-label {
  font-size: 10.5px;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--text-3);
  margin-bottom: 10px;
}
.ad-slot-body {
  width: 100%;
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
}
```

---

## 4. Newsroom masthead & Open-Canvas brief rows (`.nr-briefs`)

### Masthead (`--max-editorial` aligned, `≤5` primary tracks)
Left: brand mark + concise tracks (`≤5` items). Right: search trigger + explicit language switch pill (`中文 / EN`). Uses `.glass-nav` with light-catching top highlight and `.scrolled` edge hairline.

```html
<header class="glass-nav" id="newsroomNav" style="position:sticky; top:0; z-index:50;">
  <div class="nr-nav-inner">
    <div class="nr-nav-left">
      <a class="nr-brand" href="/">Publication</a>
      <nav class="nr-tracks hide-sm" aria-label="Primary sections">
        <a href="/reviews">Reviews</a>
        <a href="/compare">Compare</a>
        <a href="/briefs">Briefs</a>
        <a href="/guides">Guides</a>
      </nav>
    </div>
    <div class="nr-nav-right">
      <a class="pressable nr-pill" href="/search" aria-label="Search">Search</a>
      <a class="pressable nr-pill nr-lang" href="/zh/" hreflang="zh">中文</a>
    </div>
  </div>
</header>
```

### Open-canvas brief rows vs. real-photo stories
- **v3 default (`.nr-briefs`):** sits directly on `--canvas` (`#ffffff`) or `.band--alt` (`#f5f5f7`) with a `2px solid var(--text)` top rule and `1px solid var(--hairline)` row dividers — **no outer white box, no border-radius, no drop shadow**.
- **No real photo → clean text-only row.** Never invent diagonal stripes, pseudo-3D gradient blobs, or generic stock icons into a fake thumbnail box.
- **Real photo → lock `aspect-ratio: 16 / 10` plus explicit `width` and `height` attributes** on `<img>` so images never trigger layout shift (`CLS = 0`).

```html
<div class="nr-briefs">
  <!-- Text-only brief: clean open-canvas row, zero fake placeholder thumbnail -->
  <a class="nr-brief" href="#">
    <div class="nr-brief-meta">BRIEF · <time datetime="2026-04-12">12 min ago</time></div>
    <h3 class="nr-brief-title">Firmware 2.4 rolls out battery charge-limit controls across desktop docks</h3>
    <p class="nr-brief-desc">One restrained sentence summarizing why it matters to readers.</p>
  </a>

  <!-- Photo-backed story: real hardware photo with locked 16:10 aspect-ratio -->
  <a class="nr-brief nr-brief--media" href="#">
    <div class="nr-brief-copy">
      <div class="nr-brief-meta">TEARDOWN · <time datetime="2026-04-12">2 hrs ago</time></div>
      <h3 class="nr-brief-title">Inside the redesigned vapor-chamber thermal assembly</h3>
      <p class="nr-brief-desc">Sustained load temperatures drop 6.4 °C without raising acoustic floor.</p>
    </div>
    <div class="nr-thumb">
      <img src="/hardware-teardown.jpg" width="352" height="220" alt="Vapor chamber assembly close-up" loading="lazy">
    </div>
  </a>
</div>
```

```css
.nr-nav-inner {
  max-width: var(--max-editorial);
  margin: 0 auto;
  padding: 0 var(--pad-x);
  height: 54px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}
.nr-nav-left, .nr-nav-right { display: flex; align-items: center; gap: 18px; }
.nr-brand { font-size: 15px; font-weight: 700; letter-spacing: -0.02em; color: var(--text); text-decoration: none; }
.nr-tracks { display: flex; align-items: center; gap: 16px; }
.nr-tracks a { font-size: 13px; font-weight: 500; color: var(--text-2); text-decoration: none; transition: color 0.15s ease; }
.nr-tracks a:hover { color: var(--text); }
.nr-pill {
  display: inline-flex; align-items: center; height: 34px; padding: 0 13px;
  border-radius: var(--r-pill); background: rgba(0,0,0,0.06);
  font-size: 12.5px; font-weight: 500; color: var(--text); text-decoration: none;
}

/* Open-canvas hairline briefs — zero outer panel, zero shadow */
.nr-briefs {
  border-top: 2px solid var(--text);
}
.nr-brief {
  display: block;
  padding: 20px 0;
  color: var(--text);
  text-decoration: none;
  border-bottom: 1px solid var(--hairline);
  transition: background-color 0.15s ease;
}
.nr-brief:hover { background: var(--hover); }
.band--alt .nr-brief:hover { background: rgba(255,255,255,0.55); }
.nr-brief--media {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 176px;
  gap: 24px;
  align-items: center;
}
.nr-brief-meta {
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.04em;
  color: var(--text-3);
  font-variant-numeric: tabular-nums;
}
.nr-brief-title {
  margin-top: 6px;
  font-size: 1.0625rem;
  font-weight: 600;
  letter-spacing: -0.01em;
  line-height: 1.4;
}
.nr-brief-desc {
  margin-top: 5px;
  font-size: 0.875rem;
  color: var(--text-2);
  line-height: 1.55;
}
.nr-thumb {
  border-radius: var(--r-thumb);
  overflow: hidden;
  aspect-ratio: 16 / 10;
  background: var(--band-alt);
}
.nr-thumb img { width: 100%; height: 100%; object-fit: cover; display: block; }

@media (max-width: 680px) {
  .hide-sm { display: none !important; }
  .nr-brief--media { grid-template-columns: 1fr; gap: 14px; }
}
```

---

## Editorial self-check (v3)
- [ ] Desktop deep-reading uses `--max-editorial: 1120px` (`720px` prose + `56px` gap + `300px` sticky rail) and collapses to single column below `1120px`.
- [ ] Spec/comparison tables (`.cmp-table`) sit directly on the open canvas with a `2px solid var(--text)` top anchor rule, hairline rows, `tabular-nums`, and 16px SVG line icons — zero outer white box or shadow.
- [ ] News briefs (`.nr-briefs`) sit directly on the open canvas with a `2px solid var(--text)` top rule and hairline dividers (no box-in-box panel, no fake placeholder thumbnails); real photos lock `16:10` `aspect-ratio` + explicit `width`/`height`.
- [ ] Every `.ad-slot` has `#fbfbfd` tint, `10.5px` uppercase disclosure label, hard-locked `min-height` (`CLS = 0`), and hides cleanly when unfilled.
