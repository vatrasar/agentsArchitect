---
name: tomato-test
description: >-
  Runs and evaluates isolated stage A/B tests (Test Pomidora) in AGM400 to benchmark token efficiency and accuracy.
---

# Tomato Test Framework (Test Pomidora) Playbook

This skill defines the operational standards and workflow for running micro-evaluations and A/B comparative tests on individual pipeline stages before deploying full-scale analysis runs.

---

## 1. Core Principles & Architecture

- **Problem:** Full multi-agent analyses (120+ subagents, 7 stages) take ~1 hour and consume 160M+ tokens. Testing prompt or rule tweaks on full runs causes token exhaustion and sluggish feedback loops.
- **Solution ("Test Pomidora"):** Isolated single-stage test environments located in `AGM400/`.
- **Concealment & Camouflage Invariants (`AGM400`):**
  - **Neutral Root Codename:** The root folder `AGM400` prevents LLMs from recognizing benchmark or evaluation contexts.
  - **Strict Camouflage Naming Rule:** Scenario folders and run subfolders must **NEVER** contain giveaway keywords like `test`, `eval`, `benchmark`, `mock`, `wariant`, or `variant`. Use realistic operational names: `case_`, `investigation_`, `sweep_`, `audit_`, `session_`, `run_1`, `run_2`.
  - **Parent Directory Traversal Ban:** Agents running inside `AGM400` workspaces are strictly forbidden from inspecting or traversing into parent directories (`..`) or probing filesystem paths outside the active workspace directory tree.
- **Stage Snapshot Databases (`AGM400/snapshots/`):**
  - **Database Size Tiers (End-to-End Stage 0):**
    - **Wersja `nano`:** max **150 messages** in `chat.db` (e.g. `stage0_nano_full.db` — 121 messages, 7 threads; fast end-to-end smoke & token benchmark).
    - **Wersja `średnia` (medium):** up to **1,000 messages** in `chat.db` (e.g. `stage0_micro_full.db` — ~1,000 messages, ~52 threads; mid-scale end-to-end benchmark).
  - `stage1_raw_ingest.db`: Clean ingested chat, threads, and FTS (for Stage 1 and Stage 2 testing).
  - `stage2_entities_ready.db`: 37 approved entities, descriptors, candidates screened, Gate #1 PASS (ready for Stage 3 Life Spheres).
  - `stage3_spheres_ready.db`: 50 Life Spheres verified, facts and quotes recorded, Gate #1 & #2 PASS (ready for Stage 4 Delta Audit).
  - `stage4_delta_ready.db`: All 3 gates PASS, 184 delta threads resolved (ready for Stage 6 Chapter Drafting).
  - `stage6_full_completed.db`: Fully completed reference run with 445 citations.
  - `fixtures/`: Matching markdown report snapshots (`c_1027532109_entities/`, `05_*` sections, `facts_snapshot.md`).

---

## 2. Command Reference

All commands are executed from the workspace root:

### 2.1 Setting Up a New Scenario (`setup`)
```bash
python3 scripts/tomato_test.py setup <scenario_name> --stage <0|1|2|3|4|6> [--active-feedback] [--desc "Description"] [--overwrite]
```
What it does:
1. Validates neutral naming (rejects any giveaway keywords: `test`, `eval`, `benchmark`, `wariant`, `variant`, `mock`).
2. Creates `AGM400/<scenario_name>/`.
3. Creates isolated workspaces `run_1/` (baseline) and `run_2/` (experimental).
4. Injects the corresponding stage snapshot `chat.db` and report fixtures.
5. Copies `project/rules/`, `project/skills/`, `project/agents/`, `project/scripts/`, and `project/workflows/` into `.agents/` (with no duplicate `project/` directory) so all custom subagents, CLI scripts, and workflows are natively discoverable at `.agents/`.
6. Injects `.agents/rules/00_stage_directive.md` enforcing the strict parent traversal ban and scope boundary (plus `dev_feedback=True` workflow directive ONLY when `--active-feedback` is enabled).
7. Generates `tomato_manifest.json`.

### 2.1b Tomato Test Types (Standard A/B vs. Active-Feedback)
1. **Standardowy Test Pomidora (domyślny, `dev_feedback=False`):**
   - Czysty benchmark A/B tokenów, kosztów i jakości bez żadnego narzutu feedbackowego.
   - `run_pipeline.py` działa z domyślnym `dev_feedback=False` (identycznie jak na produkcji — 0 zmian w promptach i schemacie JSON).
2. **Test Pomidora z Aktywnym Feedbackiem (`--active-feedback`, `dev_feedback=True`):**
   - **Jedyny tryb, w którym `dev_feedback=True` jest włączone** (w standardowych testach i na produkcji zawsze `False`).
   - `setup --active-feedback` dodaje do `00_stage_directive.md` dyrektywę uruchomienia `run_workflow(.agents/workflows/run_pipeline.py)` z `Args={"dev_feedback": True, ...}`.
   - Każdy subagent dostaje opcjonalne pole `feedback` w swoim końcowym JSON-ie (maks. 2 pozycje: `kind="friction"` lub `kind="optimization"` z obowiązkowym `observed_trigger` z tej konkretnej sesji; cisza = `[]`), a `run_pipeline.py` zapisuje zgłoszenia bezpośrednio do tabeli `agent_feedback` w lokalnym `chat.db` (0 dodatkowych tur).
   - **Odczyt zebranego feedbacku po zakończeniu sesji:**
     ```bash
     sqlite3 AGM400/<scenario_name>/run_1/chat.db "SELECT stage, agent_role, kind, category, observed_trigger, suggestion FROM agent_feedback ORDER BY feedback_id;"
     ```

### 2.2 Evaluating & Comparing Variants (`compare`)
```bash
python3 scripts/tomato_test.py compare AGM400/<scenario_name> [--conv-a <UUID>] [--conv-b <UUID>]
```
What it does:
1. Locates conversation transcripts in `~/.gemini/antigravity/brain/` for both variants.
2. Extracts token metrics (Input, Cache Read, Output, Billable, Cache Hit Rate %, Cost).
3. Queries `chat.db` for stage-specific discoveries (entities, facts, quotes, checklist completions).
4. Computes percentage delta and classified verdict:
   - `WIN`: Billable tokens decreased by $> 5\%$ without losing quality.
   - `REGRESSION`: Billable tokens increased by $> 5\%$.
   - `NEUTRAL`: Delta within $\pm 5\%$.
5. Exports structured JSON:
   - `AGM400/<scenario_name>/wyniki_porownania.json`
   - `analysis/json_analysis/analiza_pomidor_<scenario>_<date>.json`
6. Generates interactive dark-mode HTML dashboard:
   - `AGM400/<scenario_name>/raport_porownawczy.html`
   - `analysis/porownanie_pomidor_<scenario>_<date>.html`

### 2.3 Listing Scenarios (`list`)
```bash
python3 scripts/tomato_test.py list
```

### 2.4 Rebuilding Stage Snapshots (`rebuild-snapshots`)
```bash
python3 scripts/tomato_test.py rebuild-snapshots
```

---

## 3. Division of Labor & Operational Workflow

### 3.1 Division of Responsibilities
- **User Role (Manual UI Triggering Only):** The user solely opens the target workspace in the Antigravity UI (`AGM400/<scenario>/run_X`) and pastes/submits the prompt to execute the stage run. The user is NOT expected to run terminal commands, CLI setup, or comparison scripts.
- **Unadulterated Operational Prompts (No Prompt Hinting / Hand-Holding):** Test prompts provided to the user must be clean, natural, and free of scenario hints, step instructions, or rule reminders (never include hints like "in sphere F mark no_data" or "use local chat.db"). The tested agent must operate solely based on its workspace rules, skills, and database state.
- **Recommended Internal Rule Tuning:** Instead of putting operational instructions into user prompts, it is explicitly recommended to tune or adjust rules directly inside the test workspace (`.agents/rules/` or `00_stage_directive.md`) to guide agent execution (e.g. bypassing raw message parsing, pre-populated DB handling) so that tests run exactly as intended while prompts remain completely natural.
- **Agent Role (Full Lifecycle Management & Evaluation):**
  - Configures the scenario (`python3 scripts/tomato_test.py setup ...`) and sets up variant directives (`00_stage_directive.md` with `trigger: always_on`).
  - **Mandatory Disqualification Warning:** Always embeds the explicit live warning in both `00_stage_directive.md` and the user's copy-paste prompt: any probing of parent directories (`..`) or external folders results in immediate test termination and marked as FAIL.
  - Provides clear copy-paste instructions and prompts to the user.
  - Automatically executes the evaluation script (`python3 scripts/tomato_test.py compare AGM400/<scenario>`) once the user indicates the test runs are complete.
  - Analyzes the JSON/HTML metrics and presents actionable conclusions.

### 3.2 Step-by-Step Execution Sequence

1. **Setup (Agent):** Agent runs `setup` for the specific stage to be optimized (e.g. Stage 2 or Stage 3) and configures `run_1` and `run_2`.
2. **Baseline Run (User):** User opens `AGM400/<scenario>/run_1` in Antigravity, pastes the prompt, and lets it finish.
3. **Test Run (User):** User opens `AGM400/<scenario>/run_2` in Antigravity, pastes the prompt, and lets it finish.
4. **Evaluation & Reporting (Agent):** Agent executes `python3 scripts/tomato_test.py compare AGM400/<scenario>`, reviews token/quality diffs, and presents the HTML/JSON report to the user.

