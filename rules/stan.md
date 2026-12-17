---
trigger: always_on
---

# Current System State & Agent Tooling Overview

**Updated:** 2026-11-24  
**Workspace:** `/home/vatrasar/projekty/telegramAnalysis`  
**Active `project/` Branch:** `analiza-osobowosci` (switch to `wyszukiwanie-informacji` for Q&A mode)  
**Purpose:** Concise map of the current repository layout, implemented CLI tools, and target agent bundle (`project/`). For the full multi-agent pipeline and call tree, consult `.agents/skills/road-map/SKILL.md` and `roadMap.html`.

---

## 1. Architectural Model & Workspace Layout

The repository strictly separates the **distributable agent bundle (`project/`)** from **workspace runtime state**:

```text
telegramAnalysis/                 <-- WORKSPACE ROOT (Runtime State & Dev Tooling)
├── .agents/                      <-- Meta-agent developer rules & skills
├── AGM400/                       <-- Isolated Tomato Test A/B workspaces & stage snapshots
├── analysis/                     <-- Token telemetry JSONs & HTML dashboards
├── config/                       <-- OpenRouter API key & model routing (embeddings_config.json)
├── project/                      <-- TARGET AGENT PACKAGE (Git repo; strictly stateless)
│   ├── agents/                   <-- 15 subagent definitions
│   ├── rules/                    <-- 01..06 operational rules
│   ├── scripts/                  <-- Modular CLI tools & engines
│   └── skills/                   <-- 6 domain skills
├── przykłądoweAnalizy/           <-- Gold-standard benchmark psychological profiles
├── roadMap.html                  <-- Interactive pipeline architecture dashboard
├── rozmowy/                      <-- Raw Telegram export files (e.g. result.json)
├── scripts/                      <-- Dev/eval tooling (tomato_test.py, build_stage_snapshots.py)
├── tests/                        <-- Synthetic unit, integration & live API tests
└── chat.db                       <-- Runtime analytical SQLite + FTS5 database
```

> [!IMPORTANT]
> **Stateless Agent Principle:** Never write databases (`*.db`), user secrets, or test files inside `project/`. All scripts in `project/scripts/` read/write runtime state in the workspace root (`config/`, `chat.db`, `reports/`).

---

## 2. Core Disentanglement Algorithm (RAT-FBP)

Implemented in [`project/scripts/db_builder.py`](file:///home/vatrasar/projekty/telegramAnalysis/project/scripts/db_builder.py) (`db_engine/`): **Reply-Anchored Threading with Forward Burst Propagation**:
- **Anchor Resolution:** Quoted messages become `[Anchor #ID]` prepended to the thread transcript.
- **Forward Burst Continuation:** Follow-up messages by the same sender within $\le 180$ seconds without a quote inherit the parent thread.
- **Session Delimitation:** Inactivity $> 2$ hours splits sessions; inactivity $> 24$ hours logs an entry in `silence_gaps` (tracking who broke silence).

---

## 3. Implemented CLI Toolset

### Target Agent Scripts (`project/scripts/`)
- **`setup_config.py`:** Validates `config/embeddings_config.json` and pings OpenRouter endpoints (`--triage` for System 1 / SLM). Exit codes: `0` OK, `2` missing key, `3–6` API/network errors, `7` missing local `sentence-transformers`.
- **`db_builder.py`:** Parses Telegram `result.json`, runs RAT-FBP, builds `chat.db` (`messages`, `threads`, `silence_gaps`, FTS5 indices).
- **`vector_indexer.py`:** Builds/queries thread embeddings (OpenRouter or local `sentence-transformers`, with FTS5 fallback).
- **`triage_threads.py`:** Runs Stage 1 System-1 Decisions API triage (`covered_spheres`, conflict flags) and Scaledown SLM batch enrichment (`--enrich`).
- **`query_chat.py`:** Primary analytical CLI (requires `-C <chat_id>` for chat-scoped queries):
  - Macro & timeline: `--stats`, `--gaps`, `--timeline`, `--burning-days`.
  - Search & context: `-s` (FTS), `-st` (threads FTS), `--semantic`, `-t <tid>`, `-ts <tids>`, `--around <id> -n 5`, `-c <msg_id>`.
  - Entity & fact IPC: `--triage-candidates-system1`, `--stage-entity`, `--pending-entities`, `--approve-entity`, `--conflation-audit`, `--check-watchdog-gate`, `--record-fact --quote`.
- **`checklist.py`:** Stage 3 50 Life Spheres checklist (`--init`, `--check`, `--status`).
- **`thread_checklist.py`:** Stage 4 Thread Delta Audit (`--init`, `--auto-triage-delta`, `--route-evidence`, `--auto-triage-evidence`, `--propose-custom-section`, `--scan-custom-sections-system1`, `--check`).
- **`cluster_facts.py`, `stitch_chapter.py`, `audit_epistemic.py`, `assemble_report.py`:** Stage 6 fact clustering (`--threshold 20`), chapter stitching with System-1 epistemic audit (`--audit-epistemic --strict-epistemic`), and final dossier assembly (`--check-gates`).
- **`analyze_tokens.py`:** Profiles conversation transcripts, subagent trees (`--tree`), thread redundancy (`--threads`), and exports telemetry JSON (`--save`).

### Developer / Evaluation Scripts (`scripts/`)
- **`tomato_test.py`:** Sets up and compares isolated A/B stage benchmarks in `AGM400/` (`setup`, `compare`, `list`, `rebuild-snapshots`).

---

## 4. Target Agent Bundle (`project/`)

- **Rules (`project/rules/`):** `01_epistemic_invariants.md`, `02_investigative_pipeline.md`, `03_telegram_chat_indexer.md`, `06_report_standards_and_playbook.md`.
- **Skills (`project/skills/`):** `chat-data-ingestion`, `entity-watchdog-audit`, `life-spheres-investigation`, `subagent-thread-delta-audit`, `forensic-personality-frameworks`, `dossier-report-assembly`.
- **Subagents (`project/agents/`):** 15 specialized personas across Stages 2–6 (`entity-supervisor`, `candidate-triage`, `entity-investigator`, `interlocutor-dyad-profiler`, `entity-deep-profiler`, `entity-shard-auditor`, `sphere-supervisor`, `life-sphere-investigator`, `thread-supervisor`, `thread-delta-triage`, `forensic-thread-investigator`, `evidence-curator`, `dossier-supervisor`, `chapter-drafter`, `subsection-drafter`).
