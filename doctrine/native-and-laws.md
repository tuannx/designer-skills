# Doctrine Module: Native Conventions, Perceptual, Cognitive & Minimalism Laws (`NL.*`)

> **Load when:** Designing native iOS/Android screens, composing page layouts, reducing clutter/borders, organizing choices, deciding whether to build a custom widget, or resisting generic template convergence.
> **Core dependency:** Always pair with [`../DOCTRINE.md`](../DOCTRINE.md) (`P2`/`P3` never override `P0`/`P1`).
> **Source basis:** `platform-conventions`, 6 Gestalt laws, `visual-hierarchy`, `von-restorff-effect`, `hicks-law`, `millers-law`, `jakobs-law`, `teslers-law`, `serial-position-effect`, `zeigarnik-effect`, plus `ponytail` and `unslop` (CC BY 4.0, Damir Sokolovsky / `@heydamir`, `github.com/heydamir/unslop`).

---

## NL1 · Native Platform Conventions (`platform-conventions`)

- **NL1.1 `MUST`** On native iOS/Android apps, match each OS's navigation, control idioms, and system gestures instead of shipping a lowest-common-denominator skin:
  - Bottom nav: `<= 5` tabs on iOS (HIG), `3–5` destinations on Android (M3).
  - Preserve OS back navigation (iOS edge back-swipe; Android predictive back) — **never** hijack system edge gestures.
  - Honor **Dynamic Type** (iOS) and **SP** units (Android) with flexible container heights so large-text users never clip.
- **NL1.2 `SHOULD`** Apply brand styling to color identity, typography, and core domain content while delegating sheets, alerts, pickers, switches, and scroll physics to native OS components.

## NL2 · Perceptual Grouping & Focal Scarcity (`Gestalt`, `visual-hierarchy`, `von-restorff-effect`, `unslop`)

*Root WHY (Attention Conservation & Deletion First): Every box border, badge, highlight, or competing stat card taxes perception. Weak visual cues scale cleaner than heavy chrome.*

Apply in this exact escalation order (weakest visual weight first):

1. **Proximity first (`law-of-proximity`):** Keep within-group spacing clearly smaller than between-group spacing on the `4px` scale (`F4.1`) before adding dividers or boxes.
2. **Alignment & flow (`law-of-continuity`):** Align icons, labels, and end-aligned `tabular-nums` along unbroken axes; break deliberately only at a real transition.
3. **Similarity (`law-of-similarity`):** Same-role items share identical height, gap, padding, shape, size, and weight. Always pair color coding with shape, icon, or text (`G1.4`).
4. **Closure (`law-of-closure`):** Prefer single-edge hairlines (`6–10%`), whitespace, or subtle tint over 4-sided borders; restore explicit boundaries where interactive affordance requires `>= 3:1` (`G1.3`).
5. **Common region (`law-of-common-region`):** Use the weakest container needed (tint → hairline → soft neutral shadow). **Cap container nesting at `<= 2` levels** — never bordered card inside bordered panel inside bordered section.
6. **Figure-ground (`law-of-figure-ground`):** Separate modals, drawers, and overlays via scrims, dark-mode surface steps + hairlines, or restrained light-mode shadows so foreground pops unmistakably.

- **NL2.1 `MUST`** Establish hierarchy via **`>= 1.5×` size differential**, tonal contrast, spacing, and position — allowing **at most one primary emphasis / focal moment** per view (`von-restorff-effect`). Avoid "isolation inflation": highlighting 3+ peers, adding sparklines to every stat card, or shipping rows of identical-width feature cards kills contrast and reads as a template.

## NL3 · Cognitive & Decision Laws (`Hick`, `Miller`, `Jakob`, `Tesler`, `Serial Position`, `Zeigarnik`)

- **NL3.1 · Choice Load (`hicks-law`):** Cut simultaneous competing choices via categorization, smart defaults, and progressive disclosure. **Never** hide high-frequency primary actions merely to lower counts.
- **NL3.2 · Chunking (`millers-law`):** Group related items/fields into meaningful chunks of **`4±1`** (Cowan's working-memory bound) using headings, whitespace, and formatted values (e.g., grouped phone/card digits).
- **NL3.3 · Mental Models (`jakobs-law`):** Follow established category conventions on high-frequency patterns (top-start logo → home, prominent search, standard controls). Deviate **only** with a documented user expectation conflict, demonstrable gain, and evidence — tooltips cannot rescue a broken convention.
- **NL3.4 · Complexity Conservation (`teslers-law`):** Absorb inherent complexity inside the product (smart defaults, auto-formatting, locale detection) **without** stripping power-user or edge-case controls.
- **NL3.5 · Ordering (`serial-position-effect`):** Place highest-value actions **first or last**; never bury the primary CTA in the middle of three options.
- **NL3.6 · Open Loops (`zeigarnik-effect`):** Surface **`1–2` genuine incomplete loops** (drafts, checklists, saved progress) with autosave and exact resumption context — never manipulative guilt badges.

## NL4 · Minimalism, Reuse Before Build & Anti-Convergence (`ponytail`, `unslop`)

*Root WHY: The cleanest UI code is the code never written — custom widgets duplicate accessibility bugs, keyboard traps, and maintenance debt. Equally, "cleaning" without a product direction collapses into the same dark-gray Inter template everywhere.*

- **NL4.1 `MUST` Minimum-Complete-Change Ladder (before writing any new UI widget or abstraction):**
  1. **Does it need to exist?** Skip unrequested options, configurability, sparkles, mini-charts, and speculative `"for later"` wrappers.
  2. **Already in this repo?** Reuse the house component/pattern as surrounding code does.
  3. **Standard library / platform native?** Prefer `<input type="date">`, `<dialog>`, `<details>`, native `<select>`, CSS `:focus-visible`, CSS Logical Properties over a 300-line custom widget (unless a house design-system component already beats it).
  4. **Installed dependency?** Reuse what is already installed; never add a package for a few lines.
  5. **One readable line?** Keep it one line.
  6. **Otherwise:** Write the minimum complete code touching every required caller, state, and check (a non-trivial branch/parser/state machine leaves one focused test or assert).
- **NL4.2 `MUST` Never Cut Safety While Simplifying:** Minimalism **never** strips trust-boundary validation, data-loss protection, error handling, security, or accessibility (`G1–G10`).
- **NL4.3 `MUST` Anti-Convergence (Template Test):** After clearing slop, inspect whether the screen fell into the generic fallback (pure `#161616`, default `Inter`, white text, arbitrary button color, generic centered stack, interchangeable headline). Tune the neutral ramp tint, typeface pairing, headline nouns, hero/product moment, and signature detail to the **5-line Direction** (`DOCTRINE.md` `§0.2`).
