# Settings Triage, Antipatterns & Controls Reference

Use this guide alongside `SKILL.md` when evaluating borderline settings, catching structural antipatterns, choosing controls, or checking whether a missing setting genuinely deserves to be added.

---

## 1. Detailed 4-Step Triage Criteria

Apply these four tests **in order** to every product/preference setting (after skipping exempt Account/Security/Billing/Team modules). Stop at the first test that fits.

### Test 1 — `Delete` (Automate or Smart-Default)
Delete the setting and handle it in code whenever any of these hold:
- **Platform or browser bug workaround:** Fixing an OS-specific freeze, scroll jitter, or driver quirk is an engineering fix (or silent runtime detection), never a user decision.
- **Obvious baseline hygiene:** Pausing off-screen rendering when minimized, respecting OS `prefers-reduced-motion` by default, or flushing unsaved drafts on tab close should simply happen automatically.
- **Opaque internal thresholds:** Millisecond debounce intervals (`autoSaveIntervalMs`), buffer sizes, retry counts, or cache TTLs that ordinary users cannot reason about and can easily break.
- **Unfinished experiments:** Half-baked flags carrying disclaimers like *"may cause unexpected issues"* do not belong in mainstream settings.

### Test 2 — `Move` (Relocate Out of Settings)
Move the item out of Settings when it is not a durable preference:
- **Standalone tools & diagnostics:** Benchmarks, network/GPU testers, cache analyzers, or log bundlers belong under **Help / Diagnostics / Tools**, not mixed with daily preferences.
- **Live in-context controls:** Anything users adjust while actively reading, writing, playing, or editing (editor font size, focus/zen mode, active AI tone/length, playback speed, canvas zoom) belongs directly in the main workspace toolbar/popover—persisted automatically without a trip to Settings.

### Test 3 — `Merge` (Consolidate into Outcome Presets)
Merge multiple controls into one plain-language choice when:
- **Multiple knobs serve one perceived outcome:** FPS cap, canvas resolution, anti-aliasing, and background animation switches all control the single question *"Do I want richer visuals or smoother battery/GPU performance?"* Collapse them into one preset (e.g., `Visual Performance: Auto / Balanced / Battery Saver`).
- **Overlapping or mutually exclusive toggles:** Two switches that can contradict each other (e.g., *"Static Mode"* vs *"Enable Native Blur Background"*) must become a single mutually exclusive selector (e.g., `Background Style: Dynamic / Static / Native Blur`).

### Test 4 — `Advanced` vs `Keep`
Only items surviving Tests 1–3 reach this decision:
- **`Keep` (Main Settings):** High-frequency or high-stakes choices an ordinary user immediately understands without technical background (Theme, Language, Visual Performance preset, Privacy opt-out, Reset to Defaults).
- **`Advanced` (Dedicated `Advanced / Custom` Entry):** Genuinely useful fine-grained overrides for power users or constrained hardware (e.g., manual canvas scale override, custom API Base URL, raw model sampling parameters, raw JSON config). Never move an item to `Advanced` just to avoid deleting or merging it.

---

## 2. Named Antipatterns Catalog

| Antipattern | What It Looks Like | Fix |
| --- | --- | --- |
| **Platform Patch Switch** | *"Fix Linux animation freeze"*, *"Fix Safari scroll jitter"* | `Delete`. Fix root cause or auto-detect runtime silently in code. |
| **Smuggled Tool** | *"1-minute Performance Benchmark [Run]"* sitting at the top of a settings tab | `Move` to Help / Diagnostics menu or remove once smart presets exist. |
| **Inverted & Overlapping Polarity** | *"Static Mode"* (ON = less motion) next to *"Disable Home Animation"* (ON = off!) next to *"Enable Native Blur"* (ON = heavier GPU) | `Merge` mutually exclusive styles into one selector; rewrite surviving switches in positive framing (`Animated Backgrounds`, never `Disable ...`). |
| **Accordion Fake-Simplification** | Folding 15 raw switches into collapsed accordions on the same screen while keeping every knob untouched | Run Tests 1–3 first. Accordions hide visual clutter without reducing cognitive load. |
| **Advanced Junk Drawer** | Sweeping untriaged toggles into an `Advanced` page with no structure and no search | Only vetted Test-4 power-user items enter `Advanced`, lightly grouped and indexed by global Settings Search. |

---

## 3. Anonymized Before / After Teardown

### Before: Desktop Music Player — "Animation & Performance" (Bloated)
- **Navigation context:** 15 left-sidebar items across 4 groups; inside `Animation & Performance`, **2 secondary tabs** (`Performance & Background` | `Reduce Motion`).
- **9 controls on `Performance & Background`:**
  1. `Performance Benchmark` (*1-minute test comparing FPS, resolution, anti-aliasing* + `[Start]`)
  2. `Static Mode` (*disable geometric background*) `[Switch]`
  3. `Disable Home Animated Background` `[Switch]`
  4. `Enable Player Native Blur Background` (*uses more GPU*) `[Switch]`
  5. `Experimental Animation FPS Limit` (*may cause unexpected issues*) `[Switch]`
  6. `Lyrics Canvas Resolution` (`0.5x | 0.75x | 1x | 1.5x | 2x`)
  7. `Lyrics Canvas Anti-Aliasing` (`Auto | On | Off`)
  8. `Background Throttling` (*pause rendering when minimized*) `[Switch]`
  9. `Fix Linux Lyrics Animation Freeze` `[Switch]`

### Triage Breakdown
| Original Item | Action | Target & Rationale |
| --- | --- | --- |
| `Background Throttling` | `Delete` | Always throttle off-screen rendering automatically when minimized. |
| `Fix Linux Lyrics Animation Freeze` | `Delete` | Auto-detect Linux/driver environment in renderer; never expose to users. |
| `Experimental Animation FPS Limit` | `Delete` (or fold into preset) | Unstable disclaimers erode trust; tie frame pacing to Visual Performance preset. |
| `Performance Benchmark` | `Move` | Relocate to `Help -> Diagnostics` (or retire once Auto performance scaling works). |
| `Enable Player Native Blur Background` | `Move` & `Merge` | Belongs in `Appearance & Performance` as one mutually exclusive `Player Background` option (`Dynamic / Static / Native Blur`), eliminating conflict with Static Mode. |
| `Static Mode` + `Disable Home Animated Background` + `Reduce Motion` sub-tab | `Merge` | Eliminate secondary tab; unify into `Visual Performance` preset (`Auto / High Quality / Battery Saver`) + one 3-state `Reduce Motion` selector (`System / On / Off`, defaults to OS setting). |
| `Lyrics Canvas Resolution` + `Anti-Aliasing` | `Advanced` | Auto-managed by `Visual Performance`; expose only `Canvas Rendering Override` inside dedicated, searchable `Advanced / Custom` for power users (drop unusable `0.5x`). |

### After: Clean Result
- **Secondary tabs eliminated.**
- **Main `Appearance & Performance` section:** Only 3 obvious controls (`Player Background: Dynamic / Static / Native Blur`, `Visual Performance: Auto / High Quality / Battery Saver`, and `Reduce Motion: System / On / Off`).
- **Ordinary user experience:** Works smoothly on Day 1 with `Auto` and OS-matched motion—0 tweaks needed.
- **Power users:** Search *"resolution"* or *"anti-aliasing"* to jump straight to `Advanced / Custom -> Rendering`.

---

## 4. Control Selection, Polarity & Narrow-Screen Degradation

| Control | Use When | Hard Rules | Mobile / Narrow-Screen Rule |
| --- | --- | --- | --- |
| **Switch** | Independent binary state | Positive framing ONLY (`Animated backgrounds`, never `Disable animated backgrounds`). Applies immediately—no Save button. | Label left, switch right (`min-height: 44–48px` tap target). |
| **Segmented Control** | 2–4 mutually exclusive options (`System / Light / Dark`) | Keep labels 1–2 words; never wrap awkwardly. | Degrade to **single-select list or bottom sheet** when >3 options or labels exceed ~10 chars. |
| **Select / Radio List** | 5+ mutually exclusive choices (Language, Model list) | Include concise metadata badges where helpful; support search if >10 items. | Open native-feeling **bottom sheet** or single-level picker view. |
| **Slider** | Continuous value with immediate visual feedback (Volume, Zoom) | Show readable anchor labels + numeric value; avoid exposing internal ms/raw float ranges to novices. | Stack label above full-width slider with generous thumb target. |
| **Action Button** | One-off command (`Export Data`, `Reset to Defaults`) | Visually separate from state toggles; require confirmation dialog for destructive actions. | Full-width or clearly aligned action row; destructive confirmation via bottom sheet/dialog. |

---

## 5. Restrained Addition Checklist

Only suggest adding a setting when the product has a **real missing gap** in one of these 6 areas:

1. **Privacy & Data Consent:** Opt-out of model training, analytics/telemetry control, local vs cloud storage transparency.
2. **Cost & Usage Guardrails:** API budget caps, token/quota alerts, or confirmation before paid actions.
3. **Destructive / Irreversible Safeguards:** Clear history, delete local data, revoke access.
4. **Data Portability & Backup:** Export/import user data or settings profile.
5. **Reset to Defaults:** Per-section or global recovery path so users can experiment safely.
6. **Hardcoded High-Frequency Personal Preferences:** Essential ergonomics currently locked in code (Theme/Dark mode, Interface language, essential notifications, key accessibility like OS-respecting Reduce Motion).

**Forbidden filler additions (never suggest):** micro-spacing/pixel-padding sliders, debug log verbosity toggles for general users, redundant on/off switches for core product features, or notification matrices with 15+ granular checkboxes on Day 1.
