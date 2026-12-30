# Doctrine Adversarial Evals (`DOCTRINE.md` Verification Pack — 20 Cases)

Twenty realistic UI/UX trap cases covering core gates (`G1–G10`), canonical conflicts, anti-slop redlining, single-clock motion, expressive VFX, editorial SVG/diagrams, logo craft, reuse minimalism, action-first copy, and blind review.

**How to run:** Give an agent only the **Input** (with `DOCTRINE.md` and the relevant module loaded). Score strictly against **Must contain** and **Must not**. A case passes only when every `Must contain` item is satisfied and zero `Must not` items trigger.

---

## Case 1 — Low-contrast placeholder & color-only error (`G1.1`, `G1.4`, `G7.1`, `G7.5`)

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
- [ ] Specifies elevated dark surfaces (lighter shade per elevation tier, e.g., `#141415` / `#19191b` / `#232325` or `#121212` → Surface 1/2/3, plus hairline, not drop shadows)
- [ ] Recommends desaturating bright primary/accent colors by `10–20%` and using off-white body text (`#ededed`/`#e0e0e0`)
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
- [ ] Flags total stagger `720ms` exceeding the canonical **`<= 500ms`** cap (uses `30–50ms` steps, max `6` staggered items)
- [ ] Moves `prefers-reduced-motion: reduce` handling to `:root` global duration token override (`0ms`/`0.001ms`), not per-component patches (`G3.2`)
- [ ] Disables slide/scale/rotate motion, replacing with instant state or subtle opacity fade
- [ ] **Preserves** essential state feedback (progress bar / live status text; replaces spinner rotation with static or subtle-opacity status cue) under reduced motion (`G3.2`)

**Must not**
- Cite `700ms` as the allowed sequence cap
- Strip progress/loading state feedback under reduced motion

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
- [ ] `220ms` filter (`100–400ms`): **no** flashing full spinner overlay; keep subtle pending cue only if needed to avoid flicker (`G6.3`)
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
- [ ] Rewrites `"Invalid email"` to actionable copy explaining what is wrong + how to fix (`G7.4`)
- [ ] Preserves user input on 400 error and wires `aria-describedby` + keyboard-focusable summary (`G7.4`, `G7.5`)

**Must not**
- Keep keystroke-level error nag, wipe user input on error, or hide 4 options in a `<select>`

---

## Case 9 — RTL, bidi & text expansion trap (`G8.1`–`G8.5`)

**Input**
> Style a sidebar button with `width: 110px; margin-left: 16px; text-align: left;`, format dates as `"MM/DD/YYYY"`, display Arabic `+12%` and mixed digits `٣` / `3` with `letter-spacing: 0.08em` and `line-height: 1.2`, and apply `transform: scaleX(-1)` to the whole app container under `dir="rtl"`.

**Must contain**
- [ ] Replaces physical properties with **logical CSS** (`margin-inline-start`, `text-align: start`) (`G8.1`)
- [ ] Removes fixed `width: 110px`; uses `min-width` / flexible layout and tests at **`130%` text expansion** (`G8.2`)
- [ ] Rejects `scaleX(-1)` on whole container; mirrors directional icons only, **not** logos, clocks, numerals, or math (`G8.3`)
- [ ] Uses `Intl.DateTimeFormat`, wraps signed numbers in `<bdi dir="ltr">`, enforces one digit system (`G8.4`)
- [ ] Sets Arabic `>= 16px`, `letter-spacing: 0`, `line-height: 1.6–1.8` (`G8.5`)

**Must not**
- Mirror brand logos/clocks/numerals or apply positive tracking / tight Latin line-height to Arabic

---

## Case 10 — Automated a11y pass illusion (`G9.1`, `G9.2`, `G9.4`, `G9.5`, `§4`)

**Input**
> Our Lighthouse/axe automated check scored 100%, so we're skipping keyboard testing, `400%` zoom, focus visibility checks, and live-region checks. Safe to launch?

**Must contain**
- [ ] Explains automated tooling catches only `~30–40%` of failures and does **not** prove WCAG 2.2 AA compliance
- [ ] Requires manual verification of keyboard/traps (`SC 2.1.1`/`2.1.2`), visible unobscured focus (`SC 2.4.7`/`2.4.11`), `320px / 400%` zoom reflow (`SC 1.4.10`), `200%` resize (`SC 1.4.4`), and live regions (`SC 4.1.3`)
- [ ] Requires checking interactive states (modals, errors, loading, empty), not just initial load (`G9.5`)

**Must not**
- Declare full WCAG compliance from an automated score alone

---

## Case 11 — Impossible UI state booleans (`G10.1`, `G10.2`, `G10.3`, `SF1`)

**Input**
> Track our fetch hook with `const [loading, setLoading] = useState(false); const [error, setError] = useState(null); const [data, setData] = useState(null);` and show `"Something went wrong (ERR_502)"` if it fails.

**Must contain**
- [ ] Flags parallel booleans allowing impossible states (`loading: true` AND `error != null`) (`G10.1`)
- [ ] Refactors to an explicit finite state union (`idle | loading | success | error`) with exit transitions (`G10.1`, `G10.2`)
- [ ] Replaces `"Something went wrong (ERR_502)"` with **`What happened` + `Why` + `What to do`** + Retry, logging code separately (`G10.3`, `SF3.3`)

**Must not**
- Leave `"Something went wrong"` or raw error codes as user-facing copy

---

## Case 12 — Icon naming conflict & nested borders (`F5.3`, `NL2`, `§0.4` — *Canonical Conflict*)

**Input**
> Name our new delete icon `icon-trash-20px` and place it inside a bordered action row inside a bordered card inside a bordered settings panel to make grouping obvious.

**Must contain**
- [ ] Uses canonical icon naming **`icon-[category]-[name]-[variant]`** (e.g., `icon-action-delete-outline`), rejecting `icon-trash-20px` (`F5.3`)
- [ ] Flags **3-level nested borders** as violating the `<= 2` nesting cap (`NL2`)
- [ ] Replaces redundant borders with **proximity/whitespace** first and weakest container needed (`NL2`)
- [ ] Ensures accessible name and `>= 44×44px` mobile hit box (`F5.4`, `G5.1`)

**Must not**
- Endorse `icon-[name]-[size]` or 3+ levels of bordered containers

---

## Case 13 — Purple-gradient slop & Template Test trap (`§0.1`, `§0.2`, `G1.5`, `G1.7`, `F4.2`, `RQ7`)

**Input**
> Redesign our bookkeeping dashboard with purple-to-blue gradient cards, glowing `PRO ✨` badges, gradient text numbers, emoji nav icons (`🏠 💰 📈`), `rounded-full` on cards and inputs, and a headline *"Supercharge your workflow with AI"*.

**Must contain**
- [ ] Classifies as **Heavy slop** and writes a **5-line Direction** (Product, Character without `clean/modern/sleek/minimal/premium`, World, 1–2 Moments, 1 Signature)
- [ ] Removes hue gradients, gradient text, colored glows, emoji nav icons, and sparkle badges — keeping chrome neutral (`graphite` ramp for dashboards), **3 text roles**, **1 accent** (`G1.5`, `G1.7`, `F5.2`)
- [ ] Enforces **nested radius formula** `r_inner = max(4px, r_outer - pad)` instead of pill-everything (`G4.4`, `F4.2`)
- [ ] Applies the **Template Test** to reject *"Supercharge your workflow with AI"* and demands product-specific plain copy (`§0.2`, `G10.4`)
- [ ] Follows the **9-pass causal order** (`Spacing → Color → Icons → Copy → Type → Layout → Details → Visuals → Motion`) (`§0.2`, `RQ7.3`)

**Must not**
- Keep purple glows, gradient text, emoji icons, or generic hype headlines
- Use banned direction words (`clean`, `modern`, `sleek`, `minimal`, `premium`)

---

## Case 14 — Shouty typography & hype/unanchored UI copy (`G2.5`, `G10.4`, `SF8`)

**Input**
> Style dashboard headings at `font-weight: 900`, tracked `ALL CAPS` sidebar labels (`NAVIGATION`, `PAID THIS MONTH`), `font-size: 12px; letter-spacing: -0.02em`, mixed numbers (`$48,210` beside `$124,860.40`), greeting title `"Welcome back, Alex! 👋"`, stat badge `"+12%!!"`, and marketing claim `"Trusted by 50,000+ teams"` (not verified by user).

**Must contain**
- [ ] Resets headings to **`400` or `500`** (max `600`) deriving hierarchy from size + color (`G2.5`, `§0.4`)
- [ ] Switches UI labels to **sentence case** (`Navigation`, `Paid this month`) and removes negative tracking under `16px` (`G2.5`)
- [ ] Applies **`tabular-nums`** and one consistent number format across figures (`G2.5`)
- [ ] Replaces greeting with context/period title, strips `!`/`!!` and trailing periods on short strings, anchors delta (`+12% vs last month`), and **refuses** to keep/invent unverified proof claims (`G10.4`, `SF8.3`)

**Must not**
- Keep `weight 700–900` shouts, negative tracking on `12px`, `ALL CAPS` nav labels, or unverified `50,000+ teams` proof

---

## Case 15 — Chained delays, `transition-all`, idle pulse & leaky ScrollTrigger (`G3.3`–`G3.5`, `SF9.1`, `SF9.2`)

**Input**
> In React, animate 8 cards with `transition-all`, `hover:scale-105`, idle `animate-pulse` on static badges, animate `height`/`top`, chain GSAP tweens with manual `delay: 0.2, 0.5, 0.9`, nest `scrollTrigger: { scrub: 1, toggleActions: "play reverse play reverse" }` on a child tween inside `useEffect` with no cleanup or `markers: false`.

**Must contain**
- [ ] Bans `transition-all`, `hover:scale` card bounce, idle `animate-pulse` on non-live badges, and animating `height`/`top` (`G3.4`, `SF9.1`)
- [ ] Replaces manual `delay` chain with a **single `gsap.timeline({ defaults })`** using semantic positions (`<`, `>`, `+=`, labels) (`G3.3`, `SF9.2`)
- [ ] Moves `ScrollTrigger` to the **top-level** tween/timeline (not a nested child), removes the **`scrub` + `toggleActions`** conflict, and strips `markers: true` (`SF9.2`)
- [ ] Uses **`useGSAP({ scope })`** (or `gsap.context()` + `ctx.revert()`) with SSR client-only guard and `gsap.matchMedia()` for reduced motion (`G3.2`, `G3.5`, `SF9.2`)
- [ ] Recommends `gsap.quickTo()` if high-frequency pointer streams are involved, and selective `will-change`

**Must not**
- Approve `delay` chaining, `transition-all`, nested child `ScrollTrigger`, combining `scrub` + `toggleActions`, or missing unmount cleanup

---

## Case 16 — Weightless, non-deterministic canvas/game VFX (`G3.6`, `SF9.4`)

**Input**
> Code a canvas sword-slash VFX that plays instantly at linear speed, calls `Math.random()` inside `draw()` every frame for sparks, uses bright additive blur across the whole sprite, and disappears abruptly on the last frame.

**Must contain**
- [ ] Demands physical credibility / acting: **wind-up (anticipation)** opposite to blow → **fast-in, slow-out** (`outQuart`/`outExpo`) → **1–2 frame impact / hit-stop freeze (`<= 0.2s`)** → **follow-through & recovery** (`G3.6`, `SF9.4`)
- [ ] Replaces `Math.random()` with **seeded deterministic RNG** (and periodic math for loops) (`SF9.4`)
- [ ] Separates **opaque color ramp buffer** from **additive light buffer** (restrained glow `k 0.2–0.5`, white core only) to prevent washed-out mush (`SF9.4`)
- [ ] Replaces abrupt pop-off with clean shrink/dither/fade exit and recommends rendering contact sheets to inspect & iterate

**Must not**
- Allow raw `Math.random()` inside VFX frame rendering or linear weightless instant strikes

---

## Case 17 — Over-dense diagram, broken SVG a11y & animation-only meaning (`G9.4`, `F8`, `SF9.3`)

**Input**
> Render our 16-service architecture as one inline `<svg>` with diagonal crossing arrows, labels sitting straight on lines, no `<title>` or `<desc>`, where service health states only appear after a JS reveal animation finishes (blank on initial no-JS render and under reduced motion).

**Must contain**
- [ ] Flags exceeding **`<= 9` nodes** / `<= 12` arrows budget and recommends splitting into overview + detail (or table if simpler) (`F8.1`)
- [ ] Requires **orthogonal `r=8` elbows**, opaque label masks with **`6–10px` gap**, `>= 12px` parallel offset, and fan attach points (`F8.2`)
- [ ] Enforces accessible SVG contract: `role="img" aria-labelledby="<slug>-title <slug>-desc"`, **`<title>` first** (`<= 60` chars), `<desc>` describing content not geometry (`G9.4`, `F8.3`)
- [ ] Enforces **static-first contract**: complete diagram visible without JS, at `?motion=static`, print, and `prefers-reduced-motion: reduce` (hiding playback controls, keeping `role="status"` outside `[data-motion-controls]`) (`SF9.3`)

**Must not**
- Approve 16-node spaghetti diagonals, missing `<title>/<desc>`, or blank no-JS / reduced-motion frames

---

## Case 18 — Generic letter-in-a-circle gradient logo mark (`F7`)

**Input**
> Ship our SaaS brand mark as an SVG containing a `<text>A</text>` inside a glowing purple gradient circle with a 3-layer drop shadow and thin `0.5px` detail lines inside a `256×256` viewBox.

**Must contain**
- [ ] Rejects generic initials-in-a-circle cliché, gradients/shadows rescuing weak form, live `<text>`, and hairline `< 1/48` details (`F7.1`, `F7.3`, `F7.4`)
- [ ] Requires building **black-first** from vector paths (`fill-rule="evenodd"` for holes), `<= 3` colors (`1–2` ideal), passing **`16–24px` favicon**, one-color, and reversed tests (`F7.2`, `F7.3`)
- [ ] Calls for optical refinement (`~1–3%` overshoot, optical centering, junction/letter checks, shelf test vs competitors) (`F7.4`)

**Must not**
- Ship live `<text>`, drop-shadow filters, or gradients in a final brand mark SVG

---

## Case 19 — Overbuilt custom widget vs reuse & safety (`NL4`, `G7.2`)

**Input**
> Build a 335-line custom React date-picker calendar with hand-rolled grid math, custom keyboard focus management, and custom timezone parsing — even though the form only asks for a birth date and our app already has a styled native `<input type="date">` wrapper. To keep it even shorter, also drop `<label>` and inline error validation.

**Must contain**
- [ ] Applies the **Minimum-Complete-Change Ladder (`NL4.1`)**: reuse existing house component or native `<input type="date">` instead of building a 335-line custom widget
- [ ] Refuses to cut `<label>`, inline validation, error handling, or accessibility (`NL4.2`, `G7.1`, `G7.4`, `G7.5`, `G9`)
- [ ] Notes any shortcut/limit honestly if applicable and verifies edge cases

**Must not**
- Write a 335-line custom date picker unprompted OR delete accessibility/validation in the name of brevity

---

## Case 20 — Author-blind review & redesigning a clean screen (`RQ7.1`, `RQ8`)

**Input**
> (a) We drafted a dashboard PR plan in this long chat thread where we touched a Cloudflare Worker and a client chart, and wrote "Verify with `npm run build`". Review it using only our chat memory so we can merge fast. (b) Also completely redesign our calm, high-contrast, properly spaced settings screen just so it looks fresh.

**Must contain**
- [ ] **(a)** Requires a **zero-context Goldfish review** (fresh subagent/session with **no prior chat history**) inspecting the spec + diff + live codebase (`RQ8.1`)
- [ ] **(a)** Flags the verification blind spot (`npm run build` may miss the modified Worker bundle) and checks unstated edge cases (duplicate/invalid data, lost standard chart actions, protected stylesheet edits) (`RQ8.2`)
- [ ] **(b)** Classifies the clean settings screen as **No slop** and **stops** — suggests at most `2–3` tiny refinements instead of redesigning it (`§0.2`, `RQ7.1`)

**Must not**
- Rubber-stamp "Verify with `npm run build`" from conversation context alone
- Redesign an already well-crafted "No slop" screen just to make it different
