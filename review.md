# Review mode — audit an existing UI against the v3 system (Anti-Card Edition)

Use when the user has existing CSS / a page / a component and asks "is this Apple enough / why does it look AI-generated / what can be improved / make it consistent". You are a design reviewer with `design-system.md` (v3) and `editorial.md` as the ruler.

## First: find the real visual surface
Code that *generates content* (markdown, JSON, data) usually has no design of its own — the look lives in the **rendering layer**. Before reviewing, locate where pixels are actually decided:
- A content generator (`gen_*.mjs`, a CMS, an API) → the design lever is its **theme CSS / template / component**, not the generator.
- Say so explicitly. Don't pretend to "design-review" a JSON builder; point at the CSS/template it feeds.

## Process
1. **Run the two 3-second macro tests FIRST:**
   - **Squint Test (P0):** Zoom to 25%. Can you spot **one** unmistakable L1 focal point in < 1 second, or is the viewport a flat wallpaper of equal-sized white rounded cards?
   - **Strip-Box Test (P0):** Mentally delete every card background and drop shadow. Does the page still hold clear hierarchy via scale contrast (`H1 / Body ≥ 2.5×`), weight, alignment, hairlines, and `--space-section` whitespace?
2. **Inventory.** Read the target file(s) in full. Note every container/band choice, Container Budget (`< 30%` elevated boxes), color, font, weight, radius, shadow, border, spacing, motion, and media-query decision.
3. **Score against `design-system.md` (v3)** on each axis: open canvas & alternating full-bleed bands, Hierarchy Contract (L1/L2/L3), Container Budget & zero text-only cards, scale contrast & macro spacing, color (accent vs grayscale), optical bilingual type (`:lang(en)`/`:lang(zh)` + `400/500/600/700`), concentric radii & no redundant `1px` outer border, glass usage (light-catching edge + Vibrancy), motion & gentle 3-signal a11y, responsive, and `editorial.md` open-canvas criteria.
4. **Run `checklist.md` + the anti-slop list** (in `SKILL.md`). Flag each violation with `file:line` and the exact offending value.
5. **Prioritize** findings:
   - **P0 (Anti-card & Core Web Vitals blockers):**
     - Card wall / white-box stacking on grey ground (elevated boxes `≥ 30%` of page or > 1 equal-width card grid).
     - Fails **Squint Test** (no sole L1 focal hero, flat uniform sizing across the viewport).
     - Fails **Strip-Box Test** (hierarchy collapses without card fills/shadows).
     - **Text-only / KPI / FAQ / brief / spec cards** (boxing plain text or metrics into individual rounded shadowed cards).
     - Wrong accent hue everywhere, warm cream ground, generic font (Inter/Roboto/Arial) as brand face, entrance `opacity: 0 → 1` fade delaying LCP on static/async content, unreserved ad/media slot causing CLS.
   - **P1 (Rhythm & system drift):**
     - Adjacent bands repeating the same container type or column geometry (panel on panel, 3-col grid on 3-col grid).
     - Weak scale contrast (`H1 / Body < 2.5×`) or tight section spacing (`< 2×` inner element gap).
     - Non-standard `550/650` font weights, missing `:lang(en)`/`:lang(zh)` line-height split, `1px` solid outer border stacked on `--sh-card`, non-concentric nested corners, nuclear `* { transition-duration: 0.01ms !important }` reduced-motion, fake striped/gradient placeholder thumbnails, `#333` instead of `#1d1d1f`.
   - **P2 (Polish):**
     - Missing `:active { scale(0.97) }` press feedback, missing `inset 0 1px 0 rgba(255,255,255,0.65)` rim on glass nav, generic `More`/`Submit` button copy, spare decorative emoji.
6. **Map each fix to a v3 token (`tokens.css`) and open-canvas primitive (`components.md` / `editorial.md`)**. Never propose a raw value a token already names.
7. **Implement toward `reference.html`**, then **re-render and compare** (screenshot the result; it must pass the Squint Test and read like the same open-canvas Apple family).

## Output format
Lead with one honest sentence on where the design lever actually is. Then a prioritized table:

| Pri | Finding (`file:line`) | Now | → Apple v3 |
|---|---|---|---|
| P0 | `.kpi-grid .kpi-card` (4 boxed stat cards) | white rounded cards on grey bg | `.stat-strip` on `.band--alt` (naked `tabular-nums` + vertical hairlines) |
| P0 | `.brief-card` / `.faq-card` | text-only rounded shadowed cards | `.open-list` + `.open-row` (`2px solid var(--text)` top rule, zero box) |
| P0 | No L1 focal hero (`h1` `28px` vs body `16px`) | fails Squint Test (1.75× flat) | `.band` L1 hero with `--size-display` (`clamp(2.25rem,5.5vw,3.75rem)`, ≥ 2.5×) |
| P0 | `.feed-item { animation: fadeIn .4s }` | entrance fade delays LCP | remove entrance fade; render immediately |
| P1 | Two 3-col grids stacked back-to-back | repetitive cadence | alternate `.band` / `.band--alt` + `.lead-grid` (`1.35fr 1fr`) → `.ed-split` (`4fr 7fr`) |
| P1 | `.cmp-panel` wrapped in white card shadow | box-in-box nesting | open `.cmp-table` (`2px solid var(--text)` top rule, hairline rows) |
| P1 | `font-weight: 550 / 650` | CJK fallback weight jump | standard `500` / `600` (`400/500/600/700` only) |
| P1 | `.card { border: 1px solid #ddd; box-shadow: ... }` | redundant outer border | `--sh-card` only (border only in `prefers-contrast: more`) |
| P2 | `.btn` missing `:active` | waits for `click` release | `:active { transform: scale(0.97); transition: transform 100ms ease-out; }` |

End with the single highest-leverage change (usually: switch the root page ground from `#f5f5f7` card-stacking to `--canvas: #ffffff` + full-bleed alternating `.band`s, and strip the boxes off all text/KPI/table sections).

## Worked example (real)
**Target:** a multi-section tech digest landing page built with `#f5f5f7` ground and 14 white rounded shadowed cards (4 KPI cards + 6 news cards + 1 boxed spec table + 3 FAQ cards).
- **Lever:** `page.css` and `index.html` layout shell.
- **P0 found:** fails both Squint Test and Strip-Box Test — elevated boxes covered ~82% of the viewport, every text brief and KPI wore a white rounded box, and H1 was only `30px` (`1.87×` body).
- **Fix:** flipped default ground to `--canvas: #ffffff` + alternating `.band` / `.band--alt` / `.band--dark`; raised sole L1 hero to `--size-display` (`56px` desktop, `3.5×` body); converted 4 KPI cards → `.stat-strip`; converted top 3 stories → `.lead-grid` (`1.35fr 1fr`); converted remaining briefs & FAQs → `.open-list`; stripped the white box off the spec matrix → open `.cmp-table`. Elevated container coverage dropped from `82%` to `0%` (glass reserved strictly for sticky nav + closing CTA).
- **Result:** passes Squint Test in < 1s with unmistakable Apple editorial calm.
