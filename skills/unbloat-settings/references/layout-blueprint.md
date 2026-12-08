# Cross-Stack Settings Layout Blueprint (Desktop & Mobile)

Framework-agnostic information architecture and interaction rules inspired by Apple System Settings (macOS & iOS) and Antigravity. Apply these structural rules using the target project's **existing** UI framework, component library, and visual design system.

---

## 1. Scale-Adaptive Structure

Match layout complexity to actual setting count (count **product/preference settings only**; exempt Account, Security, Billing, and Team modules are excluded from every count below):

| Product Setting Count | Required Layout | What to Avoid |
| --- | --- | --- |
| **Small (< ~10 settings)** | **Single flat page** with 2–3 cleanly titled group cards. | Do **not** add a left sidebar, search bar, or empty `Advanced` section just to look "enterprise". |
| **Standard (10–40 settings)** | **Single-level navigation** (up to 5–8 top-level product categories) + flat grouped cards per category. | Do **not** mirror every internal code module into 12–20 tiny sidebar items. |
| **Power-Rich (with vetted power-user knobs)** | Standard 5–8 categories + **1 visually separated `Advanced / Custom` entry** at the end + **Global Live Search**. | Never add a third navigation tier or scatter advanced knobs across random tabs. |

---

## 2. Dual-Platform Depth Ceiling (Strictly ≤ 2 Levels)

Every product setting must be reachable in **at most 2 structural levels** regardless of viewport:

### Desktop / Wide Web (`>= 768px`)
- **Level 1:** Single-level left navigation sidebar (5–8 product categories max, lightly grouped only if helpful).
- **Level 2:** Flat grouped setting cards in the main pane (comfortable readable measure, ~640–760px max width).
- **Forbidden:**
  - Secondary horizontal tabs inside a settings category (e.g., `Animation & Performance -> [Tab 1 | Tab 2]`). Merge or recategorize instead.
  - Multi-hop sub-page mazes where clicking a setting jumps to another page, which jumps to another page.
- **Permitted exception:** Editing a single complex sub-entity (e.g., rebinding one shortcut or configuring one external integration) may expand inline or open a **single-layer modal/drawer** with 1-click return.

### Mobile App / Narrow Responsive Web (`< 768px`)
*(Small apps with <10 product settings stay single-page flat on mobile too—no unnecessary drill-down.)*
- **Level 1 (Settings Index):** Grouped inset list of categories with icon, title, optional 2–3 word current-state preview (e.g., `System · Auto`), and chevron.
- **Level 2 (Category Detail):** Single-level push detail view (iOS Settings pattern) with back button returning directly to Level 1 in 1 tap.
- **Forbidden:**
  - Cramming a desktop sidebar or a horizontally scrolling 8-tab bar onto narrow screens.
  - 3+ level push chains (`Index -> Category -> Subcategory -> Detail`) or secondary tabs inside a detail view.
- **Touch & stacking rules:**
  - Minimum `44–48px` row tap height.
  - Switches stay horizontal (label left, switch right).
  - Sliders, text inputs, and multi-option controls stack vertically (label above, full-width control below); degrade wide segmented controls (>3 items or long labels) to a single-select list or bottom sheet.

---

## 3. Dedicated `Advanced / Custom` Entry

Place all surviving power-user customizations into one predictable home rather than scattering them across everyday screens:

- **Placement:** Anchored at the bottom of the product navigation list, visually separated by a divider or dedicated `Advanced` section header.
- **Eligibility gate:** Only controls that already survived `Delete`, `Move`, and `Merge` belong here. Never use `Advanced` as a dumping ground for untriaged clutter.
- **Internal organization:** Lightly grouped by topic (e.g., *Rendering*, *Model Parameters*, *Network*), with a brief top note signaling these overrides are optional and defaults work for most users.
- **Recovery:** Include a visible **Reset Advanced to Defaults** action.
- **Developer escape hatch (optional):** For developer-facing apps (IDEs, CLI companions, power tools), optionally offer a single `Open Raw Config (JSON)` action rather than building UI controls for obscure edge-case flags.

---

## 4. Global Live Search

Search is what makes isolating power-user controls into `Advanced / Custom` painless:

- **When required:** Mandatory once total product settings exceed **~15 items** OR whenever an `Advanced / Custom` entry exists. Omit on tiny (<10 item) single-page settings.
- **Placement:** Pinned at the top of the desktop sidebar (or top of the mobile Level-1 Settings Index).
- **Indexing contract:** Search must match:
  1. Setting titles and descriptions across **both Main Settings and `Advanced / Custom`**
  2. Everyday **synonyms** (e.g., searching *"GPU"*, *"lag"*, or *"battery"* finds `Visual Performance`; searching *"temperature"* or *"endpoint"* jumps directly into `Advanced -> AI Model Parameters`)
- **Interaction:** Selecting a search result navigates directly to the item and briefly highlights it—no manual hunting.

---

## 5. Apply Behavior & Safety Net

- **Instant Apply by Default:** Standard toggles, presets, and selectors apply immediately on change. Do **not** force users to scroll to the bottom for a `Save` button.
- **Explicit Apply / Confirmation ONLY When Required:**
  - Multi-field credentials or endpoints (`API Key` + `Base URL` with `Test Connection` + `Save`)
  - Changes that trigger a network reconnect, app restart, or billing/cost impact
  - Destructive actions (`Clear Memory`, `Delete Local Data`, `Reset All Settings`)
- **Reset to Defaults:** Provide a clear, safe way to restore sensible defaults (per-section for heavy areas like `Advanced`, or global for simple apps) so users never fear breaking the software.

---

## 6. Exempt Account & Organization Modules

When auditing or restructuring a website `/settings` area that contains **Account Profile, Password/2FA Security, Billing/Invoices (subscription plans and invoices—distinct from product-level BYOK/AI usage caps), or Team Members/RBAC**:
- **Do not** audit, prune, flatten, or redesign those routes.
- **Do not** count them against the 5–8 product category cap.
- Leave their existing list-to-detail flows intact (e.g., `/settings/team/:id`).
