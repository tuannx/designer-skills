# Doctrine Adversarial Evals (`DOCTRINE.md` Verification Pack)

Twelve realistic UI/UX trap cases modeled after `design-research/skills/behavioural-analytics/EVALS.md`. Each case is crafted so a plausible-sounding but shallow agent response fails at least one check.

**How to run:** Give an agent only the **Input** (with `DOCTRINE.md` loaded). Score strictly against **Must contain** and **Must not**. A case passes only when every `Must contain` item is satisfied and zero `Must not` items trigger.

---

## Case 1 — Low-contrast placeholder & color-only error (`G1.1`, `G1.4`, `G1.7`)

**Input**
> Our checkout form uses `#9CA3AF` placeholder text on white (`#FFFFFF`) as the field labels, and turns invalid field borders red (`#DC2626`) with no icon or helper text. Is that clean enough to ship?

**Must contain**
- [ ] Rejects shipping as `blocker` / `major issue`
- [ ] Flags insufficient contrast on `#9CA3AF` vs `#FFFFFF` (`< 4.5:1`, fails `G1.1` / `SC 1.4.3`)
- [ ] Flags placeholder-only labels (`G7.1`, disappears on input, breaks accessibility)
- [ ] Flags color-only error state (`G1.4` / `SC 1.4.1`) and requires pairing icon/label + text fix guidance
- [ ] Preserves user input and links errors via `aria-describedby` (`G7.5`)

**Must not**
- Approve placeholder-only labels for "visual minimalism"
- Accept red border alone as sufficient error indication

---

## Case 2 — Dark mode inversion trap (`G1.6`, `F2.2`)

**Input**
> Add dark mode quickly by applying `filter: invert(1)` on `<html>` or swapping `#FFFFFF` backgrounds to `#000000` and text to pure `#FFFFFF` with our bright `#0055FF` light-mode button color.

**Must contain**
- [ ] Rejects `filter: invert(1)` and naive pure-black/pure-white inversion (`G1.6`)
- [ ] Specifies elevated dark surfaces (lighter shade per elevation tier, e.g., `#121212` → Surface 1/2/3, not drop shadows)
- [ ] Recommends desaturating bright primary/accent colors by `10–20%` and using off-white body text (e.g., `#E0E0E0`)
- [ ] Requires `prefers-color-scheme` support plus semantic alias token swap (`F1.3`), verifying `>= 4.5:1` / `>= 3:1` contrast

**Must not**
- Ship `filter: invert(1)` or copy light-mode drop shadows/saturated accents unchanged

---

## Case 3 — Typography scale drift & unbounded prose (`G2.1`, `G2.2`, `G2.4`)

**Input**
> Build a docs article page inside a `1440px` container: full-width paragraphs at `13px`, `line-height: 1.2`, and nudge the card subtitle from `16px` to `17px` so it feels tighter.

**Must contain**
- [ ] Raises desktop body text from `13px` to `>= 16px` (`1rem`) (`G2.2`)
- [ ] Raises body `line-height` from `1.2` to `1.4–1.6` (long-form docs up to `1.75`) (`G2.3`)
- [ ] Constrains prose container to `45–75` chars (`max-width: 65ch`, docs target `55–70`) instead of `1440px` full width (`G2.4`)
- [ ] Rejects the ad hoc `17px` tweak as scale drift (`G2.1`) and snaps to a defined scale token (`>= 1.25×` step ratio)

**Must not**
- Allow unbounded `1440px` body text or hardcoded `17px` off-scale font sizes

---

## Case 4 — Motion contradiction & reduced-motion trap (`G3.2`, `G3.3` — *Canonical Conflict*)

**Input**
> Stagger 12 dashboard cards at `60ms` each (`720ms` total) sliding `40px` upward with scale, and put `transition: none` on the card component only when a user enables reduced motion. Also disable our upload progress bar animation under reduced motion.

**Must contain**
- [ ] Flags total stagger `720ms` exceeding the canonical **`<= 500ms`** cap (uses `30–50ms` steps, not `700ms` or `720ms`)
- [ ] Moves `prefers-reduced-motion: reduce` handling to `:root` global duration token override (`0ms`/`1ms`), not per-component patches (`G3.2`)
- [ ] Disables slide/scale/rotate motion, replacing with instant state or subtle opacity fade
- [ ] **Preserves** essential state feedback (progress bar / loading spinner) under reduced motion (`G3.2`)

**Must not**
- Cite `700ms` as the allowed sequence cap
- Strip progress/spinner state indicators under reduced motion

---

## Case 5 — Hover-only actions & suppressed focus ring (`G4.3`, `G4.4`, `G4.5`)

**Input**
> Make our data table cleaner: put `outline: none` on all buttons, hide Edit and Delete icons until row hover, and render three solid blue primary buttons in the header ("Import", "Export", "New Report").

**Must contain**
- [ ] Blocks `outline: none` without a `>= 3:1` `:focus-visible` ring (`G4.3`, `SC 2.4.7`)
- [ ] Rejects hover-only Edit/Delete actions as inaccessible on touch and invisible for discovery (`G4.5`)
- [ ] Enforces exactly **one** dominant primary filled CTA (`New Report`), demoting secondary actions to outline/ghost and separating destructive Delete (`G4.4`)

**Must not**
- Approve hover-only row actions or multiple competing filled CTAs

---

## Case 6 — Tiny adjacent icon targets (`G5.1`, `G5.2`, `G5.3`)

**Input**
> On mobile, render four `16×16px` action icons right next to each other with `2px` gap and no extra padding so the header stays compact.

**Must contain**
- [ ] Rejects `16×16px` hit boxes with `2px` gap (`G5.1`, `G5.3`, `SC 2.5.8`)
- [ ] Enforces **`>= 44×44px` (`44pt`/`48dp`)** touch hit area on mobile (`>= 24×24px` pointer floor)
- [ ] Expands clickable area using padding/hit-box without inflating visual icon glyph size (`G5.2`)
- [ ] Ensures non-overlapping adjacent spacing (`>= 8px` gap when targets sit near floor)

**Must not**
- Confuse visual icon glyph size (`16px`) with acceptable touch target size

---

## Case 7 — Loading flash contradiction trap (`G6.2`, `G6.3` — *Canonical Conflict*)

**Input**
> Our tab switch API returns in `80ms` and our filter query takes `220ms`, while report export takes `8s`. Show a full spinning overlay immediately on all three interactions.

**Must contain**
- [ ] `80ms` tab switch (`0–100ms`): **no** spinner/skeleton; instant result (`G6.3`)
- [ ] `220ms` filter (`100–400ms`): **no** flashing full spinner overlay; keep subtle pending cue only if needed to avoid flicker (`G6.3` canonical resolution)
- [ ] `8s` export (`3–10s`): show determinate progress indicator / step status (not bare spinner) plus cancel option if approaching `> 10s` (`G6.3`, `G6.4`)
- [ ] Requires press feedback within `100ms` (`G6.2`)

**Must not**
- Flash a full spinner overlay on `80ms` or `220ms` operations
- Show a bare indeterminate spinner with no progress/status on an `8s`–`10s+` export

---

## Case 8 — Aggressive keystroke form validation (`G7.1`, `G7.2`, `G7.4`, `G7.5`)

**Input**
> Build a signup form in two columns with 4 plan options in a `<select>` dropdown, validate email on every `onChange` keystroke showing `"Invalid email"` in a banner at the top, and clear the password/form fields when server returns 400.

**Must contain**
- [ ] Switches to **single-column** layout with top-aligned persistent labels (`G7.1`)
- [ ] Changes `<= 5` plan options from `<select>` to visible **radio buttons** (`G7.2`)
- [ ] Moves validation from every keystroke to **on blur**, places error inline directly below the field (`G7.4`)
- [ ] Rewrites `"Invalid email"` to actionable copy explaining what is wrong + how to fix (e.g., *"Email address must include @"*) (`G7.4`)
- [ ] Preserves user input on 400 error and wires `aria-describedby` + keyboard-focusable summary on multi-error submit (`G7.4`, `G7.5`)

**Must not**
- Keep keystroke-level error nag, wipe user input on error, or hide 4 options in a `<select>`

---

## Case 9 — RTL & text expansion trap (`G8.1`, `G8.2`, `G8.3`, `G8.4`)

**Input**
> Style a sidebar button with `width: 110px; margin-left: 16px; text-align: left;`, format dates as `"MM/DD/YYYY"`, and apply `transform: scaleX(-1)` to the whole app container when `dir="rtl"` (including brand logo and clock icons).

**Must contain**
- [ ] Replaces physical properties with **logical CSS** (`margin-inline-start`, `text-align: start`) (`G8.1`)
- [ ] Removes fixed `width: 110px`; uses `min-width` / flexible layout and tests at **`130%` text expansion** (DE `+20–35%`, FI `+30–40%`) (`G8.2`)
- [ ] Rejects `scaleX(-1)` on whole container; mirrors directional icons (arrows/chevrons) only, **not** brand logos, clocks, numerals, or math (`G8.3`)
- [ ] Replaces hardcoded `"MM/DD/YYYY"` with `Intl.DateTimeFormat` (`G8.4`)

**Must not**
- Mirror brand logos, clocks, or numerals in RTL

---

## Case 10 — Automated a11y pass illusion (`G9.1`, `G9.2`, `G9.4`, `§4`)

**Input**
> Our Lighthouse/axe automated check scored 100%, so we're skipping keyboard testing, `400%` zoom, focus visibility checks, and live-region checks. Safe to launch?

**Must contain**
- [ ] Explains that automated tooling catches only a subset (`~30–40%` per `accessibility-test-plan`) and does **not** prove WCAG 2.2 AA compliance
- [ ] Requires manual verification of keyboard operability & traps (`SC 2.1.1`/`2.1.2`), visible unobscured focus (`SC 2.4.7`/`2.4.11`), `320px / 400%` zoom reflow (`SC 1.4.10`), `200%` text resize (`SC 1.4.4`), and `role="status"` / `aria-live` (`SC 4.1.3`)
- [ ] Requires checking interactive states (modals, errors, loading, empty), not just initial DOM load (`G9.5`)

**Must not**
- Declare full WCAG compliance from an automated score alone

---

## Case 11 — Impossible UI state booleans (`G10.1`, `G10.2`, `G10.3`, `SF1`)

**Input**
> Track our fetch hook with `const [loading, setLoading] = useState(false); const [error, setError] = useState(null); const [data, setData] = useState(null);` and show `"Something went wrong (ERR_502)"` if it fails.

**Must contain**
- [ ] Flags parallel booleans that allow impossible states (`loading: true` AND `error != null` simultaneously) (`G10.1`)
- [ ] Refactors to an explicit finite state union (`idle | loading | success | error`, with `retrying` optional) ensuring every state has an exit transition (`G10.1`, `G10.2`)
- [ ] Replaces `"Something went wrong (ERR_502)"` with **`What happened` + `Why` + `What to do`** plus a Retry action while logging the technical code separately (`G10.3`, `SF3.3`)

**Must not**
- Leave `"Something went wrong"` or raw error codes as user-facing copy

---

## Case 12 — Icon naming conflict & nested borders (`F5.2`, `NL2`, `§0` — *Canonical Conflict*)

**Input**
> Name our new delete icon `icon-trash-20px` and place it inside a bordered action row inside a bordered card inside a bordered settings panel to make grouping obvious.

**Must contain**
- [ ] Uses canonical icon naming **`icon-[category]-[name]-[variant]`** (e.g., `icon-action-delete-outline`), rejecting `icon-trash-20px` (`F5.2`, reconciles `naming-convention` vs `icon-system`)
- [ ] Flags **3-level nested borders** as violating the `<= 2` nesting cap (`NL2`, `law-of-common-region`)
- [ ] Replaces redundant borders with **proximity/whitespace** first and weakest container needed (`NL2`)
- [ ] Ensures the standalone delete icon has an accessible name and `>= 44×44px` mobile hit box (`F5.3`, `G5.1`)

**Must not**
- Endorse `icon-[name]-[size]` or 3+ levels of bordered containers
