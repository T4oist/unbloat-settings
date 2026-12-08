<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/unbloat-settings-dark.svg">
    <img src="assets/unbloat-settings-light.svg" alt="unbloat-settings" width="340">
  </picture>
</p>

<h3 align="center">Make software settings feel calm again.</h3>
<p align="center">Audit, prune, and refactor bloated app &amp; web settings across any tech stack.</p>

<p align="center">
  <a href="#how-it-works">How it works</a> · <a href="#before-and-after">Before &amp; After</a> ·
  <a href="#install"><b>Install</b></a> · <a href="#tools">Tools</a> ·
  <a href="#references">References</a>
</p>

<p align="center">
  <a href="https://github.com/T4oist/unbloat-settings"><img src="https://img.shields.io/badge/Agent_Skill-SKILL.md-0ab887" alt="Agent Skill Standard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/T4oist/unbloat-settings" alt="MIT license"></a>
  <a href="https://github.com/T4oist/unbloat-settings/stargazers"><img src="https://img.shields.io/github/stars/T4oist/unbloat-settings?style=flat" alt="GitHub Stars"></a>
</p>

<p align="center"><sub><b>English</b> · <a href="README.zh-CN.md">简体中文</a></sub></p>

**Free, open source, and framework-agnostic.** Drop `unbloat-settings` into your coding agent to turn cockpit-style settings pages into calm, out-of-the-box-friendly interfaces—inspired by Apple System Settings (macOS / iOS) and Antigravity. Zero scripts, zero dependencies, preserves your existing design system.

---

<a id="how-it-works"></a>

## How it works

Modern AI-built apps often look polished on the outside—yet bury ordinary users under developer knobs, OS bug workarounds, smuggled diagnostic tools, and nested tabs. `unbloat-settings` enforces **Out-of-the-Box First** smart defaults and routes every product setting through a strict, opinionated pipeline.

<details open>
<summary><b>4-Step Triage Funnel</b> &nbsp;—&nbsp; Delete · Move · Merge · Tier</summary>

Every product preference must pass four tests in order before earning a spot in Settings:

| Step | Action | What belongs here | Destination |
| --- | --- | --- | --- |
| **1** | **Delete** | OS/browser bug patches, obvious safety/performance defaults (e.g., background throttling), opaque ms thresholds | Remove switch; automate or smart-default in code |
| **2** | **Move** | Standalone benchmarks/diagnostics; live controls tweaked while working (font size, tone, focus view) | `Help / Tools` menu or in-context main workspace UI |
| **3** | **Merge** | Overlapping knobs controlling one perceived outcome (FPS, resolution, anti-aliasing, motion toggles) | One plain-language outcome preset (`Auto / High Quality / Battery Saver`) |
| **4** | **Tier** | Surviving everyday decisions vs. vetted power-user overrides | Main Settings vs. dedicated, searchable `Advanced / Custom` |

No cosmetic accordion reshuffling, and no dumping untriaged clutter into `Advanced`. [Full triage &amp; antipattern guide →](skills/unbloat-settings/references/triage-and-antipatterns.md)

</details>

<details>
<summary><b>Dual-Platform Layout Blueprint</b> &nbsp;—&nbsp; Desktop &amp; Mobile, strictly ≤ 2 levels</summary>

| App Size / Viewport | Layout Structure | Hard Limits |
| --- | --- | --- |
| **Small app (&lt; 10 settings)** | Single flat page with 2–3 clear groups | No sidebar, no search bar, no empty `Advanced` section |
| **Desktop / Wide Web (`>= 768px`)** | Single-level left sidebar (up to 5–8 product categories) + flat cards | Zero secondary tabs inside categories; zero multi-hop sub-page mazes |
| **Mobile / Narrow Web (`< 768px`)** | Grouped index → single-level push detail (iOS Settings model) | 1-tap return; wide segmented controls degrade to lists / bottom sheets |
| **Search &amp; Apply** | Global live search required once &gt; ~15 items or `Advanced` exists | Indexes Main + `Advanced` + everyday synonyms; instant-apply by default |

[Full layout blueprint →](skills/unbloat-settings/references/layout-blueprint.md)

</details>

<details>
<summary><b>AI-Feature Settings Governance</b> &nbsp;—&nbsp; Models · Prompts · MCP Tools · Privacy</summary>

| Surface | Main Settings (Everyday Users) | `Advanced / Custom` or In-Context |
| --- | --- | --- |
| **Models &amp; API** | `Auto (Recommended)` or 2–3 outcome tiers + masked `API Key` | `Base URL`, Key-Value `Custom Headers`, `Temperature`, `Top-P`, `Max Tokens` |
| **Prompts &amp; Memory** | Persistent `Custom Instructions` + inspectable/clearable `Memory` | Per-session tone, length, persona &amp; search toggles moved in-context |
| **Tools &amp; MCP Permissions** | 3-tier trust presets (`Always Ask / Safe Auto / Full Trust`) | Per-tool allow/deny overrides (`disabledToolIds[]`) &amp; transport JSON |
| **Privacy &amp; Cost** | Always visible: training opt-out (**OFF** default), export, usage caps | Never hidden in `Advanced` |

[Full AI settings guide →](skills/unbloat-settings/references/ai-settings.md)

</details>

<details>
<summary><b>Two Operating Modes &amp; Strict Scope Exemption</b></summary>

- **Audit Mode:** Diagnoses bloated settings from source code, screenshots, or a PRD—explicitly listing unseen blind spots when given screenshots only, and acknowledging already-clean pages without inventing churn.
- **Refactor / Build Mode:** Splits edits into selectable **Group A (Settings-Layer)** and **Group B (Cross-Module)** plans with backward-compatible config migration notes, pauses for approval (or executes directly when explicitly requested), and delivers approved scope end-to-end.
- **Strict Scope Exemption:** Automatically skips **Account Profile, Password/2FA Security, Billing/Invoices, and Team/RBAC** pages so real SaaS/web apps never suffer accidental damage.
- **Automatic Language Matching:** Skill core is in English for global reuse; reports automatically match your prompt language, and UI copy matches your target app's locale.

</details>

---

<a id="before-and-after"></a>

## Before &amp; After

A real-world desktop app settings page ("Animation &amp; Performance") had **15 sidebar categories**, **2 secondary tabs**, and **9 controls on one screen**:

<details open>
<summary><b>Teardown: 15 categories + 9 dense controls → 7 flat categories + searchable Advanced</b></summary>

| Before (Bloated) | Triage | After (Unbloated) |
| --- | --- | --- |
| `Fix Linux Lyrics Animation Freeze` | **Delete** | Silent OS/driver runtime detection in code |
| `Background Throttling` | **Delete** | Enabled automatically when minimized or hidden |
| `Experimental FPS Limit` (*"may cause issues"*) | **Delete** | Removed; frame pacing tied to performance preset |
| `1-Min Performance Benchmark [Start]` | **Move** | Relocated to `Help → Diagnostics` |
| `Enable Native Blur Background` | **Move &amp; Merge** | Unified into `Player Background` (`Dynamic / Static / Native Blur`) |
| `Static Mode` + `Disable Home Animation` + `Reduce Motion` tab | **Merge** | Secondary tab removed → `Visual Performance` (`Auto / High Quality / Battery Saver`) + OS-matched `Reduce Motion` |
| `Lyrics Canvas Resolution` + `Anti-Aliasing` | **Advanced** | Auto-managed by default; overrides isolated in searchable `Advanced / Custom` |

Ordinary users get the ideal experience with **0 tweaks on Day 1**; power users search *"resolution"* or *"anti-aliasing"* to jump straight to `Advanced`.

</details>

---

<a id="install"></a>

## Install

### One-line install (`skills` CLI)

```sh
npx skills add T4oist/unbloat-settings
```

### Manual install

<details open>
<summary><b>Copy into your agent's skills folder</b></summary>

Clone or copy `skills/unbloat-settings/` into any supported path:

| Tool | Global path | Project-local path |
| --- | --- | --- |
| **Antigravity** | `~/.gemini/config/skills/unbloat-settings` | `.agents/skills/unbloat-settings` |
| **Claude Code** | `~/.claude/skills/unbloat-settings` | `.claude/skills/unbloat-settings` |
| **Codex / Universal** | `~/.agents/skills/unbloat-settings` | `.agents/skills/unbloat-settings` |
| **Cursor** | `~/.agents/skills/unbloat-settings` | `.cursor/skills/unbloat-settings` |

</details>

---

<a id="tools"></a>

## Tools &amp; Usage

**Antigravity · Claude Code · Codex CLI · Cursor · OpenCode**, and any coding agent supporting the open `SKILL.md` standard.

| Goal | Example Prompt |
| --- | --- |
| **Audit a screenshot or page** | *"Use `unbloat-settings` to audit this settings screenshot and tell me what to cut, move, or merge."* |
| **Refactor existing `/settings`** | *"Read `/settings` with `unbloat-settings`, give me a Group A/B cleanup plan, and refactor after I confirm."* |
| **Design from scratch** | *"Use `unbloat-settings` to design a clean desktop + mobile settings architecture for our AI writing app."* |

---

<a id="references"></a>

## References

| File | Purpose |
| --- | --- |
| [skills/unbloat-settings/SKILL.md](skills/unbloat-settings/SKILL.md) | Core execution engine, four hard rules, 5-step pipeline, and anti-goal self-check |
| [references/triage-and-antipatterns.md](skills/unbloat-settings/references/triage-and-antipatterns.md) | 4-step triage criteria, named antipatterns, full teardown, control &amp; addition checklists |
| [references/layout-blueprint.md](skills/unbloat-settings/references/layout-blueprint.md) | Scale-adaptive IA, desktop &amp; mobile ≤2-level rules, `Advanced` entry, search &amp; apply behavior |
| [references/ai-settings.md](skills/unbloat-settings/references/ai-settings.md) | AI-specific governance for models/API, prompts/memory, MCP/tool permissions, and privacy/cost |

---

[MIT license](LICENSE) · [Report an issue](https://github.com/T4oist/unbloat-settings/issues/new) · [简体中文文档](README.zh-CN.md)

<sub>For AI agents and automated readers: <a href="skills/unbloat-settings/SKILL.md">SKILL.md</a> · <a href="skills/unbloat-settings/references/triage-and-antipatterns.md">triage</a> · <a href="skills/unbloat-settings/references/layout-blueprint.md">layout</a> · <a href="skills/unbloat-settings/references/ai-settings.md">AI settings</a>.</sub>
