# designer-skills — UI/UX Agent Doctrine & Audit (Fork)

> **Fork mục tiêu:** Bóc tách và chấm điểm toàn bộ **111 skills** + **34 commands** từ `Owl-Listener/designer-skills` (commit `42241ae`, giấy phép MIT) theo hệ thống **Multi-Level Weighted-Axis Scoring (3 tầng · 4 trục lớn · 12 trục con)**, sau đó tinh lọc thành **bộ UI/UX Doctrine v2 (First-Principles) cho Coding Agent** — nêu rõ **WHY gốc**, **7 trừu tượng hóa phổ quát**, motion/transitions đa tầng, anti-slop redline, SVG/logo craft, minimalism reuse và blind review (đã khử mâu thuẫn, kèm WCAG 2.2 AA & 20 adversarial evals).
>
> Entrypoint doctrine: [`DOCTRINE.md`](./DOCTRINE.md) · LLM index: [`llms.txt`](./llms.txt) · Modules: [`doctrine/`](./doctrine/) · Dữ liệu scoring: [`doctrine-audit/scores.json`](./doctrine-audit/scores.json) · [`doctrine-audit/scores.csv`](./doctrine-audit/scores.csv)

## Doctrine Quickstart (Dành cho Coding Agent)

| File | Dòng | Vai trò | Khi nào load |
| --- | :---: | --- | --- |
| [`DOCTRINE.md`](./DOCTRINE.md) | 243 | **Always-On Core v2 (`G1–G10`)** — **7 First-Principles (Root WHY)**, Pre-Edit Gate (`5-line Direction` + `Template Test` + `9-pass causal order`), **7 hằng số chuẩn hóa**, schema `blocker/major/minor/pass`, attribution 11 repo (1 base + 10 bổ sung) | **Mọi tác vụ** sinh code, refactor, animation, diagram hoặc review UI |
| [`doctrine/foundations.md`](./doctrine/foundations.md) | 117 | **Foundations (`F1–F8`)** — 3-tier tokens, neutral ramps (`Graphite/Warm/Ink`), `400/500/600` type, `4px` spacing & **nested radius math**, aligned line icons, **`F7` brand marks/logos**, **`F8` editorial diagrams & accessible SVG** | Khi tạo/sửa token, palette, dark mode, type, icon, logo hoặc SVG diagram |
| [`doctrine/state-and-flows.md`](./doctrine/state-and-flows.md) | 96 | **States, Flows, Copy & Motion (`SF1–SF9`)** — FSM, loading tiers, error hierarchy, feedback, IA/nav, search, gestures, **action-first microcopy**, **`SF9` 5-tier motion ladder** (CSS → GSAP/ScrollTrigger/`useGSAP` → static-first diagram → `pixelfx` → HyperFrames seekable) | Khi code form, async/fetch, nav, copy, animation, scroll, VFX hoặc video |
| [`doctrine/native-and-laws.md`](./doctrine/native-and-laws.md) | 53 | **Native, Laws & Minimalism (`NL1–NL4`)** — iOS HIG/Android M3, 6 luật Gestalt (`<= 2` nesting), Hick/Miller/Jakob/Tesler/Serial/Zeigarnik, **`NL4` reuse ladder & anti-convergence** | Khi dựng app mobile native, bố cục mới hoặc cân nhắc tự build custom widget |
| [`doctrine/review-and-qa.md`](./doctrine/review-and-qa.md) | 87 | **Review, Anti-Slop & Blind QA (`RQ1–RQ8`)** — QA checklist, Nielsen 10 heuristics (`0–4`), critique, token/debt audit, handoff, **`RQ7` 9-pass anti-slop redline**, **`RQ8` zero-context Goldfish blind review** | Khi review PR/spec/screen, redline UI hoặc QA trước ship |
| [`doctrine/EVALS.md`](./doctrine/EVALS.md) | 329 | **Adversarial Evals (20 cases)** — format `Must contain` / `Must not` phủ kín `G1–G10`, xung đột chuẩn, anti-slop, GSAP/ScrollTrigger, `pixelfx`, SVG diagram, logo, `ponytail`, và Goldfish blind review | Khi kiểm thử mức tuân thủ của agent sau khi load Doctrine |

## Tóm tắt nhanh (Executive Summary)

| Chỉ số | Giá trị |
| --- | --- |
| Phạm vi đã đọc & chấm điểm đầy đủ | **111 / 111** `SKILL.md` (5.106 dòng · 300 KB) + **34** `commands/*.md` + **2** `EVALS.md` |
| Cấu hình trọng số | **Doctrine & Verifiability cho Coding Agent** (`A` 30% · `V` 25% · `I` 25% · `C` 20% + `Δ`) |
| Phân bổ Tier | **`T0`: 7** · **`T1`: 22** · **`T2`: 41** · **`T3`: 20** · **`T4`: 21** |
| Top 3 skill cao điểm nhất | `critique-color` (**91.1**) · `critique-typography` (**89.7**) · `motion-system` (**88.2**) |
| Cận biên sáng giá (nâng cấp → `T0`) | `fitts-law` (**86.5**, `V=3.75`) · `form-design` (**84.5**, `V=3.45`) · `accessibility-audit` (**69.8**, `I=5.00`, thiếu ngưỡng số WCAG 2.2) |
| Kiểm chứng chéo (semantic vs regex độc lập) | `V1` ↔ số lượng ngưỡng định lượng `r = 0.619` · `A1` ↔ `-human_dep` `r = 0.478` · `Final` ↔ `tech_terms` `r = 0.404` · `Final` ↔ `bytes` `r = 0.301` |

Tương quan `Final` với độ dài file (`bytes`) chỉ ở mức thấp (`r = 0.301`), trong khi tương quan với mật độ ngưỡng đo được (`r = 0.619`) cao gấp đôi — cho thấy bảng xếp hạng phản ánh **tính khả thi và độ kiểm chứng cho agent**, không thiên vị bài viết dài (ví dụ `readable-measure` 2.2 KB xếp **#9**, còn `design-negotiation` 5.6 KB xếp **#105**).

---

## 1. Hệ thống chấm điểm Multi-Level Weighted Axis (L1 → L2 → L3)

### Level 1 — Macro Axes (Tổng = 100%)

| Mã | Trục lớn | Trọng số | Ý nghĩa khi bóc tách Doctrine |
| --- | --- | :---: | --- |
| **A** | **Agent Actionability** | **30%** | Agent có tự thực thi độc lập từ code/prompt/DOM/screenshot mà không cần họp hay tuyển người dùng? |
| **V** | **Verifiability & Objective Gates** | **25%** | Có thể chuyển thành kiểm tra nhị phân, ngưỡng số, lint/CSS/a11y gate hay pass/fail rubric? |
| **I** | **Rendered UI/UX Impact** | **25%** | Mức độ tác động trực tiếp lên giao diện, khả năng sử dụng và phòng lỗi nghiêm trọng trên màn hình thật |
| **C** | **Conflict-Free Composability** | **20%** | Ranh giới phạm vi rõ ràng, nguyên tử hóa thành rule `MUST/SHOULD/AVOID`, ít chồng chéo với skill khác |

### Level 2 — 12 Sub-Axes (thang nguyên `1–5`)

| Macro | Mã | Sub-Axis | Trọng số nội trục | Trọng số toàn cục | Mốc `5` vs `3` vs `1` |
| --- | --- | --- | :---: | :---: | --- |
| **A (30%)** | `A1` | Execution Autonomy | 0.40 | 12.00% | `5` chạy solo từ code/DOM/ảnh · `3` cần input/data/tokens · `1` cần người thật/workshop/họp |
| | `A2` | Directive Specificity | 0.35 | 10.50% | `5` công thức/bảng quyết định/giá trị cụ thể · `3` nguyên tắc rõ · `1` mô tả trừu tượng |
| | `A3` | Output Determinism | 0.25 | 7.50% | `5` schema/format đầu ra bắt buộc (`pass/minor/major`) · `3` dàn ý · `1` lời khuyên mở |
| **V (25%)** | `V1` | Quantitative Thresholds | 0.40 | 10.00% | `5` nhiều ngưỡng cứng (`4.5:1`, `44pt`, `65ch`, `ms`, `rem`) · `3` 1–2 số/mốc tên · `1` định tính |
| | `V2` | Gate / Audit Readiness | 0.35 | 8.75% | `5` biến thẳng thành assert/gate tự động · `3` review bán cấu trúc · `1` cảm tính/dài hạn |
| | `V3` | Failure-Mode & Anti-Pattern | 0.25 | 6.25% | `5` nêu rõ lỗi thường gặp, never-do, severity · `3` lưu ý nhẹ · `1` chỉ happy-path |
| **I (25%)** | `I1` | Core User-Facing Blast Radius | 0.40 | 10.00% | `5` ảnh hưởng hầu hết màn hình/luồng chính · `3` tính năng đặc thù · `1` quy trình nội bộ/career |
| | `I2` | Error & Risk Prevention | 0.30 | 7.50% | `5` chặn lỗi nghiêm trọng/WCAG block/drop-off · `3` giảm ma sát · `1` kể chuyện/thẩm mỹ phụ |
| | `I3` | Cross-Platform / Scale Leverage | 0.30 | 7.50% | `5` nhân rộng qua components/themes/breakpoints/locales · `3` 1 màn hình · `1` 1 artifact đơn lẻ |
| **C (20%)** | `C1` | Scope Boundary Clarity | 0.35 | 7.00% | `5` khai báo rõ "not for / for X use Y / does not cover" · `3` ranh giới mờ · `1` chồng lấn không chặn |
| | `C2` | Atomicity & Rule Extractability | 0.35 | 7.00% | `5` tách gọn thành rule `MUST/SHOULD/AVOID` · `3` phức hợp cần tách · `1` tự sự dàn trải |
| | `C3` | Layer Orthogonality | 0.30 | 6.00% | `5` sở hữu tầng rule duy nhất · `3` cặp create/critique hoặc trùng nhẹ · `1` bị bao trùm/lặp lại |

### Level 3 — Công thức tổng hợp & Modifier `Δ`

```text
A    = 0.40·A1 + 0.35·A2 + 0.25·A3
V    = 0.40·V1 + 0.35·V2 + 0.25·V3
I    = 0.40·I1 + 0.30·I2 + 0.30·I3
C    = 0.35·C1 + 0.35·C2 + 0.30·C3
Base = 20 × (0.30·A + 0.25·V + 0.25·I + 0.20·C)   # miền [20.0, 100.0]
Final = clamp(Base + Δ, 0, 100)
```

Quy tắc Modifier `Δ` (áp dụng đồng nhất trên toàn bộ 111 skills):
- **`EVALS (+2)`**: có file `EVALS.md` kiểm chứng đối kháng kèm trong thư mục skill (`behavioural-analytics`, `qual-quant-triangulation`).
- **`HUMAN_GATE (-3)`**: thực thi *bắt buộc* có người dùng thật, tuyển mẫu, traffic production, workshop, cuộc họp hoặc thẩm quyền tổ chức (`23` skills). Không áp dụng phạt cho skill mà coding agent vẫn tự thực thi được (như `localization-design`, `accessibility-audit`, `information-architecture`) dù phần Best Practices có khuyến nghị kiểm tra thêm với người thật.
- **`THIN_SPEC (-2)`**: file `< 1.500 bytes`, hoặc `< 2.000 bytes` đồng thời `A2 ≤ 2` và `V1 ≤ 1` (`21` skills — gồm `19` file `< 1.500B` và `2` file định tính mỏng `illustration-style`, `prototype-strategy`).

---

## 2. Phân tích danh mục (Portfolio Overview)

### Theo Tier phân loại Doctrine

| Tier | Số skill | Tỷ lệ | Điều kiện | Hướng xử lý khi build Doctrine |
| :---: | :---: | :---: | --- | --- |
| **T0** | 7 | 6.3% | `Final ≥ 82` và `V ≥ 3.8` | Core Gate Doctrine — chuyển thẳng thành `MUST` invariants & automated gates (always-on) |
| **T1** | 22 | 19.8% | `Final ≥ 72` (chưa qua gate T0) | Conditional Doctrine — load theo tác vụ (`form`, `dark-mode`, `i18n`, `motion`, `state`, ...) |
| **T2** | 41 | 36.9% | `58 ≤ Final < 72` | Enrich & Merge — bổ sung ngưỡng số/ARIA/WCAG hoặc gộp cặp trùng trước khi đưa vào doctrine |
| **T3** | 20 | 18.0% | `45 ≤ Final < 58` | Workflow / Reference Only — dùng làm playbook hỗ trợ, không làm rule runtime của coding agent |
| **T4** | 21 | 18.9% | `Final < 45` | Exclude — quy trình tổ chức, workshop, deck, portfolio; giữ trong repo cho designer |

### Theo Tầng kiến trúc Doctrine (`L0`–`L5`)

| Tầng | Số skill | Điểm TB | T0 / T1 | Nội dung sở hữu |
| --- | :---: | :---: | :---: | --- |
| `L0-Foundations` | 14 | 72.8 | 3 / 6 | Token, màu sắc, typography, spacing, grid, dark mode, icon, responsive, i18n/RTL |
| `L1-Perceptual-Laws` | 12 | 69.0 | 1 / 2 | Gestalt (proximity, common region, similarity, figure-ground, continuity, closure), Fitts, Doherty, von Restorff, visual hierarchy |
| `L2-Cognitive-Interaction` | 8 | 59.7 | 0 / 0 | Hick, Miller, Jakob, Tesler, Peak-End, Serial Position, Zeigarnik, interfaces-that-feel |
| `L3-Components-Flows` | 19 | 72.3 | 0 / 9 | Form, navigation, state machine, loading, error, feedback, search, gesture, onboarding, data-viz, IA, UX writing |
| `L4-Verification-Gates` | 17 | 71.2 | 3 / 5 | 7 skill `critique-*`, WCAG/heuristic/QA/token/debt audits & test plans |
| `L5-Discovery-Strategy-Ops` | 41 | 48.2 | 0 / 0 | Research, strategy, prototyping governance, design ops, stakeholder/career toolkit |

### Bảng điểm theo Plugin (xếp giảm dần theo điểm TB)

| Plugin | Skills | TB | A | V | I | C | T0 | T1 | T4 |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `visual-critique` | 7 | **78.2** | 4.33 | 3.61 | 3.89 | 3.69 | 3 | 1 | 0 |
| `interaction-design` | 22 | **69.2** | 3.48 | 2.83 | 3.72 | 3.91 | 1 | 7 | 0 |
| `ui-design` | 19 | **68.6** | 3.21 | 2.79 | 3.92 | 4.03 | 1 | 7 | 0 |
| `design-systems` | 11 | **66.2** | 3.49 | 2.57 | 3.66 | 3.93 | 2 | 1 | 1 |
| `prototyping-testing` | 10 | **62.4** | 3.17 | 2.65 | 3.14 | 3.95 | 0 | 1 | 1 |
| `design-ops` | 9 | **56.2** | 3.02 | 2.39 | 2.98 | 3.13 | 0 | 3 | 3 |
| `design-research` | 14 | **55.0** | 2.97 | 2.32 | 2.44 | 3.59 | 0 | 0 | 3 |
| `designer-toolkit` | 7 | **50.4** | 2.94 | 1.84 | 2.37 | 3.25 | 0 | 1 | 4 |
| `ux-strategy` | 12 | **44.1** | 2.33 | 1.90 | 2.05 | 3.36 | 0 | 1 | 9 |

---

## 3. Mâu thuẫn, lỗ hổng & cụm trùng lặp cần xử lý trước khi viết Doctrine

Đây là các phát hiện đọc trực tiếp từ nội dung `SKILL.md` (không suy đoán từ tên skill):

### A. Mâu thuẫn số liệu trực tiếp (phải chốt 1 nguồn chuẩn)

| Cặp skill | Mâu thuẫn tìm thấy trong file | Đề xuất chốt Doctrine |
| --- | --- | --- |
| `motion-system` vs `animation-principles` | Giới hạn tổng thời lượng chuỗi stagger: **500ms** (`motion-system`) vs **700ms** (`animation-principles`) | Lấy **`motion-system` (500ms)** làm chuẩn token + giữ quy tắc ease-out/ease-in & `will-change`/`transform` từ `animation-principles` |
| `doherty-threshold` vs `loading-states` | `doherty-threshold`: *"never show loading state under 400ms"* vs `loading-states`: dùng skeleton/opacity ở **`100ms–1s`** | Chốt **5 mốc thống nhất**: **`0–100ms`** phản hồi tức thì (no loader) · **`100–400ms`** subtle pending state (no spinner flash) · **`400ms–3s`** skeleton/spinner · **`3–10s`** determinate progress/status · **`>10s`** ETA/background + cancel |
| `naming-convention` vs `icon-system` | Quy ước tên icon: `icon-[name]-[size]` (`naming-convention`) vs `icon-[category]-[name]-[variant]` (`icon-system`); ngoài ra mô tả `naming-convention` hứa có *worked examples* nhưng nội dung file không có | Chốt 1 schema duy nhất: `icon-[category]-[name]-[variant]` kèm ví dụ chuẩn + ESLint/Stylelint rule |

### B. Lỗ hổng đặc tả ở các skill tác động cực cao (`I ≥ 4.0`)

- **`accessibility-audit` (`69.8`, `I=5.00`, `THIN_SPEC -2`)**: chỉ `1.389 bytes`, **không chứa bất kỳ ngưỡng số WCAG 2.2 hay mã criterion nào** (không có `4.5:1`, `3:1`, `24×24px`, `SC 1.4.3`, `SC 2.5.8`). Phải bơm chuẩn định lượng từ `critique-color`, `critique-typography`, `fitts-law` và WCAG 2.2 AA để nâng lên **`T0`**.
- **`fitts-law` (`86.5`, `V=3.75`)**: trượt `T0` đúng `0.05` điểm vì thiếu khoảng cách tối thiểu giữa các target (WCAG 2.5.8). Bổ sung `24×24px` + khoảng hở `≥ 8px` là thăng hạng `T0`.
- **`form-design` (`84.5`, `V=3.45`)**: đã có bảng quyết định `≤5 radio / 6+ select`, blur validation, `aria-describedby` và error summary focusable, nhưng mới có 1 ngưỡng số (`5/6`). Bổ sung rule `autocomplete`, timeout/autosave, độ dài label và đối chiếu WCAG 3.3.x để thăng hạng `T0`.
- **Nền tảng `L0` bị `THIN_SPEC`**: `spacing-system` (`1.416B`), `icon-system` (`1.130B`), `theming-system` (`1.419B`), `naming-convention` (`1.233B`), `design-token` (`1.554B`, chưa có W3C DTCG JSON/CSS vars), `component-spec` (`1.344B`). Nên bổ sung ngưỡng định lượng, ví dụ code CSS/token và anti-patterns khi bóc tách.
- **Lỗ hổng Eval harness**: chỉ **2 / 111** skills có `EVALS.md` (`behavioural-analytics`, `qual-quant-triangulation`). Cả 7 skill `T0` hiện **chưa có** file eval kiểm tra bẫy!
- **Lỗi đồng bộ Upstream**:
  - `ui-design` commands `responsive-audit` và `type-system` trỏ tới **cùng 5 skill giống hệt nhau**, và bỏ sót `readable-measure` (**`T0 #9, 83.2`**).
  - Các command của `design-systems` gọi `documentation-template` (**`T4, 43.3`**) thay vì `motion-system` (`T0`), `localization-design` (`T0`), `icon-system` (`T1`).
  - Dòng 194 của Upstream README ghi *"all 107 skills"* (thực tế là **111 skills**).

### C. Bản đồ gộp/loại trùng lặp (Deduplication Map)

| Cụm trùng lặp | Cách gộp khi viết Doctrine |
| --- | --- |
| `critique-composition` ↔ 5 Gestalt laws (`proximity`, `similarity`, `figure-ground`, `continuity`, `closure`) + `spacing-system` | Tách luật Gestalt vào `L1`; chỉ giữ balance & macro/micro whitespace trong `critique-composition` |
| `color-system` ↔ `critique-color` · `typography-scale` ↔ `critique-typography` · `visual-hierarchy` ↔ `critique-visual-hierarchy` | Gộp thành cặp **Spec + Gate** cho từng miền (tránh 2 nguồn ngưỡng tương phản/line-height lệch nhau) |
| `documentation-template` ↔ `component-spec` + `pattern-library` | Bỏ `documentation-template`, nhúng khung tài liệu thẳng vào `component-spec` & `pattern-library` |
| `design-review-process` ↔ `handoff-spec` (Gate 3) + `design-qa-checklist` (Gate 4) | Bỏ phần lặp Gate 3/4, chỉ dùng `handoff-spec` và `design-qa-checklist` làm artifact chuẩn |
| `content-strategy` ↔ `information-architecture` | Khử trùng mục *Content Model* (đặt quyền sở hữu ở `information-architecture`) |
| `business-design` ↔ `competitive-analysis` · `presentation-deck` ↔ `case-study` | Tầng `L5` loại khỏi coding doctrine; giữ chú thích chéo nếu dùng cho thiết kế sản phẩm |
| `interfaces-that-feel` ↔ `motion-system`, `error-handling-ux`, `loading-states`, `onboarding-design` | Giải tán: rút copy-tone & timing pause `300–600ms` nhập về `ux-writing` / `error-handling-ux` / `motion-system` |

---

## 4. Kiến trúc UI/UX Agent Doctrine v2 (First-Principles — Đã triển khai)

Bộ doctrine đã được nâng cấp lên **v2 First-Principles** (**925 dòng tổng cộng** — 596 dòng rules/abstractions + 329 dòng evals), tập trung nêu rõ **WHY gốc** và **7 trừu tượng hóa phổ quát** thay vì chỉ liệt kê checklist rời rạc:

1. **[`DOCTRINE.md`](./DOCTRINE.md) (Always-on · `MUST` + First Principles · 243 dòng)** — chắt lọc từ **7 skill `T0`** + **3 skill nâng cấp** (`fitts-law`, `form-design`, `accessibility-audit` + WCAG 2.2 AA), bổ sung **§0.1 (7 trừu tượng hóa phổ quát & root WHY)**, **§0.2 Pre-Edit Gate** (`5-line Direction`, `Template Test`, `9-pass causal order`), **7 hằng số chuẩn hóa** (khử cả xung đột hairline vs interactive border, weight `400/500/600`, UI ease-out vs tactile spring, sentence case vs diagram arrow tags), output schema (`blocker/major/minor/pass`), checklist *Never Do*, và bảng attribution 11 repo (1 base + 10 bổ sung).
2. **`doctrine/*.md` (Task-scoped · `SHOULD` / chuyên sâu):**
   - [`doctrine/foundations.md`](./doctrine/foundations.md) (`F1–F8`, 117 dòng) — bổ sung neutral ramps `Graphite/Warm/Ink`, nested radius `r_inner = max(4px, r_outer - pad)`, `400/500/600` type & `tabular-nums`, line-icon alignment, **`F7` Brand Marks & Logo Craft**, và **`F8` Editorial Diagrams & Accessible SVG Contract**.
   - [`doctrine/state-and-flows.md`](./doctrine/state-and-flows.md) (`SF1–SF9`, 96 dòng) — bổ sung **`SF8` Action-First Microcopy** (front-loaded, concrete baselines, hype-free) và **`SF9` Unified 5-Tier Motion Ladder** (CSS micro-UI → GSAP timelines/`quickTo`/ScrollTrigger/`useGSAP`/`matchMedia` → static-first diagram 4 modes → `pixelfx` wind-up/hit-stop/seeded RNG → HyperFrames seekable/`frame.md`).
   - [`doctrine/native-and-laws.md`](./doctrine/native-and-laws.md) (`NL1–NL4`, 53 dòng) — gắn 6 luật Gestalt với *Attention Conservation*, bổ sung **`NL4` Minimum-Complete-Change Reuse Ladder & Anti-Convergence**.
   - [`doctrine/review-and-qa.md`](./doctrine/review-and-qa.md) (`RQ1–RQ8`, 87 dòng) — bổ sung **`RQ7` Anti-Slop Audit & 9-Pass Causal Redline** (kèm honest triage Heavy/Light/No slop) và **`RQ8` Zero-Context Goldfish Blind Review**.
3. **[`doctrine/EVALS.md`](./doctrine/EVALS.md) (20 adversarial trap cases · 329 dòng)** — phủ kín `G1–G10`, các xung đột chuẩn hóa, gradient/emoji slop, shouty typography/copy, `transition-all`/delay chain/leaky ScrollTrigger, weightless/unseeded VFX, over-dense/no-JS-broken SVG diagram, `<text>` gradient logo, overbuilt 335-line date picker, và blind review / no-slop restraint.
4. **Thứ tự ưu tiên khi xảy ra xung đột (Precedence Order):**
   `P0 Safety/WCAG 2.2 AA & Static-First` > `P1 Tokens, Geometry & Logical CSS` > `P2 Perceptual, Optical & Motor Physics` > `P3 Cognitive Ergonomics & Deletion First` > `P4 Flows, Idioms & Craft Defaults` > `P5 Aesthetic Taste`.
5. **10 repo tham chiếu bổ sung cho v2 (ghi plain text theo quy chuẩn safety check của repo):**
   - **Taste & Brand:** `github.com/heydamir/unslop` (**CC BY 4.0** — Damir Sokolovsky / `@heydamir`, giữ nguyên attribution theo giấy phép) · `github.com/kaankiziltug/logo-design-skill`
   - **Motion & FX:** `github.com/greensock/gsap-skills` (MIT) · `github.com/patch-gg/pixelfx` (MIT)
   - **Visual Output & Seekable Time:** `github.com/heygen-com/hyperframes` (Apache 2.0) · `github.com/cathrynlavery/diagram-design` (MIT)
   - **Workflow & Discipline:** `github.com/DietrichGebert/ponytail` · `github.com/google/elephant-goldfish-model` (Apache 2.0)
   - **Agent & Scope Note:** `github.com/ayghri/i-have-adhd` (MIT) · `github.com/Panniantong/Agent-Reach` (*ngoài phạm vi runtime UI doctrine — chỉ là CLI nghiên cứu web*)
6. **Backlog mở rộng (`T2` còn lại):** `responsive-design`, `component-spec`, `data-visualization`, `user-flow-diagram`, `wireframe-spec`, `onboarding-design`, `micro-interaction-spec`, `conversational-ux`, `critique-brand-consistency`.

---

## 5. Bảng điểm đầy đủ 111 Skills (Multi-Level Weighted Axis)

| # | Tier | Final | Base | Δ | A | V | I | C | Layer | Plugin | Skill | Rule cốt lõi bóc tách được | Modifier | Overlap / Ghi chú gộp |
| ---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | --- | --- | --- | --- | --- |
| 1 | **T0** | **91.1** | 91.1 | 0 | 4.65 | 5.00 | 4.40 | 4.05 | `L4` | `visual-critique` | [`critique-color`](./visual-critique/skills/critique-color/SKILL.md) | Audit rendered color for 4.5:1/3:1 WCAG contrast, token coherence, non-color-only semantics, CVD, and forced-colors as pass/minor/major. | — | Paired create/critique with color-system; overlaps critique-typography (contrast) and critique-brand-consistency (hex tokens); product-wide audit in accessibility-audit |
| 2 | **T0** | **89.7** | 89.7 | 0 | 4.65 | 5.00 | 4.40 | 3.70 | `L4` | `visual-critique` | [`critique-typography`](./visual-critique/skills/critique-typography/SKILL.md) | Audit type scale steps (>=1.25x), 16px/14px minima, leading, 45-75ch measure, WCAG contrast, consistency, and tokens as pass/minor/major. | — | Paired create/critique with typography-scale; overlaps readable-measure (45-75ch), critique-color (WCAG contrast), and critique-brand-consistency (tokens) |
| 3 | **T0** | **88.2** | 88.2 | 0 | 4.75 | 4.40 | 4.30 | 4.05 | `L0` | `design-systems` | [`motion-system`](./design-systems/skills/motion-system/SKILL.md) | Define 4–6 duration tokens, semantic easing curves, 30–50ms stagger capped at 500ms, and global reduced-motion overrides. | — | Significant overlap with animation-principles — reconcile sequence cap (500ms here vs 700ms there) and duration tiers. |
| 4 | **T0** | **86.5** | 86.5 | 0 | 4.65 | 3.85 | 4.40 | 4.35 | `L4` | `visual-critique` | [`critique-affordance`](./visual-critique/skills/critique-affordance/SKILL.md) | Audit clickability, 44x44px targets, six interactive states, single dominant CTA, and discoverable actions as pass/minor/major issues. | — | Minor overlaps with responsive-design (44px target), law-of-similarity (interactive cues), and visual-hierarchy/von-restorff-effect (single CTA); defers sizing to fitts-law |
| 5 | **T1** | **86.5** | 86.5 | 0 | 4.50 | 3.75 | 4.40 | 4.70 | `L1` | `interaction-design` | [`fitts-law`](./interaction-design/skills/fitts-law/SKILL.md) | Size touch targets at least 44pt/48dp (24px pointer) via padding, place actions near content, exploit screen edges. | — | Minor overlap with icon-system on 44×44px touch target floor. |
| 6 | **T0** | **86.2** | 86.2 | 0 | 4.10 | 4.40 | 4.40 | 4.40 | `L1` | `interaction-design` | [`doherty-threshold`](./interaction-design/skills/doherty-threshold/SKILL.md) | Keep interactions under 400ms, acknowledge presses within 100ms, avoid sub-400ms spinners, and show indicators or progress beyond. | — | Paired with loading-states (shared latency tiers, skeletons, optimistic UI); reconcile spinner start boundary (100ms in loading-states vs 400ms here). |
| 7 | **T0** | **86.0** | 86.0 | 0 | 4.10 | 4.25 | 4.60 | 4.30 | `L0` | `design-systems` | [`localization-design`](./design-systems/skills/localization-design/SKILL.md) | Use logical CSS properties, flexible containers, RTL mirroring rules, non-Latin typography, and Intl formatting for multi-locale UI. | — | — |
| 8 | **T1** | **84.5** | 84.5 | 0 | 4.50 | 3.45 | 4.30 | 4.70 | `L3` | `interaction-design` | [`form-design`](./interaction-design/skills/form-design/SKILL.md) | Use single-column forms, persistent top-aligned labels, matched input types, blur validation, inline/summary errors, autosave, and ARIA wiring. | — | Minor overlap with error-handling-ux on inline validation/error copy and teslers-law on smart defaults. |
| 9 | **T0** | **83.2** | 83.2 | 0 | 3.90 | 4.50 | 3.70 | 4.70 | `L0` | `ui-design` | [`readable-measure`](./ui-design/skills/readable-measure/SKILL.md) | Constrain body copy line length to 45-75 characters (ideal 66, max-width: 65ch) across breakpoints and typefaces. | — | Minor overlap with 1 line in typography-scale (45-75 chars) and critique-typography Readability check |
| 10 | **T1** | **79.9** | 79.9 | 0 | 4.40 | 2.80 | 4.70 | 4.00 | `L3` | `interaction-design` | [`state-machine`](./interaction-design/skills/state-machine/SKILL.md) | Model UI as states, events, transitions, guards, and actions to eliminate impossible states and dead ends. | — | Minor overlap with component-spec (component state inventory); pairs cleanly as behavioral verification model. |
| 11 | **T1** | **79.5** | 79.5 | 0 | 3.85 | 3.25 | 4.60 | 4.30 | `L3` | `ui-design` | [`platform-conventions`](./ui-design/skills/platform-conventions/SKILL.md) | Match iOS HIG and Android M3 navigation, controls, back gestures, and Dynamic Type/SP scaling on native apps. | — | Distinct native OS scope; delegates breakpoints to responsive-design and competitor norms to jakobs-law (interaction-design) |
| 12 | **T1** | **79.2** | 79.2 | 0 | 4.05 | 3.35 | 4.70 | 3.65 | `L4` | `design-ops` | [`design-qa-checklist`](./design-ops/skills/design-qa-checklist/SKILL.md) | Verify builds against specs across tokens, layout, states, 44px targets, real content, WCAG AA, and devices. | — | pairs cleanly with handoff-spec; overlaps design-review-process Gate 4 |
| 13 | **T1** | **79.1** | 79.1 | 0 | 4.05 | 3.60 | 4.40 | 3.70 | `L4` | `prototyping-testing` | [`heuristic-evaluation`](./prototyping-testing/skills/heuristic-evaluation/SKILL.md) | Audit screens solo as novice and expert against Nielsen's 10 heuristics, reporting severity 0–4 and fixes. | — | Demarcated from design-critique (design-ops); umbrella audit spanning cognitive/interaction principles (visibility, recognition, error prevention/recovery). |
| 14 | **T1** | **78.5** | 78.5 | 0 | 3.90 | 3.65 | 4.40 | 3.70 | `L0` | `ui-design` | [`typography-scale`](./ui-design/skills/typography-scale/SKILL.md) | Build a modular ratio type scale with 16px minimum body, 400-700 weights, and 1.2/1.5/1.75 line heights. | — | Paired create/critique with critique-typography; minor leak into readable-measure (45-75 chars) and responsive-design |
| 15 | **T1** | **77.8** | 77.8 | 0 | 3.55 | 3.65 | 4.40 | 4.05 | `L3` | `interaction-design` | [`loading-states`](./interaction-design/skills/loading-states/SKILL.md) | Never show blank screens; match skeletons/spinners/progress to wait tiers (100ms/1s/10s), avoid layout shifts, rollback failed optimistic UI. | — | Paired with doherty-threshold — reconcile 100ms-400ms indicator threshold (100ms-1s here vs 'never under 400ms' in doherty-threshold). |
| 16 | **T1** | **77.8** | 77.8 | 0 | 3.35 | 3.60 | 4.70 | 4.05 | `L3` | `ux-strategy` | [`information-architecture`](./ux-strategy/skills/information-architecture/SKILL.md) | Keep primary IA within 3 levels and 3 clicks, separating nav tiers, flagging orphans and dead ends. | — | Duplicates Content Model subsection of content-strategy (merge/dedupe); pairs with navigation-patterns (interaction-design), card-sort-analysis (design-research), and click-test-plan. |
| 17 | **T1** | **77.2** | 77.2 | 0 | 3.50 | 3.75 | 4.00 | 4.35 | `L0` | `ui-design` | [`dark-mode-design`](./ui-design/skills/dark-mode-design/SKILL.md) | Translate light palettes using lighter elevation surfaces, 10-20% desaturated hues, off-white #E0E0E0 text, 4.5:1 contrast, and prefers-color-scheme. | — | Extends color-system; minor dark-mode caveats also appear in law-of-figure-ground, law-of-common-region, law-of-closure |
| 18 | **T1** | **76.8** | 76.8 | 0 | 3.75 | 3.25 | 4.40 | 4.00 | `L3` | `interaction-design` | [`navigation-patterns`](./interaction-design/skills/navigation-patterns/SKILL.md) | Match global/local nav to destination count (3–5 mobile, 4–7 desktop), avoid desktop hamburgers, mark active states non-color-only. | — | Light overlap with hicks-law (7-item limit), jakobs-law (placement conventions), and serial-position-effect (order). |
| 19 | **T1** | **76.7** | 76.7 | 0 | 4.00 | 3.25 | 4.60 | 3.35 | `L4` | `design-ops` | [`design-debt-audit`](./design-ops/skills/design-debt-audit/SKILL.md) | Inventory five design debt categories and prioritize fixes by Severity times Frequency divided by Effort. | — | umbrella touching design-token-audit, external accessibility-audit, and design-review-process |
| 20 | **T1** | **76.2** | 76.2 | 0 | 3.15 | 3.50 | 5.00 | 3.70 | `L0` | `ui-design` | [`color-system`](./ui-design/skills/color-system/SKILL.md) | Build tonal brand, neutral, and semantic palettes meeting 4.5:1 text and 3:1 UI contrast without color-alone cues. | — | Paired create/critique with critique-color; delegates dark mode to dark-mode-design, chart ramps to data-visualization, multi-brand tokens to theming-system |
| 21 | **T1** | **75.9** | 75.9 | 0 | 4.30 | 3.25 | 3.80 | 3.70 | `L4` | `visual-critique` | [`critique-visual-hierarchy`](./visual-critique/skills/critique-visual-hierarchy/SKILL.md) | Audit entry point, F/Z eye flow, >=1.5x weight distribution, and singular emphasis zone, rating each pass/minor/major. | — | Paired create/critique with visual-hierarchy; overlaps von-restorff-effect (single emphasis zone) and critique-affordance (buried CTA) |
| 22 | **T1** | **74.8** | 74.8 | 0 | 4.05 | 2.45 | 4.70 | 3.70 | `L3` | `interaction-design` | [`error-handling-ux`](./interaction-design/skills/error-handling-ux/SKILL.md) | Prevent, detect, clearly explain what/why/next without blaming users, preserve input, offer retry/undo, and log errors across flows. | — | Paired with form-design (form validation/inline+summary) and feedback-patterns (error persistence/undo); copy tone echoed in interfaces-that-feel. |
| 23 | **T1** | **74.3** | 74.3 | 0 | 4.05 | 2.55 | 4.30 | 3.95 | `L4` | `designer-toolkit` | [`design-token-audit`](./designer-toolkit/skills/design-token-audit/SKILL.md) | Map code and design values to tokens, flag hardcoded or deprecated drift, and recommend lint automation. | — | — |
| 24 | **T1** | **73.3** | 75.3 | -2 | 3.40 | 3.50 | 4.00 | 4.35 | `L0` | `design-systems` | [`icon-system`](./design-systems/skills/icon-system/SKILL.md) | Standardize icons on a 24x24px grid with tiered sizes, semantic naming, ARIA/aria-hidden labels, and 44x44px touch targets. | THIN_SPEC(-2) | Minor overlap with naming-convention (asset prefix) and fitts-law (44px touch target). |
| 25 | **T1** | **73.3** | 73.3 | 0 | 4.05 | 2.20 | 4.40 | 4.00 | `L3` | `design-ops` | [`handoff-spec`](./design-ops/skills/handoff-spec/SKILL.md) | Specify visual tokens, interaction states, motion timing, keyboard and ARIA, localization, assets, and edge cases. | — | pairs cleanly with design-qa-checklist; overlaps design-review-process Gate 3 |
| 26 | **T1** | **72.6** | 72.6 | 0 | 3.55 | 2.90 | 4.40 | 3.70 | `L0` | `ui-design` | [`layout-grid`](./ui-design/skills/layout-grid/SKILL.md) | Align pages to 4/8/12 responsive columns with consistent gutters, margins, and breakpoints from 375px to 1440px. | — | Overlaps responsive-design (breakpoints, fluid/adaptive, column drop) and spacing-system (margins, gutters, baseline) |
| 27 | **T1** | **72.5** | 72.5 | 0 | 3.75 | 3.25 | 3.30 | 4.30 | `L3` | `interaction-design` | [`search-ux`](./interaction-design/skills/search-ux/SKILL.md) | Provide scoped placeholders, 2–3 char autocomplete (5–8 items), nav matches, highlighted results, removable filters, tolerant zero-results states. | — | — |
| 28 | **T1** | **72.0** | 74.0 | -2 | 3.55 | 3.25 | 4.10 | 4.00 | `L0` | `ui-design` | [`spacing-system`](./ui-design/skills/spacing-system/SKILL.md) | Apply spacing exclusively from a 4px/8px-based scale (2-64px) across inset, stack, inline, gap, and density modes. | THIN_SPEC(-2) | Minor overlap with layout-grid (page margins/gutters) and law-of-proximity (4-32px scale) |
| 29 | **T1** | **72.0** | 72.0 | 0 | 3.65 | 2.85 | 3.70 | 4.35 | `L1` | `ui-design` | [`law-of-common-region`](./ui-design/skills/law-of-common-region/SKILL.md) | Use proximity before containment; choose the weakest container, cap nesting at two levels, and avoid redundant borders. | — | Pairs with law-of-proximity and law-of-closure; summarized inside critique-composition |
| 30 | **T2** | **71.9** | 71.9 | 0 | 4.40 | 2.20 | 3.70 | 4.00 | `L3` | `prototyping-testing` | [`user-flow-diagram`](./prototyping-testing/skills/user-flow-diagram/SKILL.md) | Map one goal per flow using standard nodes, labeled triggers, decision branches, error recovery, and async states. | — | Demarcated from journey-map (design-research); adjacent to information-architecture (sitemap vs paths) and service-blueprint (backend system nodes). |
| 31 | **T2** | **71.4** | 71.4 | 0 | 3.30 | 2.45 | 4.40 | 4.35 | `L1` | `ui-design` | [`law-of-figure-ground`](./ui-design/skills/law-of-figure-ground/SKILL.md) | Separate actionable foreground layers from receding backgrounds using elevation, modal scrims, contrast, and text-on-image separation layers. | — | Minor dark-mode elevation overlap with dark-mode-design; summarized inside critique-composition |
| 32 | **T2** | **71.4** | 71.4 | 0 | 3.30 | 2.45 | 4.40 | 4.35 | `L1` | `ui-design` | [`law-of-similarity`](./ui-design/skills/law-of-similarity/SKILL.md) | Assign identical visual attributes to same-role elements and pair color with shape or size for redundant coding. | — | Minor overlaps with critique-affordance (interactive signaling), data-visualization (series coding), and critique-composition (Gestalt check) |
| 33 | **T2** | **71.0** | 71.0 | 0 | 3.55 | 2.60 | 4.10 | 4.05 | `L3` | `interaction-design` | [`feedback-patterns`](./interaction-design/skills/feedback-patterns/SKILL.md) | Acknowledge every action closest to source; match intensity to importance, auto-dismiss toasts 3–5s, persist errors, avoid color-only. | — | Minor overlap with loading-states (progress/activity), error-handling-ux (error persistence), and doherty-threshold (immediate button response). |
| 34 | **T2** | **71.0** | 69.0 | +2 | 3.60 | 2.45 | 3.30 | 4.65 | `L5` | `design-research` | [`behavioural-analytics`](./design-research/skills/behavioural-analytics/SKILL.md) | Audit event definitions, denominators, step enforceability, releases, and platform splits before reading shapes or writing falsifiable hypotheses. | EVALS(+2) | — |
| 35 | **T2** | **70.9** | 70.9 | 0 | 3.90 | 3.40 | 3.10 | 3.75 | `L1` | `interaction-design` | [`animation-principles`](./interaction-design/skills/animation-principles/SKILL.md) | Match easing to direction, keep UI animations under 400ms, stagger 30–50ms under 700ms, animate transform, honor reduced-motion. | — | Largely redundant with motion-system; conflicts on sequence cap (700ms vs 500ms) and lacks bezier curves/root reduced-motion pattern. |
| 36 | **T2** | **70.8** | 70.8 | 0 | 3.90 | 2.85 | 3.70 | 3.65 | `L4` | `visual-critique` | [`critique-information-density`](./visual-critique/skills/critique-information-density/SKILL.md) | Audit cognitive load, content priority, F/Z scanning, and progressive disclosure on dense screens, rating each pass/minor/major. | — | Minor F/Z scan overlap with visual-hierarchy and critique-visual-hierarchy; defers choice-count law to hicks-law (interaction-design) |
| 37 | **T2** | **70.7** | 70.7 | 0 | 3.60 | 3.45 | 2.60 | 4.70 | `L5` | `prototyping-testing` | [`concept-selection`](./prototyping-testing/skills/concept-selection/SKILL.md) | Fix falsifiable threshold and trade-off criteria before comparing equal-fidelity concepts; never graft losers, log rejections. | — | Paired sequentially with parallel-concepts; feeds design-rationale (designer-toolkit); demarcated from opportunity-framework and a-b-test-design. |
| 38 | **T2** | **70.5** | 70.5 | 0 | 2.90 | 3.25 | 4.70 | 3.35 | `L0` | `ui-design` | [`responsive-design`](./ui-design/skills/responsive-design/SKILL.md) | Adapt layouts across 375-1440px+ breakpoints using mobile-first reflow, 44px touch targets, keyboard focus, and responsive media. | — | Overlaps layout-grid (breakpoints/column drop), typography-scale (fluid type), and critique-affordance (44px touch target) |
| 39 | **T2** | **70.3** | 70.3 | 0 | 3.15 | 3.25 | 3.60 | 4.30 | `L3` | `interaction-design` | [`gesture-patterns`](./interaction-design/skills/gesture-patterns/SKILL.md) | Pair gestures with visible affordances, non-gesture alternatives, 10–15px activation, 500ms long-press, direction locks, undo, and reduced-motion. | — | — |
| 40 | **T2** | **70.3** | 70.3 | 0 | 3.40 | 2.35 | 4.40 | 4.05 | `L0` | `design-systems` | [`design-token`](./design-systems/skills/design-token/SKILL.md) | Organize visual values into global, semantic alias, and component tokens; never reference raw values inside components. | — | Merge/align naming pattern with naming-convention; pairs with theming-system (Layer 2 overrides) and motion-system (motion tokens). |
| 41 | **T2** | **70.1** | 70.1 | 0 | 3.55 | 2.20 | 4.40 | 3.95 | `L3` | `designer-toolkit` | [`ux-writing`](./designer-toolkit/skills/ux-writing/SKILL.md) | Write clear, localized UI copy with specific verb CTAs, actionable errors, guiding empty states, and undo confirmations. | — | — |
| 42 | **T2** | **69.8** | 71.8 | -2 | 3.30 | 2.20 | 5.00 | 4.00 | `L4` | `design-systems` | [`accessibility-audit`](./design-systems/skills/accessibility-audit/SKILL.md) | Audit static and interactive UI states against WCAG 2.2 POUR principles, assigning four-tier severity and code remediations. | THIN_SPEC(-2) | Minor overlap with scattered non-color-only/label/44px checks in form-design, navigation-patterns, feedback-patterns, icon-system, fitts-law. |
| 43 | **T2** | **69.7** | 69.7 | 0 | 4.30 | 2.85 | 3.50 | 3.05 | `L4` | `visual-critique` | [`critique-composition`](./visual-critique/skills/critique-composition/SKILL.md) | Audit balance, macro/micro whitespace, spacing rhythm, and five Gestalt principles on rendered screens, rating each pass/minor/major. | — | Aggregates law-of-proximity, law-of-similarity, law-of-figure-ground, law-of-continuity, law-of-closure, and spacing-system rhythm; only balance/macro whitespace is unique |
| 44 | **T2** | **69.5** | 67.5 | +2 | 3.35 | 2.45 | 3.30 | 4.65 | `L5` | `design-research` | [`qual-quant-triangulation`](./design-research/skills/qual-quant-triangulation/SKILL.md) | Assign each question to its valid source, trust revealed behavior over stated intent, and specify falsification criteria. | EVALS(+2) | — |
| 45 | **T2** | **69.4** | 69.4 | 0 | 3.30 | 2.35 | 4.10 | 4.35 | `L1` | `ui-design` | [`law-of-proximity`](./ui-design/skills/law-of-proximity/SKILL.md) | Make within-group spacing smaller than between-group spacing on a consistent scale so relationships read without borders. | — | Complements law-of-common-region and law-of-similarity; minor scale overlap with spacing-system; summarized in critique-composition |
| 46 | **T2** | **68.8** | 71.8 | -3 | 2.60 | 3.00 | 5.00 | 4.05 | `L4` | `prototyping-testing` | [`accessibility-test-plan`](./prototyping-testing/skills/accessibility-test-plan/SKILL.md) | Combine CI automated checks with keyboard, 200%/400% zoom, contrast, reduced-motion, AT, and disability user testing. | HUMAN_GATE(-3) | Pair with accessibility-audit (design-systems) — audit handles solo design/code checks, this handles AT test matrix and disability user testing. |
| 47 | **T2** | **68.2** | 68.2 | 0 | 3.35 | 3.15 | 3.30 | 3.95 | `L3` | `interaction-design` | [`conversational-ux`](./interaction-design/skills/conversational-ux/SKILL.md) | Design voice/chat turns with constrained prompts, escalating non-repeating reprompts, confirmation matched to risk, and clear human exits. | — | — |
| 48 | **T2** | **68.2** | 68.2 | 0 | 3.40 | 2.60 | 4.00 | 3.70 | `L3` | `prototyping-testing` | [`wireframe-spec`](./prototyping-testing/skills/wireframe-spec/SKILL.md) | Specify grayscale screen structures with real labels, H1–H3/content bounds, behavior notes, breakpoints, and four UI states. | — | Overlaps fidelity taxonomy with prototype-strategy; demarcated from layout-grid (ui-design); consumes content-strategy inputs. |
| 49 | **T2** | **67.7** | 67.7 | 0 | 3.75 | 2.85 | 2.70 | 4.35 | `L5` | `prototyping-testing` | [`parallel-concepts`](./prototyping-testing/skills/parallel-concepts/SKILL.md) | Generate equal-fidelity concepts differing on behavior (sequence, unit, labor, entry, commitment), not just visuals. | — | Paired sequentially with concept-selection; demarcated from opportunity-framework (ux-strategy). |
| 50 | **T2** | **67.2** | 70.2 | -3 | 3.30 | 4.05 | 2.60 | 4.30 | `L5` | `design-research` | [`survey-design`](./design-research/skills/survey-design/SKILL.md) | Order behavioral questions before attitudinal ones, avoid biased wording, use labeled midpoint scales, and report full distributions. | HUMAN_GATE(-3) | — |
| 51 | **T2** | **67.2** | 69.2 | -2 | 3.65 | 2.10 | 4.40 | 3.70 | `L3` | `design-systems` | [`component-spec`](./design-systems/skills/component-spec/SKILL.md) | Specify each library component with overview, anatomy, variants, props API, states, behavior, accessibility, and usage guidelines. | THIN_SPEC(-2) | Pair/dedupe with documentation-template (duplicates Component Docs fields) and state-machine (state/transition depth). |
| 52 | **T2** | **66.4** | 66.4 | 0 | 2.90 | 2.75 | 4.10 | 3.70 | `L1` | `ui-design` | [`visual-hierarchy`](./ui-design/skills/visual-hierarchy/SKILL.md) | Separate primary-to-quaternary levels via 1.5x+ size, weight, contrast, spacing, and position, allowing one primary action per view. | — | Paired create/critique with critique-visual-hierarchy; overlaps von-restorff-effect (one primary action) and critique-information-density (F/Z scan) |
| 53 | **T2** | **65.5** | 65.5 | 0 | 2.90 | 2.45 | 3.70 | 4.35 | `L1` | `ui-design` | [`von-restorff-effect`](./ui-design/skills/von-restorff-effect/SKILL.md) | Visually isolate only one meaningful element per view against uniform peers using non-color-only cues across all states. | — | Specializes single-element emphasis from visual-hierarchy and critique-visual-hierarchy; minor overlap with critique-affordance CTA clarity |
| 54 | **T2** | **65.2** | 65.2 | 0 | 3.60 | 3.65 | 2.20 | 3.60 | `L5` | `design-research` | [`research-repository`](./design-research/skills/research-repository/SKILL.md) | Store atomic, past-tense insights with controlled plural lowercase tags (5–8 max), confidence ratings, and weekly/quarterly upkeep. | — | — |
| 55 | **T2** | **64.5** | 64.5 | 0 | 3.15 | 2.25 | 3.40 | 4.35 | `L2` | `interaction-design` | [`serial-position-effect`](./interaction-design/skills/serial-position-effect/SKILL.md) | Place critical items first or last in sequences; rescue middle-zone items via visual distinction and end summaries. | — | Light overlap with peak-end-rule (end weighting), millers-law (chunking), and navigation-patterns (nav item placement). |
| 56 | **T2** | **64.3** | 64.3 | 0 | 2.90 | 2.35 | 3.60 | 4.30 | `L3` | `ui-design` | [`data-visualization`](./ui-design/skills/data-visualization/SKILL.md) | Match chart type to data relationship, start bar y-axes at zero, and encode series beyond color alone. | — | Color ramp delegated to color-system; minor series-coding overlap with law-of-similarity |
| 57 | **T2** | **64.0** | 64.0 | 0 | 3.15 | 2.65 | 3.70 | 3.35 | `L2` | `interaction-design` | [`hicks-law`](./interaction-design/skills/hicks-law/SKILL.md) | Reduce simultaneous choices through grouping, smart defaults, and progressive disclosure without hiding frequent actions or reducing clarity. | — | Overlaps millers-law (grouping/forms/pricing), navigation-patterns (nav item cap), and search-ux (5-8 suggestions citation). |
| 58 | **T2** | **64.0** | 64.0 | 0 | 3.15 | 2.65 | 3.70 | 3.35 | `L2` | `interaction-design` | [`millers-law`](./interaction-design/skills/millers-law/SKILL.md) | Chunk content into meaningful groups (~4±1) using headings, whitespace, and formatting rather than rigid seven-item caps. | — | Overlaps hicks-law (grouping/forms/pricing) and serial-position-effect (chunking shrinks middle valley). |
| 59 | **T2** | **63.8** | 63.8 | 0 | 3.85 | 2.45 | 3.00 | 3.35 | `L4` | `visual-critique` | [`critique-brand-consistency`](./visual-critique/skills/critique-brand-consistency/SKILL.md) | Audit a screen against existing mood.md, voice.md, and tokens.md files, flagging divergences as pass/minor/major without inventing rules. | — | Token Compliance overlaps critique-color and critique-typography; distinct mood/voice checks; defers style creation to illustration-style |
| 60 | **T2** | **63.8** | 63.8 | 0 | 3.65 | 2.35 | 2.80 | 4.05 | `L3` | `interaction-design` | [`micro-interaction-spec`](./interaction-design/skills/micro-interaction-spec/SKILL.md) | Specify single interactions via trigger, rules, multi-channel feedback, loops/modes, 100–500ms duration/easing, accessibility, and reduced-motion support. | — | Minor overlap with animation-principles/motion-system on duration/easing/reduced-motion and feedback-patterns on channels. |
| 61 | **T2** | **63.3** | 65.3 | -2 | 3.40 | 2.55 | 3.20 | 4.05 | `L0` | `design-systems` | [`naming-convention`](./design-systems/skills/naming-convention/SKILL.md) | Apply predictable, purpose-based naming patterns across components, tokens, files, code identifiers, and assets; enforce via automated linting. | THIN_SPEC(-2) | Overlaps token pattern in design-token and icon pattern in icon-system; note inconsistent asset pattern (icon-[name]-[size] vs icon-system's icon-[category]-[name]-[variant]). |
| 62 | **T2** | **63.1** | 63.1 | 0 | 2.90 | 2.25 | 3.70 | 4.00 | `L1` | `ui-design` | [`law-of-continuity`](./ui-design/skills/law-of-continuity/SKILL.md) | Align sequential elements along unbroken vertical or directional axes, using deliberate breaks or indents to signal transitions. | — | Minor reading-flow overlap with visual-hierarchy; summarized inside critique-composition |
| 63 | **T2** | **62.4** | 62.4 | 0 | 3.15 | 2.50 | 3.00 | 4.00 | `L2` | `interaction-design` | [`zeigarnik-effect`](./interaction-design/skills/zeigarnik-effect/SKILL.md) | Surface at most 1–2 genuine open loops with autosave, exact resumption context, and clear completion paths. | — | Light overlap with onboarding-design (checklists/re-entry) and peak-end-rule (closing arcs). |
| 64 | **T2** | **62.2** | 62.2 | 0 | 3.10 | 2.50 | 3.30 | 3.65 | `L3` | `interaction-design` | [`onboarding-design`](./interaction-design/skills/onboarding-design/SKILL.md) | Reach first value fast via contextual onboarding, skippable steps, smart defaults, sample data, and actionable empty states. | — | Minor overlap with zeigarnik-effect (onboarding checklists/re-entry) and peak-end-rule (ending on first value). |
| 65 | **T2** | **61.9** | 63.9 | -2 | 2.80 | 1.95 | 4.00 | 4.35 | `L0` | `design-systems` | [`theming-system`](./design-systems/skills/theming-system/SKILL.md) | Map themes via semantic token overrides; in dark mode, avoid inversion, elevate via lighter surfaces, desaturate colors. | THIN_SPEC(-2) | Pairs with design-token (shared 3-layer architecture). |
| 66 | **T2** | **60.4** | 63.4 | -3 | 3.20 | 2.45 | 2.90 | 4.35 | `L5` | `ux-strategy` | [`service-blueprint`](./ux-strategy/skills/service-blueprint/SKILL.md) | Map one as-is scenario across 5 lanes and 3 lines to expose handoff gaps, fragility, and uncommunicated waits. | HUMAN_GATE(-3) | Paired with experience-map (customer-visible only) and journey-map (design-research); complements user-flow-diagram (backend system nodes). |
| 67 | **T2** | **60.1** | 60.1 | 0 | 2.75 | 2.10 | 3.70 | 3.65 | `L2` | `interaction-design` | [`jakobs-law`](./interaction-design/skills/jakobs-law/SKILL.md) | Follow category conventions on high-frequency interactions; deviate only with stated user expectations, clear benefit, and testing evidence. | — | Minor overlap with navigation-patterns (logo/hamburger/platform conventions). |
| 68 | **T2** | **60.1** | 60.1 | 0 | 2.75 | 2.10 | 3.70 | 3.65 | `L2` | `interaction-design` | [`teslers-law`](./interaction-design/skills/teslers-law/SKILL.md) | Eliminate extraneous complexity; absorb inherent complexity via smart defaults without hiding controls needed for edge cases. | — | Light overlap with form-design (smart defaults/date pickers) and error-handling-ux (suggest fixes). |
| 69 | **T2** | **59.0** | 59.0 | 0 | 3.15 | 2.25 | 2.90 | 3.60 | `L5` | `design-ops` | [`version-control-strategy`](./design-ops/skills/version-control-strategy/SKILL.md) | Branch designs from approved main, apply semantic versioning to libraries and tokens, keep changelogs, and archive history. | — | — |
| 70 | **T2** | **58.1** | 58.1 | 0 | 2.90 | 2.25 | 2.70 | 4.00 | `L1` | `ui-design` | [`law-of-closure`](./ui-design/skills/law-of-closure/SKILL.md) | Prefer single-edge rules, corner accents, or clipped edges over full borders when whitespace lets eyes complete shapes. | — | Complements law-of-common-region (inverse choice); summarized inside critique-composition |
| 71 | **T3** | **57.0** | 60.0 | -3 | 2.95 | 3.25 | 2.30 | 3.65 | `L5` | `design-research` | [`interview-script`](./design-research/skills/interview-script/SKILL.md) | Structure timed funnelled interviews and rewrite leading or closed prompts into neutral open questions. | HUMAN_GATE(-3) | pairs upstream with summarize-interview (post-session analysis) |
| 72 | **T3** | **56.4** | 56.4 | 0 | 3.25 | 2.00 | 2.70 | 3.35 | `L5` | `design-research` | [`user-persona`](./design-research/skills/user-persona/SKILL.md) | Synthesize 2–4 behavior-based personas grounded in research with goals, frustrations, scenarios, primary priority, and noted gaps. | — | minor overlap with empathy-map and jobs-to-be-done |
| 73 | **T3** | **56.2** | 56.2 | 0 | 2.60 | 1.85 | 3.30 | 3.70 | `L5` | `ux-strategy` | [`content-strategy`](./ux-strategy/skills/content-strategy/SKILL.md) | Audit content, model reusable types before components, define tone counter-examples, semantic hierarchy, and quarterly ownership governance. | — | Duplicates Content Model subsection of information-architecture (merge/dedupe); cleanly demarcated from ux-writing (designer-toolkit), SEO, and Brand. |
| 74 | **T3** | **54.9** | 54.9 | 0 | 3.65 | 1.95 | 2.00 | 3.30 | `L5` | `designer-toolkit` | [`design-rationale`](./designer-toolkit/skills/design-rationale/SKILL.md) | Document decisions contemporaneously with context, alternatives, evidence, reasoning, explicit trade-offs, and a measurable validation plan. | — | pairs with design-negotiation (live conversation vs written defense) |
| 75 | **T3** | **54.8** | 57.8 | -3 | 2.60 | 2.25 | 2.70 | 4.35 | `L4` | `prototyping-testing` | [`test-scenario`](./prototyping-testing/skills/test-scenario/SKILL.md) | Write single-goal, jargon-free usability tasks with backstory motivation, no UI hints, and measurable completion criteria. | HUMAN_GATE(-3) | Paired with usability-test-plan (design-research); demarcated from click-test-plan and a-b-test-design. |
| 76 | **T3** | **54.6** | 57.6 | -3 | 2.60 | 2.90 | 2.30 | 4.00 | `L4` | `prototyping-testing` | [`a-b-test-design`](./prototyping-testing/skills/a-b-test-design/SKILL.md) | Draft A/B tests with one isolated hypothesis, guardrail metrics, 95%/80% power, and full-week non-peeking runs. | HUMAN_GATE(-3) | metrics-definition (primary/guardrail metric selection); explicitly demarcated from test-scenario and concept-selection. |
| 77 | **T3** | **54.1** | 57.1 | -3 | 2.60 | 2.40 | 2.70 | 4.00 | `L4` | `prototyping-testing` | [`click-test-plan`](./prototyping-testing/skills/click-test-plan/SKILL.md) | Design hint-free, single-task first-click tests with 20–50 participants targeting above 65% first-click success. | HUMAN_GATE(-3) | Explicitly demarcated from test-scenario; referenced by information-architecture for validating labels. |
| 78 | **T3** | **54.1** | 54.1 | 0 | 3.00 | 2.25 | 2.30 | 3.35 | `L5` | `design-research` | [`affinity-diagram`](./design-research/skills/affinity-diagram/SKILL.md) | Tag observations by participant ID, cluster bottom-up evenly across transcripts, flag single-source patterns, and derive ranked insights. | — | pairs with summarize-interview (upstream single-session) and empathy-map (inner-state snapshot) |
| 79 | **T3** | **53.0** | 55.0 | -2 | 3.65 | 1.35 | 2.60 | 3.35 | `L5` | `design-systems` | [`pattern-library`](./design-systems/skills/pattern-library/SKILL.md) | Document recurring UX solutions problem-first with context, anatomy, variants, behavior, good/bad examples, accessibility, and related patterns. | THIN_SPEC(-2) | Overlaps documentation-template Pattern Docs section; consider merging. |
| 80 | **T3** | **52.7** | 52.7 | 0 | 3.60 | 2.50 | 1.60 | 2.65 | `L5` | `design-ops` | [`design-impact-reporting`](./design-ops/skills/design-impact-reporting/SKILL.md) | Link design interventions to user, product, and business outcomes with baselines, sample sizes, failures, and co-factor caveats. | — | touches design-rationale, case-study, and external metrics-definition |
| 81 | **T3** | **52.7** | 52.7 | 0 | 3.00 | 1.60 | 2.70 | 3.30 | `L5` | `design-research` | [`jobs-to-be-done`](./design-research/skills/jobs-to-be-done/SKILL.md) | Frame user motivation with when, want, so job statements across three dimensions and eight lifecycle stages. | — | minor goal overlap with user-persona |
| 82 | **T3** | **52.1** | 52.1 | 0 | 3.00 | 1.75 | 2.40 | 3.35 | `L5` | `design-research` | [`journey-map`](./design-research/skills/journey-map/SKILL.md) | Map 5–7 persona stages with goals, actions, touchpoints, emotions, friction, moments of truth, and prioritized opportunities. | — | pairs with external experience-map (multi-channel) and user-flow-diagram (screen-level); touches user-persona/jobs-to-be-done |
| 83 | **T3** | **52.1** | 52.1 | 0 | 2.75 | 1.50 | 2.70 | 3.65 | `L2` | `interaction-design` | [`peak-end-rule`](./interaction-design/skills/peak-end-rule/SKILL.md) | Design each flow's emotional peak and final state deliberately; never end on errors or administrative screens. | — | Reinforced by serial-position-effect (ending) and onboarding-design (end on first value); paired with zeigarnik-effect. |
| 84 | **T3** | **52.0** | 55.0 | -3 | 2.60 | 2.25 | 2.20 | 4.30 | `L5` | `design-systems` | [`design-system-governance`](./design-systems/skills/design-system-governance/SKILL.md) | Establish ownership, contribution lifecycle, semantic versioning, deprecation timelines, breaking-change guides, and quality gates for shared systems. | HUMAN_GATE(-3) | — |
| 85 | **T3** | **51.5** | 54.5 | -3 | 2.60 | 2.60 | 3.30 | 2.35 | `L4` | `design-ops` | [`design-review-process`](./design-ops/skills/design-review-process/SKILL.md) | Enforce four scalable review gates from concept through implementation QA with checklists and documented sign-offs. | HUMAN_GATE(-3) | heavily overlaps handoff-spec (Gate 3), design-qa-checklist (Gate 4), design-critique, and team-workflow |
| 86 | **T3** | **50.5** | 50.5 | 0 | 2.35 | 2.30 | 3.10 | 2.35 | `L2` | `interaction-design` | [`interfaces-that-feel`](./interaction-design/skills/interfaces-that-feel/SKILL.md) | Map each state's felt emotion to blame-free copy voice, intentional easing, 150–600ms timing, and error recovery pauses. | — | Cross-cuts animation-principles/motion-system (easing/duration), error-handling-ux (blame-free error copy), loading-states, and onboarding-design without referencing them. |
| 87 | **T3** | **49.4** | 49.4 | 0 | 3.00 | 1.60 | 2.00 | 3.35 | `L5` | `design-research` | [`empathy-map`](./design-research/skills/empathy-map/SKILL.md) | Map research quotes, inferred beliefs, observed actions, emotions, goals, and pain points, noting remaining evidence gaps. | — | pairs/overlaps lightly with user-persona, summarize-interview, and affinity-diagram |
| 88 | **T3** | **49.2** | 51.2 | -2 | 3.25 | 2.00 | 1.70 | 3.30 | `L5` | `design-research` | [`summarize-interview`](./design-research/skills/summarize-interview/SKILL.md) | Convert one transcript into themes, JTBD, pain severity, workarounds, quotes, surprises, and explicit versus inferred ratings. | THIN_SPEC(-2) | pairs downstream with affinity-diagram and upstream with interview-script |
| 89 | **T3** | **46.7** | 46.7 | 0 | 2.15 | 1.50 | 3.10 | 2.70 | `L1` | `ui-design` | [`aesthetic-usability`](./ui-design/skills/aesthetic-usability/SKILL.md) | Maintain consistent spacing, alignment, type, and error-state polish to earn trust without masking underlying usability flaws. | — | Meta-wrapper over spacing-system, layout-grid, typography-scale, visual-hierarchy consistency rules; pairs with interfaces-that-feel (interaction-design) |
| 90 | **T3** | **45.9** | 47.9 | -2 | 2.40 | 1.25 | 2.00 | 4.30 | `L0` | `ui-design` | [`illustration-style`](./ui-design/skills/illustration-style/SKILL.md) | Standardize geometric/flat/line illustration style using a palette subset, context sizes, dark variants, and non-exclusive meaning. | THIN_SPEC(-2) | Delegates icons to icon-system (design-systems); referenced by critique-brand-consistency |
| 91 | **T4** | **44.6** | 49.6 | -5 | 2.25 | 2.00 | 2.30 | 3.65 | `L5` | `ux-strategy` | [`design-principles`](./ux-strategy/skills/design-principles/SKILL.md) | Write rank-ordered, arguable 3–6-word principles with rationale, example, counter-example, and explicit trade-off to settle debates. | HUMAN_GATE(-3), THIN_SPEC(-2) | Demarcated from design-brief; adjacent to north-star-vision (pillars) and feeds criteria into concept-selection. |
| 92 | **T4** | **43.3** | 45.3 | -2 | 2.05 | 1.60 | 2.40 | 3.25 | `L5` | `design-research` | [`card-sort-analysis`](./design-research/skills/card-sort-analysis/SKILL.md) | Build a similarity matrix from open or closed sort data, flag ambiguous cards, and propose navigation groupings. | THIN_SPEC(-2) | — |
| 93 | **T4** | **43.3** | 45.3 | -2 | 3.30 | 1.35 | 1.60 | 2.70 | `L5` | `design-systems` | [`documentation-template`](./design-systems/skills/documentation-template/SKILL.md) | Standardize component, pattern, and foundation docs with consistent headings, comparison tables, maturity status, and paired code. | THIN_SPEC(-2) | Largely redundant with component-spec and pattern-library section outlines; consider merging into them. |
| 94 | **T4** | **42.8** | 45.8 | -3 | 2.25 | 1.80 | 2.30 | 2.95 | `L5` | `design-research` | [`usability-test-plan`](./design-research/skills/usability-test-plan/SKILL.md) | Define objectives, 5–8 participants per segment, 5–8 realistic tasks with metrics, facilitation script, and pilot checklist. | HUMAN_GATE(-3) | pairs with external test-scenario (task scenario writing) |
| 95 | **T4** | **42.0** | 45.0 | -3 | 2.20 | 2.05 | 1.70 | 3.25 | `L5` | `design-ops` | [`design-sprint-plan`](./design-ops/skills/design-sprint-plan/SKILL.md) | Run a five-day sprint from challenge framing and sketching to prototyping and testing with five users. | HUMAN_GATE(-3) | — |
| 96 | **T4** | **41.6** | 44.6 | -3 | 1.95 | 1.90 | 2.00 | 3.35 | `L5` | `design-ops` | [`design-critique`](./design-ops/skills/design-critique/SKILL.md) | Separate exploration from refinement critiques, share goals first, use observation-question-rationale stems, and assign dated action owners. | HUMAN_GATE(-3) | pairs with design-review-process and team-workflow; contrasted with external heuristic-evaluation |
| 97 | **T4** | **41.3** | 44.3 | -3 | 2.00 | 1.50 | 2.60 | 2.95 | `L5` | `designer-toolkit` | [`design-system-adoption`](./designer-toolkit/skills/design-system-adoption/SKILL.md) | Drive adoption through documentation, onboarding, migration guides, reduced friction, review criteria, and tracked production usage. | HUMAN_GATE(-3) | minor metric touch with design-token-audit (override styles, coverage) |
| 98 | **T4** | **41.1** | 44.1 | -3 | 2.60 | 2.25 | 1.30 | 2.70 | `L5` | `ux-strategy` | [`business-design`](./ux-strategy/skills/business-design/SKILL.md) | Map significant design work to one revenue/cost metric, framing bets, counterfactuals, and judgment calls transparently. | HUMAN_GATE(-3) | Substantially overlaps competitive-analysis (Competitive Landscape Mapping section) and metrics-definition (KPI alignment); demarcated from design-negotiation (designer-toolkit). |
| 99 | **T4** | **40.2** | 45.2 | -5 | 2.00 | 2.05 | 2.00 | 3.25 | `L5` | `design-research` | [`diary-study-plan`](./design-research/skills/diary-study-plan/SKILL.md) | Plan 1–4 week diary studies with 8–15 participants, triggered prompts, check-ins, coding framework, and attrition tactics. | HUMAN_GATE(-3), THIN_SPEC(-2) | — |
| 100 | **T4** | **40.2** | 42.2 | -2 | 2.25 | 1.75 | 1.60 | 3.00 | `L5` | `ux-strategy` | [`metrics-definition`](./ux-strategy/skills/metrics-definition/SKILL.md) | Define 3–5 baselined behavioral and attitudinal HEART metrics specifying definition, method, source, target, frequency, and owner. | THIN_SPEC(-2) | Overlaps business-design (KPI alignment) and a-b-test-design (primary/secondary metrics); demarcated from design-impact-reporting (design-ops). |
| 101 | **T4** | **39.8** | 39.8 | 0 | 3.00 | 1.25 | 1.00 | 2.65 | `L5` | `designer-toolkit` | [`case-study`](./designer-toolkit/skills/case-study/SKILL.md) | Lead with outcomes, show real iterations and trade-offs, specify personal role, and keep narrative scannable. | — | overlaps Portfolio/Case Study subtype inside presentation-deck |
| 102 | **T4** | **39.6** | 44.6 | -5 | 2.25 | 1.25 | 2.30 | 3.35 | `L5` | `ux-strategy` | [`experience-map`](./ux-strategy/skills/experience-map/SKILL.md) | Map as-is multi-channel phases across actions, touchpoints, channels, emotions, pain points, opportunities, and handoffs. | HUMAN_GATE(-3), THIN_SPEC(-2) | Paired with service-blueprint (customer-visible vs backstage) and journey-map (design-research). |
| 103 | **T4** | **39.1** | 44.1 | -5 | 2.25 | 1.60 | 1.60 | 3.65 | `L5` | `ux-strategy` | [`design-brief`](./ux-strategy/skills/design-brief/SKILL.md) | Frame each project kickoff with problem, audience, measurable criteria, explicit constraints, and sign-off before solving. | HUMAN_GATE(-3), THIN_SPEC(-2) | Demarcated from north-star-vision, design-principles, and opportunity-framework; feeds success criteria into concept-selection. |
| 104 | **T4** | **38.5** | 40.5 | -2 | 2.00 | 1.75 | 1.30 | 3.30 | `L5` | `ux-strategy` | [`opportunity-framework`](./ux-strategy/skills/opportunity-framework/SKILL.md) | Triangulate candidate opportunities using Impact–Effort, RICE, Kano, and Value–Complexity, documenting ranking rationale and dependencies. | THIN_SPEC(-2) | Upstream of design-brief, parallel-concepts, and concept-selection (explicitly cross-referenced). |
| 105 | **T4** | **38.3** | 41.3 | -3 | 2.05 | 2.15 | 1.30 | 2.95 | `L5` | `designer-toolkit` | [`design-negotiation`](./designer-toolkit/skills/design-negotiation/SKILL.md) | Frame scope or timeline trade-offs with user problems, evidence, explicit risks, alternatives, fallbacks, and written follow-ups. | HUMAN_GATE(-3) | pairs with design-rationale (written artifact vs live conversation) |
| 106 | **T4** | **36.5** | 38.5 | -2 | 2.40 | 1.65 | 1.30 | 2.35 | `L5` | `ux-strategy` | [`competitive-analysis`](./ux-strategy/skills/competitive-analysis/SKILL.md) | Compare direct, indirect, and aspirational competitors across full user journeys and UX quality, not features alone. | THIN_SPEC(-2) | Overlaps business-design's Competitive Landscape Mapping section (same aspirational benchmarks lens); demarcated from jakobs-law (interaction-design). |
| 107 | **T4** | **34.2** | 36.2 | -2 | 2.15 | 1.25 | 1.30 | 2.65 | `L5` | `prototyping-testing` | [`prototype-strategy`](./prototyping-testing/skills/prototype-strategy/SKILL.md) | Match prototype fidelity and method to the riskiest assumption and question, avoiding over-polished early builds. | THIN_SPEC(-2) | Overlaps fidelity levels in wireframe-spec; demarcated from test-scenario. |
| 108 | **T4** | **33.8** | 36.8 | -3 | 2.25 | 1.25 | 1.00 | 3.00 | `L5` | `designer-toolkit` | [`presentation-deck`](./designer-toolkit/skills/presentation-deck/SKILL.md) | Build internal decks around problem, context, journey, solution, evidence, and ask with one idea per slide. | HUMAN_GATE(-3) | Portfolio/Case Study subtype overlaps case-study; Design Review subtype touches design-critique |
| 109 | **T4** | **29.6** | 32.6 | -3 | 1.60 | 1.40 | 1.60 | 2.00 | `L5` | `design-ops` | [`team-workflow`](./design-ops/skills/team-workflow/SKILL.md) | Document task states, collaboration rituals, communication norms, tooling, and the six-stage design to engineering workflow. | HUMAN_GATE(-3) | broad umbrella overlapping design-critique, design-review-process, handoff-spec, and design-qa-checklist |
| 110 | **T4** | **29.1** | 34.1 | -5 | 1.60 | 1.25 | 1.00 | 3.30 | `L5` | `ux-strategy` | [`stakeholder-alignment`](./ux-strategy/skills/stakeholder-alignment/SKILL.md) | Establish stakeholder map, RACI, decision rights, communication cadence, and feedback protocol at kickoff before conflicts arise. | HUMAN_GATE(-3), THIN_SPEC(-2) | Demarcated from design-negotiation (designer-toolkit); underpins 'name who decides' in concept-selection. |
| 111 | **T4** | **26.3** | 31.3 | -5 | 1.25 | 1.40 | 1.00 | 2.95 | `L5` | `ux-strategy` | [`north-star-vision`](./ux-strategy/skills/north-star-vision/SKILL.md) | Draft a one-sentence vision with 3–5 pillars, future scenarios, success criteria, and 1/2–3/5+ year horizons. | HUMAN_GATE(-3), THIN_SPEC(-2) | Demarcated from design-brief; adjacent to design-principles (pillars vs trade-offs). |

### Chi tiết 12 Sub-Axes cho nhóm `T0` + `T1` (29 skills trọng tâm)

| # | Tier | Skill | Final | A1 | A2 | A3 | V1 | V2 | V3 | I1 | I2 | I3 | C1 | C2 | C3 | Dẫn chứng thực tế đọc từ `SKILL.md` |
| ---: | :---: | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| 1 | **T0** | `critique-color` | **91.1** | 5 | 4 | 5 | 5 | 5 | 5 | 5 | 5 | 3 | 5 | 4 | 3 | 3178B, 45L; 4.5:1 AA, 18px+ regular, 14px+ bold, 3:1 large text, 3:1 UI, 40% placeholder example, CVD + forced-colors; Obs/Problem/Fix + pass/minor/major; 5 failure patterns |
| 2 | **T0** | `critique-typography` | **89.7** | 5 | 4 | 5 | 5 | 5 | 5 | 5 | 5 | 3 | 4 | 4 | 3 | 3335B, 46L; >=1.25x ratio, 16px/1rem desktop, 14px mobile, 1.1-1.3/1.4-1.6 leading, 45-75 chars, 4.5:1/3:1 WCAG, 1-2px drift, >2 weights; Obs/Problem/Fix + pass/minor/major; 5 failure patterns |
| 3 | **T0** | `motion-system` | **88.2** | 5 | 5 | 4 | 5 | 4 | 4 | 4 | 4 | 5 | 4 | 5 | 3 | 59 lines/4515B; 6 duration tokens (50/100/200/300/400/600ms), 5 easing tokens with exact cubic-bezier curves, 30-50ms stagger, 500ms max sequence, :root prefers-reduced-motion 0ms/1ms override (disable slide/scale/rotate, replace with opacity, preserve spinners), 'what should NOT animate' rule. Excludes animation-principles. |
| 4 | **T0** | `critique-affordance` | **86.5** | 5 | 4 | 5 | 3 | 4 | 5 | 5 | 5 | 3 | 5 | 4 | 4 | 3243B, 46L; 44x44px target, 6 named states; Obs/Problem/Fix + pass/minor/major schema; 5 failure patterns incl. outline: none, hover-only touch actions, dead empty states |
| 5 | **T1** | `fitts-law` | **86.5** | 5 | 5 | 3 | 4 | 4 | 3 | 5 | 4 | 4 | 5 | 5 | 4 | 45 lines/3535B; exact formula MT = a + b × log₂(2D / W), hard target sizes (44×44pt Apple HIG, 48×48dp Material, 24×24px pointer, 16px icon -> 44px tap area), 7-row pattern table (small/distant destructive actions), padding expansion rule, 'What Fitts's Law Does Not Cover'. Missing inter-target spacing px (WCAG 2.5.8). Excludes hicks-law. |
| 6 | **T0** | `doherty-threshold` | **86.2** | 4 | 5 | 3 | 5 | 4 | 4 | 5 | 4 | 4 | 5 | 5 | 3 | 44 lines/3792B; 6-tier response table (0-100, 100-300, 300-400, 400ms-1s, 1s+, 10s+), 300ms autocomplete, 100ms button press, 400ms-3s loader, >3s progress, 5-step fallback ladder, 'never show loading state under 400ms', 'What Doherty Threshold Is Not'. Excludes loading-states. |
| 7 | **T0** | `localization-design` | **86.0** | 4 | 5 | 3 | 4 | 4 | 5 | 4 | 5 | 5 | 4 | 4 | 5 | 73 lines/5309B; expansion table (DE +20-35%, FR +15-25%, FI +30-40%, AR -20-30%, 130% nav test), Arabic/Hebrew 16px+ min, CSS logical properties (margin-inline-start, padding-block-end, text-align: start, dir=rtl), RTL mirror vs non-mirror lists, Intl.DateTimeFormat, cultural color table, offensive hand gestures, pseudo-loc test. Calls for cultural consultants/in-market users. Excludes ux-writing. |
| 8 | **T1** | `form-design` | **84.5** | 5 | 5 | 3 | 2 | 4 | 5 | 4 | 5 | 4 | 5 | 5 | 4 | 56 lines/3992B; 8-row input-type decision table (<=5 radio vs 6+ select/combobox), exact DOM/ARIA rules (<label for>, aria-label, aria-describedby, focusable top error summary), blur not keystroke validation, mark optional not required, anti-examples (no placeholder-only, no ALL CAPS, no 'Invalid email', no freeform dates, no color-only). Only 1 numeric threshold (5/6). Excludes error-handling-ux and onboarding-design. |
| 9 | **T0** | `readable-measure` | **83.2** | 5 | 4 | 2 | 5 | 5 | 3 | 4 | 3 | 4 | 5 | 5 | 4 | 2246B, 35L; 45-75 chars, 66 ideal, 50-60 sustained, max-width: 65ch, 16px+ mobile (<70 chars), 4-row context table (55-70, 45-65, 40-60, 30-45); notes both <45 and >75 failures + exemptions |
| 10 | **T1** | `state-machine` | **79.9** | 5 | 4 | 4 | 1 | 4 | 4 | 5 | 5 | 4 | 4 | 4 | 4 | 42 lines/1952B; 5 formal FSM primitives (States/Events/Transitions/Actions/Guards), 4 canonical UI state machines (Form/Data Fetching/Auth/Wizard), 6-step modeling approach, explicit invariants (no loading+error simultaneously, no dead ends, map every state to UI). Zero numeric thresholds or formal syntax (e.g., XState/Mermaid example). Excludes micro-interaction-spec. |
| 11 | **T1** | `platform-conventions` | **79.5** | 4 | 5 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 3 | 5 | 6631B, 101L; 5 iOS-vs-Android tables, hybrid decision rules, 5-item 'What Not to Do' (Dynamic Type/SP a11y failure, back-swipe); only 2 numeric counts (up to 5 / 3-5 tabs), no pt/dp target sizes |
| 12 | **T1** | `design-qa-checklist` | **79.2** | 5 | 3 | 4 | 3 | 4 | 3 | 5 | 5 | 4 | 3 | 4 | 4 | 2135 bytes; 28 concrete check items across 6 categories (Visual Accuracy, Layout, Interaction, Content, Accessibility, Cross-Platform) plus 5-step QA flow. Directly executable by agent using DOM/CSS/browser dev tools/screenshots. Includes 2 hard refs (44px min touch target, WCAG AA) but lacks numeric contrast ratios (4.5:1/3:1), breakpoint widths, or bug severity tiers. Frontmatter scopes out handoff-spec. |
| 13 | **T1** | `heuristic-evaluation` | **79.1** | 5 | 3 | 4 | 3 | 4 | 4 | 5 | 4 | 4 | 4 | 4 | 3 | Explicitly solo ('without recruiting participants'; 3-5 evaluators noted as ideal). Lists all 10 Nielsen heuristics (brief glosses), 7-step walkthrough (new + experienced user + task flows), 6 issue fields (heuristic, description, location, severity 0-4, screenshot/ref, recommendation), explicit 0-4 severity scale (4 = catastrophe/must fix before release). Gaps: lacks sub-checklists per heuristic and notes 'not edge cases' caveat. |
| 14 | **T1** | `typography-scale` | **78.5** | 5 | 4 | 2 | 5 | 4 | 1 | 5 | 3 | 5 | 4 | 4 | 3 | 1542B, 44L; 1.25/1.333 ratios, 12-64px scale, 400/500/600/700 weights, 1.2/1.5/1.75 leading, -0.02/0/0.05em tracking, 4-5 active sizes, 16px min, 45-75 chars; happy-path only, no failure patterns |
| 15 | **T1** | `loading-states` | **77.8** | 5 | 3 | 2 | 4 | 3 | 4 | 5 | 4 | 4 | 5 | 4 | 3 | 37 lines/1918B; 5 loading patterns (skeleton/spinner/progressive/optimistic/placeholder), 4 duration tiers (<100ms, 100ms-1s, 1-10s, >10s), 30-50ms list stagger, no layout shift, preserve scroll, never blank, cancel/back for long loads, reduced-motion shimmer. Missing aria-busy/live-region specs. Excludes doherty-threshold and feedback-patterns. |
| 16 | **T1** | `information-architecture` | **77.8** | 3 | 4 | 3 | 3 | 4 | 4 | 5 | 4 | 5 | 5 | 4 | 3 | 4 deliverables (sitemap flagging orphans/redundant paths/dead ends, 4-tier nav model: global/local/utility/contextual, taxonomy/labeling, content model), 5 IA heuristics with two hard numbers (<3 clicks from any entry point, 3 levels max for primary content), 5-step process, 4 Common Mistakes (org-chart IA, nav=URL conflation, homepage-outward, search-replaces-IA). Gaps: lacks concrete sitemap/table schema; process steps require open/closed card sorts and tree tests with target users. |
| 17 | **T1** | `dark-mode-design` | **77.2** | 4 | 4 | 2 | 4 | 4 | 3 | 4 | 4 | 4 | 5 | 4 | 4 | 1718B, 40L; #121212 base, Surface 1-3, 10-20% desaturation, #E0E0E0 not #FFFFFF, 4.5:1, prefers-color-scheme + manual toggle; lacks hex/luminance deltas for Surface 1-3 and large-text 3:1 |
| 18 | **T1** | `navigation-patterns` | **76.8** | 4 | 4 | 3 | 3 | 3 | 4 | 5 | 4 | 4 | 4 | 4 | 4 | 65 lines/4165B; 4 nav types, 6-row pattern selection table, item-count bounds (3-5 mobile tab bar, 4-7 desktop top nav, 2-4 segmented control, >7 choice paralysis), 5 active-state variants, non-color-only active rule, 5 Common Mistakes (desktop hamburger, mixed levels, jargon). Missing ARIA nav/aria-current/px breakpoints. Excludes information-architecture. |
| 19 | **T1** | `design-debt-audit` | **76.7** | 4 | 4 | 4 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 3 | 3 | 4644 bytes; 5 debt categories (Visual, Structural, Accessibility, Documentation, Implementation), 4 tagging dimensions, Severity (Critical/Moderate/Minor) and Effort (Low/Medium/High) tiers, explicit formula (Severity x Frequency / Effort), 4 remediation buckets, 6-field living debt register, quarterly review, and causal Common Findings. Runs solo on screenshots/code (best practice suggests engineering input on effort). No numeric thresholds for Critical/Moderate/Minor. Routes token gaps to design-token-audit and WCAG gaps to accessibility-audit. |
| 20 | **T1** | `color-system` | **76.2** | 4 | 3 | 2 | 4 | 4 | 2 | 5 | 5 | 5 | 4 | 4 | 3 | 1682B, 35L; 50-950 scale, 4.5:1 AA, 7:1 AAA, 3:1 large text, 3:1 UI; no large-text px bounds, ramp-generation math, or failure-pattern list; minor body overlap mentioning dark-mode/dataviz/illustration |
| 21 | **T1** | `critique-visual-hierarchy` | **75.9** | 5 | 3 | 5 | 3 | 3 | 4 | 5 | 3 | 3 | 5 | 3 | 3 | 2453B, 41L; >=1.5x size differential, F/Z pattern, 'exactly one primary emphasis zone'; Obs/Problem/Fix + pass/minor/major; 4 failure patterns |
| 22 | **T1** | `error-handling-ux` | **74.8** | 5 | 3 | 4 | 1 | 3 | 4 | 5 | 5 | 4 | 4 | 4 | 3 | 50 lines/1950B; 4-tier hierarchy (Prevention/Detection/Communication/Recovery), 3-part Error Message Format (what/why/what to do), 5 context mappings (forms/pages/network/empty/permissions), anti-patterns (never blame, not 'Something went wrong', don't clear forms). Zero numeric thresholds (no backoff/timeout ms) or ARIA rules. Excludes form-design. |
| 23 | **T1** | `design-token-audit` | **74.3** | 5 | 3 | 4 | 1 | 4 | 3 | 4 | 4 | 5 | 4 | 3 | 5 | 1944 bytes; checks coverage (global vs semantic vs component tier), consistency (redundant/deprecated), and gaps (missing scale steps); 6-step process (inventory, categorize, map, flag, prioritize, recommend), 5-part report format, and explicit lint-rule automation note. Directly runnable on codebases/tokens. Zero hard target coverage % or exception rules (e.g., alpha/optical offsets). Frontmatter scopes out design-token. |
| 24 | **T1** | `icon-system` | **73.3** | 4 | 3 | 3 | 4 | 4 | 2 | 4 | 3 | 5 | 4 | 5 | 4 | 28 lines/1130B; concrete numbers (24x24px base grid, XS 12-16px, S 20px, M 24px, L 32px, XL 48px+, 44x44px min touch target) and naming pattern icon-[category]-[name]-[variant] with 8 categories. Missing stroke weight px, corner radius, contrast ratio, and worked SVG wrapper code. Excludes illustration-style. |
| 25 | **T1** | `handoff-spec` | **73.3** | 5 | 3 | 4 | 1 | 3 | 3 | 5 | 4 | 4 | 4 | 4 | 4 | 1987 bytes; 6 spec sections (Visual, Interaction, Content, Asset Delivery, Edge Cases, Implementation Notes) including token names not hex codes, default/hover/focus/active/disabled states, duration/easing/properties, tab order/shortcuts, char limits/truncation, text expansion/RTL, SVG/responsive images, min/max content, ARIA. Solo-authorable (best practice mentions dev walkthrough). Zero hard numeric values/thresholds. Frontmatter scopes out design-qa-checklist and component-spec. |
| 26 | **T1** | `layout-grid` | **72.6** | 5 | 3 | 2 | 4 | 3 | 1 | 5 | 3 | 5 | 4 | 4 | 3 | 1616B, 35L; 4/8/12 cols, 16/24/32px gutters, 16px/24-48px margins, 375/768/1024/1440px breakpoints, 4/8px baseline (all 'typical/e.g.'); happy-path only, no failure patterns |
| 27 | **T1** | `search-ux` | **72.5** | 4 | 4 | 3 | 3 | 3 | 4 | 3 | 4 | 3 | 4 | 4 | 5 | 69 lines/4341B; covers entry (auto-focus, Enter, clear button, persistent query), autocomplete (2-3 chars, 5-8 suggestions, keyboard nav, bold match), search-as-navigation, result layout/items, filter counts/'Clear all', zero-results recovery (never blank, typo/broader/alternatives), 5 search analytics metrics. Missing ARIA combobox/debounce ms. Excludes navigation-patterns. |
| 28 | **T1** | `spacing-system` | **72.0** | 5 | 3 | 2 | 4 | 4 | 1 | 5 | 2 | 5 | 4 | 4 | 4 | 1416B (<1500B), 39L; 4/8px base, 8 steps (2xs=2px to 3xl=64px), 4 spacing types, 3 density modes; no component-to-step rules, no anti-patterns beyond 'never arbitrary values' |
| 29 | **T1** | `law-of-common-region` | **72.0** | 5 | 4 | 1 | 2 | 3 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 2987B, 42L; comparison table vs Proximity, 7-row pattern table, 'limit nesting depth to two levels', 'When Containment Is Counterproductive', low-contrast/dark-mode caveats |

---

## 6. Command Leverage Matrix (34 Commands)

Xếp hạng theo điểm trung bình của các skill được mỗi command tham chiếu:

| Command | Plugin | Điểm TB | T0/T1 | Skills được gọi (`Tier:Score`) |
| --- | --- | :---: | :---: | --- |
| `/visual-critique:critique-screen` | `visual-critique` | **78.2** | 4/7 | `critique-color` (T0:91), `critique-typography` (T0:90), `critique-affordance` (T0:86), `critique-visual-hierarchy` (T1:76), `critique-information-density` (T2:71), `critique-composition` (T2:70), `critique-brand-consistency` (T2:64) |
| `/visual-critique:critique-ux` | `visual-critique` | **77.7** | 2/3 | `critique-affordance` (T0:86), `critique-visual-hierarchy` (T1:76), `critique-information-density` (T2:71) |
| `/interaction-design:error-flow` | `interaction-design` | **75.9** | 3/4 | `state-machine` (T1:80), `loading-states` (T1:78), `error-handling-ux` (T1:75), `feedback-patterns` (T2:71) |
| `/ui-design:platform-audit` | `ui-design` | **75.0** | 1/2 | `platform-conventions` (T1:80), `responsive-design` (T2:70) |
| `/interaction-design:map-states` | `interaction-design` | **74.9** | 3/5 | `state-machine` (T1:80), `loading-states` (T1:78), `error-handling-ux` (T1:75), `feedback-patterns` (T2:71), `animation-principles` (T2:71) |
| `/interaction-design:design-form` | `interaction-design` | **74.7** | 4/7 | `fitts-law` (T1:86), `form-design` (T1:84), `loading-states` (T1:78), `error-handling-ux` (T1:75), `feedback-patterns` (T2:71), `hicks-law` (T2:64), `millers-law` (T2:64) |
| `/ui-design:design-screen` | `ui-design` | **73.3** | 5/7 | `typography-scale` (T1:78), `dark-mode-design` (T1:77), `color-system` (T1:76), `layout-grid` (T1:73), `spacing-system` (T1:72), `responsive-design` (T2:70), `visual-hierarchy` (T2:66) |
| `/prototyping-testing:evaluate` | `prototyping-testing` | **73.3** | 1/3 | `heuristic-evaluation` (T1:79), `user-flow-diagram` (T2:72), `accessibility-test-plan` (T2:69) |
| `/interaction-design:design-interaction` | `interaction-design` | **72.6** | 3/7 | `state-machine` (T1:80), `loading-states` (T1:78), `error-handling-ux` (T1:75), `feedback-patterns` (T2:71), `animation-principles` (T2:71), `gesture-patterns` (T2:70), `micro-interaction-spec` (T2:64) |
| `/ui-design:color-palette` | `ui-design` | **72.6** | 2/3 | `dark-mode-design` (T1:77), `color-system` (T1:76), `data-visualization` (T2:64) |
| `/ui-design:responsive-audit` | `ui-design` | **72.0** | 3/5 | `typography-scale` (T1:78), `layout-grid` (T1:73), `spacing-system` (T1:72), `responsive-design` (T2:70), `visual-hierarchy` (T2:66) |
| `/ui-design:type-system` | `ui-design` | **72.0** | 3/5 | `typography-scale` (T1:78), `layout-grid` (T1:73), `spacing-system` (T1:72), `responsive-design` (T2:70), `visual-hierarchy` (T2:66) |
| `/prototyping-testing:explore-options` | `prototyping-testing` | **71.5** | 1/5 | `heuristic-evaluation` (T1:79), `user-flow-diagram` (T2:72), `concept-selection` (T2:71), `wireframe-spec` (T2:68), `parallel-concepts` (T2:68) |
| `/design-ops:handoff` | `design-ops` | **65.8** | 2/4 | `design-qa-checklist` (T1:79), `handoff-spec` (T1:73), `version-control-strategy` (T2:59), `design-review-process` (T3:52) |
| `/prototyping-testing:experiment` | `prototyping-testing` | **63.2** | 0/2 | `user-flow-diagram` (T2:72), `a-b-test-design` (T3:55) |
| `/design-systems:create-component` | `design-systems` | **62.8** | 0/5 | `design-token` (T2:70), `accessibility-audit` (T2:70), `component-spec` (T2:67), `naming-convention` (T2:63), `documentation-template` (T4:43) |
| `/design-systems:audit-system` | `design-systems` | **62.6** | 0/6 | `design-token` (T2:70), `accessibility-audit` (T2:70), `component-spec` (T2:67), `naming-convention` (T2:63), `theming-system` (T2:62), `documentation-template` (T4:43) |
| `/designer-toolkit:write-rationale` | `designer-toolkit` | **62.5** | 0/2 | `ux-writing` (T2:70), `design-rationale` (T3:55) |
| `/interaction-design:design-onboarding` | `interaction-design` | **62.0** | 0/6 | `feedback-patterns` (T2:71), `millers-law` (T2:64), `zeigarnik-effect` (T2:62), `onboarding-design` (T2:62), `jakobs-law` (T2:60), `peak-end-rule` (T3:52) |
| `/design-systems:tokenize` | `design-systems` | **59.7** | 0/4 | `design-token` (T2:70), `naming-convention` (T2:63), `theming-system` (T2:62), `documentation-template` (T4:43) |
| `/prototyping-testing:prototype-plan` | `prototyping-testing` | **59.6** | 0/5 | `user-flow-diagram` (T2:72), `accessibility-test-plan` (T2:69), `wireframe-spec` (T2:68), `test-scenario` (T3:55), `prototype-strategy` (T4:34) |
| `/designer-toolkit:write-case-study` | `designer-toolkit` | **54.9** | 0/3 | `ux-writing` (T2:70), `design-rationale` (T3:55), `case-study` (T4:40) |
| `/design-research:synthesize` | `design-research` | **53.4** | 0/2 | `affinity-diagram` (T3:54), `jobs-to-be-done` (T3:53) |
| `/design-research:interview` | `design-research` | **53.1** | 0/2 | `interview-script` (T3:57), `summarize-interview` (T3:49) |
| `/prototyping-testing:test-plan` | `prototyping-testing` | **53.0** | 0/4 | `accessibility-test-plan` (T2:69), `test-scenario` (T3:55), `click-test-plan` (T3:54), `prototype-strategy` (T4:34) |
| `/designer-toolkit:build-presentation` | `designer-toolkit` | **52.9** | 0/3 | `ux-writing` (T2:70), `design-rationale` (T3:55), `presentation-deck` (T4:34) |
| `/design-research:discover` | `design-research` | **52.6** | 0/3 | `user-persona` (T3:56), `journey-map` (T3:52), `empathy-map` (T3:49) |
| `/design-ops:setup-workflow` | `design-ops` | **52.2** | 1/5 | `design-qa-checklist` (T1:79), `version-control-strategy` (T2:59), `design-review-process` (T3:52), `design-critique` (T4:42), `team-workflow` (T4:30) |
| `/design-research:test-plan` | `design-research` | **42.8** | 0/1 | `usability-test-plan` (T4:43) |
| `/design-ops:plan-sprint` | `design-ops` | **41.0** | 0/3 | `design-review-process` (T3:52), `design-sprint-plan` (T4:42), `team-workflow` (T4:30) |
| `/ux-strategy:benchmark` | `ux-strategy` | **38.7** | 0/4 | `metrics-definition` (T4:40), `experience-map` (T4:40), `opportunity-framework` (T4:38), `competitive-analysis` (T4:36) |
| `/ux-strategy:frame-problem` | `ux-strategy` | **38.3** | 0/5 | `design-principles` (T4:45), `metrics-definition` (T4:40), `design-brief` (T4:39), `opportunity-framework` (T4:38), `stakeholder-alignment` (T4:29) |
| `/ux-strategy:strategize` | `ux-strategy` | **37.8** | 0/7 | `design-principles` (T4:45), `metrics-definition` (T4:40), `experience-map` (T4:40), `design-brief` (T4:39), `opportunity-framework` (T4:38), `competitive-analysis` (T4:36), `north-star-vision` (T4:26) |
| `/designer-toolkit:start-here` | `designer-toolkit` | — | — | Router command (cross-collection) |

---

## Upstream README — The Designer Skills Pack

Design skills for the agent era, written so an AI agent can actually use them.

**273 skills and 76 commands across 33 plugins, in five collections**, for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) and [Gemini CLI](https://github.com/google-gemini/gemini-cli).

**Not sure which skill you need? Start with the [skill index](./INDEX.md)** — every skill in this repo arranged by the situation you're in, plus the pairs most often mistaken for each other.

## Getting started (no coding needed)

These skills run inside an AI coding assistant. The easiest place to use them is Claude Code, and it takes three steps. No terminal required.

**1. Get Claude Code.** It's a free app from Anthropic (claude.com). Download it, sign in, and open it. You only do this once.

**2. Add the suite.** In Claude Code, type this and press enter:

```
/plugin marketplace add Owl-Listener/designer-skills
```

This just tells Claude where the skills live. Nothing installs yet.

**3. Pick what you want.** Type `/plugin` and press enter, then open the **Discover** tab. You'll see all the collections. Move with the arrow keys, press space to tick the ones you want, and enter to install. That's it.

**4. Don't know which skill you need?** Type `/designer-toolkit:start-here` and say what you're working on. It names the stage you're at, gives you one command to run now and the two that follow it, and tells you what you can skip. Use it whenever you're unsure where a piece of work begins.

### I only want the design skills, not everything

Same three steps. On the Discover list in step 3, just tick the design ones, design-research, design-systems, ui-design, interaction-design, and so on, and leave the rest. Install as few or as many as you like, and come back for more any time.

### I only want one specific collection

Each collection also has its own door. Swap the command in step 2 for the one you want, for example:

```
/plugin marketplace add Owl-Listener/inclusive-design-skills
```

Then do step 3 the same way.

### Prefer Gemini CLI?

Each plugin is also a Gemini CLI extension. From your project root:

```
git clone https://github.com/Owl-Listener/designer-skills /tmp/designer-skills
mkdir -p .gemini/extensions
cp -r /tmp/designer-skills/.gemini/extensions/. .gemini/extensions/
```

## The five collections

| Collection | Plugins | What it covers |
| --- | --- | --- |
| Design practice (this repo) | 9 | Research, systems, UX strategy, UI, interaction, prototyping & testing, design ops, the designer's toolkit, visual critique. |
| [AI product design](https://github.com/Owl-Listener/ai-design-skills) | 6 | Designing agentic experiences: model interaction, alignment reasoning, system behaviour, evaluation, agent orchestration, prompt architecture. |
| [UX program management](https://github.com/Owl-Listener/ux-pgm-skills) | 6 | Running design programs: planning, stakeholder comms, delivery, alignment, measurement, process design. |
| [Design leadership](https://github.com/Owl-Listener/design-leadership-skills) | 6 | Leading design: people, teams, strategy, org influence, operating cadence, leadership craft. |
| [Inclusive design](https://github.com/Owl-Listener/inclusive-design-skills) | 6 | Accessible by default: cognitive accessibility, inclusive interaction, accessible content, inclusive personas, adaptive interfaces, accessibility decisions. |

The other four collections each live in their own repo, with their own stars and full detail, and this marketplace pulls their plugins in for you — so the one install above covers all five. This repo is the front door, and the home of the design-practice collection below.

---

## Design practice (this repo)

Agentic skills, commands, and plugins for design, from research to systems, UI, interaction, and delivery. **111 skills and 34 commands across 9 plugins.**

### Plugins

| Plugin | Skills | Commands | Description |
| --- | --- | --- | --- |
| design-research | 14 | 4 | User research, qualitative and quantitative: personas, empathy maps, journey maps, interviews, usability testing, card sorting, surveys, behavioural analytics, and qual-quant triangulation. |
| design-systems | 11 | 3 | Build and maintain design systems: tokens, components, accessibility, theming, motion, governance, and localization. |
| ux-strategy | 12 | 3 | Shape product direction: competitive analysis, design principles, experience mapping, information architecture, content strategy, and service blueprints. |
| ui-design | 19 | 5 | Craft polished interfaces: layout grids, color systems, typography, responsive design, data viz, Gestalt/perceptual principles, and platform conventions. |
| interaction-design | 22 | 5 | Design meaningful interactions: micro-animations, state machines, gestures, feedback, cognitive laws, forms, onboarding, navigation, search, and conversational UX. |
| prototyping-testing | 10 | 5 | Validate designs: prototyping strategies, usability testing, heuristic evaluation, and A/B experiments. |
| design-ops | 9 | 3 | Streamline operations: critique frameworks, handoff specs, sprint planning, team workflows, design debt, and impact reporting. |
| designer-toolkit | 7 | 4 | Essential utilities: design rationale, presentations, case studies, UX writing, system adoption, and design negotiation. |
| visual-critique | 7 | 2 | Visual critique: hierarchy, brand consistency, composition, typography, colour, affordance, and information density. |

These nine plugins ship from **this** repo — none of them has a separate repo, and there is nothing to clone. After adding the marketplace, install one by name:

```
/plugin install ux-strategy@designer-skills
```

### All commands

| Command | Plugin | Description |
| --- | --- | --- |
| `/design-ops:handoff` | design-ops | Run the full handoff workflow — specs, measurements, assets, states, and a QA checklist — and output a developer-ready package. |
| `/design-ops:plan-sprint` | design-ops | Run a design sprint end to end — challenge framing, schedule, exercises, and prototype test plan. |
| `/design-ops:setup-workflow` | design-ops | Set up a team's operating rhythm end to end — rituals, task flow, tooling, review gates, and version control. |
| `/design-research:discover` | design-research | Run a full user research cycle — persona creation, empathy mapping, and journey mapping for a product or feature. |
| `/design-research:interview` | design-research | Prepare an interview script or summarize an interview transcript into structured insights. |
| `/design-research:synthesize` | design-research | Synthesize research data into affinity diagrams, themes, and actionable insights. |
| `/design-research:test-plan` | design-research | Run the full usability study workflow — research questions, participant criteria, tasks, metrics, and facilitation guide. |
| `/design-systems:audit-system` | design-systems | Run a comprehensive audit of an existing design system for consistency, completeness, and accessibility. |
| `/design-systems:create-component` | design-systems | Scaffold a full component specification end to end — props, states, variants, accessibility, and documentation. |
| `/design-systems:tokenize` | design-systems | Extract tokens from an existing design or stylesheet and organise them — naming, structure, and theme mapping. |
| `/designer-toolkit:build-presentation` | designer-toolkit | Build a design presentation end to end — audience framing, narrative structure, and supporting rationale. |
| `/designer-toolkit:start-here` | designer-toolkit | Find where to start in the collection — name what you're working on and get routed to one command, the two that follow it, and the stages you can skip. |
| `/designer-toolkit:write-case-study` | designer-toolkit | Build a portfolio case study end to end — project framing, process narrative, outcomes, and visuals. |
| `/designer-toolkit:write-rationale` | designer-toolkit | Write design rationale for a set of decisions, linking each to user needs, business goals, and principles. |
| `/interaction-design:design-form` | interaction-design | Design a form end to end — structure, decision points, chunking, validation, errors, and completion. |
| `/interaction-design:design-interaction` | interaction-design | Design a complete interaction flow for a feature or component. |
| `/interaction-design:design-onboarding` | interaction-design | Design a first-run experience end to end — activation path, progressive disclosure, and time to first value. |
| `/interaction-design:error-flow` | interaction-design | Design an error flow end to end — prevention, detection, messaging, and recovery paths. |
| `/interaction-design:map-states` | interaction-design | Model a component's states and transitions end to end — states, events, guards, and edge cases. |
| `/prototyping-testing:evaluate` | prototyping-testing | Run a heuristic evaluation end to end — expert review against heuristics with severity ratings and recommended fixes. |
| `/prototyping-testing:experiment` | prototyping-testing | Design an A/B experiment end to end — hypothesis, variants, primary metric, and sample size. |
| `/prototyping-testing:explore-options` | prototyping-testing | Run a parallel exploration end to end — frame the decision, build a spread of behaviourally distinct concepts, pressure-test each, and converge with a decision record. |
| `/prototyping-testing:prototype-plan` | prototyping-testing | Create a prototyping and testing plan for a design initiative. |
| `/prototyping-testing:test-plan` | prototyping-testing | Choose a testing method and build the plan around it — method selection, task scenarios, click tests, and accessibility coverage. |
| `/ui-design:color-palette` | ui-design | Run the full colour workflow — tonal scales, semantic mapping, contrast checks, dark mode, and chart colours — and output a documented palette. |
| `/ui-design:design-screen` | ui-design | Design a complete screen layout from a description or requirements. |
| `/ui-design:platform-audit` | ui-design | Audit a design for iOS and Android convention compliance — navigation, controls, typography, and platform-specific gaps. |
| `/ui-design:responsive-audit` | ui-design | Audit a design's responsive behaviour across breakpoints — layout, touch targets, and content reflow. |
| `/ui-design:type-system` | ui-design | Build a typography system end to end — scale, weights, line heights, measure, and responsive behaviour. |
| `/ux-strategy:benchmark` | ux-strategy | Run a competitive benchmark across a set of products — pattern comparison, gap analysis, and opportunity callouts. |
| `/ux-strategy:frame-problem` | ux-strategy | Structure an ambiguous design challenge into a clear problem definition with constraints and criteria. |
| `/ux-strategy:strategize` | ux-strategy | Develop a complete UX strategy for a product or feature area. |
| `/visual-critique:critique-screen` | visual-critique | Run all seven visual critiques on a screen and output a prioritised fix list. |
| `/visual-critique:critique-ux` | visual-critique | Run a focused UX critique on a screen — affordances, information density, and hierarchy — and output a prioritised fix list. |

## What are skills and commands?

**Skills** are domain knowledge units — nouns. They teach Claude about a design topic: how to create a user persona, how to define design tokens, how to write a non-leading interview question.

**Commands** are workflows — verbs. They chain skills together to do a complete job: `/design-research:discover` runs personas, empathy map, and journey map in one go.

You'll mostly reach for commands. The skills run underneath them.

## Pick your starting point

### I'm starting a new product from scratch

Start with research, even if you think you know the users.

```
/design-research:discover
```

Tell Claude: what you're building, who you think the users are, and what problem you're solving. It will run a full discovery cycle — personas, empathy map, journey map — and surface the gaps in your assumptions.

From there, move in sequence:

- `/ux-strategy:frame-problem` — structure the design challenge before you start designing
- `/ui-design:design-screen` — when you're ready to build
- `/interaction-design:design-interaction` — for any flows that have meaningful state or motion
- `/design-systems:create-component` — when patterns start repeating and you need to systemise them

**Minimum install for this path:** design-research, ux-strategy, ui-design, interaction-design

### I'm working on an existing product

Start with a critique, not new work.

```
/visual-critique:critique-screen
```

Drop a screenshot. Get a prioritised fix list covering hierarchy, brand consistency, composition, and typography. This tells you what's actually broken before you add anything new.

Then:

- `/prototyping-testing:evaluate` — run a heuristic evaluation if you want a fuller audit
- `/design-ops:handoff` — if you're in a delivery phase and need specs
- `/design-systems:audit-system` — if you suspect system debt is the root cause

**Minimum install for this path:** visual-critique, prototyping-testing, design-ops

### I have a specific deliverable to produce

Go directly to the plugin that covers it. You don't need everything.

| What you need to produce | Plugin | Command |
| --- | --- | --- |
| User personas | design-research | — |
| Interview script | design-research | `/design-research:interview` |
| Journey map | design-research | — |
| Competitive analysis | ux-strategy | `/ux-strategy:benchmark` |
| Colour palette | ui-design | `/ui-design:color-palette` |
| Typography system | ui-design | `/ui-design:type-system` |
| Component spec | design-systems | `/design-systems:create-component` |
| Design tokens | design-systems | `/design-systems:tokenize` |
| Usability test plan | prototyping-testing | `/prototyping-testing:test-plan` |
| Developer handoff | design-ops | `/design-ops:handoff` |
| Design rationale | designer-toolkit | `/designer-toolkit:write-rationale` |
| Case study | designer-toolkit | `/designer-toolkit:write-case-study` |

That covers the most common asks. For all 107 skills — including the ones without a command in front of them — see the [skill index](./INDEX.md).

### I'm building with AI and need to design the AI experience

This collection covers conventional design. For designing AI products specifically — model interaction, alignment reasoning, error personality, agent orchestration — use the companion collection:

```
/plugin marketplace add Owl-Listener/ai-design-skills
```

The two collections are designed to work alongside each other.

## Recommended install for most designers

If you're not sure where to start, install these five and you'll have coverage across the full design cycle, plus the router that tells you where to begin:

```
/plugin install design-research@designer-skills
/plugin install ux-strategy@designer-skills
/plugin install ui-design@designer-skills
/plugin install design-ops@designer-skills
/plugin install designer-toolkit@designer-skills
```

`designer-toolkit` is the one carrying `/start-here`, so install it even if you want nothing else from it.

Add others as you need them. The plugins are lightweight — installing more doesn't slow things down.

## A note on sequence

The plugins aren't a strict pipeline, but there's a natural grain to them:

**design-research → ux-strategy → ui-design / interaction-design → design-systems → design-ops**

Research informs strategy. Strategy shapes UI decisions. Patterns in UI become system components. Systems flow into ops. Working against this grain is fine — but if something feels hard, it's often because a step earlier in the sequence was skipped.

## Why this exists

Most design knowledge is written for humans to read and interpret. An agent gets none of that nuance. It reads what we wrote literally, and guesses where we left the meaning out, and the guesses pile up into something hollow. This suite writes the judgment down: what a thing is for, when to use it, and what to never do. Taste, made legible.

## Questions?

Open an issue. If something isn't working the way you expected, or if a skill output feels wrong for your context, that's signal worth capturing.

## Contributing

Contribute to a collection in the repo that hosts it. The nine design-practice plugins live here, so skills and fixes for them — `ux-strategy` included — are PRs against this repo. The other four collections take contributions in their own repos, linked in the table above. Add a skill, ship its plugin manifest in the same commit, and open a PR.
PRs for new skills or structural changes without a corresponding open issue will be closed without review.

## Community Integrations

Tools and plugins built on top of designer-skills:

IntegrationDescriptionMaintainerdesign-library-pluginClaude Code plugin exposing designer-skills via /design-process, with keyword activation across wireframe, prototype, user research, design sprint, and handoff workflows@zeta92

If you've built something on top of this collection and want it listed here, open an issue.

## License

MIT.

By MC Dean · [MC Percolates on Substack](https://marieclairedean.substack.com)
