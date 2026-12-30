# Doctrine Module: Review, Anti-Slop Redline & Zero-Context Audits (`RQ.*`)

> **Load when:** Reviewing a PR/diff/screen/design doc, running pre-ship QA, auditing tokens or design debt, executing a visual redline pass, or preparing developer handoff specs.
> **Core dependency:** Always emit findings using the unified schema in [`../DOCTRINE.md`](../DOCTRINE.md) §3 (`blocker` / `major issue` / `minor issue` / `pass`).
> **Source basis:** `design-qa-checklist`, `heuristic-evaluation`, `design-debt-audit`, `design-token-audit`, `critique-visual-hierarchy`, `critique-composition`, `critique-information-density`, `handoff-spec`, plus `unslop` (CC BY 4.0, Damir Sokolovsky / `@heydamir`, `github.com/heydamir/unslop`) and `elephant-goldfish-model`.

---

## RQ1 · Pre-Ship Design QA Checklist (`design-qa-checklist`)

Run against the **actual spec + rendered DOM/CSS/screenshots** (never memory), using **real content**, edge cases, slow networks, and `320px / 768px / 1024px / 1440px` viewports:

1. **Visual & Tokens:** Semantic tokens used (no stray hex/px), modular type scale, weights `400/500/600`, nested radius math (`F4.2`), icons aligned (`F5.2`, single set), aspect ratios intact.
2. **Layout:** `4px` grid rhythm, clean reflow at all breakpoints, zero overflow/clipping, `45–75ch` prose (`G2.4`), balanced macro/micro whitespace.
3. **Interaction & Motion:** All states distinct (`default/hover/focus/active/disabled/selected/loading/error`); hit boxes `>= 44×44px` touch / `>= 24×24px` pointer; logical tab order; `:focus-visible >= 3:1`; compositor-only motion (`G3.4`); ScrollTrigger/React cleanup (`SF9.2`).
4. **Content:** Real copy (zero `lorem ipsum`, hype, exclamation marks, unanchored metrics, or fabricated proof), truncation safe, empty/error/loading states present, `130%` text expansion & RTL checked where localized.
5. **Accessibility & SVG:** Semantic HTML/ARIA, WCAG 2.2 AA contrast (`4.5:1`/`3:1`), live regions, `prefers-reduced-motion` static-first complete frame, `200%` resize / `400%` zoom, `<svg>` `<title>`/`<desc>` or `aria-hidden` (`G9.4`).
6. **Cross-Platform:** Supported browsers/devices, Dynamic Type/SP scaling, high-DPI rendering.

## RQ2 · Solo Heuristic Evaluation (`heuristic-evaluation`)

Walk each core task as **both** novice and expert against Nielsen's 10 heuristics: (1) System status (`G6`), (2) Real-world match (`SF8`), (3) User control/freedom, (4) Consistency (`NL3.3`, `F1–F6`), (5) Error prevention (`SF3.1`), (6) Recognition over recall, (7) Efficiency, (8) Aesthetic/minimalist design (`NL2`, `RQ7`), (9) Error diagnosis/recovery (`G10.3`), (10) Help/documentation. Score **`0–4`** mapped to `DOCTRINE.md` §3.

## RQ3 · Screen Visual Critiques (`critique-visual-hierarchy`, `critique-composition`, `critique-information-density`)

- **Visual Hierarchy:** One unmistakable entry point, intentional F/Z reading flow (mirrored RTL), `>= 1.5×` differential across tiers, single dominant CTA & focal moment (`von-restorff-effect`).
- **Composition:** Balanced hero/viewport framing (scene or asymmetric split — avoid default centered stack when a visual exists), varied card rhythm (not equal identical cards side by side), `NL2` Gestalt checks (`<= 2` nesting).
- **Information Density:** Strip decorative chrome, mini-sparklines on simple stat cards, and redundant badges; progressively disclose secondary controls; keep tables scannable.

## RQ4 · Token Drift Audit (`design-token-audit`)

1. Inventory hardcoded values (`hex`, `rgb/hsl/oklch`, `font-size`, `padding/margin/gap`, `border-radius`, `box-shadow`, `z-index`, durations/beziers).
2. Classify against 3-tier tokens (`Global / Alias / Component`).
3. Flag raw values, deprecated tokens, duplicate near-miss values (`15px` vs `16px`), and missing scale steps.
4. Emit concrete token replacements plus lint rules preventing regression.

## RQ5 · Design Debt Audit (`design-debt-audit`)

Categorize across 5 buckets (`Visual`, `Structural`, `Accessibility`, `Documentation`, `Implementation`). Prioritize by:

```text
Priority = (Severity × Frequency) / Effort
```

Track `id`, `category`, `location`, `severity`, `frequency`, `effort`, `owner`, and `remediation bucket` (route contrast/ARIA → `G9`, raw values → `RQ4`, slop → `RQ7`).

## RQ6 · Developer Handoff Spec (`handoff-spec`)

Before coding begins, verify coverage of: (1) **Visual** (semantic tokens, spacing/grid, nested radii, breakpoints), (2) **Interaction & Motion** (all states, named tokens/timeline spec, keyboard shortcuts, reduced-motion static frame), (3) **Content** (real labels, limits, `130%` expansion/RTL), (4) **Assets** (`F5.3` icons, `F7` SVG marks, aspect ratios), (5) **Edge Cases** (empty, min/max, offline, timeout, permission, recovery), (6) **Accessibility** (landmarks, heading outline, ARIA/`aria-describedby`, live regions, SVG `<title>/<desc>`).

## RQ7 · Anti-Slop Audit & 9-Pass Redline Workflow (`unslop`)

*Attribution: Adapted from `unslop` by Damir Sokolovsky (`@heydamir`, `github.com/heydamir/unslop`), licensed under CC BY 4.0.*

### RQ7.1 · Honest Triage (Before Changing Anything)
Render/screenshot the screen first (never judge code alone). Classify honestly:
- **Heavy slop** (many signs across color, type, icons, copy, motion): run full 5-line Direction + 9 passes.
- **Light slop** (mostly designed, a few defects): **Polish mode** — keep existing brand, palette, type, and layout; fix only audit findings. Put bigger visual ideas in the report as suggestions.
- **No slop:** **Stop.** State it plainly and suggest at most `2–3` small refinements with exact values. Never redesign a good screen just to make it different.

### RQ7.2 · Anti-Slop Redline Checklist
- **Surfaces/Color:** purple/violet-blue gradients, gradient text, colored glows/shadows, blurred radial blobs, neon borders, glass cards, 10 near-identical text tints, every element accented.
- **Type:** `700–900` heading shouts (unless brand-mandated), tracked `ALL CAPS` UI labels (`NAVIGATION`), mixed number formats (`$48,210` next to `$124,860.40`), negative tracking `< 16px`, italic emphasis.
- **Icons:** emoji as nav/label/status icons or inside counts (`18 👤`), sparkle `✨` for AI, mixed sizes/colors/strokes, misaligned icon columns.
- **Spacing:** arbitrary px (`mt-[13px]`), mismatched sibling heights/padding, groups closer to neighbors than own items, uneven section rhythm.
- **Copy:** greeting titles (`Welcome back! 👋`), exclamation marks (`!`/`!!`), unanchored deltas (`+12%`), wordy placeholders (`Search anything...`), hype words (`supercharge`, `seamless`, `unlock`, `magic`), trailing periods on short UI strings, fake proof counts.
- **Components & Heroes:** glowing count/plan pills, `PRO`/`New ✨`/`Beta 🚀` badges, pill-everything radii, rainbow/glowing chart bars, sparklines stuffed into every stat card, equal duplicate cards, gradient sparkle logo tiles, floating blob heroes, generic interchangeable headline, 3+ hero buttons.
- **Visuals & Motion:** glossy 3D blobs/brains/robots, baked-in text inside generated images, hard-edged unblended images; idle `animate-pulse`/`animate-ping`, `transition-all`, `hover:scale`, bouncy UI springs, everything flying in on load, layout-property animations.
- **Template Look:** generic `#161616` + default `Inter` + old button color ignoring the product's world; headline fitting any competitor; empty placeholder box hero.

### RQ7.3 · The 9 Causal Redline Passes (In Order)
Finish each pass across the screen before starting the next (re-render to verify; cap redundant renders at `~3`):
`1. Spacing` → `2. Color` → `3. Icons` → `4. Copy` → `5. Type` → `6. Layout` → `7. Details` → `8. Visuals` → `9. Motion`.

## RQ8 · Zero-Context "Goldfish" Blind Review (`elephant-goldfish-model`)

*Root WHY: The author and long drafting conversation ("Elephant") develop shared blind spots — assuming unstated edge cases, hidden dependencies, and ambiguous UX flows are obvious.*

- **RQ8.1 `MUST` Separate Drafter from Blind Reviewer (for specs, major UI redesigns, and PRs):**
  - **Elephant (context-rich):** holds repo history, product context, and user intent; drafts the spec, UI, or PR plan.
  - **Goldfish (zero-context fresh session/subagent):** receives **only** the artifact/spec, git diff, rendered screenshot, and live codebase — **zero prior conversation history**.
- **RQ8.2 `MUST` Goldfish Audit Prompt Checks:**
  1. **Unstated assumptions & edge cases:** missing rules for duplicate/invalid/empty data, offline/timeout, permission denial, or RTL/expansion.
  2. **Verification blind spots:** do the stated build/test commands actually exercise the modified runtime surface (e.g., Worker/server bundle, not just client `npm run build`)?
  3. **Silent regressions:** removed standard actions (sort/export/dismiss), altered protected design-system stylesheets/tokens, broken keyboard flow or focus order.
  4. **Clarity & Template Test:** can a fresh reader state what the screen/feature does in one sentence without needing author context?
- **RQ8.3 `SHOULD` Drift Check:** Periodically compare checked-in design docs (`DOCTRINE.md` or downstream project doctrine pointers) against live code and emit a dated drift report so either code or spec is deliberately reconciled.
