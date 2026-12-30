# Doctrine Module: System Foundations (`F.*`)

> **Load when:** Creating or editing design tokens, palettes, dark mode, type/spacing/grid scales, iconography, themes, or naming rules.
> **Core dependency:** Always pair with [`../DOCTRINE.md`](../DOCTRINE.md) (`G1`, `G2`, `G3`, `G8`).
> **Source skills:** `color-system`, `dark-mode-design`, `typography-scale`, `spacing-system`, `layout-grid`, `icon-system`, `design-token`, `naming-convention`, `theming-system`.

---

## F1 · Three-Tier Token Architecture (`design-token` + `theming-system`)

- **F1.1 `MUST`** Separate tokens into three strict layers:
  1. **Global (primitive):** raw values (`blue-500`, `space-4`, `font-size-md`)
  2. **Alias (semantic):** purpose-based references (`color-bg-surface`, `color-text-primary`, `color-status-error-bg`)
  3. **Component:** scoped bindings (`button-primary-bg-hover`)
- **F1.2 `MUST`** Components consume semantic or component tokens only — **never** reference global primitives or raw hex/px values directly in component code.
- **F1.3 `MUST`** Support multi-theme switching (light/dark, brand, density) by swapping the **Alias** layer only, without altering component templates.

## F2 · Color Palette Construction (`color-system` + `dark-mode-design`)

- **F2.1 `SHOULD`** Generate full tonal ramps (`50–950` or equivalent) for brand (primary, secondary, accent), neutral grays (text, surfaces, borders), and semantic hues (`success`, `warning`, `error`, `info`), each shipping background, foreground, border, and icon variants.
- **F2.2 `MUST`** Plan dark-mode semantic mappings alongside light mode from day one:
  - Elevate depth via progressively lighter surfaces (e.g., `#121212` base → Surface 1 cards → Surface 2 modals/dropdowns → Surface 3 tooltips/menus), not drop shadows.
  - Desaturate vibrant brand/accent hues by **`10–20%`** on dark backgrounds.
  - Use off-white body text (e.g., `#E0E0E0`, not pure `#FFFFFF`) and subtle low-opacity white borders.
  - Slightly dim bright photos/illustrations and provide light-on-dark logo variants.
- **F2.3 `SHOULD`** Document distinct sequential, diverging, and categorical ramps for data visualization separately from UI status tokens.

## F3 · Modular Type Scale (`typography-scale`)

- **F3.1 `SHOULD`** Anchor sizes on a mathematical ratio (`1.25` major third or `1.333` perfect fourth):
  `caption: 12px` · `body-sm: 14px` · `body: 16px` · `subheading: 20px` · `h3: 24px` · `h2: 32px` · `h1: 40px` · `display: 48–64px`.
- **F3.2 `SHOULD`** Limit regular weights to `400`, `500`, `600`, `700`; define font families for `primary` (UI/body), optional `secondary` (headings/editorial), and `mono` (code/tabular data).
- **F3.3 `MUST`** Scale headings down gracefully on mobile while keeping body copy `>= 16px` and prose containers within `45–75ch` (`G2.2`, `G2.4`).

## F4 · Spacing & Layout Grid (`spacing-system` + `layout-grid`)

- **F4.1 `MUST`** Derive all padding, margin, and gap values from a `4px`/`8px` base scale:
  `2xs: 2px` · `xs: 4px` · `sm: 8px` · `md: 16px` · `lg: 24px` · `xl: 32px` · `2xl: 48px` · `3xl: 64px`.
  Never emit arbitrary values outside the scale (except documented optical nudges).
- **F4.2 `SHOULD`** Classify spacing intent explicitly: **inset** (container padding), **stack** (vertical rhythm), **inline** (horizontal gaps), and **grid gap**. Use smaller steps (`sm`/`md`) for related items and larger steps (`lg`/`xl`) between distinct sections.
- **F4.3 `SHOULD`** Support density modes by shifting one step cleanly (`compact`: `-1 step` for dense data views, `comfortable`: default, `spacious`: `+1 step` for reading views).
- **F4.4 `MUST`** Align page structure to responsive columns and breakpoints:
  - Mobile (`375–639px`): `4 cols`, `16px` margin/gutter
  - Tablet (`640–1023px`): `8 cols`, `16–24px` gutter
  - Desktop (`1024–1439px` / `1440px+`): `12 cols`, `24–32px` gutter, `24–48px` margin
  - Use a `4px`/`8px` baseline rhythm and mobile-first reflow (never overflow horizontally at `320px`).

## F5 · Iconography (`icon-system`)

- **F5.1 `MUST`** Draw/size icons on a **`24×24px`** base grid with consistent stroke weight and corner radius. Use named tiers: `XS: 12–16px` · `S: 20px` · `M: 24px` · `L: 32px` · `XL: 48px+`.
- **F5.2 `MUST`** Canonical name pattern (reconciled over `naming-convention`): **`icon-[category]-[name]-[variant]`** where category is one of `action | navigation | content | communication | social | status | file | device`.
  - Examples: `icon-action-delete-outline`, `icon-navigation-chevron-start-solid`, `icon-status-warning-filled`.
- **F5.3 `MUST`** Mark decorative icons `aria-hidden="true"`; give standalone actionable icons an accessible label (`aria-label` or visually hidden text) and a **`>= 44×44px`** touch target (`G5.2`). Pair icons with visible text for critical actions.

## F6 · Canonical Naming Conventions (`naming-convention` — Enriched With Examples)

*(Includes worked examples omitted from upstream `naming-convention/SKILL.md`.)*

| Asset / Artifact | Pattern | Valid Example | Invalid Example |
| --- | --- | --- | --- |
| Components | `[category]/[name]/[variant]/[state]` | `input/text-field/outlined/error` | `NewBlueInput2` |
| Tokens | `{category}-{property}-{variant}-{state}` | `color-bg-surface-elevated`, `space-inset-md` | `gray-light-box-2`, `left-gap` |
| Files | `[type]-[name]-[variant].[ext]` | `component-date-picker-range.tsx` | `DP_v3_final.tsx` |
| Code casing | CSS `kebab-case`, React `PascalCase`, props `camelCase` | `--color-text-primary`, `<StatusBadge isCompact />` | `--TextColor`, `<status_badge />` |
| Icons | `icon-[category]-[name]-[variant]` | `icon-action-edit-outline` | `edit_ic_20px` |
| Illustrations | `illust-[scene]-[variant]` | `illust-empty-inbox-dark` | `pic1_final` |

- **F6.1 `MUST`** Name tokens and components by **purpose**, not visual appearance (`color-text-danger`, not `color-red-bright`). Avoid author-only abbreviations and directional words (`start`/`end`, not `left`/`right`).
- **F6.2 `SHOULD`** Enforce naming patterns via automated lint rules in CI.
