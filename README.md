English | [简体中文](./README.zh-CN.md)

# unbloat-settings

**An Agent Skill that turns bloated, developer-exposed settings pages into calm, intuitive, out-of-the-box-friendly interfaces.**

Modern AI-assisted apps and websites often look polished on the surface—yet their Settings pages feel like a cockpit. Every uncertain default becomes a switch, every OS bug gets a workaround toggle, standalone diagnostic tools get stuffed next to preferences, and simple choices vanish under nested tabs.

`unbloat-settings` gives your AI coding agent a strict, opinionated methodology (inspired by Apple System Settings on macOS/iOS and Antigravity) to **audit**, **prune**, **restructure**, and **refactor** settings pages across any tech stack without overriding your existing visual design system.

---

## Before & After Example

A real-world desktop app settings page ("Animation & Performance") had **15 sidebar categories**, **2 secondary tabs**, and **9 controls on one screen**:

| Before (Bloated) | Triage | After (Unbloated) |
| --- | --- | --- |
| `Fix Linux Lyrics Animation Freeze` | **Delete** | Handled silently via runtime OS/driver detection |
| `Background Throttling` | **Delete** | Enabled automatically whenever the window is hidden |
| `Experimental FPS Limit` (*"may cause issues"*) | **Delete** | Removed; frame pacing tied to performance preset |
| `1-Min Performance Benchmark [Start]` | **Move** | Relocated to `Help -> Diagnostics` |
| `Enable Native Blur Background` | **Move & Merge** | Combined into `Appearance -> Player Background` (`Dynamic / Static / Native Blur`) |
| `Static Mode` + `Disable Home Animation` + `Reduce Motion` sub-tab | **Merge** | Secondary tab eliminated -> `Visual Performance` (`Auto / High Quality / Battery Saver`) + OS-matched `Reduce Motion` |
| `Lyrics Canvas Resolution` + `Anti-Aliasing` | **Advanced** | Auto-managed by default; overrides isolated in searchable `Advanced / Custom` |

Result: **15 sidebar items -> 7 flat categories + 1 searchable `Advanced / Custom` entry**, zero nested tabs, and 0 tweaks required for ordinary users on Day 1.

---

## What It Does

- **Two Operating Modes:**
  - **Audit Mode:** Diagnose bloated settings from source code, screenshots, or a PRD/settings list (with explicit blind-spot probing when reviewing screenshots).
  - **Refactor / Build Mode:** Inspect your codebase, present a selectable **Group A (Settings-Layer)** vs **Group B (Cross-Module)** plan with backward-compatible config migration notes, wait for approval, and implement confirmed changes end-to-end.
- **Out-of-the-Box First:** Enforces smart defaults so ordinary users get 90%+ of the ideal experience with 0–2 tweaks.
- **4-Step Triage Funnel:** Every product setting is strictly routed through `Delete` -> `Move` -> `Merge` -> `Advanced` vs `Keep` (no cosmetic accordion/tab reshuffling, and no dumping untriaged clutter into `Advanced`).
- **Dual-Platform Layout Blueprint (<= 2 Levels):**
  - **Small apps (<10 settings):** Single flat page with 2–3 groups (no forced sidebar, search bar, or empty `Advanced`).
  - **Desktop / Wide Web (`>= 768px`):** Single-level sidebar (5–8 product categories max) + flat grouped cards; zero secondary tabs.
  - **Mobile / Narrow Web (`< 768px`):** Grouped index -> single-level push detail (iOS Settings model) + narrow-screen control degradation.
  - **Global Live Search:** Indexes Main Settings, `Advanced / Custom`, and everyday synonyms.
- **AI-Feature Settings Governance:** Dedicated rules for Models & API Keys, Prompts & Memory (in-context vs global), Trust-Level Tool/MCP Presets (`Always Ask / Safe Auto / Full Trust`), and visible Privacy & Cost Safeguards.
- **Strict Scope Exemption:** Automatically skips Account Profile, Password/2FA Security, Billing/Invoices, and Team/RBAC admin pages so real SaaS/web apps never suffer accidental damage.
- **Automatic Language Matching:** The skill core is written in concise English, and automatically responds in the user's language while authoring UI labels in the target app's language.

---

## Installation

### Quick Install (`skills` CLI)

```bash
npx skills add <your-github-username>/unbloat-settings
```

*(Replace `<your-github-username>` with the repository owner once published.)*

### Manual Install

Copy the `skills/unbloat-settings` folder into your agent's skills directory:

- **Antigravity:** `~/.gemini/config/skills/unbloat-settings` (or project-local `.agents/skills/unbloat-settings`)
- **Claude Code:** `~/.claude/skills/unbloat-settings` (or project-local `.claude/skills/unbloat-settings`)
- **Codex / Universal Agent Skills:** `~/.agents/skills/unbloat-settings`
- **Cursor:** `.cursor/skills/unbloat-settings` (or `~/.agents/skills/unbloat-settings`)

---

## Usage Examples

**Audit a bloated settings page (code or screenshot):**
> "Use `unbloat-settings` to audit this settings page screenshot and tell me what to cut, merge, or move."
>
> 「用 `unbloat-settings` 帮我评审一下这张设置页截图，告诉我哪些该删、该合、该移出设置页。」

**Refactor an existing project's `/settings` directory:**
> "Read our `/settings` code with `unbloat-settings`, give me a cleanup plan separating settings-layer and cross-module changes, and refactor it after I approve."
>
> 「用 `unbloat-settings` 读取我们项目的设置页代码，先出增删与重组方案，我确认后再帮我重构。」

**Design settings from scratch for an AI app:**
> "Use `unbloat-settings` to design a clean desktop + mobile settings architecture for our new AI writing assistant."

---

## Repository Structure

```text
.
├── README.md                                       # English documentation
├── README.zh-CN.md                                 # Simplified Chinese documentation
└── skills/
    └── unbloat-settings/
        ├── SKILL.md                                # Core execution engine
        └── references/
            ├── triage-and-antipatterns.md          # 4-step triage criteria, antipatterns, teardown, controls, addition checklist
            ├── layout-blueprint.md                 # Desktop & mobile <=2-level IA, Advanced entry, global search, apply rules
            └── ai-settings.md                      # AI-specific settings rules (Models/API, Prompts/Memory, MCP/Tools, Privacy/Cost)
```
