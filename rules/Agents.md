---
trigger: always_on
---

# Project Overview & Agent Operating Guidelines

## 1. Project Context & Objectives

This repository focuses on developing an automated agent system (skills, scripts, and rules) capable of efficiently analyzing massive chat logs exported from Telegram (often exceeding 50,000+ messages). 

Directly ingesting and analyzing logs of this scale poses major challenges for LLMs (context limits, attention degradation, token costs). The goal of this project is to develop specialized scripts and skills that pre-process, filter, aggregate, and structure conversation data to empower an AI analysis agent to perform high-quality psychological, relational, and behavioral analyses.

---

## 2. Directory Structure & Git Architecture

- **`project/` (THE PRIMARY GIT REPOSITORY / The Agent Package / Future `.agents/`)**  
  **The primary active workspace and the main Git repository.** The repository root is located directly in `project/` (`project/.git`).
  - **Git Operations:** All Git operations (`git checkout`, `git commit`, `git branch`, `git push`, branch switching) MUST be executed within `project/`. Inside this repository, files are organized at the root:
    - **Agent-Managed Commits:** The developer agent is responsible for committing its own changes in `project/` upon completing modifications (stage and commit with a concise, descriptive message; do not push unless requested).
    - `skills/`: Skills, tools, and processing scripts developed for the target analysis agent.
    - `rules/`: Operational rules and prompts for the target analysis agent.
    - `scripts/`: Reusable scripts and processing utilities for the target agent.
    - `agents/`: Dedicated subagent personas and definitions.
    - `workflows/`: Orchestration scripts (`run_workflow`) for the target agent.
  - **Stateless Agent Principle:** Because `project/` represents the distributable agent bundle, **it must remain strictly stateless and clean**.
    - **NEVER** write or generate runtime databases (e.g., `*.db`), user configuration files, secrets/API keys, processing output, or test files/suites inside `project/`.
    - **Strict Isolation of Databases & Tests from `project/`:** Under NO circumstances may any database (production, runtime, or test SQLite `*.db`) or test scripts be placed inside `project/`. The `project/` repository is exclusively for distributable agent code, rules, skills, and prompts.
    - All tools and scripts inside `project/scripts/` **must output and manage runtime data in the parent workspace root (above `project/`)**, such as `../config/` or `../chat.db`.
  - **Target Deployment Path Rule (`.agents/` vs. `project/`):**
    - `project/` exists **ONLY** in this development workspace (because `.agents/` here belongs to the developer meta-agent).
    - In every deployed analysis workspace, this Git repository IS `.agents/` (`rules/`, `skills/`, `agents/`, `scripts/`, `workflows/`).
    - **MANDATORY:** Inside ALL target-agent files (`project/rules/*.md`, `project/skills/*/SKILL.md`, `project/agents/*.md`, `project/workflows/*.py`, and CLI help/error messages in `project/scripts/**/*.py`), **ALWAYS** reference target-agent paths as `.agents/scripts/...`, `.agents/workflows/...`, `.agents/skills/...`, `.agents/agents/...`, `.agents/rules/...`. **NEVER** hardcode `project/scripts/`, `project/workflows/`, `project/agents/`, `project/skills/`, or `` `project/` `` as the agent package path.
    - In Python workspace-root helpers (`project/scripts/common/config.py`), detect `.agents/` as the primary bundle marker while keeping `project/` as a dev-mode fallback so local tests in `telegramAnalysis/` still work.

### 2.1 Git Branches & Specialized Operational Modes
The project repository uses two dedicated, isolated Git branches to prevent context cross-contamination between distinct use cases:

1. **`wyszukiwanie-informacji` (Information Retrieval & Chat Q&A Mode):**
   - **Purpose:** Fact-finding, answering factual questions about conversation logs, timeline tracking, and event verification.
   - **Key Behaviors & Invariants:**
     - **Initial Person Scan:** On first invocation for any chat, MUST run an entity scan (`query_chat.py -C <chat_id> --entities` / `--watchdog-scan`) to map participants and third-party figures, preventing misattributions and severe hallucinations.
     - **Semantic Search Priority:** Heavily emphasizes vector/semantic search (`--semantic`) for conceptual, thematic, and emotional queries, complemented by lexical FTS (`-s`) and mandatory context audits ($N-5 \dots N+5$).
     - **Incremental Delta Scan:** When chat data is updated, scans for new people ONLY across newly added threads (via `thread_entity_audit`).
     - **Zero Profiling Clutter:** Stripped of psychological frameworks (no Big Five, attachment theories, 8-part dossiers, or life spheres checklist gates).

2. **`analiza-osobowosci` (Comprehensive Forensic Personality Profiling Mode):**
   - **Purpose:** Deep forensic personality analysis, psychodynamic profiling, relational dynamics, and multi-stage behavioral dossier generation.
   - **Key Behaviors & Invariants:**
     - Full profiling toolchain and rules (`01_epistemic_invariants.md` through `06_report_standards_and_playbook.md`).
     - Complete specialized skills (`chat-data-ingestion`, `entity-watchdog-audit`, `forensic-personality-frameworks`, `life-spheres-investigation`, `subagent-thread-delta-audit`, `dossier-report-assembly`).
     - Enforces the incremental delta scan rule on newly added threads when chat updates.

- **Mode Switching:**
  - Run `git checkout wyszukiwanie-informacji` inside `project/` for search/Q&A inquiries.
  - Run `git checkout analiza-osobowosci` inside `project/` for comprehensive psychological profiling.
- **Cross-Branch Synchronization (Mandatory):**
  - Whenever a bugfix, CLI/script enhancement, or shared epistemic/tooling improvement applies to both operational modes (`wyszukiwanie-informacji` and `analiza-osobowosci`), immediately apply and commit it on **both** branches (adapting branch-specific rules/agents as needed without cross-contaminating mode-specific files) rather than leaving it on only one branch. Verify tests on the target branch before finishing.

- **Workspace Root (Parent of `project/`)**  
  Contains external runtime data, user configuration, test suites, and input/output files (NOT the Git repository):
  - `config/`: User-specific environment configuration (e.g. API keys, model selections) located above `project/`.
    - **Active OpenRouter Configuration:** The active OpenRouter API key and model routing are configured in `config/embeddings_config.json`. The agent is explicitly authorized to load and use this key via `common.config.load_config()` / `get_api_key()` for live System 1 evaluations, deciders, Scaledown SLMs, and benchmarks without needing further user confirmation.
  - `tests/`: Unified test suite for Python scripts, schema, pipelines, and live OpenRouter APIs (`python3 tests/run_all_tests.py` or `python3 -m unittest discover tests`). Uses isolated in-memory or ephemeral synthetic test databases (`conftest_data.py`) with strictly zero user conversations.
  - `rozmowy/`: Contains sample raw chat exports from Telegram used for testing and validation.
  - `przykłądoweAnalizy/`: Benchmark / reference psychological analyses.
  - Runtime analytical databases (e.g. `chat.db`) and generated reports.

- **`.agents/`**  
  Configuration and rules for the **developer agent** (the meta-agent currently interacting with the user to build the project).

---

## 3. Strict Target Boundary & Editing Rules

### Default Assumption: Target is `project/`
- Whenever the user requests creating, updating, or modifying skills, rules, prompts, or scripts, **always assume the target is within `project/`** (e.g., `project/skills/` or `project/rules/`).

### Guarding Developer Rules (`.agents/` and outside `project/`)
- **NEVER** edit files outside `project/` (especially `.agents/rules/`, `.agents/skills/`, or root configs) unless:
  1. The user explicitly and directly instructs you to modify a specific external file (e.g., explicitly referencing `@[.agents/rules/Agents.md]`), **OR**
  2. You have explicitly asked the user for permission in the conversation and received affirmative confirmation.
- If in doubt, ask before modifying any file outside `project/`.

---

## 4. Language & User Communication Standard

- All code, scripts, skills, rules, documentation, and technical comments inside `project/` **must be written in English**.
- Conversations with the user should be conducted in the user's preferred language (e.g., Polish if the user prompts in Polish), while artifacts and project deliverables in `project/` remain strictly in English.
- **Human-Friendly Explanations (No Dense Pseudocode in Chat):** Dense symbolic notation (`[SCOPE: REQUIRE ... !FORBID ...]`) is strictly for machine-facing prompt files inside `project/`. When explaining rules, changes, contradictions, or agent behavior **to the user**, NEVER paste or speak in compressed pseudocode—always translate and explain every rule in clear, plain, natural language so a human can immediately grasp what it means and why it matters.

---

## 5. Rules vs. Skills Architecture & Token Budget Discipline

### 5.1 Token Budget Protection & Dense Authoring Standard
- The Antigravity customization engine enforces a strict **20,000-token ceiling** on always-on rules. If exceeded, rules are automatically degraded to path pointers or excluded.
- **Dense Notation for `project/` Prompts:** When authoring or updating `project/rules/*.md`, `project/skills/*/SKILL.md`, and `project/agents/*.md`, write directives in dense, prescriptive notation (`[SCOPE: REQUIRE x !FORBID y]`, where `!` = forbidden, terse bullets, `A -> B -> C` flows) instead of verbose English prose or motivational essays.
- **Deduplicate Against Always-On Rules:** In `project/agents/` and `project/skills/`, do not restate invariants already defined in `project/rules/01_epistemic_invariants.md` and `02_investigative_pipeline.md`—use a one-line pointer (`[INVARIANTS: rules 01+02 apply in full]`) and keep only role-specific deltas.
- **Keep Verbatim:** Never compress YAML frontmatter, exact CLI commands/flags, file paths, table/column names, numeric thresholds, output/handshake templates, required headings/emojis, language requirements, or domain taxonomies/criteria lists.

### 5.2 Heuristic: When to Use a Rule vs. a Skill
- **Rules (Always-On Context):**
  - Use for non-negotiable epistemic invariants, negative formatting constraints, safety boundaries, and **daily-driver tools executed repeatedly across multiple turns** (e.g., core `query_chat.py` search and context inspection flags).
  - *Caution:* Never hide frequently used operations in skills—agents lose track of them or fail to trigger them over extended conversation histories.
- **Skills (On-Demand Loading):**
  - Use for specialized procedures, deep taxonomies, and **milestones executed once or at a specific episodic moment** (e.g., initial database ingestion/setup, sequential watchdog scans, comprehensive life spheres probing, report assembly).

### 5.3 Small & Modular Skills Principle
- **Prefer Small Skills:** Large, monolithic skills degrade model attention and cause instructions to be forgotten. Keep skills targeted to a single operational phase.
- **Micro-Descriptions in YAML Frontmatter:** Skill descriptions (`description:` in `SKILL.md`) are injected into the always-on system prompt. Keep them strictly within **1–2 sentences ($\le 25$ words)** describing what the skill does and when to invoke it. Never paste paragraphs of rules or script manuals into skill descriptions.

---

## 6. Coding Practices & Clean Code Standards

### 6.1 Strict File Length Limit ($\le$ 500 Lines)
- **Hard Ceiling:** No source code or script file may exceed **500 lines of code**.
- **Explicit Exception (`project/workflows/*.py`):** Antigravity `run_workflow` orchestration scripts in `project/workflows/` are explicitly exempt from the 500-line ceiling because `run_workflow` does not support default local-module imports and exposes its orchestration primitives (`agent`, `parallel`, `pipeline`, `phase`, `log`) directly inside the script. Keep them self-contained and readable rather than splitting them with fragile import hacks.
- **Mandatory Decomposition:** For all other scripts and modules, if a file approaches or exceeds 500 lines, it **must** be broken down into cohesive, well-structured submodules across separate files (e.g., by splitting logic into packages, helper modules, or domain-specific layers).
- **Proactive Refactoring of Legacy Scripts:** When maintaining, modifying, or extending existing oversized scripts, prioritize refactoring and decomposing them into modular components that strictly comply with the $\le 500$-line limit.

### 6.2 Modular Architecture & Separation of Concerns (SoC)
- **Eliminate Monoliths:** Avoid "god files" or monolithic kitchen-sink scripts that mix CLI parsing, database access, business logic, API calls, and text formatting.
- **Layered Structure:** Decompose complex tools into distinct, dedicated modules:
  - **CLI / Entrypoints:** Argument parsing, command routing, and high-level pipeline orchestration.
  - **Data Access Layer:** Database schemas, SQLite queries, vector storage, and file I/O operations.
  - **Domain & Analytics Logic:** Business rules, scoring algorithms, metrics calculation, and filtering.
  - **External Service Clients:** Integrations with LLMs, SLMs, OpenRouter, or external APIs.
  - **Presentation / Formatting:** Report assembly, terminal output, markdown generation, and progress indicators.
- **Package Organization:** When a tool requires multiple files, organize it into a dedicated subpackage (e.g., `project/scripts/<tool_name>/`) with a clear `__init__.py` and well-defined public exports.

### 6.3 Code Quality & Maintainability
- **Type Annotations:** Use Python type hints (`typing`) across all function signatures and public APIs.
- **Single Responsibility Principle (SRP):** Keep functions small, focused, and purposeful. Avoid sprawling functions with deep control-flow nesting.
- **DRY & Shared Utilities:** Extract common utility functions (e.g., database connection helpers, workspace configuration loaders, common logging setup) into shared library modules instead of duplicating them across scripts.
- **Zero Silent Error Swallowing:** Never use bare `except:` or `except Exception: pass` to hide failures in scripts. Catch specific exceptions and always emit a clear, actionable diagnostic message visible to the calling agent (on `stderr`/CLI output, or in a dedicated warning/error field for `--json` output) stating what failed and why.
- **Mandatory Fallback Disclosure:** Whenever a script uses a sanctioned degraded/fallback path (e.g., falling back from semantic/vector search to lexical FTS5 or SQL `LIKE` when embeddings are missing or fail), it must **never** switch silently. It must always print/return an explicit notice informing the agent that the primary capability was not used, the exact reason, and which fallback method is being executed instead. (For LLM/SLM/System-1 model API errors, the stricter ban on model substitution in `model-and-eval-governance.md` still applies.)

### 6.4 Test Suite & Database Isolation Standards (`tests/`)
- **Location:** All unit, integration, and live API tests are strictly located in the workspace root under `tests/` (outside `project/`).
- **Zero Artifact / Database Pollution in `project/`:** **NEVER** write or place test files, fixtures, or runtime/test databases (`*.db`) inside `project/`. The `project/` directory is strictly the distributable package and must remain completely stateless.
- **Synthetic Test Databases Only:** Tests must NEVER load real user conversation logs or mutate existing analytical databases (such as `chat.db`). All tests must operate on ephemeral in-memory or temporary synthetic databases (constructed via `tests/conftest_data.py`).
- **Running Tests:** Execute full test suite via `python3 tests/run_all_tests.py` or standard `python3 -m unittest discover tests`.

### 6.5 Language-Agnostic & Zero-Hardcoded-Entity Standard
- **Language Independence:** Every solution we build (both in `project/` and in prototype/test scripts) MUST be **language-agnostic** and **independent of English**. Never rely on hardcoded English-only role groups, nationality/family synonym tables, or language-specific heuristics when universal semantic embeddings, dynamic DB metadata, or model-driven decisions can be used.
- **Zero Hardcoded Dialogue Entities or Participants:** Never hardcode specific participant names, third-party names, or dialogue-specific labels (e.g., `"Ismi"`, `"Szymon"`, or specific case-study characters) in `project/` scripts, prompts, or prototype/test code. Always derive participants and entities dynamically from the database (`threads.participants`, `participant_norms`, etc.).

### 6.6 Generalizable Fixes Over Case-Specific Prompt Tweaks
- **No Brittle Case-Specific Prompt Patches:** Never patch a single test failure by tweaking prompt wording or adding narrow special-case phrasing tailored to that one example. Solutions—both in prompts and in code—must be **generalizable across arbitrary cases**, grounded in clear structural invariants (data flow, isolation of inputs, architectural decomposition, or universal semantic checks) rather than overfitting to a specific benchmark case.





