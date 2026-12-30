# Doctrine Module: States, Flows & Copy (`SF.*`)

> **Load when:** Building stateful components, async fetching, error handling, toast/banner feedback, navigation, search, IA, or UI microcopy.
> **Core dependency:** Always pair with [`../DOCTRINE.md`](../DOCTRINE.md) (`G6`, `G7`, `G10`).
> **Source skills:** `state-machine`, `loading-states`, `error-handling-ux`, `feedback-patterns`, `navigation-patterns`, `search-ux`, `information-architecture`, `ux-writing`, `gesture-patterns`.

---

## SF1 · Finite State Modeling (`state-machine`)

- **SF1.1 `MUST`** Declare exhaustive, mutually exclusive states (e.g., via discriminated unions or explicit FSMs) for every interactive/async unit — never loose parallel booleans (`isLoading && isError`).
  - Data fetch: `idle → loading → success | error` (`error → retrying → success | error`)
  - Form: `idle → editing → validating → submitting → success | error → idle`
  - Auth: `logged-out → authenticating → logged-in → logging-out → logged-out`
  - Wizard: `step1 → step2 → ... → review → submitting → complete`
- **SF1.2 `MUST`** Define explicit **events**, **guards** (`isValid`, `hasPermission`), **entry/exit actions**, and a valid UI representation for every state. Every state must have a way out (no dead ends).

## SF2 · Loading & Optimistic Transitions (`loading-states` — Reconciled With `G6`)

- **SF2.1 `MUST`** Follow canonical wait tiers from `DOCTRINE.md` `G6.3`: no loader `< 100ms`; suppress flashing spinners on `100–400ms`; skeleton/spinner on `400ms–3s`; determinate progress on `3–10s`; ETA/cancel/background `> 10s`.
- **SF2.2 `SHOULD`** Match skeleton geometry to real content to prevent layout shift (CLS). Fade loaded content in (do not pop), stagger list reveals by `30–50ms` capped at `<= 500ms` total (`G3.3`), and disable shimmer motion under `prefers-reduced-motion: reduce`.
- **SF2.3 `MUST`** When applying optimistic UI updates, reconcile against the server response and cleanly roll back + notify if the mutation fails.

## SF3 · Error Handling Hierarchy & Context (`error-handling-ux`)

- **SF3.1 `MUST`** Apply the 4-layer order: **1. Prevention** (smart defaults, constrained inputs, autosave, destructive confirmation) → **2. Detection** (blur, submit, network, timeout, permission) → **3. Communication** (`What happened` + `Why` + `What to do`) → **4. Recovery** (preserve input, retry/backoff, undo, alternate path).
- **SF3.2 `MUST`** Match error surface to context:
  - **Form:** inline below field + focusable summary at top on multi-error submit
  - **Page load failure:** full-page error state with Retry and Back
  - **Transient network failure:** persistent banner/toast with Retry (auto-retry with backoff where safe)
  - **Empty/zero results:** helpful guidance + recovery actions (never blank)
  - **Permissions:** state what access is required and how to request it
- **SF3.3 `MUST`** Log technical details/codes for debugging while showing blame-free plain language to users.

## SF4 · Feedback Patterns (`feedback-patterns`)

- **SF4.1 `MUST`** Acknowledge every user action closest to its source (proximity ladder: `inline > component > page > system`).
- **SF4.2 `MUST`** Auto-dismiss non-critical confirmation toasts in **`3–5s`**. **Persist** error messages until acknowledged or resolved. Prefer **undo** over interrupting *"Are you sure?"* dialogs for reversible destructive actions.
- **SF4.3 `MUST`** Pair visual status with text/icon and expose async status changes to assistive tech via `role="status"` / `aria-live="polite"` (or `role="alert"` for urgent blocking errors) without stealing focus (`SC 4.1.3`).

## SF5 · Information Architecture & Navigation (`information-architecture` + `navigation-patterns`)

- **SF5.1 `SHOULD`** Keep primary IA depth **`<= 3` levels** and primary destinations reachable in **`< 3` clicks** from any entry point. Separate global, local, utility, and contextual navigation tiers — never mix global and local levels inside one bar.
- **SF5.2 `MUST`** Match pattern to destination count:
  - Mobile primary: bottom tab bar (`3–5` items, in thumb reach)
  - Desktop primary: top nav (`4–7` items) or sidebar (`> 7` / hierarchical / dense workspaces)
  - Parallel views of same content: tabs or segmented control (`2–4` items)
  - Deep hierarchy: breadcrumbs + local sidebar
  - **Never** hide primary desktop navigation behind a hamburger menu.
- **SF5.3 `MUST`** Keep navigation structure and labels consistent across screens (user vocabulary, not internal org jargon). Every active/selected nav item must signal state beyond color alone (weight, underline, or indicator bar) plus `aria-current="page"`.
- **SF5.4 `MUST`** Audit sitemaps for orphaned routes, redundant paths, and dead ends.

## SF6 · Search UX (`search-ux`)

- **SF6.1 `MUST`** Provide descriptive placeholders (*"Search orders, customers, or SKUs"*, not *"Search…"*), auto-focus on dedicated search views, submit on Enter plus touch submit control, retain the submitted query for refinement, and show a clear/reset button once non-empty.
- **SF6.2 `SHOULD`** Trigger autocomplete after **`2–3` characters**, capped at **`5–8` suggestions**, ordered recent → popular → predicted, bolding matched text, with full keyboard navigation (`↑/↓/Enter/Esc`). Surface exact-match navigation pages so search-as-navigation never dead-ends.
- **SF6.3 `MUST`** Show total result count, highlight matches in titles/snippets, display relevant filter counts with removable chips and *"Clear all filters"*, and tolerate typos/synonyms/plurals.
- **SF6.4 `MUST`** Never render a blank zero-results screen: echo the query, suggest spelling/broader terms, and offer alternate browse/popular paths.

## SF7 · Gestures (`gesture-patterns`)

- **SF7.1 `MUST`** Provide visible, single-pointer/button alternatives for every swipe, drag, pinch, or multipoint gesture (`SC 2.5.1`, `SC 2.5.7`), plus undo for destructive swipes.
- **SF7.2 `SHOULD`** Use a **`10–15px`** minimum activation distance (direction-locked to prevent scroll/swipe conflict) and **`~500ms`** threshold separating tap from long-press. Avoid precision-timing gestures.

## SF8 · UI Microcopy (`ux-writing`)

- **SF8.1 `MUST`** Use clear, concise, specific language over cleverness, jargon, idioms, or unexplained abbreviations. Write CTAs as specific verb+object actions (*"Delete project"*, *"Save changes"* — never *"OK"*, *"Yes"*, *"Submit"*).
- **SF8.2 `MUST`** Use placeholder text strictly as an example (`name@company.com`), never as a label or required instruction.
- **SF8.3 `MUST`** Write empty states that explain what belongs there and give the primary next action; write confirmation messages stating what completed plus undo where reversible.
