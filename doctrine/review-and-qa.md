# Doctrine Module: Review, Audits & Handoff (`RQ.*`)

> **Load when:** Reviewing a PR/diff/screen, running pre-ship QA, auditing tokens or design debt, running a heuristic evaluation, or preparing developer handoff specs.
> **Core dependency:** Always emit findings using the unified schema in [`../DOCTRINE.md`](../DOCTRINE.md) §3 (`blocker` / `major issue` / `minor issue` / `pass`).
> **Source skills:** `design-qa-checklist`, `heuristic-evaluation`, `design-debt-audit`, `design-token-audit`, `critique-visual-hierarchy`, `critique-composition`, `critique-information-density`, `handoff-spec`.

---

## RQ1 · Pre-Ship Design QA Checklist (`design-qa-checklist`)

Run against the actual spec + rendered DOM/CSS/screenshots (never memory), testing **real content**, edge cases, slow networks, and `320px / 768px / 1024px / 1440px` viewports:

1. **Visual Accuracy:** Semantic tokens used (no stray hex/px), type styles match scale, radius/shadow/opacity exact, icons match `24×24px` grid & stroke, images preserve aspect ratio.
2. **Layout:** Grid alignment intact, responsive reflow clean at all breakpoints, zero unintended overflow/clipping, `min/max-width` (`65ch` prose) respected.
3. **Interaction:** `default`, `hover`, `focus`, `active`, `disabled`, `loading`, `error` all render distinctly; transitions match `G3` tokens; hit targets `>= 44×44px` touch / `>= 24×24px` pointer; keyboard tab order logical; focus indicators `>= 3:1`.
4. **Content:** Real copy (zero `lorem ipsum`), truncation handled with full-text access, empty/error/loading states verified, `130%` text expansion / RTL checked when localized.
5. **Accessibility:** Semantic landmarks/ARIA valid, WCAG 2.2 AA contrast (`4.5:1` / `3:1`), live regions announce updates, `prefers-reduced-motion` honored, `200%` text resize / `400%` zoom passes.
6. **Cross-Platform:** Supported browsers/devices, OS dynamic font scaling, high-DPI rendering.

## RQ2 · Solo Heuristic Evaluation (`heuristic-evaluation`)

Walk each core task as **both** a first-time user and an experienced user against Nielsen's 10 heuristics:
1. Visibility of system status (`G6`)
2. Match between system and real world (`SF8`)
3. User control and freedom (undo/cancel/back)
4. Consistency and standards (`NL3.3`, `F1–F6`)
5. Error prevention (`SF3.1`)
6. Recognition rather than recall
7. Flexibility and efficiency of use
8. Aesthetic and minimalist design (`NL2`)
9. Help users recognize, diagnose, and recover from errors (`G10.3`)
10. Help and documentation

Score each finding **`0–4`** (`4` = catastrophe / `blocker`, `3` = `major issue`, `1–2` = `minor issue`, `0` = `pass`) with `heuristic`, `location`, `observation`, `violation`, `screenshot/ref`, and `fix`.

## RQ3 · Screen Visual Critiques (`critique-visual-hierarchy`, `critique-composition`, `critique-information-density`)

*(Use `G1`, `G2`, `G4` for Color, Typography, and Affordance critiques; use this section for the remaining three visual lenses.)*

- **Visual Hierarchy:** One unmistakable entry point, intentional F/Z reading flow (mirrored in RTL), `>= 1.5×` differential across key tiers, and exactly one primary emphasis zone.
- **Composition:** Balanced macro/micro whitespace, consistent rhythm across sections, plus `NL2` Gestalt checks (proximity before borders, `<= 2` nesting levels, aligned axes).
- **Information Density:** Strip redundant chrome/metadata that does not serve the screen's primary task; progressively disclose secondary controls/columns; preserve clear scannability rather than wall-of-data tables.

## RQ4 · Token Drift Audit (`design-token-audit`)

1. Inventory all hardcoded values (`hex`, `rgb/hsl/oklch`, `font-size`, `padding/margin/gap`, `border-radius`, `box-shadow`, `z-index`, durations/beziers).
2. Classify each against the 3-tier token layer (`Global` / `Alias` / `Component`).
3. Flag: raw hardcoded values, deprecated tokens, duplicate near-miss values (e.g., `15px` vs `16px`), and missing scale steps.
4. Recommend concrete token replacements plus lint rules preventing regressions.

## RQ5 · Design Debt Audit (`design-debt-audit`)

Categorize debt across **5 buckets**: `Visual`, `Structural`, `Accessibility`, `Documentation`, `Implementation`.
Prioritize remediation using the explicit score:

```text
Priority = (Severity × Frequency) / Effort
```

Track each debt item with: `id`, `category`, `location`, `severity` (`Critical / Moderate / Minor`), `frequency`, `effort` (`Low / Medium / High`), `owner`, and `remediation bucket` (route contrast/ARIA issues to `G9` and hardcoded values to `RQ4`).

## RQ6 · Developer Handoff Spec (`handoff-spec`)

Before implementation begins, ensure the spec covers:
1. **Visual:** Semantic token names (never raw hex), spacing/grid specs, responsive breakpoint behavior.
2. **Interaction:** All states (`default`, `hover`, `focus`, `active`, `disabled`, `loading`, `error`), motion token duration/easing/properties, keyboard tab order and shortcuts.
3. **Content:** Real labels, character limits & truncation rules, `130%` text expansion & RTL notes.
4. **Assets:** SVG/icon names (`F5.2`), responsive image aspect ratios/sources.
5. **Edge Cases:** Empty, min/max content length, offline/timeout, permission denied, error recovery.
6. **Accessibility:** Landmark/heading outline, ARIA roles/names/`aria-describedby`, live-region announcements.
