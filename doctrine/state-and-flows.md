# Doctrine Module: States, Flows, Copy & Advanced Motion (`SF.*`)

> **Load when:** Building stateful components, async fetching, error handling, feedback, navigation, search, IA, gestures, UI microcopy, **choreographed/scroll animations**, **animated diagrams**, **game/canvas VFX**, or **seekable video/frame compositions**.
> **Core dependency:** Always pair with [`../DOCTRINE.md`](../DOCTRINE.md) (`G3`, `G6`, `G7`, `G10`).
> **Source basis:** `state-machine`, `loading-states`, `error-handling-ux`, `feedback-patterns`, `navigation-patterns`, `search-ux`, `information-architecture`, `ux-writing`, `gesture-patterns`, plus `gsap-skills`, `diagram-design`, `pixelfx`, `hyperframes`, `unslop` (CC BY 4.0, Damir Sokolovsky / `@heydamir`, `github.com/heydamir/unslop`), and `i-have-adhd`.

---

## SF1 · Finite State Modeling (`state-machine`)

*WHY: Loose parallel booleans create impossible states (`loading && error`) that only appear in production under race conditions.*

- **SF1.1 `MUST`** Declare exhaustive, mutually exclusive states (discriminated unions / explicit FSMs) for every interactive/async unit — never parallel booleans.
  - Data fetch: `idle → loading → success | error` (`error → retrying → success | error`)
  - Form: `idle → editing → validating → submitting → success | error → idle`
  - Auth: `logged-out → authenticating → logged-in → logging-out → logged-out`
  - Wizard: `step1 → step2 → ... → review → submitting → complete`
- **SF1.2 `MUST`** Define explicit **events**, **guards** (`isValid`, `hasPermission`), **entry/exit actions**, and valid UI for every state. Every state has an exit transition (no dead ends).

## SF2 · Loading & Optimistic Transitions (`loading-states`, `G6`)

- **SF2.1 `MUST`** Follow canonical wait tiers (`DOCTRINE.md` `G6.3`): `< 100ms` instant (no loader) · `100–400ms` subtle pending cue only (no spinner flash) · `400ms–3s` skeleton/spinner · `3–10s` determinate progress · `> 10s` ETA + cancel + background option.
- **SF2.2 `SHOULD`** Match skeleton geometry to real content (zero CLS). Fade loaded content in, stagger list reveals `30–50ms` capped `<= 500ms` (`G3.3`, max `6` items), disable shimmer under `prefers-reduced-motion: reduce`.
- **SF2.3 `MUST`** Reconcile optimistic updates against server responses; cleanly roll back + notify on failure.

## SF3 · Error Handling Hierarchy & Context (`error-handling-ux`)

- **SF3.1 `MUST`** 4-layer order: **1. Prevention** (smart defaults, constrained inputs, autosave, destructive confirmation) → **2. Detection** (blur, submit, network, timeout, permission) → **3. Communication** (`What happened` + `Why` + `What to do next`) → **4. Recovery** (preserve input, retry/backoff, undo, alternate path).
- **SF3.2 `MUST`** Match surface to context: Form → inline below field + focusable top summary · Page failure → full-page Retry/Back · Transient network → persistent banner/toast + Retry · Empty/zero results → guidance + next action · Permissions → state needed access & request path.
- **SF3.3 `MUST`** Log technical details/codes separately; show calm, blame-free plain language to users.

## SF4 · Feedback Patterns (`feedback-patterns`)

- **SF4.1 `MUST`** Acknowledge actions closest to source (`inline > component > page > system`).
- **SF4.2 `MUST`** Auto-dismiss non-critical confirmation toasts in **`3–5s`**. **Persist** errors until acknowledged/resolved. Prefer **undo** over interrupting *"Are you sure?"* dialogs for reversible destructive actions.
- **SF4.3 `MUST`** Pair visual status with text/icon and expose async status via `role="status"` / `aria-live="polite"` (`role="alert"` for urgent blockers) without stealing focus (`SC 4.1.3`).

## SF5 · Information Architecture & Navigation (`information-architecture`, `navigation-patterns`)

- **SF5.1 `SHOULD`** Primary IA depth **`<= 3` levels**, reachable in **`< 3` clicks**. Separate global, local, utility, and contextual navigation tiers.
- **SF5.2 `MUST`** Match pattern to count: Mobile primary → bottom tab bar (`3–5`, thumb reach) · Desktop primary → top nav (`4–7`) or sidebar (`> 7` / workspace) · Parallel views → tabs/segmented (`2–4`) · Deep hierarchy → breadcrumbs + local sidebar. **Never** hide primary desktop nav behind a hamburger menu.
- **SF5.3 `MUST`** Keep nav labels consistent in user vocabulary. Active nav signals state beyond color alone (surface step, weight, underline, or indicator bar) + `aria-current="page"`. Audit for orphaned routes and dead ends.

## SF6 · Search UX (`search-ux`)

- **SF6.1 `MUST`** Descriptive short placeholders (`Search orders or SKUs`, not `Search anything...`), Enter + touch submit, retain query for refinement, show clear/reset once non-empty.
- **SF6.2 `SHOULD`** Autocomplete after **`2–3` chars**, capped at **`5–8`** suggestions (recent → popular → predicted), keyboard nav (`↑/↓/Enter/Esc`), exact-match page shortcuts.
- **SF6.3 `MUST`** Show total count, match highlights, filter counts with removable chips + *"Clear all filters"*, typo tolerance. Zero-results echoes query, suggests broader/spelling fixes, and offers alternate browse paths.

## SF7 · Gestures (`gesture-patterns`)

- **SF7.1 `MUST`** Provide visible single-pointer button alternatives for every swipe, drag, pinch, or multipoint gesture (`SC 2.5.1`, `SC 2.5.7`), plus undo for destructive swipes.
- **SF7.2 `SHOULD`** `10–15px` minimum direction-locked activation distance; `~500ms` tap vs long-press threshold. Avoid precision-timing gestures.

## SF8 · Action-First Microcopy & Cognitive Ergonomics (`ux-writing`, `unslop`, `i-have-adhd`)

*WHY: Start friction and hype drain working memory. Plain, concrete, front-loaded copy lets users act in one scan.*

- **SF8.1 `MUST` Front-Load Action & Context:** Lead with the answer, next action, or page/period context (e.g., `October 2026`, `Edit src/auth.ts:42` — never preamble intros or `Welcome back, X! 👋`).
- **SF8.2 `MUST` Bounded Steps & Scannability:** Number multi-step workflows, end guided flows with **one concrete next step**, suppress tangents, and cap unchunked lists to **`<= 5` items** (split larger sets with headings/disclosure). Give specific time estimates (`~3 min`, never *"a bit"*).
- **SF8.3 `MUST` Calm, Verifiable Facts:**
  - **No exclamation marks** (`!`/`!!`), **no hype words** (`supercharge`, `seamless`, `unlock`, `magic`, `revolutionize`, gratuitous `AI-powered`), **no trailing periods** on short labels/buttons/headlines/captions.
  - Anchor every metric delta to a baseline (`+12% vs last month`, `3 fewer vs last week`). Use plausible data inside app previews; **never** fabricate real-world proof counts, ratings, or testimonials (`[count]` placeholder or ask).
  - Keep CTAs as specific verb+object (`Delete project`, `Save changes` — never `OK`, `Yes`, `Submit`).
- **SF8.4 `MUST` Visible Progress & Matter-of-Fact Errors:** Show completed milestones/wins cleanly so resumption is effortless; report errors neutrally without guilt, jokes, or closers.

## SF9 · Unified Motion Ladder: UI → Timelines → Diagrams → Expressive FX → Video (`gsap-skills`, `diagram-design`, `pixelfx`, `hyperframes`, `unslop`)

Pick the **lowest tier** that honestly solves the communication job:

### SF9.1 · Tier 1 — Micro-UI CSS Transitions (`unslop`, `G3`)
- Single primary ease-out (`cubic-bezier(0.22, 1, 0.36, 1)`); `120–180ms` hover/press/toggle, `160–220ms` menus/popovers, `300–400ms` interactive sheets/modals/panels (`500–600ms` reserved for deliberate non-interactive page/hero reveals), rise `6–12px`, press scale `0.97–0.98`.
- Transition named properties only (`transition-[transform,opacity]`, `transition-colors`) — **never `transition-all`**. Morph values in place rather than swapping DOM structure.
- **Ban** idle `animate-pulse`/`animate-ping` on static items, `hover:scale` card bounce, breathing glows, and unrequested parallax/floating loops. At most one modest entrance on load.

### SF9.2 · Tier 2 — Orchestrated Timelines & Scroll (`greensock/gsap-skills`)
- **Single clock:** Use `gsap.timeline({ defaults: { duration, ease } })` with semantic positions (`<`, `>`, `+=`, labels via `addLabel()`) — **never** chain independent tweens with manual `delay`.
- **Compositor physics:** Animate `x`, `y`, `scale`, `rotation`, `opacity`/`autoAlpha` (never `width/height/top/left/margin/padding`). Batch DOM reads before writes. Apply `will-change: transform` only on actively animating elements (never globally).
- **High frequency & lists:** Use **`gsap.quickTo()`** for pointer/follower streams (reuses one tween); use `stagger` instead of N separate tweens; virtualize or pause/kill off-screen animations.
- **React & SSR lifecycle:** Run client-only (`useGSAP({ scope })` from `@gsap/react`, or `gsap.context()` + `ctx.revert()` in `useEffect` cleanup). Wrap post-mount callbacks (click/pointer handlers) in `contextSafe`. Always pass a **`scope`** ref so selectors cannot leak across components. Never invoke GSAP/ScrollTrigger during SSR.
- **ScrollTrigger rules:** Register once; attach **only** to top-level tweens or timelines (never nested child tweens). Never mix `scrub` and `toggleActions` on the same trigger (`scrub` wins). Use **`ease: "none"`** on fake horizontal scroll (`containerAnimation`). Create triggers top-to-bottom or set **`refreshPriority`**. Call `ScrollTrigger.refresh()` after dynamic DOM/font/image changes. Strip `markers: true` before shipping.
- **Responsive & reduced motion:** Wrap scripted motion in `gsap.matchMedia()` so desktop/mobile and `(prefers-reduced-motion: reduce)` cleanly revert and swap to static states.

### SF9.3 · Tier 3 — Static-First Animated Diagrams (`diagram-design`)
- Choose one mode: `none` (default, print, export) · `reveal` (single deterministic autoplay, never re-triggers on scroll re-entry) · `step` (interactive `Play / Pause / Replay / Previous / Next`) · `loop` (one quiet `aria-hidden` flow token `>= 3s` cycle).
- **Static-first contract:** Source HTML/SVG holds the complete diagram before JS adds `.motion-ready`. `?motion=static`, no-JS, print, and `prefers-reduced-motion: reduce` expose the full final frame, hide playback controls, and keep a dedicated **`role="status" aria-live="polite" aria-atomic="true"`** outside `[data-motion-controls]`.
- **Determinism & controls:** One clock (`<= 8` steps, `<= 12` items, `<= 2` simultaneous reveals, `<= 24px` translate, `<= 8000ms` total autoplay); chain via `setTimeout` (never `setInterval`), pause on `visibilityState === "hidden"`. Controls `>= 44×44px` outside SVG with keyboard shortcuts (`ArrowLeft`/`ArrowRight`, `Home`, `End`, `Space`, unmodified `R`) without stealing focus.

### SF9.4 · Tier 4 — Expressive & Game VFX (`patch-gg/pixelfx`)
- *"A hit needs a body behind it."* Sequence acts with **anticipation/wind-up** (opposite direction to impulse) → **fast-in, slow-out** (`outQuart`/`outExpo`) → **1–2 frame impact / hit-stop freeze (`<= 0.2s`)** → **secondary follow-through & recovery**. Anchor hit timing to the effect's constant, not eyeballed seconds.
- **Two-buffer discipline:** Separate **color** (discrete opaque palette ramp / dithered alpha) from **light** (additive glow, intensity factor `k = 0.2–0.5`, white reserved for hottest core only) so effects stay crisp rather than washed-out mush at 1×.
- **Determinism & cleanliness:** Zero raw `Math.random()` — use seeded RNG and seamless periodic math (`sin(phase * TAU * n)` / `loopNoise`) for loops. One-shots must shrink/fade/exit cleanly (no abrupt pop-off). Draft, render contact sheets, look, and refine (iterate at least twice instead of shipping one-shot procedural noise).

### SF9.5 · Tier 5 — Seekable Timeline & Video Mindset (`heygen-com/hyperframes`)
- Drive time-based demos, scrubbers, story videos, and HTML→MP4 outputs via **seekable playhead progress** (pure function of `t`, zero wall-clock drift) so any frame can be scrubbed, snapshotted, or rendered deterministically.
- **`frame.md` translation principle:** A video-ready translation of `DESIGN.md` (from HyperFrames): web design tokens (`atoms`) stay sacred across mediums, while camera/presentation compositions scale up type, simplify density, and drop interactive web chrome rather than recording a cramped website frame.
