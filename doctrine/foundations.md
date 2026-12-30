# Doctrine Module: System Foundations (`F.*`)

> **Load when:** Creating or editing design tokens, palettes, dark mode, type/spacing/radius/grid scales, iconography, themes, naming rules, **brand marks/logos**, or **editorial diagrams/SVGs**.
> **Core dependency:** Always pair with [`../DOCTRINE.md`](../DOCTRINE.md) (`G1`, `G2`, `G4`, `G8`, `G9`).
> **Source basis:** `color-system`, `dark-mode-design`, `typography-scale`, `spacing-system`, `layout-grid`, `icon-system`, `design-token`, `naming-convention`, `theming-system`, plus `unslop` (CC BY 4.0, Damir Sokolovsky / `@heydamir`, `github.com/heydamir/unslop`), `logo-design-skill`, and `diagram-design`.

---

## F1 · Three-Tier Token Architecture (`design-token`, `theming-system`)

*WHY: Swapping themes or worlds at one alias layer keeps components pure and eliminates brittle find-and-replace styling.*

- **F1.1 `MUST`** Separate tokens into three strict layers:
  1. **Global (primitive):** raw values (`graphite-900`, `space-4`, `font-size-md`)
  2. **Alias (semantic):** purpose-based references (`color-bg-surface`, `color-text-primary`, `color-status-error-bg`)
  3. **Component:** scoped bindings (`button-primary-bg-hover`)
- **F1.2 `MUST`** Components consume semantic or component tokens only — **never** global primitives or raw hex/px values.
- **F1.3 `MUST`** Support light/dark, brand, and density modes by swapping the **Alias** layer only.

## F2 · Neutral Ramps, Accent Scarcity & Dark Mode (`color-system`, `dark-mode-design`, `unslop`)

*WHY: Neutral surfaces keep chrome quiet so content and 1–2 focal moments carry meaning; luminance steps replace muddy shadows on dark UI.*

- **F2.1 `MUST`** Anchor each screen on **one neutral ramp** (apps/dashboards stay neutral like Graphite so content leads; landing pages may tint subtly toward the product's world). Keep saturation low so surfaces never read as a colored wash.
- **F2.2 `SHOULD`** Starting ramps (adapt to existing brand systems rather than overwriting them):

| Role | Dark · Graphite | Dark · Warm | Dark · Ink | Light · Graphite | Light · Warm | Light · Ink |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Deepest (sidebar) | `#0f0f10` | `#12110f` | `#07080d` | — | — | — |
| Page background | `#141415` | `#161513` | `#0b0d14` | `#fafafa` | `#f7f4ee` | `#f5f7fa` |
| Card | `#19191b` | `#1c1a18` | `#11141c` | `#ffffff` | `#fdfbf7` | `#ffffff` |
| Raised (input/active) | `#232325` | `#262421` | `#1a1e28` | `#f4f4f5` | `#efe9df` | `#eceff4` |
| Primary text | `#ededed` | `#efe9de` | `#eef0f5` | `#171717` | `#1f1b16` | `#111827` |
| Secondary text | `#a1a1a6` | `#aaa398` | `#a3a9b8` | `#525252` | `#5e554a` | `#4b5565` |
| Muted text/icons | `#8e8e94` | `#948d83` | `#848ca0` | `#666666` | `#665e53` | `#5a6375` |
| Structural hairline | `primary @ 8%` | `primary @ 8%` | `primary @ 8%` | `primary @ 8%` | `primary @ 8%` | `primary @ 8%` |

*(Muted hexes above clear `>= 4.5:1` across `deepest`, `page`, `card`, and `raised` surfaces — min `4.71:1` dark Warm raised, `5.22:1` light Graphite raised; disabled controls exempt per WCAG. Interactive borders and focus rings must stay `>= 3:1` per `G1.3` — structural `6–10%` hairlines are for decorative dividers/card edges only.)*

- **F2.3 `MUST`** Semantic text tones clear `>= 4.5:1` across all surfaces in their theme (`positive`: `#4cc38a` dark [`>= 6.99:1`] / `#157347` light [`>= 4.86:1`]; `negative`: `#f06a6f` dark [`>= 5.16:1`] / `#b91c1c` light [`>= 5.36:1`]). Separate non-text graphic/icon accents if brighter hues (`>= 3:1`) are desired. Keep **one chrome accent** (real brand color, or drawn from the world — warm: amber/coral/ember; cool: cobalt/teal/sky; natural: moss/sage; avoid default purple→blue gradients). Desaturate bright accents **`10–20%`** in dark mode, verify `>= 4.5:1` contrast for text on/of accent, and note that on dark themes an off-white button with dark text often outperforms a loud colored button.
- **F2.4 `MUST`** Depth separation: dark themes use surface luminance steps + hairline (optional `inset 0 1px 0 rgba(255,255,255,0.12)` top highlight on active row/dark primary button — no glow). Light themes use restrained neutral shadows (`0 1px 2px rgba(0,0,0,0.05)` small, `0 8px 24px rgba(0,0,0,0.06)` floating).
- **F2.5 `SHOULD`** Separate sequential, diverging, and categorical data-viz palettes from UI status tokens. One accent per chart — neutral steps carry context.

## F3 · Modular Type Scale & Optical Restraint (`typography-scale`, `unslop`)

*WHY: Hierarchy comes cleanly from size and tonal contrast; excessive weights, tracking, and mixed number formats shout without clarifying.*

- **F3.1 `SHOULD`** Pair one interface family with at most one optional partner matching the Direction character (`precise`: Geist/Inter/IBM Plex Sans + mono; `warm`: Instrument Sans/DM Sans/Figtree + display serif hero only; `editorial`: Inter/Instrument Sans + Newsreader/Fraunces; `playful`: Space Grotesk/Bricolage + mono). Display serifs never belong on buttons or small labels.
- **F3.2 `SHOULD`** Keep `4–5` active sizes drawn from a modular scale (`>= 1.25×` between consecutive scale tokens, `>= 1.5×` primary-to-body jump) and default weights **`400` and `500`** (`600` rare emphasis; avoid `700–900` shouts). Starting role presets (select a subset; do not treat adjacent rows as consecutive scale steps):
  - Meta/labels/counts (non-body): `12px / 16px` (`400`, mono welcome)
  - Secondary/captions: `13–14px / 20px` (`400`)
  - Body/nav: `14–16px / 1.4–1.6` (`400–500`; `>= 16px` for desktop reading/Arabic/Hebrew, `>= 14px` compact app body floor)
  - Card figures: `28–32px / 1` (`500`, `tabular-nums`, single consistent format)
  - Page title: `28–36px / 1.15` (`400–500`) · Hero headline (Latin): `56–72px` desktop / `36–44px` mobile (`1.02–1.10`, `400–500`; Arabic `1.3–1.4`)
- **F3.3 `MUST`** Tracking (Latin only; Arabic/RTL uses `0`): `0` under `40px` (optional `+0.01em` muted meta under `16px`; never negative under `16px`); `-0.02em` at `40–55px`; `-0.03em` at `>= 56px`. Use **sentence case** in UI chrome and **never** italicize solely for emphasis.
- **F3.4 `MUST`** Constrain prose containers to `45–75ch` (`max-width: 65ch`, `G2.4`) and scale headings down on mobile without shrinking readable body copy.

## F4 · Spacing, App Shell, Nested Radius & Grid (`spacing-system`, `layout-grid`, `unslop`)

*WHY: Consistent `4px` rhythm creates subconscious grouping; concentric radii stop corners from pinching.*

- **F4.1 `MUST`** Derive spacing from the `4px` scale (`4, 8, 12, 16, 20, 24, 28, 32, 36, 40, 48, 64, 80, 96, 128`; `2px` allowed only for tight micro-gaps/optical nudges). Remove arbitrary values (`mt-[13px]`, `h-[31px]`).
  - Inside controls: `4–12px` · Related rows: `2–8px` · Between groups: `12–24px` · Sections: `32–64px` (landing `80–128px`).
  - Desktop nav rows: `32–36px` tall (`2–4px` gap), section labels `24px` above / `8px` below. Touch/mobile nav rows: **`>= 44px`** hit height (`G5.1`).
- **F4.2 `MUST`** **Nested Radius Formula:** `r_inner = max(4px, r_outer - padding_between)`. Example: a `16px` card with `8px` padding holds `8px`-radius children. Starting roles: tags/keycaps `4–6px` · rows/inputs/buttons `8–10px` · cards `12–16px` · panels/windows `14–20px`. Avoid pill-everything.
- **F4.3 `SHOULD`** Classify spacing intent (`inset`, `stack`, `inline`, `grid gap`) and support density shifts (`-1 / 0 / +1` step). Typical app proportions: sidebar `240–280px`, topbar `56–64px`, page padding `24–32px`, max content `1440–1600px`, main chart `>= 2/3` content width (`280–360px` tall) paired with a narrower list/table rather than a second equal chart.
- **F4.4 `MUST`** Responsive columns: Mobile (`320–639px`) `4 cols`, `16px` margin/gutter · Tablet (`640–1023px`) `8 cols`, `16–24px` gutter · Desktop (`1024px+`) `12 cols`, `24–32px` gutter, `24–48px` margin. Clean reflow at `320px` (`G9.1`).

## F5 · Iconography (`icon-system`, `unslop`)

*WHY: Mixed emoji, strokes, and uneven icon boxes shatter horizontal alignment and read as template slop.*

- **F5.1 `MUST`** Use **one line-icon set** across a product (`lucide` if none exists), sized `16px` or `18px` in standard UI (`24×24px` base grid; tiers `XS 12–16 / S 20 / M 24 / L 32 / XL 48+`), unified stroke (`1.5`), inheriting the secondary or muted text role color (never rainbow fills).
- **F5.2 `MUST`** Keep **fixed equal icon-box width** in every nav/list row with **`8px`** gap (up to `12px` spacious) to label on the `4px` scale so text aligns on one vertical axis. Replace emoji-as-UI-icons and sparkle badges (`✨`) with line icons or plain text/status dots.
- **F5.3 `MUST`** Canonical name pattern: **`icon-[category]-[name]-[variant]`** (`action | navigation | content | communication | social | status | file | device`). Example: `icon-action-delete-outline`.
- **F5.4 `MUST`** Decorative icons carry `aria-hidden="true"`; standalone actionable icons carry `aria-label` (or visually hidden text) and **`>= 44×44px`** mobile hit box (`G5.2`).

## F6 · Canonical Naming Conventions (`naming-convention`)

| Asset / Artifact | Pattern | Valid Example | Invalid Example |
| --- | --- | --- | --- |
| Components | `[category]/[name]/[variant]/[state]` | `input/text-field/outlined/error` | `NewBlueInput2` |
| Tokens | `{category}-{property}-{variant}-{state}` | `color-bg-surface-elevated`, `space-inset-md` | `gray-light-box-2`, `left-gap` |
| Files | `[type]-[name]-[variant].[ext]` | `component-date-picker-range.tsx` | `DP_v3_final.tsx` |
| Code casing | CSS `kebab-case`, React `PascalCase`, props `camelCase` | `--color-text-primary`, `<StatusBadge isCompact />` | `--TextColor`, `<status_badge />` |
| Icons | `icon-[category]-[name]-[variant]` | `icon-action-edit-outline` | `edit_ic_20px` |
| Illustrations | `illust-[scene]-[variant]` | `illust-empty-inbox-dark` | `pic1_final` |

- **F6.1 `MUST`** Name by **purpose**, not appearance or direction (`color-text-danger`, `start`/`end` — never `color-red-bright`, `left`/`right`).

## F7 · Brand Marks & Logo Craft (`logo-design-skill`)

*WHY: A logo is an identifier, not an explanation. Effects (gradients, glows, orbs) hide weak geometry that collapses at `16px` favicon scale or in one color.*

- **F7.1 `MUST` Concept & Cliché Filter:** Express **one idea** in one sentence (relevant, not clip-art literal). List and avoid category clichés (fintech shields/up-arrows, AI sparkle orbs, SaaS initials in a circle) unless given an ownable twist. Pass the **shelf test** (distinct next to competitors) and **familiarity test** (does not echo an existing mark).
- **F7.2 `MUST` Black-First Construction:** Build solid black on white (`viewBox="0 0 256 256"` for symbols) before introducing color. Use few anchors, exact angles (`0/15/30/45/60/90°`), consistent stroke weights/radii, and real negative-space holes (`fill-rule="evenodd"`).
- **F7.3 `MUST` Scale & Color Survival:** The mark must survive **`16–24px`** (favicon), **one-color**, **reversed** (thin strokes slightly when reversed on dark to offset halation), and greyscale. Details must be **`>= 1/48`** of mark width; keep `<= 3` colors (`1–2` ideal).
- **F7.4 `MUST` Optical Refinement & Final Hygiene:** Overshoot curved/pointed edges **`~1–3%`** past flat baselines; center **optically** (slightly above geometric center); run the **letter test** (modified letters read correctly at a glance), **junction check** (no accidental slivers/lumps/ink traps), and mirror/180° check for unintended shapes. **Ban** live `<text>`, embedded rasters, filters, masks, or gradients rescuing weak geometry in final SVG marks.

## F8 · Editorial Diagrams & Accessible SVG Contract (`diagram-design`)

*WHY: Unbounded Mermaid dumps and spaghetti lines overwhelm working memory; deletion and strict routing turn schematics into instant explanations.*

- **F8.1 `MUST` Should-Draw & Budget Gate:** Before drawing, ask *"Would a 3-column table or paragraph say this faster?"* If yes, do not draw. Target **`4/10` density** on a `4px` structural grid: **`<= 9` nodes**, **`<= 12` arrows/transitions**, **`<= 2` focal-accent elements**, **`<= 2` callouts**. Above 9 nodes, split into overview + detail.
- **F8.2 `MUST` Connector Geometry:**
  1. **Orthogonal only** — rounded right-angle elbows (`r=8`, min `r=6`); straight line only when both ends share `x` or `y`. No diagonals.
  2. **Label mask gap** — edge labels (`<= 14 chars`, optional uppercase mono tag on diagrams only) sit on an opaque mask with visible **`6–10px` gap** from the stroke (never sitting on top of the line).
  3. **No overlaps** — offset parallel routes `>= 12px`; bridge/hop at a single crossing.
  4. **Fan attach points** — distribute multiple connections on one edge at `L * k / (N + 1)`, `>= 12px` apart (`>= 8px` tiny boxes).
  5. **No transit behind non-endpoint boxes** (unavoidable only: dashed `4,3`, label at visible end, no marker on intervening box).
  6. **Mask before node** — never let a label mask paint over a node drawn later.
- **F8.3 `MUST` Accessible SVG Contract (`G9.4`):**
  1. Informative `<svg>` carries `role="img" aria-labelledby="<slug>-title <slug>-desc"` (slug-prefixed IDs, never bare `title`/`desc`).
  2. `<title>` is the **first child** of `<svg>` before `<defs>`, `<= 60` chars.
  3. `<desc>` is one sentence describing **meaning/content**, not shapes or coordinates.
  4. Decorative-only `<svg>` carries `aria-hidden="true"` instead.
- **F8.4 `SHOULD` Diagram Skinning:** Reuse project semantic tokens (`paper`, `ink`, `muted`, `rule`, `accent` for 1–2 focal nodes only). Keep static HTML/SVG as the default; only add motion when order/propagation genuinely requires it (`SF9.3`).
