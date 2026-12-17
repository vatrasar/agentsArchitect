---
name: test-zemsty
description: >-
  Runs fail-fast 3-tier "Test Zemsty" agentic workflow benchmarks with planted synthetic ground truth and System-1/deterministic judging.
---

# Test Zemsty — 3-Tier Fail-Fast Agentic Benchmark

## Invocation & Sequential Fail-Fast Semantics
Unless the user explicitly asks to run *only* a single tier in isolation (e.g. *"tylko poziom 2"*), tiers execute **sequentially with a strict fail-fast gate** to save time and tokens:
- **"Test Zemsty poziom 1":** Run **Tier 1**.
- **"Test Zemsty poziom 2":** Run **Tier 1** -> if `PASS`, run **Tier 2**. If Tier 1 fails, **STOP immediately** (do not run Tier 2).
- **"Test Zemsty poziom 3"** or **"Test Zemsty full":** Run **Tier 1** -> if `PASS`, run **Tier 2** -> if `PASS`, run **Tier 3**. Stop immediately on the first failing tier. *(Tier 3 / `full` is heavy and run rarely.)*

---

## Core Principles
- Test **actual agent/workflow behavior end-to-end** (e.g., in isolated `AGM400/` workspaces or stage runners), not just isolated helper functions.
- Embed **planted synthetic ground-truth cases** (`ground_truth.json`) at every tier so precision, recall, and failure modes are scored automatically.
- **Test Integrity (No Masking Vulnerabilities):** Fix system bugs or pure test-assertion bugs directly; NEVER rewrite test inputs, dialogues, or ground-truth expectations after a `FAIL` to make a benchmark pass. If a `FAIL` exposes an unexpected ambiguity or edge case where changing the scenario seems needed, report the exact `FAIL` to the user to decide whether to harden the system or adjust the scenario.
- **Subject-Scoping of Synthetic Traps (`analiza-osobowosci`):** In personality-profiling mode, the pipeline intentionally filters out private affairs of the interlocutor (`circle=interlocutor`, e.g. their HR matters, personal loans, or unrelated housing) from `discovered_facts` and the final dossier so they do not pollute the target subject's profile. When designing traps, either anchor `expected_facts` in the **target subject's** own history, actions, or reactions, or—for `circle=interlocutor`-only traps—assert entity registration/disambiguation (`chat_entities`) and `forbidden_claims` instead of requiring `discovered_facts` quotes or report inclusion.
- Never place test databases (`*.db`) or test files inside `project/`.
- **Regression Case Catalog (`tests/zemsta_cases/<stage>.md`):** Store generalized, abstract hard-case patterns discovered per stage (e.g., `tests/zemsta_cases/stage_2a_watchdog.md`) in `tests/zemsta_cases/` (never in the workspace root or `project/`, and never with private chat names). When authoring or updating a Test Zemsty for a stage, read its catalog file and include representative regression patterns as **~20–30% of Tier 2 traps** alongside **~70–80% fresh general/background coverage** (never test *only* historical regression cases). Whenever a new hard failure mode is uncovered in real-data or Tier 3 runs, append its generalized pattern and `PASS` assertion to the stage's catalog file.

---

## Tier 1 — Isolated Micro-Test (1 Thread / Small Fact Batch)
- **Scope:** 1 dialogue thread or a small batch of facts passed through the target agent/stage workflow.
- **Purpose:** Fast sanity check that the agent follows instructions, invokes the right CLI tools, and handles a targeted edge case (homonym collision, multi-label sphere assignment, epistemic contradiction/citation).
- **Gate:** Must `PASS` before advancing to Tier 2.

## Tier 2 — Medium Trap-Injected Benchmark (~20–40 Threads)
- **Scope:** Realistic background slice combined with **planted synthetic traps** and `ground_truth.json` (runtime: a few minutes).
- **Purpose:** Validate multi-thread state, cross-thread memory, disambiguation, and robustness under ambiguity.
- **Standard Trap Classes:**
  - *Delayed resolution:* unnamed/generic mention -> later reveal -> distant update.
  - *Homonyms / near-duplicates:* identical names or similar roles belonging to distinct entities with contradicting facts.
  - *Temporal traps:* close-in-time events vs distant occurrences months apart.
  - *Relational anchoring & multilingual inputs:* dependent third-party relations and non-English dialogues.
- **Gate:** Must `PASS` before advancing to Tier 3.

## Tier 3 — Full-Scale Stress Test (~150–350+ Threads)
- **Scope:** Large-volume run testing latency, token cost, context limits, shift rotation, and memory stability across the full workflow.
- **Mandatory Requirement:** Still inject **synthetic ground-truth cases** into the large test DB so final precision/recall is measured objectively alongside timing/cost metrics.

---

## Hybrid Evaluation (Deterministic + System-1 Judge) & Offline Sweeps
- **Structured / DB Outputs:** When an agent writes to SQLite (`chat_entities`, `discovered_facts`, `watchdog_extracted_people`) or strict JSON, score `ground_truth.json` deterministically via exact queries/assertions.
- **Unstructured / Free-Form Text Outputs:** When an agent outputs prose (drafted chapters, narrative summaries, epistemic explanations), use **System 1 (`noul` / `score` via OpenRouter Decisions API)** as an automated semantic judge—converting each `ground_truth.json` expectation or forbidden conflation into a calibrated `noul` assertion.
- **Offline Threshold Sweeps:** Before re-running paid/long API benchmarks for threshold tuning, run offline sweeps against saved SQLite/JSON outputs (`thread_triage.raw_response`, cached stage results) at zero API cost.
