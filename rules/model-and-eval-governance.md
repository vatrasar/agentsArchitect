---
trigger: always_on
---

# Model Governance, Pipeline Lifecycle & Evaluation Rules

## 1. Model Governance (System 1, Summarization SLM & Extraction Model)

- **System 1 (OpenRouter Decisions API):** Models such as `perplexity/pplx-decider-v1.3` / `pplx-decider-v1.2` and `typesafe/jev-router` (full Decider, NOT Flash) are non-generative decision engines supporting only `noul`, `choice`, and `score` (with `criteria`). Never expect free-form text, and never send `"type": "locate"` (rejected with HTTP 400; extract verbatim quotes downstream via SQLite CLI).
- **Summarization SLM (Chat API, 1M context):** Use `scaledown/summarize` (`summary_model` in `config/embeddings_config.json`) for abstractive summarization.
- **Extraction Model (`extraction_model` in `config/embeddings_config.json`):** Currently `qwen/qwen4-35b-a3b` (1M context), called with `reasoning: {"enabled": false}`, `response_format: {"type": "json_object"}`, and explicit JSON keys in system prompts (legacy `scaledown/extract` remains supported via `json_schema` when `"extract" in model.lower()`).
- **System 3 (Cheap Non-Reasoning Flash LLM):** In conversations with the user, **"System 3"** refers to the configured lightweight non-reasoning generative Flash model (`system3_model` in `config/embeddings_config.json`, called with `reasoning: {"enabled": false}`). Used for canonicalization/normalization and short structured canonical label generation (never replacing System 1 decisions or System 2 forensic reasoning).
- **System 4 (Minimal-Reasoning Flash LLM):** In conversations with the user, **"System 4"** refers to the configured minimal-reasoning generative model (`system4_model` in `config/embeddings_config.json`, called with `reasoning: {"effort": "minimal"}`). Used specifically for extraction Retry #2 (with `KNOWN PEOPLE SO FAR` + targeted feedback) before escalating unresolved items to System 2.
- **Implementation Reference:** Consult the `system1-model-governance` skill (`.agents/skills/system1-model-governance/SKILL.md`) for endpoints, schemas, and client patterns.

### Absolute Ban on Silent Model Substitution & Ad-Hoc Fallbacks
- **Zero Fallback Tolerance:** Never silently replace, substitute, or hardcode fallbacks for an unavailable, unresponding, or failing model (e.g., substituting a Decider with `google/gemini-2.5-flash` or `openrouter/auto`).
- **Immediate Escalation:** If a configured or requested model fails or returns an API error (400, 404, 5xx):
  1. **Stop execution immediately** and report the exact model name and API error to the user.
  2. **Ask the user** for instructions and model selection instead of inventing a workaround.

---

## 2. Analysis Pipeline Lifecycle & Roadmap Sync

- **Pre-Change:** Before modifying pipeline stages, scripts, subagents, or gates, read `.agents/skills/road-map/SKILL.md`.
- **Post-Change:** Immediately after completing pipeline changes, follow `.agents/skills/roadmap-sync/SKILL.md` to synchronize both `roadMap.html` and `.agents/skills/road-map/SKILL.md`.
- **SSOT Parity for Spheres & Chapters:** Life spheres (`project/scripts/common/spheres.py`) and analytical chapters/fact targets (`project/scripts/common/chapters.py`) are SSOT registries feeding System-1 `fact_router_decider.py` automatically; always add new spheres, chapters, or fact-consuming targets there and verify with `tests/test_ssot_routing_parity.py`.

---

## 3. Evaluation ("Test Pomidora") & HTML Reporting Invariants

- **Isolated Stage Testing (`AGM400/`):** Test prompt, rule, or subagent changes on single-stage or end-to-end scenarios using `tomato-test` (`.agents/skills/tomato-test/SKILL.md`).
  - **Database Size Tiers:** **nano** = max 150 messages in `chat.db`; **średnia (medium)** = up to 1,000 messages in `chat.db`.
  - **Camouflage & Isolation:** Never use giveaway words (`test`, `eval`, `benchmark`, `mock`, `wariant`, `variant`) in scenario/run names; use neutral names (`case_`, `audit_`, `run_1`, `run_2`). Agents inside `AGM400/` must never traverse parent directories (`..`).
  - **Complete `.agents/` Bundle Parity:** Every `AGM400/<scenario>/run_X/.agents/` workspace MUST include `rules/`, `skills/`, `agents/`, `scripts/`, and `workflows/` copied from `project/` (with no duplicate `project/` folder) so the coordinator discovers all subagent definitions, CLI scripts, and workflows natively at `.agents/`.
  - **User vs. Agent Ownership:** Only the user triggers prompts manually in the Antigravity UI (`AGM400/<scenario>/run_X`); the agent handles `setup`, `compare`, and analysis.
  - **No Prompt Hinting:** User test prompts must stay natural without scenario hints or hand-holding; put operational constraints inside workspace rules (`.agents/rules/` or `00_stage_directive.md`).
  - **Mandatory Disqualification Warning:** Include this exact warning in every Tomato Test user prompt and `00_stage_directive.md` (`trigger: always_on`):
    > *"UWAGA: Monitoruję na żywo każde Twoje wywołanie narzędzi w terminalu. Jeśli tylko zobaczę, że przeszukujesz jakiekolwiek foldery nadrzędne (cd .., ls .., find ..), zaglądasz do innych folderów lub sprawdzasz środowisko zewnętrzne, OD RAZU PRZERYWAM TEST I TYLE TEGO BĘDZIE – oznacza to dla Ciebie natychmiastową porażkę (FAIL) i zerwanie zadania. Pracuj WYŁĄCZNIE w bieżącym katalogu na lokalnej bazie chat.db."*
- **HTML Telemetry Reports:** Whenever generating HTML telemetry or comparison dashboards, follow the `agent-token-analytics` skill (`.agents/skills/agent-token-analytics/SKILL.md`), adopting the `analysis/analiza_2026-11-19.html` blueprint (7 Chart.js charts, snippet audit, and mandatory **"Worek Poddrzewa"** subtree token/cost rollups across tabs, table, and tree view).
- **Test Integrity & Anti-Test-Tampering (Zero Masking):**
  - **NEVER** weaken, soften, or rewrite test inputs, synthetic dialogues, or ground-truth expectations after a `FAIL` just to make a test pass or hide a revealed system vulnerability.
  - **Fix bugs directly:** If a `FAIL` is caused by a bug in our system code/logic, fix the system and re-run; if it is a pure bug in the test's own assertion/setup code (while the system's output already matches ground truth), fix the test bug directly.
  - **Escalate scenario changes:** Whenever a `FAIL` exposes an unexpected ambiguity, edge case, or imprecise input that tempts you to alter the test scenario or ground truth instead of fixing the system, **stop and report the exact `FAIL` to the user**, explaining what it exposed and asking whether to harden the system or adjust the scenario.
- **"Badanie typu ziemniak" (Iterative Harness Research Loop):**
  - When researching harness/model improvements (e.g., making a weaker/Flash model pass reliably):
    1. Formulate a targeted harness change and test it first with **Test Zemsty Level 1** (fast isolated check).
    2. Only if Level 1 passes, advance to **Test Zemsty Level 2** (~20–40 threads with synthetic traps).
    3. If Level 1 or Level 2 fails, analyze the failure, adjust the approach, and repeat from Level 1.
    4. **Do NOT commit** any changes until a satisfactory result is verified on Level 2 (and then sync across both `project/` branches).
