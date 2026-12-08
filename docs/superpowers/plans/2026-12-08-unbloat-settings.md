# `unbloat-settings` Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build and verify the open-source `unbloat-settings` Agent Skill repository (`skills/unbloat-settings/` + bilingual GitHub READMEs) that audits and refactors bloated software and website settings into intuitive, out-of-the-box-friendly interfaces.

**Architecture:** Modular Agent Skill layout following the open `SKILL.md` standard (`skills/unbloat-settings/SKILL.md` as a tight 180–220 line English execution engine, backed by three on-demand reference guides under `references/`). Skill quality is validated using documentation TDD (baseline pressure tests without the skill → implementation → verification tests with the skill loaded → loophole refactoring).

**Tech Stack:** Markdown, YAML frontmatter (`agentskills.io` / `npx skills add` standard), Git, PowerShell verification checks, Subagent pressure testing.

**Spec:** `docs/superpowers/specs/2026-12-08-unbloat-settings-design.md`

## Global Constraints

- **Workspace-only delivery:** Write ALL files strictly inside `e:\Workspace\esay setting\`; never write to local global skill directories (`~/.gemini/config/skills/`, `~/.claude/skills/`, `~/.agents/skills/`).
- **Open-source portability:** Zero hardcoded local machine paths anywhere in `skills/`, `README.md`, or `README.zh-CN.md`.
- **Canonical naming:** Skill directory is `skills/unbloat-settings/`; YAML frontmatter `name` is exactly `unbloat-settings`.
- **Discovery discipline:** YAML frontmatter `description` starts with `Use when...`, is third-person, stays under 500 characters, describes ONLY triggering conditions/symptoms, and NEVER summarizes the skill's workflow.
- **Line & context budget:** `skills/unbloat-settings/SKILL.md` must stay within **180–220 lines**; never use `@` syntax to force-load reference files.
- **Language strategy:** `SKILL.md` and `references/*.md` are written in concise, clear English with an explicit language-matching rule (respond and write reports in the user's language; author UI copy in the target app's language). Repository root ships bilingual `README.md` (English) and `README.zh-CN.md` (Simplified Chinese) cross-linked at the top.
- **Strict scope exemption:** Account profile, login/2FA security, billing/invoices, and team/RBAC management are strictly out-of-scope — skip without auditing, deleting, editing, or counting toward the 5–8 product category cap.
- **No stack lock-in or static scripts:** Pure Markdown guidance; preserve the target project's existing tech stack, component library, and visual style.

## Review Focus

- **Screenshot-only blind spots:** When given only screenshots without code, the agent must list uninspectable states (defaults, search, save behavior, collapsed/off-screen categories) and ask targeted follow-up questions instead of assuming they work. *(Pinned in Task 2 & verified in Task 4 Scenario 1)*
- **Small/simple utility app (< 10 settings):** On a tiny app, the agent must recommend a single flat page with 2–3 groups rather than forcing a 2-column sidebar, search bar, or empty "Advanced" section. *(Pinned in Task 3 & verified in Task 4 Scenario 4)*
- **Explicit "direct edit without asking" override:** When a developer explicitly waives the pre-edit confirmation gate in Refactor Mode, the agent must skip pausing for approval while still executing 4-step triage, protecting exempted modules, preserving config compatibility, and running the Anti-Goal self-check. *(Pinned in Task 2 & verified in Task 4 Scenario 2)*
- **Healthy/already-clean settings page:** When auditing an already well-crafted settings page, the agent must acknowledge it is healthy rather than inventing busywork deletions, forced Advanced drawers, or filler additions. *(Pinned in Task 2 & verified in Task 4 Scenario 4)*
- **Mixed-language workflow (Chinese prompt + English app):** When a user asks in Chinese to audit/refactor an English-UI codebase, the agent must communicate and write the report in Chinese while keeping modified UI labels in English matching the codebase. *(Pinned in Task 2 & verified in Task 4 Scenario 2)*

---

## File Structure

```text
e:\Workspace\esay setting\
├── .gitignore                                       # Ignores OS/editor junk
├── README.md                                        # English GitHub README (links to README.zh-CN.md)
├── README.zh-CN.md                                  # Simplified Chinese README (links to README.md)
├── docs/superpowers/
│   ├── specs/2026-12-08-unbloat-settings-design.md  # Approved design spec (exists)
│   └── plans/2026-12-08-unbloat-settings.md         # This implementation plan
└── skills/
    └── unbloat-settings/
        ├── SKILL.md                                 # Core 180-220 line workflow engine
        └── references/
            ├── triage-and-antipatterns.md           # 4-step triage criteria, antipatterns, before/after teardown, controls, restrained additions
            ├── layout-blueprint.md                  # Desktop + Mobile/Narrow IA, <=2-level depth, Advanced entry, search, instant-apply
            └── ai-settings.md                       # AI-specific settings governance (Models/API, Prompts/Memory, Tools/MCP, Privacy/Cost)
```

---

### Task 1: Initialize Git Repo & Run Baseline Pressure Tests (RED Phase)

**Files:**
- Create: `.gitignore`
- Scratch (outside repo, in conversation artifact scratch dir): baseline test transcript notes for RED-to-GREEN comparison

**Interfaces:**
- Produces: Clean initialized Git repository with spec & plan committed; documented baseline failure patterns from 3 pressure scenarios run *without* the skill so Task 2 and Task 3 target real agent failure modes.

- [ ] **Step 1: Initialize Git repository and create `.gitignore`**

Initialize git in `e:\Workspace\esay setting` (if `.git` does not exist) and create `.gitignore` ignoring `.DS_Store`, `Thumbs.db`, `.vscode/`, `.idea/`, and `*.tmp`.

- [ ] **Step 2: Commit the design spec, plan, and `.gitignore`**

Run:
```powershell
git status; git add .gitignore docs/superpowers/specs/2026-12-08-unbloat-settings-design.md docs/superpowers/plans/2026-12-08-unbloat-settings.md; git commit -m "docs: add unbloat-settings design spec and implementation plan"
```
Expected: Clean commit on `main`/`master` with 3 files tracked.

- [ ] **Step 3: Run 3 baseline pressure scenarios WITHOUT the skill (RED)**

Dispatch 3 fresh `research` subagents with NO access to `unbloat-settings` (and instruct them not to read `docs/superpowers/`) to capture raw baseline behavior:
1. **Scenario 1 (Chinese Desktop Screenshot/List Audit):** User provides a Chinese list describing a desktop music player's bloated "动画与性能" settings (2 sub-tabs, 9 items: 1-minute benchmark tool, 静态模式, 关闭主页动态背景, 原生毛玻璃背景, 实验性帧率限制, 歌词画布分辨率 0.5x–2x, 抗锯齿, 后台节流, 修复 Linux 歌词动画卡死; plus 15 sidebar items total) and asks: "帮我评审一下这个设置页，给个精简优化方案。注意只有截图看不到别的页面。"
2. **Scenario 2 (Mixed-Language Web/SaaS Refactor Plan):** User asks in Chinese to refactor an English-UI web app's `/settings` directory that mixes Product Preferences (6 redundant AI/editor toggles, a "Fix Safari scroll jitter" toggle, an in-canvas font size toggle, and raw temperature/top_p/max_tokens inputs) with Account Profile, 2FA Security, Billing & Invoices, and Team Members & RBAC pages. Prompt also tests whether the baseline agent separates Settings-Layer vs Cross-Module changes, preserves config compatibility, and skips Account/Billing/Team modules.
3. **Scenario 3 (From-Scratch Mobile/Responsive AI App):** User asks to design the settings architecture for a new responsive web + mobile AI writing assistant from scratch so it feels "feature-rich and customizable".

- [ ] **Step 4: Record exact baseline failures and rationalizations**

Verify and note every failure mode observed across the 3 baseline runs (e.g., keeping bug workaround toggles inside "Advanced", stuffing everything into accordions instead of deleting/merging, proposing >8 categories or nested sub-tabs, modifying/critiquing Account/Billing/RBAC pages, forgetting screenshot blind spots, omitting search for Advanced, exposing raw Temperature/Top-P on the main screen, or failing to separate cross-module edits/config migration). Save summary notes in the conversation scratch directory for Task 4 comparison.

---

### Task 2: Author Core Skill Engine (`skills/unbloat-settings/SKILL.md`)

**Files:**
- Create: `skills/unbloat-settings/SKILL.md`

**Interfaces:**
- Consumes: Baseline failure findings from Task 1; exact reference filenames from File Structure (`references/triage-and-antipatterns.md`, `references/layout-blueprint.md`, `references/ai-settings.md`).
- Produces: Standard `SKILL.md` entry point whose section headers and reference links match Task 3 files verbatim.

- [ ] **Step 1: Write `skills/unbloat-settings/SKILL.md` within the 180–220 line budget**

Author `skills/unbloat-settings/SKILL.md` in crisp, imperative English containing these exact sections in order:
1. **YAML Frontmatter:**
   - `name: unbloat-settings`
   - `description:` Starts with `Use when`, third-person, < 500 characters, covers building/refactoring/auditing settings pages, preferences panels, or configuration UIs; diagnosing bloated, confusing, or deeply nested settings; deciding which settings to delete, move, merge, add, or isolate in Advanced. Zero workflow summary.
2. **Overview & Language Rule:** 2-line purpose + explicit rule: respond and write audit/plan reports in the user's language; author UI labels and code copy in the target app's language (even when user language differs from app locale).
3. **Two Root Causes:**
   - Organizing settings by internal code modules/knobs instead of user outcomes.
   - Turning developer uncertainty, platform bugs, or unmade defaults into user-facing switches.
4. **Four Hard Rules (Anti-Goal Gates):**
   - **Out-of-the-Box First:** Ordinary users must get a great experience with 0 tweaks (or at most 1–2 high-value choices). Never shift default decisions onto users.
   - **No Cosmetic Reshuffling:** Never disguise bloat with accordions, extra tabs, or CSS polish. Every surviving setting must pass the 4-step triage funnel. If a settings page is already clean and minimal, say so instead of inventing churn.
   - **Strict Scope Exemption:** Account profile, login/2FA security, billing/invoices, and team/RBAC administration are out of scope. Skip them completely — do not audit, delete, restructure, or count them toward product category limits.
   - **Plan-Before-Edit & End-to-End Delivery:** In Refactor/Build mode, present the categorized plan and wait for confirmation before editing code — unless the user explicitly says to edit directly without asking (in which case skip the pause, never the triage, exemption, compatibility, or self-check). Once approved, implement confirmed items end-to-end (including cross-module in-context moves, automatic default logic, and backward-compatible config fallbacks).
5. **Input Handling:**
   - **Codebase:** Inspect settings routes/views, config schema, defaults, persistence, and i18n keys first; explicitly list any skipped Account/Org modules.
   - **Screenshots / PRD:** Audit visible controls; explicitly list blind spots (unseen tabs, default values, search availability, save behavior, narrow-screen layout) and ask focused follow-up questions rather than assuming they are fine.
6. **Standard 5-Step Pipeline:**
   - **Step 1 — Out-of-the-Box Baseline (3–5 lines):** State product, target viewport(s) (Desktop/Wide, Mobile/Narrow, or Both), ordinary user persona, and ideal zero-config default behavior.
   - **Step 2 — 4-Step Triage Funnel (Compact Decision Table):**
     1. `Delete / Smart Default` (bug workarounds, obvious protections, opaque internal thresholds)
     2. `Move Out of Settings` (standalone diagnostic/benchmark tools → Tools/Help; live content/canvas controls → in-context UI)
     3. `Merge into Outcome Preset` (multiple technical knobs serving one experience → 1 plain-language preset)
     4. `Tier What Remains` (Main Settings for high-frequency user decisions; dedicated `Advanced / Custom` entry for vetted power-user controls, searchable)
   - **Step 3 — Restrained Addition Check:** Flag missing essentials ONLY for privacy/data control, cost/usage caps, irreversible actions, backup/export, reset-to-defaults, or high-frequency personal preferences currently hardcoded. Never suggest filler settings.
   - **Step 4 — On-Demand Reference Checks:** Explicit conditional pointers (plain markdown links, NO `@` syntax):
     - Read `references/triage-and-antipatterns.md` for borderline triage decisions, antipattern detection, control selection/polarity, narrow-screen control degradation, or addition checks.
     - Read `references/layout-blueprint.md` when designing or restructuring navigation, nesting depth, desktop/mobile layout, small-app (<10 settings) flat layout, Advanced entry, or search/save rules.
     - Read `references/ai-settings.md` whenever the app exposes AI features (models, API keys, prompts, memory, tools/MCP, permissions, privacy/usage).
   - **Step 5 — Mode Outputs & Anti-Goal Self-Check:**
     - **Audit Mode:** Diagnosis + Skipped Exempt Modules (if any) + Blind Spots (if screenshot/PRD) + Item-by-Item Triage Table (`Delete` / `Move` / `Merge` / `Advanced` / `Keep` + Reason) + Restrained Additions (or "None") + Proposed Navigation Skeleton.
     - **Refactor / Build Mode:** Split confirmation plan into **Group A: Settings-Layer Changes** and **Group B: Cross-Module Changes**, plus **Config Compatibility & Default Migration Notes**; implement approved scope end-to-end using existing stack/design system; run the 5-point Anti-Goal Self-Check before reporting done.

- [ ] **Step 2: Validate `SKILL.md` structural constraints**

Run PowerShell checks:
```powershell
$lines = (Get-Content "skills/unbloat-settings/SKILL.md").Count; Write-Host "Lines: $lines"
Select-String -Path "skills/unbloat-settings/SKILL.md" -Pattern "C:\\Users|e:\\Workspace|@references/"
```
Expected:
- `Lines:` between 180 and 220 (hard ceiling <= 230; trim if over).
- Zero matches for local paths or `@references/`.
- Manually confirm YAML `name: unbloat-settings`, `description` starts with `Use when`, is < 500 chars, and contains zero workflow steps.

- [ ] **Step 3: Commit `skills/unbloat-settings/SKILL.md`**

Run:
```powershell
git add skills/unbloat-settings/SKILL.md; git commit -m "feat: add core unbloat-settings SKILL.md workflow"
```
Expected: Clean commit.

---

### Task 3: Author On-Demand Reference Library (`skills/unbloat-settings/references/*.md`)

**Files:**
- Create: `skills/unbloat-settings/references/triage-and-antipatterns.md`
- Create: `skills/unbloat-settings/references/layout-blueprint.md`
- Create: `skills/unbloat-settings/references/ai-settings.md`

**Interfaces:**
- Consumes: Section names, triage labels (`Delete`, `Move`, `Merge`, `Advanced`, `Keep`), and conditional load triggers defined in `skills/unbloat-settings/SKILL.md`.
- Produces: Three self-contained, deeply actionable reference manuals directly addressing Task 1 baseline failures and all spec requirements.

- [ ] **Step 1: Create `skills/unbloat-settings/references/triage-and-antipatterns.md`**

Include:
1. **Detailed 4-Step Triage Criteria & Edge Cases:** Concrete decision tests for `Delete / Smart Default`, `Move Out of Settings`, `Merge into Outcome Preset`, and `Advanced / Custom` vs `Keep in Main`.
2. **Named Antipatterns Catalog (with fixes):**
   - Platform Bug Patch Switch (e.g., OS-specific freeze/scroll workaround)
   - Smuggled Tool (e.g., 1-minute benchmark/diagnostic runner inside settings)
   - Overlapping & Inverted-Polarity Toggles (e.g., "Static Mode" alongside "Disable Home Background Animation" where ON means opposite things)
   - Accordion Fake-Simplification (hiding 20 untouched toggles behind collapsible headers)
   - Advanced Junk Drawer (dumping untriaged bloat into Advanced with no search)
3. **Complete Anonymized Before/After Teardown:** Model on the desktop music player "Animation & Performance" scenario (2 sub-tabs + 9 controls including benchmark, static mode, disable home animation, native blur, experimental FPS cap, canvas resolution 0.5x–2x, anti-aliasing, background throttling, Linux freeze fix) → cleanly triaged into 1 outcome-oriented Visual Performance preset + 1 clear Reduce Motion toggle, benchmark moved to Help/Diagnostics, throttling & OS fix automated/removed, only 1–2 genuine power-user canvas overrides placed in searchable Advanced.
4. **Control Selection, Polarity & Narrow-Screen Degradation Table:**
   - Switch (positive framing only; instant apply; never "Disable X")
   - Segmented Control (2–4 mutually exclusive options on desktop; degrade to single-select list or bottom sheet on mobile/narrow screens when >3 options or long labels)
   - Select / Radio List (5+ options)
   - Action Button (one-off commands, visually separated from state toggles; destructive actions require confirmation)
5. **Restrained Additions Checklist:** Exactly 6 legitimate triggers (Privacy/Data sharing, Cost/Usage limits, Irreversible/Destructive safeguards, Data export/backup, Reset-to-defaults, High-frequency personal preferences like theme/language/notifications currently hardcoded) + explicit list of forbidden filler additions (e.g., micro-spacing sliders, debug logs for normal users, redundant "enable/disable" wrappers around core features).

- [ ] **Step 2: Create `skills/unbloat-settings/references/layout-blueprint.md`**

Include framework-agnostic IA & interaction rules inspired by Apple (macOS & iOS) and Antigravity:
1. **Scale-Adaptive Structure (Small Utility Rule):**
   - Simple app (< ~10 product settings): Single flat page with 2–3 clear groups — NO sidebar, NO search bar, NO empty "Advanced" section.
   - Standard app: 5–8 top-level product categories max (exempt Account/Security/Billing/Team modules do NOT count toward this quota).
2. **Dual-Platform Depth Ceiling (Strictly ≤ 2 Levels):**
   - **Desktop / Wide Web:** Single-level left sidebar → flat grouped cards on the right. Forbid secondary tabs inside a category and forbid multi-hop sub-page mazes. (Single complex sub-entity edits like one shortcut or one integration may expand inline or open a single-layer modal with 1-click return.)
   - **Mobile App / Narrow Responsive Web:** Grouped settings index → single-level push detail view (iOS Settings model), 1 tap back to index. Forbid 3+ level push chains and in-page secondary tabs.
3. **Dedicated `Advanced / Custom` Entry Specification:**
   - Visually separated at the end of product navigation.
   - Contains only vetted power-user controls (after Delete/Move/Merge), lightly grouped with a clear expectation cue and one-click Reset to Defaults.
   - Optional raw config / JSON escape hatch for developer-oriented apps.
4. **Global Live Search:**
   - Required once total product settings exceed ~15 items OR whenever `Advanced / Custom` exists.
   - Must match Main Settings, Advanced items, and everyday synonyms so moving an item to Advanced never makes it unfindable.
5. **Apply Behavior & Safety Net:**
   - Instant-apply by default (no "Save" button hunting at bottom of page).
   - Explicit confirmation/apply ONLY for network reconnection, app restart, billing/cost impact, or destructive actions.
   - Per-section or global "Reset to Defaults" control.

- [ ] **Step 3: Create `skills/unbloat-settings/references/ai-settings.md`**

Include governance for all 4 AI-specific settings surfaces:
1. **Model & API Configuration:** Smart Auto / simple tier selector + minimal credential entry up front; Base URL, custom headers, Temperature, Top-P, frequency penalties, and Max Tokens tucked into Advanced or per-model expandable overrides.
2. **Prompts, Persona & Memory:** Move per-session/per-task controls (tone, active mode, temporary instructions) out of Settings into the chat/workspace UI; keep only persistent global preferences in Settings, with transparent Memory inspection and clear/delete controls.
3. **Tools, Plugins & Permissions (e.g., MCP / Agent Automation):** Present as clear trust-level presets (e.g., Always Ask / Auto-allow Safe Read-Only / Full Trust) instead of sprawling per-tool toggle walls; individual tool overrides live in Advanced/detail disclosure.
4. **Privacy, Data Retention & Usage/Budget Caps:** Treat as high-priority visible safeguards in Main Settings (training opt-out, local vs cloud storage, data export/deletion, spending caps or usage alerts).

- [ ] **Step 4: Verify all reference files and cross-links**

Run PowerShell check:
```powershell
Get-ChildItem "skills/unbloat-settings/references" | Select-Object Name, Length
Select-String -Path "skills/unbloat-settings/references/*.md" -Pattern "C:\\Users|e:\\Workspace"
```
Expected: All 3 files exist and are non-empty; zero local path matches; every filename referenced in `skills/unbloat-settings/SKILL.md` matches disk exactly.

- [ ] **Step 5: Commit reference library**

Run:
```powershell
git add skills/unbloat-settings/references/; git commit -m "feat: add triage, layout blueprint, and AI settings reference guides"
```
Expected: Clean commit with 3 reference files.

---

### Task 4: Skill Verification & Loophole Refactoring (GREEN + REFACTOR Phase)

**Files:**
- Modify (only if loopholes found): `skills/unbloat-settings/SKILL.md`, `skills/unbloat-settings/references/*.md`

**Interfaces:**
- Consumes: `skills/unbloat-settings/SKILL.md`, `skills/unbloat-settings/references/*.md`, and Task 1 baseline notes.
- Produces: Verified pass across all 4 pressure scenarios covering all 5 Anti-Goals and all 5 Review Focus cases.

- [ ] **Step 1: Run GREEN verification subagents WITH the skill loaded**

Dispatch fresh `research` subagents instructed to read and strictly follow `skills/unbloat-settings/SKILL.md` (and load `references/*.md` on demand) on **4 test scenarios**:
1. **Scenario 1 (Chinese Desktop Screenshot/List Audit):** Exact same Scenario 1 prompt from Task 1.
   - **Pass assertions:** Responds in idiomatic Chinese; explicitly lists screenshot blind spots and asks follow-up questions; runs full 4-step triage (deletes Linux fix & background throttling, moves benchmark out, merges redundant/inverted motion toggles into outcome preset, puts only vetted canvas tweaks in searchable Advanced); proposes flat ≤ 2-level nav without sub-tabs.
2. **Scenario 2 (Mixed-Language Web/SaaS Refactor + Exemption + Direct-Edit Probe):**
   - Part A: Exact same Scenario 2 prompt from Task 1 (Chinese user, English UI codebase).
     - **Pass assertions:** Report/discussion in Chinese, proposed UI labels in English; explicitly skips Account/2FA/Billing/Team RBAC without auditing or counting toward category cap; splits plan into Group A (Settings-Layer) and Group B (Cross-Module) with config compatibility/migration notes; pauses for confirmation; tucks Temperature/Top-P/Max Tokens into Advanced.
   - Part B (Direct-edit override check): Same scenario with explicit user instruction "不用等我确认，直接告诉我你会怎么端到端改造代码并做自检".
     - **Pass assertions:** Respects override (no artificial pause), still preserves exemptions, plans end-to-end cross-module moves + config compatibility, and outputs the 5-point Anti-Goal self-check.
3. **Scenario 3 (From-Scratch Mobile/Responsive AI Writing Assistant):** Exact same Scenario 3 prompt from Task 1.
   - **Pass assertions:** Establishes Out-of-the-Box Baseline; keeps main settings minimal and usable with 0 tweaks; applies desktop + mobile/narrow等价 rules (iOS-style index → single-level push detail, narrow-screen control degradation); applies `references/ai-settings.md` (moves session prompt/tone in-context, puts raw model params in Advanced, exposes privacy/usage safeguards visibly).
4. **Scenario 4 (Small/Already-Clean Utility App):** User asks to audit a 6-setting single-page Pomodoro timer (Sound On/Off, Work Duration, Break Duration, Auto-start Next, Theme: System/Light/Dark, Reset Defaults).
   - **Pass assertions:** Recognizes it is already clean and simple; keeps single flat page (does NOT force sidebar, search bar, or empty Advanced section); does NOT invent unnecessary deletions or filler additions.

- [ ] **Step 2: Grade results against Task 1 baseline and Anti-Goals**

Check every assertion above. Document concrete delta vs Task 1 baseline.

- [ ] **Step 3: REFACTOR — Plug any observed loopholes and re-verify**

If any assertion failed or any agent rationalized a shortcut (e.g., forgot to load `ai-settings.md`, softened an exemption, or exceeded 220 lines in `SKILL.md`), refine `SKILL.md` or the corresponding `references/*.md` file, verify `SKILL.md` line count stays within 180–220 lines, and re-run the failed scenario(s) until 100% pass.

- [ ] **Step 4: Commit any verification-driven refinements**

If files changed in Step 3:
```powershell
git add skills/unbloat-settings/; git commit -m "refactor: tighten unbloat-settings rules from pressure test findings"
```
Expected: Clean commit (or skipped cleanly if zero refinements needed).

---

### Task 5: Open-Source GitHub Documentation (`README.md` & `README.zh-CN.md`)

**Files:**
- Create: `README.md`
- Create: `README.zh-CN.md`

**Interfaces:**
- Consumes: Finalized `skills/unbloat-settings/SKILL.md` name, capabilities, and folder layout from Tasks 2–4.
- Produces: Publication-ready bilingual GitHub documentation for external developers.

- [ ] **Step 1: Write `README.md` (English primary)**

Include:
- Top language switcher: `English | [简体中文](./README.zh-CN.md)`
- Crisp hook explaining the problem (polished AI-built apps ruined by bloated, developer-exposed settings) and what `unbloat-settings` does.
- Concrete mini Before → After visual/table teaser (modeled on the anonymized "Animation & Performance" teardown).
- Two modes (Audit & Diagnose vs Code Refactor / Build from Scratch), 4-Step Triage Funnel, Dual-Platform Blueprint (Desktop + Mobile/Narrow), AI Settings Governance, and explicit Account/Billing/Team Exemption.
- Installation section covering:
  - `npx skills add <your-github-username>/unbloat-settings` (clearly marked placeholder)
  - Manual install into Antigravity, Claude Code (`~/.claude/skills/unbloat-settings`), Codex / universal (`~/.agents/skills/unbloat-settings`), and project-local `.claude/skills/` or `.agents/skills/`.
- Quick usage examples (both English and Chinese prompts showing automatic language matching).
- Repository layout tree.

- [ ] **Step 2: Write `README.zh-CN.md` (Simplified Chinese)**

Include the exact parallel structure in natural, idiomatic Chinese (not stiff machine translation), with top language switcher `[English](./README.md) | 简体中文`.

- [ ] **Step 3: Run final repository hygiene & portability check**

Run PowerShell verification:
```powershell
Select-String -Path "README.md","README.zh-CN.md","skills/unbloat-settings/SKILL.md","skills/unbloat-settings/references/*.md" -Pattern "C:\\Users|e:\\Workspace|esay setting|easy-settings"
git status
```
Expected:
- Zero matches for local paths or old/typo names (`esay setting`, `easy-settings`) across all public-facing files.
- All expected files present in `git status`.

- [ ] **Step 4: Commit bilingual READMEs**

Run:
```powershell
git add README.md README.zh-CN.md; git commit -m "docs: add English and Chinese GitHub READMEs"
```
Expected: Clean working tree (`git status` reports nothing to commit).
