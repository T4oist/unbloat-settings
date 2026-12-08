# AI-Feature Settings Governance Reference

Read this guide whenever the software or website includes AI capabilities (LLM models, API keys, prompts, personas, memory, tools/MCP, agent automation, or AI data/cost controls).

AI products bloat faster than traditional software because engineers tend to expose the entire LLM API payload and every agent capability directly in Settings. Apply these four pillars on top of the 4-Step Triage Funnel.

---

## 1. Model & API Configuration

**Ordinary user goal:** *"Just work reliably with minimal setup."*

- **Main Settings (keep minimal):**
  - **Model selection:** Default to `Auto (Recommended)` or 2–3 outcome-labeled tiers (e.g., `Fast` / `Balanced` / `Deep Reasoning`) instead of dumping 20 raw model slugs upfront.
  - **Credentials (if BYOK):** Single `Provider` selector + masked `API Key` input + `Test Connection` button.
- **Move to `Advanced / Custom` (or per-model collapsible override inside Advanced):**
  - `Base URL` / custom OpenAI-compatible endpoints (auto-reveal only when `Custom Provider` is chosen, or place in `Advanced`).
  - `Custom Headers` (use a validated Key-Value editor rather than a raw JSON textarea prone to syntax errors).
  - Raw sampling parameters: `Temperature`, `Top-P`, `Frequency/Presence Penalty`, `Max Output Tokens`, `Seed`. (If everyday users need creativity control, expose at most one plain-language preset like `Precise / Balanced / Creative`—never raw `Temperature` and `Top-P` side by side on the main screen.)
- **`Delete` / Smart Default:**
  - Streaming chunk intervals, retry backoff timings, tokenizer heuristics, or HTTP timeout knobs (handle automatically in code).

---

## 2. Prompts, Personas & Memory

Separate **session-local controls** from **persistent global preferences**:

- **`Move` out of Settings (In-Context UI):**
  - Active writing tone, formality, output length, active persona/mode, web-search toggle for the current query, or per-document/per-chat instructions. Users change these per task; put them right in the composer/editor toolbar, not buried in Settings.
- **`Keep` in Main Settings (Persistent Global Only):**
  - **Global Custom Instructions** (use plain language like `Custom Instructions` rather than developer jargon like `System Prompt`, unless the app is explicitly an LLM playground).
  - **Memory:** One clear toggle (`Remember preferences across sessions`) paired with a transparent **Manage Memory** view where users can inspect and delete individual saved items or clear all memory.
- **Default rule:** Do not force new users to write a system prompt or configure a persona before getting good answers.

---

## 3. Tools, Plugins & Agent Permissions (MCP / Automation)

Never dump 15–50 individual tool switches or a massive nested accordion page onto the main settings screen.

- **Main Settings — Lead with Trust-Level Presets:**
  - Express agent/tool permissions as **3 clear trust modes**, e.g.:
    - `Always Ask` — confirm before running any external tool or modifying files
    - `Safe Auto` *(recommended default)* — auto-run read-only/search tools; ask before writes, commands, or external sends
    - `Autonomous / Full Trust` — run enabled tools without prompting
  - Show connected integrations/MCP servers as concise high-level cards (name, status, 1-click Enable/Disconnect).
- **Move granular overrides to `Advanced / Custom` (or single-layer integration detail):**
  - Per-tool allow/deny lists (`enableTool1`..`enableTool18`), custom MCP server JSON/transport configs, and environment variables.
  - Data modeling note during Refactor Mode: replace hardcoded boolean columns (`enableTool1..N`) with metadata-driven allow/deny lists (`disabledToolIds[]`) while keeping a clean backward-compatible adapter for legacy stored configs.

---

## 4. Privacy, Data Retention & Usage / Budget Caps

Unlike developer sampling knobs, **privacy and cost controls are high-priority user safeguards**—they belong visibly in **Main Settings**, never hidden in `Advanced`.

- **Training & Data Sharing:** Clear, plain-language toggle (e.g., `Help improve models with my data`), **OFF by default** for writing/productivity/private apps.
- **Data Retention & Portability:** Clear control for history auto-deletion (optional, non-destructive default) plus `Export Data` and `Delete All History` (with explicit confirmation).
- **Cost & Usage Guardrails (when usage is metered or BYOK):** Visible monthly spending cap or usage alert threshold so users never suffer surprise API bills.
- **Smart Default Check:** Verify via Step 3 (`Restrained Addition Check`) whether any of these safeguards are missing from an existing AI app—this is one of the few places where adding a setting genuinely improves trust.
