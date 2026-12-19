# Apple Liquid Glass — a design skill for AI coding agents (v3 · Anti-Card Edition)

[English](./README.md) · [中文](./README.zh-CN.md)

> **Open white canvas + full-bleed alternating bands (`#ffffff` ↔ `#f5f5f7` ↔ `#1d1d1f`) + hairline order + one unmistakable L1 focal hero. Containers must be earned; glass appears only where layers overlap.**

A portable, markdown-based **skill** that teaches AI coding agents (Claude Code, Antigravity, Codex, and any agent that reads skill files) to design **Apple-grade web & iOS UI** — the open, architectural calm of `apple.com`, Apple Newsroom, Apple Compare, and macOS. Not a component library you import; a **design system + visual hierarchy discipline** that stops LLMs from defaulting to flat walls of rounded info cards.

<p align="center">
  <img src="examples/screenshots/v3-02-stat-strip-asymmetric.png" width="880" alt="Apple Liquid Glass v3 — Naked stat strip, asymmetric 1.35fr 1fr hardware spotlight, and open hairline wire">
</p>

---

## The problem v3 solves

Ask any LLM for a "clean, Apple-style page" and you get one of two AI-slop failures:

1. **Fragmented rainbow cards**: bordered boxes, tinted fills, colored left-bars, blur smeared on plain content, Inter everywhere.
2. **The subtler v2 trap — flat stacks of white rounded boxes**: even when told "keep it minimal and white," agents wrap *every* section, KPI, brief, and guide inside identical white rounded cards on a grey page — killing visual hierarchy and making the entire page feel flat.

**v3 (Anti-Card Edition)** fixes both by turning visual restraint into **mechanical rules & copy-paste open-canvas primitives**:

- **Open canvas + full-bleed alternating bands.** Web pages default to pure white `#ffffff` and separate sections with full-bleed alternating bands (`#ffffff` ↔ `#f5f5f7` ↔ `#1d1d1f`) + generous whitespace (`56–96px`) + `1px` hairlines — not floating white boxes.
- **Strict Container Budget (`< 30%`).** Floating rounded containers must be earned. Text-only briefs, KPIs/metrics, FAQs, and spec tables are **forbidden** from sitting inside individual cards. *(In blind A/B tests on the exact same multi-section dataset, elevated box area dropped from **45–46%** in v2 to **< 4%** in v3.)*
- **Mandatory 3-tier Hierarchy Contract before coding.** Every page commits up front to: one dominant **L1** focal hero (`H1 / Body ≥ 2.5×`), asymmetric **L2** support (`1.35fr 1fr` or `4fr 7fr`), and compact **L3** open hairline lists — with **alternating section rhythm** (never two identical container patterns in a row).
- **Glass is seasoning, not the dish.** `backdrop-filter: saturate(180%) blur(20px)` with a `inset 0 1px 0 rgba(255,255,255,0.65)` light-catching top rim appears **only** where layers truly overlap: sticky nav, summoned sheets/modals, and colored CTA pills over blurred light orbs.
- **Optical bilingual typography & gentle fluid motion.** System SF / PingFang stacks with `font-optical-sizing: auto`, strict `400 / 500 / 600 / 700` weights (no CJK `550`/`650` jumps), `:lang(en)` (`1.65`) / `:lang(zh)` (`1.85`) split, concentric radii ($R_{\text{inner}} = \max(6\text{px}, R_{\text{outer}} - \text{padding})$), zero-latency `:active { scale(0.97) }`, interruptible CSS transitions, zero LCP-blocking entrance fades, and three gentle `prefers-reduced-*` media queries.

---

## Showcase — real pages built with v3

Every screenshot below comes directly from a real multi-section bilingual site rendered under v3 rules — zero card walls, clear L1→L2→L3 visual weight, and surgical Liquid Glass:

### 1. Open white canvas & decisive L1 scale contrast
No hero card, no fake placeholder art when a lead story is text-first. Pure `#ffffff` canvas, `3.6×` display-to-body ratio, restrained action pills, and hairline-separated subleads transitioning into the next full-bleed `#f5f5f7` band.

<p align="center">
  <img src="examples/screenshots/v3-01-open-canvas-hero.png" width="880" alt="Open white canvas with L1 display hero and hairline subleads">
</p>

### 2. Naked Stat Strip + Asymmetric `1.35fr 1fr` Lead Grid
Replaces "4 identical KPI cards + equal bento boxes" with naked `tabular-nums` figures separated by `1px` hairlines, paired with one dominant real-photo spotlight on the left and a dense hairline wire on the right.

<p align="center">
  <img src="examples/screenshots/v3-02-stat-strip-asymmetric.png" width="880" alt="Naked stat strip and asymmetric hardware spotlight with hairline wire">
</p>

### 3. Editorial `720px + 300px` Open Hairline List
High-density editorial feed sitting directly on `#ffffff`: single-row scrollable segmented filter pill (`.seg`), real `16:10` hardware photos seamlessly mixed with text-only rows (zero fake striped placeholders), paired with a hairline track directory and a restrained `CLS = 0` reserved slot on the sticky rail.

<p align="center">
  <img src="examples/screenshots/v3-03-editorial-open-list.png" width="880" alt="Editorial 720px + 300px open hairline list with segmented filter and sticky rail">
</p>

### 4. Full-bleed `#1d1d1f` dark showcase + surgical Liquid Glass CTA
Light-to-dark alternating cadence delivers Apple.com-grade visual contrast: real hardware photography on a deep `#1d1d1f` ground, followed by the page's single luminous Liquid Glass CTA block (with blurred light orbs behind frosted `.glass-chip` buttons).

<p align="center">
  <img src="examples/screenshots/v3-04-dark-showcase-cta.png" width="880" alt="Full-bleed dark hardware showcase and Liquid Glass CTA">
</p>

### 5. Liquid Glass where it actually belongs — materialized floating sheet
Pressing Search / `/` summons a `.glass-sheet` that materializes (blur + scale + opacity together via interruptible CSS transition) over a dimmed scrim — showing genuine `backdrop-filter: saturate(180%) blur(20px)` refraction and a crisp light-catching top rim.

<p align="center">
  <img src="examples/screenshots/v3-05-liquid-glass-sheet.png" width="880" alt="Materialized Liquid Glass search sheet over dimmed page">
</p>

### 6. Native `:lang(zh)` bilingual optical typography
Automatic `:lang(en)` / `:lang(zh)` tracking and leading split (`1.65` Latin vs `1.85` CJK, strict `400 / 500 / 600 / 700` weights) keeps Chinese editorial pages just as calm, breathable, and card-free.

<p align="center">
  <img src="examples/screenshots/v3-06-bilingual-zh-showcase.png" width="880" alt="Chinese bilingual edition with optical typography and anti-card band rhythm">
</p>

### 7. App / iOS screens (`app.md`)
For phone screens, `app.md` adds the mobile shell: an **exact-spec iPhone device frame** (bezel, Dynamic Island, status bar, home indicator), **large-title nav collapsing on scroll**, **glass tab bar** (curated Lucide line icons from `icons.md`), and an **edge-anchored bottom sheet**. See `examples/wallet.html`.

<p align="center">
  <img src="examples/screenshots/05-app-wallet.png" width="300" alt="iOS wallet screen — device frame, balance hero, unified transaction list">
  &nbsp;&nbsp;
  <img src="examples/screenshots/06-app-sheet.png" width="300" alt="Bottom sheet rising from the edge">
</p>

---

## Install

Clone into your agent's skills directory.

**Claude Code:**
```bash
git clone https://github.com/naplesblue/apple-design-skill.git \
  ~/.claude/skills/apple-liquid-glass
```

**Shared agent skills (Antigravity / multi-agent `~/.agents/skills`):**
```bash
git clone https://github.com/naplesblue/apple-design-skill.git \
  ~/.agents/skills/apple-liquid-glass
```

**Already installed? Update to v3:**
```bash
git -C ~/.claude/skills/apple-liquid-glass pull
```

No build step, no package dependencies — everything is plain Markdown + CSS + a standalone `reference.html`.

**Triggers:** `"Apple style"`, `"liquid glass"`, `"make it look like apple.com"`, `"clean / premium / minimal UI"`, `"苹果风"`, `"液态玻璃"`.

---

## How it works

Two modes:

- **Build** — new UI. The agent follows a strict workflow: commit to a **3-line Hierarchy Contract (L1 / L2 / L3)** → read `design-system.md` → drop in `tokens.css` → pick a rhythm recipe from `patterns.md` → compose from open-canvas primitives in `components.md` (+ `editorial.md` / `app.md` / `icons.md` / `motion.md` when applicable) → compare against `reference.html` → pass the P0/P1 gates in `checklist.md`.
- **Review** — audit existing CSS/pages. `review.md` runs a 3-second **Squint Test** and **Strip-Box Test**, locates the real rendering surface, flags P0 anti-card / CWV / flatness violations with `file:line`, and maps every fix back to v3 tokens and open-canvas primitives.

**Framework-agnostic:** plain HTML/CSS snippets translate cleanly to React, Vue, Svelte, Astro, or Tailwind — preserve the exact token values, the open-canvas + alternating-band architecture, and the glass-only-on-overlap discipline.

---

## What's in the box

| File | Role |
|---|---|
| `SKILL.md` | Entry point — v3 Anti-Card philosophy, mandatory Hierarchy Contract, workflow, anti-slop list, self-check. |
| `design-system.md` | Full spec: open canvas & alternating bands, `< 30%` Container Budget, optical bilingual `:lang()` typography, concentric radii, shadows, glass rim + Vibrancy. |
| `tokens.css` | `:root` tokens (`--canvas`, `--band-alt`, `--band-dark`, `--space-section`, optical `:lang()` rules), 5 open-canvas primitives, `.glass-*`, `:active` press, and 3 gentle `prefers-reduced-*` queries. |
| `components.md` | Copy-paste HTML+CSS led by 5 non-card primitives (`.band`, `.stat-strip`, `.lead-grid`, `.open-list`, `.ed-split`) + glass nav, segmented pill, CTA; legacy `.panel`/`.card` demoted with strict guardrails. |
| `editorial.md` | Optional publication/review module: `720px + 300px` two-column grid, borderless Apple Compare spec matrix, `CLS = 0` `.ad-slot`, Newsroom masthead & text-only brief rows. |
| `patterns.md` | Hierarchy Contract template, alternating section rhythm recipes, container widths (`720` / `1080` / `1120`), and anti-card decision trees. |
| `motion.md` | Fluid interaction layer for summoned/dismissed surfaces: `pointer-down` press, critical damping, interruptible CSS transitions, same-path enter/exit anchored to trigger, materialize, gentle reduced-motion. |
| `app.md` | **App / iOS shell layer** — exact iPhone device frame, status bar, large-title-collapse nav, glass tab bar, edge-anchored bottom sheet, safe areas. |
| `icons.md` | **Line-icon layer** — curated [Lucide](https://lucide.dev) 24-grid inline SVG set, grayscale `currentColor` with accent only on action/active. |
| `checklist.md` | Standalone P0/P1 "done" gate: Squint Test, Strip-Box Test, zero text-only cards, alternating rhythm, scale contrast, CWV & a11y. |
| `review.md` | Review-mode audit workflow with P0/P1 violation table mapped to v3 tokens. |
| `reference.html` | Self-contained living style guide (zero dependencies, EN/ZH toggle) — open in any browser as visual ground truth. |

---

## Self-check gate (P0/P1 highlights)

Before claiming "done," every page must pass:

- **Squint Test (P0):** Zoomed out to 25%, one dominant **L1** focal point stands out immediately — never a uniform wall of equal rounded rectangles.
- **Strip-Box Test (P0):** Removing all card backgrounds and shadows leaves the hierarchy completely intact via scale, weight, alignment, and whitespace.
- **Zero Text-Only Cards & `< 30%` Budget (P0):** Pure text items, KPIs, FAQs, specs, and news wires never sit in individual cards; elevated boxes stay `< 30%` of page area.
- **Alternating Rhythm & Scale Contrast (P1):** No two consecutive sections share the same container structure; `H1 / Body ≥ 2.5×`; section gap `≥ 2×` inner gap.
- **Surgical Glass & Zero LCP Regressions (P0/P1):** `backdrop-filter` only on nav / sheet / colored CTA (with top light-catching rim); zero `opacity: 0 → 1` entrance fades on static/async content; gentle `prefers-reduced-motion` (never `* { transition-duration: 0.01ms !important }`).

---

## Credits & license

- **Motion layer** (`motion.md`) is adapted from [emilkowalski/skills](https://github.com/emilkowalski/skills) `apple-design` (MIT © Emil Kowalski), distilled from Apple's WWDC talks on fluid interfaces and typography.
- **Icon paths** (`icons.md`) are from [Lucide](https://lucide.dev) (ISC License © Lucide Contributors).
- Everything else © 2026 naplesblue.
- **[MIT License](./LICENSE)** — use, modify, ship freely; keep the notice.

Not affiliated with or endorsed by Apple Inc. "Apple," "macOS," and related marks belong to Apple Inc. This skill teaches a *visual language*; it ships no Apple assets.
