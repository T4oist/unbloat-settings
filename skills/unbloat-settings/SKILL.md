---
name: unbloat-settings
description: Use when designing, building, auditing, or refactoring software or website settings pages, preferences panels, or configuration UIs—especially when settings feel bloated, confusing, deeply nested, crowded with developer knobs, or when deciding what settings to remove, merge, move, add, or isolate in Advanced.
---

# Unbloat Settings

Turn bloated, developer-exposed settings pages into calm, intuitive, out-of-the-box-friendly interfaces inspired by Apple System Settings (macOS/iOS) and Antigravity.

**Language Rule:** Always write your diagnosis, discussion, and refactor plan in the language of the user's request. Write UI labels, option names, and code copy in the target application's language (if the user asks in Chinese about an English-UI codebase, write the report in Chinese and keep UI copy in English).

**Modes Supported:**
- **Audit Mode:** Diagnose an existing settings page from source code, screenshots, or a PRD/settings list.
- **Refactor / Build Mode:** Read a codebase (or product spec) to simplify an existing settings experience or design a new one from scratch using the project's existing tech stack and visual design system.

**Scope Boundary:** Focus on settings information architecture, triage, smart defaults, control selection, and settings-specific label clarity (positive toggle polarity, outcome-oriented names)—not full-site microcopy or visual redesigns.

## Two Root Causes

1. **Implementation-shaped menus:** AI and engineers build settings around internal code modules and raw parameters instead of the outcomes ordinary users care about.
2. **Outsourced decisions:** Whenever a default is uncertain or a platform bug appears, teams add another switch instead of making the software behave sensibly automatically.

When a rule below does not cover an edge case, judge against these two root causes.

## Four Hard Rules

Violating any of these is a failure even if the report looks thorough or the refactored code compiles:

1. **Out-of-the-Box First:** An ordinary user must get 90%+ of the ideal experience without opening Settings—or by adjusting at most 1–2 obvious choices. Even when asked for a "feature-rich, customizable" settings page, resist dumping dozens of knobs onto the main screen; solve routine ergonomics with smart defaults and in-context controls first.
2. **No Cosmetic Reshuffling:** Never disguise bloat with prettier cards, extra sub-tabs, or collapsible accordions that leave the same switches intact. Every surviving product setting must earn its spot through the 4-Step Triage Funnel. Conversely, if an existing settings page is already clean and minimal, say so—never invent busywork deletions, empty `Advanced` sections, or filler additions.
3. **Strict Scope Exemption:** Account profile, password/2FA security, billing/invoices, and team members/RBAC administration are **out of scope**. Identify them upfront and skip them completely—do not audit, delete, restyle, or count them toward product category limits.
4. **Plan-Before-Edit & End-to-End Delivery:** In Refactor/Build mode, always present the categorized plan and wait for confirmation before editing code—**unless** the user explicitly instructs you to edit directly without asking (in that case skip the pause only; never skip triage, exemptions, compatibility checks, or the self-check). Once scope is confirmed, implement every approved item end-to-end, including cross-module moves and automatic default logic.

## Input Handling

- **Codebase:** Inspect settings routes/views, config schema, default values, persistence/storage, and i18n strings first. Inventory every product setting and explicitly name any skipped Account/Security/Billing/Team modules.
- **Screenshots or PRD only:** Inventory all visible items, then explicitly list **blind spots** you cannot verify (out-of-the-box defaults, other/unseen categories or tabs, whether global search exists, instant-apply vs explicit save/restart, narrow/mobile behavior) and ask targeted follow-up questions. Never assume unseen states are healthy.

## Standard 5-Step Pipeline

Both modes run Steps 1–4 in order, then branch at Step 5.

### Step 1: Set the Out-of-the-Box Baseline (3–5 lines)

State:
- **Product & ordinary user:** Who uses this daily and what they want to accomplish.
- **Target viewport(s):** Desktop/wide web, mobile/narrow web, or both.
- **Zero-config baseline:** What the app should do automatically with zero setting changes.

### Step 2: Run the 4-Step Triage Funnel

Check Step 4 reference triggers first whenever AI features or borderline controls are present. Evaluate every product/preference setting in strict order (skip exempt Account/Security/Billing/Team items):

| Order | Action | Criterion | Destination |
| --- | --- | --- | --- |
| 1 | `Delete` | Platform/browser bug workarounds, obvious safety/performance defaults (e.g., background throttling), opaque ms/internal thresholds | Remove switch; automate or hardcode a smart default |
| 2 | `Move` | Standalone diagnostics/benchmarks; live canvas/session controls adjusted while working (font size, tone, focus view) | Tools/Help menu (diagnostics) or in-context main UI (live controls) |
| 3 | `Merge` | Multiple technical knobs controlling one perceived outcome (FPS cap, resolution, anti-aliasing, motion switches) | One plain-language outcome preset (e.g., `Visual Performance: Auto / Balanced / Battery Saver`) |
| 4 | `Advanced` vs `Keep` | Survives Steps 1–3, genuinely useful only to power users (`Advanced`) vs high-frequency, plain-language choice for everyday users (`Keep`) | Dedicated `Advanced / Custom` entry (with search) vs Main Settings |

**Never dump untriaged clutter into `Advanced`.** An item may enter `Advanced` only after proving it cannot be deleted, moved, or merged.

### Step 3: Restrained Addition Check

Suggest adding a missing setting **only** when a critical gap exists in one of six areas:
1. Privacy or data-sharing consent (e.g., training opt-out, telemetry)
2. Cost, token, or usage limits
3. Irreversible or destructive safeguards
4. Data export, import, or backup
5. Reset-to-defaults safety net
6. High-frequency personal preference currently hardcoded (e.g., theme, language, essential notifications)

If none are missing, write **"None"**. Never invent filler settings.

### Step 4: Load On-Demand References

Read only the reference files relevant to the current task (do not skip them when their condition matches):

- Read [references/triage-and-antipatterns.md](references/triage-and-antipatterns.md) for borderline triage calls, named antipattern checks, anonymized Before/After teardown, control selection & positive-toggle polarity, narrow-screen control degradation, or addition checks.
- Read [references/layout-blueprint.md](references/layout-blueprint.md) when designing or restructuring navigation, checking small-app (<10 settings) flat layout vs 5–8 category limits, enforcing ≤2-level depth on desktop and mobile/narrow screens, structuring the dedicated `Advanced / Custom` entry, or defining search and apply behavior.
- Read [references/ai-settings.md](references/ai-settings.md) whenever the app includes AI capabilities (models, API keys, prompts, persona, memory, tools/MCP permissions, AI privacy/cost).

### Step 5: Mode-Specific Delivery

#### Audit Mode Output
Deliver in this exact order:
1. **Out-of-the-Box Baseline** (from Step 1)
2. **Core Diagnosis** (root causes observed, citing specific bloat/nesting/polarity issues—or confirm the page is already healthy)
3. **Skipped Exempt Modules** (list Account/Security/Billing/Team modules left untouched, if present)
4. **Blind Spots & Follow-Up Questions** (mandatory when reviewing screenshots or incomplete PRDs)
5. **Item-by-Item Triage Table** (`Item | Action (Delete/Move/Merge/Advanced/Keep) | Reason & Target`)
6. **Restrained Additions** (critical gaps only, or `None`)
7. **Proposed Navigation Skeleton** (flat ≤2-level structure matching target viewport(s), search placement, and dedicated `Advanced` entry if needed—or keep existing layout unchanged when already healthy)

#### Refactor / Build Mode Output
1. **Confirmation Plan** (present and wait unless user explicitly waived confirmation):
   - Include Steps 1–3 summary, **Blind Spots & Open Questions** (if working from screenshots or an incomplete PRD), and Proposed Navigation Skeleton.
   - Split all code edits into two selectable groups:
     - **Group A — Settings-Layer Changes:** Pruned/merged controls, navigation flattening, dedicated `Advanced` entry, search, smart defaults, positive-polarity labels.
     - **Group B — Cross-Module Changes:** In-context controls moved into main business screens/menus, automatic runtime detection replacing deleted bug-patch switches, diagnostic tools moved to Help/Tools.
   - Include **Config Compatibility & Migration Notes** *(if refactoring existing code; N/A for greenfield builds)*: How removed/merged keys fall back safely or migrate without breaking persisted user settings.
2. **End-to-End Implementation:** Using the project's existing framework, component library, i18n locale files, and visual style, implement every confirmed Group A and Group B item completely. Keep translation keys in sync and do not leave stubbed moves or unimplemented auto-defaults.
3. **Anti-Goal Self-Check (Mandatory before finishing):** Verify and report pass/fail on all five:
   - [ ] Real decision count and cognitive load actually decreased (no cosmetic accordion/tab reshuffling)
   - [ ] Ordinary users can use the app comfortably out of the box with 0–2 tweaks
   - [ ] `Advanced / Custom` holds only vetted power-user items and is discoverable via search
   - [ ] Exempt Account/Security/Billing/Team modules were untouched
   - [ ] Approved cross-module moves and legacy config compatibility *(if applicable)* are implemented end-to-end

## Common Rationalizations

| Excuse | Reality |
| --- | --- |
| "The user asked for 'full-featured and customizable', so add every knob" | Users want effortless control, not a cockpit on Day 1. Use smart defaults and in-context controls; isolate vetted power-user knobs in searchable `Advanced`. |
| "A collapsed accordion on the same page cleans it up" | Cosmetic reshuffling. Delete bug fixes/obvious defaults, move tools/live controls out, and merge overlapping knobs first. |
| "Account, Security, Billing, and Team are inside `/settings`, so tidy them too" | Strictly exempt. Skip them completely and exclude them from the 5–8 product category limit. |
| "Keep the OS/browser bug toggle in Advanced just in case" | Platform bugs belong in automatic runtime detection or code fixes, never in user settings. |
| "Only one screenshot was shared, so assume defaults and search are fine" | Never assume unseen states. Explicitly list blind spots and ask targeted follow-up questions. |
| "Give this 6-setting app a sidebar and search bar so it feels polished" | Apps with <10 product settings belong on one flat page with 2–3 groups—no sidebar, no search bar, no empty `Advanced` entry. |
