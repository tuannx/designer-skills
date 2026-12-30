# Doctrine Module: Native Conventions, Perceptual & Cognitive Laws (`NL.*`)

> **Load when:** Designing native iOS/Android screens, composing page layouts, reducing clutter/borders, organizing choices, or deciding whether to deviate from familiar patterns.
> **Core dependency:** Always pair with [`../DOCTRINE.md`](../DOCTRINE.md) (`P2`/`P3` never override `P0`/`P1`).
> **Source skills:** `platform-conventions`, `law-of-proximity`, `law-of-common-region`, `law-of-similarity`, `law-of-figure-ground`, `law-of-continuity`, `law-of-closure`, `visual-hierarchy`, `von-restorff-effect`, `hicks-law`, `millers-law`, `jakobs-law`, `teslers-law`, `serial-position-effect`, `zeigarnik-effect`.

---

## NL1 · Native Platform Conventions (`platform-conventions`)

- **NL1.1 `MUST`** On native iOS/Android apps, match each OS's navigation, control idioms, and system gestures instead of shipping a single lowest-common-denominator skin:
  - Navigation tabs: `<= 5` bottom tabs on iOS (HIG) and `3–5` destinations on Android (M3).
  - Preserve OS back navigation (iOS edge back-swipe; Android predictive back gesture/button) — **never** hijack system edge gestures.
  - Honor OS text scaling (**Dynamic Type** on iOS, **SP** units on Android) with flexible container heights so large-text users never clip.
- **NL1.2 `SHOULD`** Reserve shared brand styling for colors, typography identity, and core domain content while delegating sheets, alerts, pickers, switches, and scroll physics to native OS components.

## NL2 · Perceptual Grouping & Visual Hierarchy (`Gestalt` + `visual-hierarchy` + `von-restorff-effect`)

Apply in this exact escalation order (weakest visual weight first):

1. **Proximity first (`law-of-proximity`):** Make within-group spacing clearly smaller than between-group spacing on the `4px`/`8px` scale (`F4.1`) before reaching for borders.
2. **Alignment & flow (`law-of-continuity`):** Align sequential elements along unbroken horizontal/vertical axes; break or indent deliberately only to mark a real transition.
3. **Similarity (`law-of-similarity`):** Give same-role elements identical visual attributes (shape, size, color, weight). Always pair color coding with shape, icon, or label for color-vision deficiency safety.
4. **Closure (`law-of-closure`):** Prefer single-edge rules, whitespace, or subtle accents over 4-sided card borders when grouping remains unambiguous; restore explicit boundaries in low-contrast, dense, or dark-mode contexts.
5. **Common region (`law-of-common-region`):** Use the weakest container needed (tint before border, border before heavy shadow). **Cap container nesting at `<= 2` levels** — never wrap a bordered card inside a bordered panel inside a bordered section.
6. **Figure-ground (`law-of-figure-ground`):** Separate modals, drawers, popovers, and text-on-image layers via scrims, elevation (or lighter dark-mode surfaces + subtle borders), and contrast so the foreground unmistakably pops forward.

- **NL2.1 `MUST`** Establish clear primary-to-quaternary hierarchy using **`>= 1.5×` size differential**, weight, contrast, spacing, and position — allowing **at most one primary emphasis / isolated focal element** per view (`von-restorff-effect`). Avoid "isolation inflation" (highlighting 3+ peers destroys contrast).

## NL3 · Cognitive & Decision Laws (`Hick`, `Miller`, `Jakob`, `Tesler`, `Serial Position`, `Zeigarnik`)

- **NL3.1 · Choice Load (`hicks-law`):** Reduce simultaneous competing choices via categorization, smart defaults, and progressive disclosure. **Never** hide high-frequency primary actions just to hit an arbitrary low count.
- **NL3.2 · Chunking (`millers-law`):** Group related items, fields, or menu clusters into meaningful chunks of roughly **`4±1`** (Cowan's working-memory bound) using headings, whitespace, and formatted values (e.g., grouped phone/card digits). Do not invent artificial rigid 7-item caps.
- **NL3.3 · Mental Models (`jakobs-law`):** Follow established category conventions on high-frequency patterns (top-left/start logo → home, search top/prominent, cart top-end, standard form controls). Deviate **only** with a documented user expectation conflict, demonstrable gain, and testing evidence — never purely for differentiation or novelty; onboarding tooltips cannot rescue a broken convention.
- **NL3.4 · Complexity Conservation (`teslers-law`):** Strip extraneous complexity; absorb inherent complexity into the product (smart defaults, auto-formatting, locale detection, contextual suggestions) **without** removing controls needed by power users or edge cases.
- **NL3.5 · Ordering (`serial-position-effect`):** Put the highest-value items **first or last** in nav bars, lists, and action groups; rescue middle items through grouping/chunking or visual emphasis. Never bury a primary CTA in the middle of three options.
- **NL3.6 · Open Loops (`zeigarnik-effect`):** Surface at most **`1–2` genuine incomplete loops** (saved drafts, setup checklists, progress bars) with autosave and exact resumption context. Never manufacture manipulative guilt loops or uncompletable progress indicators.
