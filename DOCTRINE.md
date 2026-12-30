# UI/UX Engineering Doctrine (Agent Core — v2 First-Principles)

> **Purpose:** Machine-actionable, conflict-free UI/UX rules **grounded in root WHY and universal design abstractions**, distilled from `tuannx/designer-skills` (`doctrine-audit/scores.json`) and enriched with 9 interface/motion/workflow disciplines (plain-text attribution in §5). Load this file as the **always-on core** for any UI generation, refactor, animation, diagram, or review task. Load task-scoped modules under `./doctrine/` only when the task touches that surface.
>
> **Core basis:** 7 `T0` skills (`critique-color`, `critique-typography`, `motion-system`, `critique-affordance`, `doherty-threshold`, `localization-design`, `readable-measure`) + 3 promoted `T1`/`T2` skills (`fitts-law`, `form-design`, `accessibility-audit` with WCAG 2.2 AA) + first-principles craft from `unslop` (CC BY 4.0, Damir Sokolovsky / `@heydamir`), `logo-design-skill`, `gsap-skills`, `pixelfx`, `hyperframes`, `diagram-design`, `ponytail`, `elephant-goldfish-model`, and `i-have-adhd`.

---

## 0. First Principles, Precedence & Canonical Constants

### 0.1 Seven Universal Abstractions (The Root WHY)

Rules rot when applied by rote; abstractions generalize to every screen, device, and era. Every gate in `G1–G10` derives from one of these seven causal laws:

| # | Universal Abstraction | Root WHY (First Principle) | Concrete Rule Consequence |
| :---: | --- | --- | --- |
| 1 | **Attention Conservation (Quiet Chrome / Focal Scarcity)** | Human visual attention is zero-sum. Spreading color, glow, gradients, bold weights, icons, hype copy, and thick borders across chrome makes everything compete — signal cancels itself out and nothing leads. | Keep chrome neutral and quiet; reserve rich color/material for **1–2 focal moments** and **1 dominant primary CTA** per view (`G1`, `G2`, `G4`, `G10.4`, `F2`, `NL2`). |
| 2 | **Deletion & Reuse Before Addition** | Every extra node, line, wrapper, custom widget, or word taxes perception, creates edge cases, and raises maintenance cost. The highest-quality move is removing what does not earn its ink or reusing what already works. | Prefer house component → native platform element → existing dep → minimum code. Cap diagrams at `<= 9` nodes, nesting at `<= 2`, and keep forms minimal (`G7`, `F8`, `NL4`). |
| 3 | **Causal Order of Design Decisions** | Upstream decisions constrain downstream ones. Spacing sets grouping rhythm so every later value reads differently; copy length dictates headline size and placement; visuals and motion only amplify a screen that already works statically. | Execute redesigns/redlines in strict causal sequence: **`Spacing → Color → Icons → Copy → Type → Layout → Details → Visuals → Motion`** (`§0.2`, `RQ7`). |
| 4 | **Static-First, State-Complete Integrity** | Happy-path animated screenshots hide failure. Real users hit touch, keyboards, zoom, screen readers, no-JS, print, `prefers-reduced-motion`, slow networks, multiple locales/RTL, empty data, and errors. | Source HTML/SVG holds complete meaning before motion; every interactive unit is a finite state machine with visible recovery, localization resilience, and no dead ends (`G3`, `G6`, `G7`, `G8`, `G9`, `G10`, `SF1–SF3`, `SF9`). |
| 5 | **Physical, Motor & Temporal Fidelity** | Independent `delay` chains drift, layout-property animations drop frames, uncleaned listeners leak, weightless easing feels robotic, and small adjacent targets amplify human motor error. Interfaces must honor real biomechanics, one clock, and frame budgets. | Size targets by Fitts's Law (`G5`), use compositor-friendly `transform`/`opacity`, one timeline/clock over chained delays, `useGSAP`/cleanup, `matchMedia()` reduced-motion, and `wind-up → impact/hit-stop → follow-through → recovery` for expressive/game FX (`G3`, `G5`, `SF9`). |
| 6 | **Optical & Geometric Honesty** | Human vision perceives curvature, brightness, weight, writing direction, and center nonlinearly. Naive math (pure-black invert, mismatched nested radii, geometric-centered triangles, tight negative tracking on small/Arabic text) looks subtly broken. | Compute nested radius `r_inner = max(4px, r_outer - pad)`, elevate dark mode by luminance steps (not shadows/invert), respect script metrics/bidi (`G8`), apply `1–3%` optical overshoot on marks, use `tabular-nums`, and verify marks at `16px` / one-color (`G1`, `G2`, `G8`, `F2`, `F4`, `F7`). |
| 7 | **Low Working-Memory Friction & Blind-Eye Verification** | Working memory holds roughly `4±1` chunks, start friction stops action, and authors/long contexts build a "shared hallucination" that an ambiguous UI or spec is clear. | Lead with context/action/answer, bound steps, keep forms single-column with inline blur guidance (`G7`), state concrete baselines (`+12% vs last month`), and run a **zero-context Goldfish review** against the real code/rendered pixels before shipping (`G7`, `G10`, `SF8`, `NL3`, `RQ8`). |

### 0.2 Pre-Edit Gate: Direction, Template Test & 9-Pass Order

Before designing a new screen or performing a visual redesign, anchor the work so removing slop does not collapse into a bland generic template:

1. **Five-Line Direction (derived from the product, never trends):**
   - **Product:** One plain sentence — what it does and for whom.
   - **Character:** 2–3 concrete adjectives (e.g., `calm, exact, warm`). **Banned:** `clean`, `modern`, `sleek`, `minimal`, `premium` (they describe every template).
   - **World:** Material/place the product belongs to (e.g., paper & ink, night-shift instruments, maps & window light) — sets neutral tint, accent, and visual style.
   - **Moments:** 1–2 places carrying rich color, detail, or material (a chart, a real product object, a key preview).
   - **Signature:** 1 product-specific detail used consistently (e.g., live status dot, keycaps, route line) — one, not five.
2. **Template Test:** *"If you swapped the product name, would this headline, palette, and layout still fit a competitor?"* If yes, the direction is unfinished.
3. **9-Pass Causal Order:** Fix one layer across the whole screen before starting the next:
   `1. Spacing` → `2. Color` → `3. Icons` → `4. Copy` → `5. Type` → `6. Layout` → `7. Details` → `8. Visuals` → `9. Motion`.
4. **Honest Triage First:** Never redesign an already-good screen just to change it (`RQ7`). Heavy slop → full 9 passes; Light slop → polish defects only while keeping brand/layout; No slop → stop and propose at most 2–3 small refinements.

### 0.3 Precedence & Conflict Resolution

When two rules compete, apply the higher-priority tier unconditionally:

1. **P0 — Hard Safety & Accessibility Gates** (WCAG 2.2 AA contrast, target size, keyboard/focus, reduced motion, non-color-only meaning, state integrity, static-first accessibility)
2. **P1 — System Tokens, Geometry & Localization Mechanics** (design tokens, nested radii, logical CSS, RTL/CJK readiness, type/spacing/motion scales)
3. **P2 — Perceptual, Optical & Motor Laws** (Attention Conservation, Fitts, Doherty, Gestalt escalation, optical corrections, compositor physics)
4. **P3 — Cognitive & Ergonomic Laws** (Hick, Miller, Jakob, Tesler, serial position, Zeigarnik, action-first scannability, Deletion First)
5. **P4 — Component, Flow & Craft Defaults** (forms, search, navigation, loading, error recovery, native platform idioms, brand mark & diagram craft)
6. **P5 — Aesthetic Preference** (brand mood, visual world, signature flair — **never** overrides P0–P4; explicit brand overrides apply only to aesthetic defaults such as gradients or display weights, never P0–P1 contrast, accessibility, or token gates)

### 0.4 Canonical Constants (Reconciled Across All Sources)

| Conflict / Ambiguity | Divergent Sources | Doctrine Standard (Single Source of Truth) |
| --- | --- | --- |
| Stagger sequence cap | `motion-system`: `500ms` vs `animation-principles`: `700ms` | **`<= 500ms`** total sequence span (first-item start to last-item end; `30–50ms` offset, max `6` items); single interactive UI transition `<= 400ms` |
| Loading indicator start | `doherty-threshold`: *"never under 400ms"* vs `loading-states`: `100ms–1s` | **`0–100ms`**: instant, no loader · **`100–400ms`**: subtle pending cue only (no spinner flash) · **`400ms–3s`**: skeleton/spinner · **`3–10s`**: determinate progress + status · **`> 10s`**: ETA/background + cancel |
| Icon naming pattern | `naming-convention`: `icon-[name]-[size]` vs `icon-system`: `icon-[category]-[name]-[variant]` | **`icon-[category]-[name]-[variant]`** (`action`, `navigation`, `content`, `communication`, `social`, `status`, `file`, `device`) |
| Structural hairline vs interactive border | `unslop`: `6–10%` opacity hairlines vs `G1.3`: `>= 3:1` borders | **Decorative dividers / card edges**: `6–10%` primary-text hairline · **Interactive control boundaries, inputs & focus rings**: **`>= 3:1`** contrast (`SC 1.4.11`) |
| Heading weight & emphasis | `typography-scale`: `400–700` vs `unslop`: `400–500` (max `600`) | **Default `400` / `500`** (`600` rare emphasis); derive hierarchy from size + color rather than `700–900` bold shouting (exception: explicit brand typeface requirement, never overriding P0–P1) |
| Motion easing & springs | `motion-system`: includes `ease-spring` vs `unslop`: single ease-out, ban bouncy UI | **Standard UI**: `cubic-bezier(0.22, 1, 0.36, 1)` (or `ease-decelerate`/`ease-accelerate`; `ease-linear` for loops/progress only) · **`ease-spring` & `pixelfx` acts**: strictly for explicitly tactile/game/hero moments, never routine buttons/cards |
| Case of UI labels vs diagram edge tags | `unslop`: sentence case everywhere vs `diagram-design`: short caps edge labels | **All UI controls, headings, nav, labels**: **sentence case** · **Technical diagram arrow tags only**: optional short uppercase mono (`<= 14 chars`) on opaque mask |

---

## 1. Core `MUST` Gate Suites (Always-On)

Every UI change must satisfy `G1–G10`. Cite exact IDs during review.

### G1 · Color, Surface Restraint & Contrast (`critique-color`, `dark-mode-design`, `unslop`)

*WHY: Neutral quiet surfaces stop chrome from fighting content; contrast guarantees legibility across vision, lighting, and high-contrast modes.*

- **G1.1 `MUST`** Body and muted meta/caption text contrast **`>= 4.5:1`** against effective background (`>= 7:1` where AAA required; disabled/inactive controls exempt per WCAG `SC 1.4.3`).
- **G1.2 `MUST`** Large text (**`>= 24px` / `18pt` regular**, **`>= 18.66px` / `19px` / `14pt` bold**) contrast `>= 3:1` (`SC 1.4.3`).
- **G1.3 `MUST`** Interactive controls, input borders, focus rings, and essential graphical cues contrast `>= 3:1` against adjacent surfaces (`SC 1.4.11`). Purely decorative hairlines/card dividers use `6–10%` primary-text opacity.
- **G1.4 `MUST`** Never use color alone to convey state (error, success, warning, active, required, chart series). Always pair with icon, label, shape, underline, or pattern (`SC 1.4.1`).
- **G1.5 `MUST`** Reference semantic tokens only — never one-off raw hex in components. Build from one neutral ramp (`graphite`, `warm`, or `ink` — apps/dashboards stay neutral so content carries color; landing pages may tint toward the world), **3 text roles** (primary, secondary, muted), and **1 chrome accent** (covering a few percent of the view; text on/of accent reaches `>= 4.5:1`).
- **G1.6 `MUST`** Dark mode: never apply `filter: invert(1)` or pure `#000`/`#FFF` slap swaps. Elevate via lighter surface steps + hairlines (not drop shadows), desaturate bright brand colors `10–20%`, use off-white text (`#ededed`/`#e0e0e0`), honor `prefers-color-scheme`, and expose override where switching exists.
- **G1.7 `MUST`** Reject AI-slop surface effects unless brand-mandated: hue-to-hue gradients (e.g., purple→blue/pink) on cards/buttons/nav, gradient text, colored glows/shadows, radial blobs/washes, neon borders, and glossy glass cards. Survive CVD (deuteranopia/protanopia) and `forced-colors` mode.

### G2 · Typography, Restraint & Readable Measure (`critique-typography`, `readable-measure`, `unslop`)

*WHY: Controlled scale, line length, and quiet weight reduce eye fatigue and make hierarchy instant without shouting.*

- **G2.1 `MUST`** Use defined type-scale tokens only (`>= 1.25×` step ratio across consecutive scale tokens; primary/heading-to-body jump `>= 1.5×` per `NL2.1`). No arbitrary `1–2px` scale drift or hardcoded `font-size`.
- **G2.2 `MUST`** Minimum text sizes: desktop reading/prose/Arabic/Hebrew body **`>= 16px` (`1rem`)**; compact app UI/mobile **body** floor **`>= 14px`**; non-body meta/caption floor **`>= 12px`** (absolute floor `>= 11px` only inside scaled miniature previews).
- **G2.3 `MUST`** Match `line-height` to role: Latin display/hero (`>= 36px`) `1.02–1.10`, headings `1.1–1.3` (Arabic `1.3–1.4`), UI body `1.4–1.6`, long-form docs up to `1.75` (Arabic `1.6–1.8` to avoid clipping dots/diacritics).
- **G2.4 `MUST`** Constrain prose to **`45–75` chars/line** (ideal `66`, `max-width: 65ch`): docs `55–70`, UI body `45–65`, captions `40–60`, callouts `30–45` — per column in multi-column layouts.
- **G2.5 `MUST`** Limit active sizes (`4–5`) and weights (**`400` and `500`**, rare `600`; ban `700–900` heading shouts unless brand-mandated). Use **sentence case** for UI labels/headings/nav (no tracked `ALL CAPS` chrome; diagram edge tags excepted per `§0.4`/`F8.2`), `tabular-nums` + single consistent format for numeric figures, tracking **`0` under `40px`** (optional `+0.01em` muted meta under `16px`; **never** negative under `16px`; display `40–55px`: `-0.02em`, `>= 56px`: `-0.03em`), and no italic solely for emphasis.
- **G2.6 `MUST`** Keep alignment and semantic styles consistent across peer elements. Avoid centered long headlines (`<= 2` short lines only).

### G3 · Motion, Choreography & Physical Credibility (`motion-system`, `gsap-skills`, `diagram-design`, `pixelfx`, `unslop`)

*WHY: Motion exists solely to explain state change, spatial relationship, or physical impact — never to decorate static elements or break 60fps.*

- **G3.1 `MUST`** Use named motion tokens (**`7` durations** + semantic curves):
  - Durations: `50ms` instant · `100ms` fast · `180ms` hover/press/toggle · `200ms` menu/popover · `300ms` modal/panel · `400ms` view transition · `600ms` deliberate non-interactive reveal.
  - Default UI curves: `ease-standard: cubic-bezier(0.22, 1, 0.36, 1)` (primary crisp ease-out) · `ease-decelerate: cubic-bezier(0, 0, 0.2, 1)` · `ease-accelerate: cubic-bezier(0.3, 0, 1, 0.3)` · `ease-linear: linear` (progress/loops only). Reserve `ease-spring` exclusively for explicit tactile/game/hero moments.
- **G3.2 `MUST`** Handle `@media (prefers-reduced-motion: reduce)` globally at `:root` (and via `gsap.matchMedia()` for scripted motion): collapse durations to `0ms`/`0.001ms`, disable slide/scale/rotate/decorative loops, initialize animated figures at their **complete static frame** while hiding playback controls, and **preserve** essential state feedback (progress bars, live status text; replace spinning rotation with a static/subtle-opacity status cue).
- **G3.3 `MUST`** Sequence multi-step choreography on **one shared clock/timeline** (semantic positions `<`, `>`, `+=`, labels + shared `defaults`) — **never** brittle chained `delay` hacks. Stagger grouped items `30–50ms` offset (max `6` items, **`<= 500ms` total span**), leading with the primary element. Morph values in place rather than swapping DOM structure blindly.
- **G3.4 `MUST`** Animate **compositor-friendly** properties (`transform` aliases `x/y/scale/rotation`, `opacity`/`autoAlpha`); quick named paint-only transitions (`color`, `background-color`, `border-color`) are acceptable for small hover/focus states. **Ban** `transition-all`, idle `animate-pulse`/`animate-ping` on non-live elements, `hover:scale` bounces on cards/buttons, unrequested parallax/floating loops, and animating `width/height/top/left/margin/padding` or large blurs.
- **G3.5 `MUST`** Keep scripted motion leak-free and smooth: batch DOM reads before writes, apply `will-change` only on actively animating elements, reuse one tween via `quickTo()` for high-frequency pointer/scroll streams, pause/kill off-screen animations, scope selectors + clean up on unmount (`useGSAP({ scope })` / `ctx.revert()` / `st.kill()` or `ScrollTrigger.killAll()`), and guard animation calls out of SSR.
- **G3.6 `MUST`** For expressive/game VFX (`pixelfx`), make hits physically credible (`anticipation/wind-up → fast-in slow-out → 1–2 frame impact/hit-stop <= 0.2s → follow-through/recovery`), separate opaque color ramps from additive light, and use **seeded deterministic RNG** (never raw `Math.random()`). Static-first contract: required meaning is never hidden behind animation, hover, or JS (`SF9`).

### G4 · Affordance, Geometry & Interactive States (`critique-affordance`, `unslop`)

*WHY: Users act effortlessly when controls communicate interactivity, geometry nests harmoniously, and one action leads each view.*

- **G4.1 `MUST`** Interactive controls look unmistakably different from static text (no false or missing affordances). Replace emoji-as-UI-icons and sparkle badges with a single line-icon set (`16/18px`, `1.5` stroke, fixed icon-box width) or plain text.
- **G4.2 `MUST`** Render distinct `default`, `hover`, `active`, `focus`, `disabled`, and `selected` states (plus `loading`/`error`). Active nav uses a subtle surface step + hairline/indicator + `aria-current="page"`, not glowing gradients. Disabled states never rely on faint color alone.
- **G4.3 `MUST`** Never suppress focus outlines (`outline: none`) without a **`>= 3:1`** `:focus-visible` indicator unobscured by sticky chrome (`SC 2.4.7`, `SC 2.4.11`).
- **G4.4 `MUST`** Exactly **one dominant primary CTA** per viewport/section (specific verb+object label, e.g., `Save changes`). Secondary actions use outline/ghost/text; destructive actions are visually separated. Never use pills for everything: follow **nested radius math** `r_inner = max(4px, r_outer - padding_between)` (tags `4–6`, controls `8–10`, cards `12–16`, panels `14–20`).
- **G4.5 `MUST`** Never hide essential actions (edit, delete, share) solely behind hover/tooltips. Empty states explain what belongs there and offer the next action.

### G5 · Target Size, Spacing & Reach (`fitts-law`, WCAG 2.5.8)

*WHY: Movement error scales inversely with target area and directly with distance; small adjacent targets cause mis-taps and frustration.*

- **G5.1 `MUST`** Minimum interactive hit box (clickable box, not glyph): **`>= 44×44px`** mobile web (`44pt` iOS / `48dp` Android), **`>= 24×24px`** pointer floor (WCAG 2.5.8 AA).
- **G5.2 `MUST`** Expand undersized icons via padding/pseudo-element hit boxes without distorting glyph size.
- **G5.3 `MUST`** Keep `>= 8px` non-overlapping gap between adjacent targets near the floor.
- **G5.4 `MUST`** Place actions next to the content they affect; mobile primary nav in bottom thumb reach; separate destructive actions from primary confirms.
- **G5.5 `SHOULD`** Exploit screen edges/corners for persistent desktop chrome without bloating CTAs.

### G6 · Perceived Response & Loading Timing (`doherty-threshold`, `loading-states`)

*WHY: Flow breaks around 400ms; premature spinners feel slower than instant switches, while silent long waits look frozen.*

- **G6.1 `MUST`** Direct interactions/view switches stay under **`400ms`** perceived latency.
- **G6.2 `MUST`** Visual press feedback renders within **`100ms`**; autocomplete within **`300ms`**.
- **G6.3 `MUST`** Canonical wait tiers: **`0–100ms`** instant (no loader) · **`100–400ms`** subtle pending cue only (no spinner flash) · **`400ms–3s`** layout-matched skeleton or quiet spinner · **`3–10s`** determinate progress/step status · **`> 10s`** progress + ETA + cancel/background option.
- **G6.4 `MUST`** Never show a blank screen while loading, prevent CLS on content arrival, preserve scroll position on refresh, avoid competing loaders, and roll back optimistic UI cleanly on failure.

### G7 · Forms, Input & Validation (`form-design`, WCAG 3.3.x)

*WHY: Forms are high-friction work; forgiving defaults, persistent context, and timely inline guidance prevent abandonment and data loss.*

- **G7.1 `MUST`** Single-column layout, top-aligned persistent sentence-case labels. **Never** use placeholder text as the sole label.
- **G7.2 `MUST`** Match input to data: `<= 5` mutually exclusive choices → visible radios; `6+` → select/combobox; dates → native/house date picker or segmented input (prefer platform widget over custom overbuilds per `NL4`); passwords → show/hide toggle; phone/card → formatted input with `autocomplete` (`SC 1.3.5`).
- **G7.3 `MUST`** Mark optional/required fields consistently; display character counters persistently when limits exist.
- **G7.4 `MUST`** Validate inline **on blur** (not every keystroke). Place errors directly below the field explaining **what went wrong + how to fix**, preserving all user input on failure.
- **G7.5 `MUST`** Wire `<label for>`, `aria-describedby`, logical focus order, keyboard-focusable error summary on multi-error submit, and non-color-only markers (`SC 3.3.1`/`3.3.3`/`3.3.4`).
- **G7.6 `MUST`** Multi-step flows show step progress, preserve back-nav data, autosave long drafts, confirm before discarding partial input, and include review steps for high-stakes actions.

### G8 · Localization, Text Expansion, RTL & Non-Latin Scripts (`localization-design`, `unslop`)

*WHY: Physical CSS, rigid boxes, and Latin-only typography break immediately across languages, writing directions, and scripts.*

- **G8.1 `MUST`** Use CSS **logical properties** (`margin-inline-start`, `padding-block-end`, `inset-inline-start`, `text-align: start`) and semantic token names (`start`/`end`, never `left`/`right`).
- **G8.2 `MUST`** Never fix container sizes to English strings; test nav/buttons at **`130%` text length** (DE `+20–35%`, FR `+15–25%`, FI `+30–40%`).
- **G8.3 `MUST`** Under `dir="rtl"` + `lang`: mirror flow, sidebars, progress fill direction, and **directional icons only** (arrows/chevrons/back). **Never** mirror logos, clocks, numerals, math, media controls, or generic photos.
- **G8.4 `MUST`** Wrap mixed-direction runs in `<bdi>` / `unicode-bidi: isolate` and signed numbers in `<bdi dir="ltr">`. Use one digit system per screen (never mix `٣` and `3`). Use locale punctuation (`،` / `؟` in Arabic) and `Intl.DateTimeFormat` / `Intl.NumberFormat`.
- **G8.5 `MUST`** Set Arabic/Hebrew `>= 16px`, `letter-spacing: 0`, body `line-height: 1.6–1.8` (headings `1.3–1.4`), and genuine script-native weights (no fake-bold/fake-italic on Arabic or CJK). Never add glow/gradients/animation onto quoted sacred/scriptural text.

### G9 · WCAG 2.2 AA Verification & Accessible SVG Gate (`accessibility-audit`, `diagram-design`)

*WHY: Accessibility is structural correctness, not an afterthought; automated checks catch only `~30–40%` of failures.*

- **G9.1 `MUST` Perceivable:** Text alternatives (`SC 1.1.1`), captions/transcripts (`SC 1.2.2`), semantic landmarks/headings (`SC 1.3.1`), `4.5:1`/`3:1` contrast (`SC 1.4.3`/`1.4.11`), non-color-only state (`SC 1.4.1`), **`320px` / `400%` zoom** reflow with zero horizontal scroll (`SC 1.4.10`), **`200%` text resize** without clipping (`SC 1.4.4`).
- **G9.2 `MUST` Operable:** Full keyboard operability, zero traps (`SC 2.1.1`/`2.1.2`), skip-link (`SC 2.4.1`), logical focus order (`SC 2.4.3`), visible unobscured focus (`SC 2.4.7`/`2.4.11`), single-pointer alternatives to drag/multipoint (`SC 2.5.1`/`2.5.7`), `>= 24px` pointer / `>= 44px` touch (`SC 2.5.8`), no flash `> 3/s` (`SC 2.3.1`).
- **G9.3 `MUST` Understandable:** Declared `<html lang>` (`SC 3.1.1`), predictable focus/input (`SC 3.2.1`/`3.2.2`), error identification + fix (`SC 3.3.1`/`3.3.3`), confirmation/undo for high-stakes actions (`SC 3.3.4`).
- **G9.4 `MUST` Robust & Accessible SVG:** Native HTML before custom ARIA; valid roles/names (`SC 4.1.2`); live updates via `role="status"` / `aria-live` without stealing focus (`SC 4.1.3`). Informative `<svg>` carries `role="img" aria-labelledby="<slug>-title <slug>-desc">` with **`<title>` first** (`<= 60` chars) and `<desc>` describing content (not geometry); decorative `<svg>` carries `aria-hidden="true"`.
- **G9.5 `MUST`** Audit static **and** interactive states (focus, hover, error, modal, empty, loading) with `location`, `WCAG SC`, `severity`, `impact`, `remediation`, and `code fix`.

### G10 · State Integrity, Recovery & Action-First Copy (`state-machine`, `error-handling-ux`, `i-have-adhd`, `unslop`)

*WHY: Impossible states produce broken UI; vague hype and buried instructions drain working memory and erase trust.*

- **G10.1 `MUST`** Model multi-state UI as explicit finite states (`idle | loading | success | error`, etc.) — **impossible states must be unrepresentable** (never `loading` AND `error` simultaneously).
- **G10.2 `MUST`** Every state has an exit transition (no dead ends). Every error offers recovery (retry, undo, back, alternative) and preserves user input.
- **G10.3 `MUST`** Errors state **`What happened` + `Why` (if helpful) + `What to do next`** in blame-free matter-of-fact language (never *"Something went wrong"*, stack traces, or bare codes).
- **G10.4 `MUST`** UI copy is concrete, calm, and action-first: title names the context/period (no *"Welcome back, X! 👋"*), **no exclamation marks** (`!`/`!!`), **no hype words** (`supercharge`, `seamless`, `unlock`, `magic`, `revolutionize`, gratuitous `AI-powered`), no trailing periods on short labels/buttons/headlines, and **explicit comparison baselines** on metrics (`+12% vs last month`, not `+12%`). Never invent fake marketing proof counts/testimonials.

---

## 2. Conditional Doctrine Modules (Load On Demand)

| Task / Trigger | Load Module | Scope |
| --- | --- | --- |
| Tokens, palettes, dark mode, type/spacing/radius/grid, icons, **brand marks/logos**, **editorial diagrams/SVGs** | [`./doctrine/foundations.md`](./doctrine/foundations.md) | `F1–F8` (`color-system`, `dark-mode`, `type`, `spacing`, `icon`, `naming`, `logo-design-skill`, `diagram-design`) |
| Forms, FSM, async/errors, feedback, nav, search, gestures, **action-first microcopy**, **GSAP/scroll/FX/video motion** | [`./doctrine/state-and-flows.md`](./doctrine/state-and-flows.md) | `SF1–SF9` (`state-machine`, `loading`, `error`, `IA/nav`, `search`, `ux-writing`, `i-have-adhd`, `gsap-skills`, `diagram-anim`, `pixelfx`, `hyperframes`) |
| Native iOS/Android, Gestalt escalation, cognitive laws, **minimalism & reuse ladder**, anti-convergence | [`./doctrine/native-and-laws.md`](./doctrine/native-and-laws.md) | `NL1–NL4` (`platform-conventions`, Gestalt, Hick/Miller/Jakob/Tesler/Serial/Zeigarnik, `ponytail`, Template Test) |
| PR review, pre-ship QA, heuristics, token/debt audit, **9-pass anti-slop redline**, **Goldfish zero-context review** | [`./doctrine/review-and-qa.md`](./doctrine/review-and-qa.md) | `RQ1–RQ8` (`QA`, `heuristic`, `critique-*`, `token/debt`, `handoff`, `unslop` 9-pass, `elephant-goldfish-model`) |
| Evaluating agent compliance on adversarial trap cases | [`./doctrine/EVALS.md`](./doctrine/EVALS.md) | **20 trap cases** (`Must contain` / `Must not`) covering `G1–G10`, conflicts, slop, motion, SVG, logo, reuse, blind review |

---

## 3. Unified Verification Output Schema

Output one ranked report for every UI/UX review, audit, or redline pass:

| Gate Rating | Heuristic Severity | Accessibility Tier | Release Action |
| --- | :---: | --- | --- |
| `blocker` | `4` (Catastrophe) | `Critical` | **Block ship** — fix before merge |
| `major issue` | `3` (Major) | `Major` | **Fix now** — severe usability/WCAG/motion failure |
| `minor issue` | `1–2` (Cosmetic/Minor) | `Minor` | **Fix or track** — friction/consistency/slop issue |
| `pass` | `0` (No issue) | `Enhancement` (opt) | No defect found |

For every finding, emit:
1. **Observation** — neutral factual state (selector, token, measured ratio/px/ms, or screenshot region)
2. **Violation & Rule ID** — exact rule (`G1.1`, `G3.5`, `F7`, `SF9`, `SC 1.4.3`, etc.) and root WHY it hurts users
3. **Fix** — concrete code/token/copy/motion change with target value

When reviewing a screen redesign or spec, also note: **Slop tier** (`heavy` / `light` / `none`), **Template Test** (`pass` / `fail`), and **Review mode** (`self` vs `zero-context Goldfish`).

---

## 4. Universal "Never Do" Checklist

- Never remove focus outlines (`outline: none`) without a `>= 3:1` `:focus-visible` ring.
- Never convey state, validation, active nav, or chart series through color alone.
- Never ship purple/hue gradients, gradient text, glowing pills, radial blobs, emoji-as-UI-icons, or sparkle badges as default visual chrome.
- Never use placeholder text as a sole label, validate on every keystroke, or wipe user input on error.
- Never hide essential row/card actions behind hover states.
- Never emit raw hardcoded hex/font-size/spacing values when a semantic token exists, or physical `margin-left`/`padding-right`/`text-align: left` in reusable UI.
- Never animate layout properties (`width/height/top/left`), use `transition-all`, leave idle `animate-pulse`/`animate-ping` on static items, chain animations with `delay`, or leak uncleaned ScrollTrigger/React tweens.
- Never hide required meaning behind animation, hover, or JS; never use raw `Math.random()` inside expressive/game VFX loops.
- Never ship a blank loader, a flashing spinner `< 400ms`, nested containers `> 2` levels, or `> 1` competing primary filled CTA.
- Never build a custom 300-line widget when a house component or native platform element satisfies the job (`NL4`).
- Never leave live `<text>`, rasters, or gradients in a final brand mark SVG, or skip `<title>`/`<desc>` on an informative diagram SVG.
- Never ship hype copy (`Supercharge!`), greeting headlines (`Welcome back! 👋`), unanchored metrics (`+12%`), or invented proof claims.
- Never treat an automated a11y pass (`~30–40%`) or an author-context self-review as full ship verification.
- Never redesign a clean "no slop" screen just to make it look different.

---

## 5. Attribution & Scope Reference

| Source Repo (plain text slug) | License / Author | Role in This Doctrine |
| --- | --- | --- |
| `github.com/Owl-Listener/designer-skills` (`42241ae`) | MIT | Primary base (111 scored skills, 34 commands) |
| `github.com/heydamir/unslop` | **CC BY 4.0** (`creativecommons.org/licenses/by/4.0/`) — Damir Sokolovsky (`@heydamir`) | Adapted/distilled: Quiet Chrome/Focal Scarcity, 5-line Direction, Template Test, 9-pass causal order, neutral ramps, nested radius, anti-slop signs, RTL specifics. *Credit retained per CC BY 4.0.* |
| `github.com/kaankiziltug/logo-design-skill` | Open-source skill | Brand mark craft (`F7`): black-first, `16px`/1-color survival, optical overshoot, no `<text>`, cliché/shelf test |
| `github.com/greensock/gsap-skills` | MIT — GreenSock | Single-clock timelines, `quickTo`, compositor perf, `ScrollTrigger`, `useGSAP()` cleanup, SSR & `matchMedia` (`G3`, `SF9`) |
| `github.com/patch-gg/pixelfx` | MIT | Physical credibility / game FX juice (`wind-up → impact/hit-stop → recovery`), two-buffer ramp/light, seeded RNG (`SF9`) |
| `github.com/heygen-com/hyperframes` | Apache 2.0 — HeyGen | Seekable playhead-driven determinism & `frame.md` camera-scale token translation mindset (`SF9`) |
| `github.com/cathrynlavery/diagram-design` | MIT | Deletion-first diagrams, `4/10` density, orthogonal connectors, accessible SVG contract, static-first 4-mode motion (`F8`, `G9`, `SF9`) |
| `github.com/DietrichGebert/ponytail` | Open-source guide | Deletion & reuse ladder before custom UI code; never cut safety/validation/accessibility (`NL4`) |
| `github.com/google/elephant-goldfish-model` | Apache 2.0 — Google | Elephant/Goldfish separation, zero-context blind review & drift audit (`RQ8`) |
| `github.com/ayghri/i-have-adhd` | MIT | Action-first scannability, numbered bounded steps, concrete estimates, visible progress (`G10`, `SF8`) |
| `github.com/Panniantong/Agent-Reach` | Research CLI tool | **Out of scope** for runtime UI doctrine (external research/web-fetch tooling, not interface rules) |

Skills ranked `T3`–`T4` in `doctrine-audit/scores.json` (workshops, sprints, stakeholder maps, career case studies, decks, diary studies) remain out of scope for runtime coding doctrine and serve only as human-facilitated playbooks.
