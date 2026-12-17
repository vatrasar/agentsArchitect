---
name: road-map
description: >-
  Authoritative chat analysis pipeline architecture reference. Read to understand current process structure and ALWAYS before initiating changes to the analysis process.
---

# Multi-Agent Chat Analysis Pipeline Architecture (`road-map`)

> **Machine-Actionable Operational Architecture**  
> Companion reference to [`roadMap.html`](file:///home/vatrasar/projekty/telegramAnalysis/roadMap.html).  
> Designed for rapid LLM ingestion: concise, token-efficient, prescriptive, and free of narrative fluff.

---

## 1. Global Call Tree (Who Calls Whom)

Primary full-pipeline orchestration runs deterministically via `run_workflow` (`.agents/workflows/run_pipeline.py`), supporting idempotent SQLite sub-stage checkpoint resume (`pipeline_checkpoints`, `Args["resume"]=True` default, `Args["start_stage"]=0..6`, `Args["start_substage"]`), single-agent auto-retry on missing `finish`, and three execution modes (`Args["mode"]`):
- **`full` (default):** Deterministic Stages 0–6 on `(chat_id, subject)`.
- **`vextra` (Extraction-Only, Stages 0–5):** Runs Stages 0–5 on `(chat_id, subject)` without drafting `03_*.md` or Stage 6; repeatable across multiple chats for the same `subject`.
- **`atena` (Subject-Centric Synthesis, Stage 6 Only):** Runs Stage 6 for `subject` across all chats previously analyzed for that `subject` (`discover_chats_for_subject`): verifies Gates #1–#3 on each chat, runs cross-chat `entity-reconciler` (`--merge-subject-entities`) and unified `--subject-brief` if `>1` chat, synthesizes Chapter 3 (`03_a`–`03_g` active spheres from `common/spheres.py`) alongside Chapters 1–2 & 4–8 + custom sections, and uses `[<ChatLabel> #<msg_id> | YYYY-MM-DD]` anchors when `>1` chat.

The 4 legacy LLM supervisors (`entity-supervisor`, `sphere-supervisor`, `thread-supervisor`, `dossier-supervisor`) remain available as manual fallback for single-stage runs.

```
[User / Session Start]
   │
   ▼
[Root Coordinator] ──► run_workflow(.agents/workflows/run_pipeline.py) [Deterministic Stages 0–6]
   │
   ├── [Stage 0–1] CLI: setup_config.py -> triage_threads.py -> triage_threads.py --summarize-only (chain summaries)
   │
   ├── [Stage 2] Deterministic Watchdog v2 & Canonicalization (Fallback: entity-supervisor)
   │     ├── 2a_watchdog: watchdog-supervisor (batch up to 8 escalations/shift) -> query_chat.py --run-entity-watchdog --pause-on-escalation --defer-staging (SQLite-cached Phase-1 Gate -> parallel Phase-2A [Extract+S1 Verify+Sys4 Retry #2] -> pre-Stream-A batch escalation cache -> uninterrupted chronological Stream A w/ intra-thread parallel + speculative lookahead multi-noul S1 merge>=0.85, batched end-of-thread embeds -> post-stream Sys3 polish + wave-based Union-Find/contested-entity consolidation + Weak-S1 transitive veto + normalization_model; Process B retired)
   │     ├── 2a_audit: --finalize-watchdog-staging (System-1 noise filter -> staging_entities)
   │     ├── 2a_reconcile: 1 lightweight entity-reconciler (--consolidate-pending-duplicates -> --pending-reconcile-groups -> --resolve-entities-batch; uncertain groups -> entity-investigator snippet-first)
   │     ├── 2b_dyad: interlocutor-dyad-profiler (Central Dyad: macro-metrics, grounding & baselines)
   │     └── 2_gate1: --check-watchdog-gate (0 pending staging, 0 pending watchdog_escalations, 0 pending duplicate flags, 0 HARD_ANCHOR_OVERLAP)
   │
   ├── [Stage 3] Deterministic Python Orchestrator (Fallback: sphere-supervisor)
   │     ├── CLI: checklist.py --list-spheres --json (SSOT from common/spheres.py) -> checklist.py --init -> Wave 3A (`3a_extract`) -> Wave 3B (`3b_synthesize` + empty-sphere fast-path) -> checklist.py --check
   │     ├── Wave 3A: forensic-thread-investigator (Unthrottled `parallel()` Thread-First across unique sphere threads; 45–50 threads/worker in 3 sequential `-ts ... --sphere AUTO` turns of 15–17; SQLite cache/lock guard; --stage-entity & --flag-duplicate-entity)
   │     └── Wave 3B: life-sphere-investigator (parallel synthesizers for non-empty active spheres A–G; 0 sub-workers; DB-First `--facts-for-sphere` synthesis -> `checklist.py` + `03_*.md`; --flag-duplicate-entity)
   │
   ├── [Stage 4] Deterministic Python Orchestrator (Fallback: thread-supervisor)
   │     ├── CLI: thread_checklist.py --init -> --auto-triage-delta
   │     ├── forensic-thread-investigator (Parallel batches <=10 novel threads — intentional exception to 10–20 rule; --flag-duplicate-entity)
   │     └── evidence-curator (Routes evidence, proposes custom chapters; System-1 custom scanner)
   │
   ├── [Stage 5] Late-Discovery, DB-First Deep Profiling & Triple Hard-Stop Gate (full & vextra)
   │     ├── 5a_late_reconcile: --pending-duplicate-flags + --entity-salience-report -> 1 entity-reconciler (late staging_entities + entity_duplicate_flags + Salience Gate `qualified_entities`)
   │     ├── 5b_deep_profile: --plan-deep-profile-batches (fact_reduce index for audited threads + Overlap-First unaudited_threads) -> entity-deep-profiler (+ entity-shard-auditor if >25 unaudited) + conditional post_phase_b_dedup
   │     └── 5_gates: --check-watchdog-gate, checklist.py --check, thread_checklist.py --check (all exit 0) + --list-custom-sections + --refresh-subject-brief --stage pre_stage6
   │
   └── [Stage 6] Deterministic Dossier Assembly & Self-Healing Audit (Fallback: dossier-supervisor)
         ├── CLI: fact_reduce.py + plan_chapter_draft.py -C <chat_id> --chapter <name> --json (Pre-Reduce dedup -> INDEX_SINGLE_PASS G<=350 vs TARGETED_INDEX_WITH_TOC G>350; 0 reducer subagents)
         ├── chapter-drafter (Parallel chapters `02..06`; reads chapter-ranked index or Top-K + Global Cluster TOC + live `--search-facts` + `--export-facts --fact-ids ...`; `02_b_cast.md` uses pre-injected eligible briefs + atomic `cast_table.py --commit-batch`; hard OCEAN isolation to Ch. 4; 3-part Polish rhythm; Python runs audit_epistemic.py --db --strict + editorial_qa.py retry)
         ├── portrait-prompter (08_portrait_prompt.md in English painterly style)
         ├── dossier-editor (Narrow LLM Matrix & Case Header Synthesizer: drafts BOTH `07_matrix.md` and `01_dossier.md` in one pass at end of Stage 6 from pre-injected `--stats`/`--subject-brief`, SQLite baselines & `04_attachment_ocean.md`, followed by `editorial_qa.py` + `audit_epistemic.py --db --strict` retry)
         └── CLI: editorial_qa.py --sections-dir ... --strict --json -> assemble_report.py --sections-dir ... -o reports/<chat_id>_personality_analysis.md --db chat.db --check-gates (normalizes #/##/###/#### + 2-level Polish Spis treści)
```

---

## 2. Chronological Pipeline Stages (Stages 0 to 6)

### Stage 0: Pre-Flight, Ingestion & Vectorization

- **Owner:** Root Coordinator ONLY (Subagents strictly prohibited).
- **Invariants:**
  - Execute pre-flight check:
    
    ```bash
    python3 .agents/scripts/setup_config.py
    ```
    - Exit code 0 (`SUCCESS`): Proceed.
    - Exit code 2 (`ACTION_REQUIRED`): Halt, request OpenRouter API key.
    - Exit code 3–6 (`ERROR`): Diagnostic failure (auth, quota, model, network), halt.
  - If database does not exist:
    
    ```bash
    python3 .agents/scripts/db_builder.py
    python3 .agents/scripts/vector_indexer.py
    ```
- **Output:** Verified `chat.db` with vector index; configuration locked in `config/embeddings_config.json`.

---

### Stage 1: Macro-Reconnaissance, System-1 Triage & Scaledown Enrichment

- **Owner:** Root Coordinator.
- **Workflow:**
  1. Quantitative Baselines:
     
     ```bash
     python3 .agents/scripts/query_chat.py -C <chat_id> --stats --gaps --timeline --burning-days
     ```
  2. Salience Radars & Multi-Label Sphere Pre-Mapping:
     System-1 triage (`triage_threads.py`) tags multi-label life spheres (`covered_spheres: A-G` from `common/spheres.py`), sections (`covered_sections`), and all active checklist subsections (`covered_subsections`, `subsection_scores`), and identifies relational conflicts (`is_relational_conflict` from `conflict_playbook`). Verbatim evidence anchors are extracted downstream from SQLite via CLI.
  3. Batch Chain & Thread Summarization via Scaledown SLM:
     
     ```bash
     python3 .agents/scripts/triage_threads.py -C <chat_id> --summarize-only
     ```
     
     Generates dense summaries (`summary_short`) and whole-chain SLM summaries (`thread_chain_summaries`: `SHORT` for 2–3 parts, `SHORT` + `MAP` for `>=4` parts, with conservative 80k-token rolling chunking for oversized chains) feeding Stage 2 Watchdog v2 & Disambiguation. Flat `candidate_entities` extraction is skipped here (superseded by Watchdog v2 Process A & B).
- **Output:** Global activity profile, temporal boundaries, enriched anomaly threads, candidate entity extraction list, baseline conflict markers.

---

### Stage 2: Watchdog v2, Canonicalization & Per-Thread Identifier Disambiguation (Hard-Stop Gate #1)

- **Owner:** `.agents/workflows/run_pipeline.py` (deterministic CLI + `watchdog_engine`) + **`watchdog-supervisor`** + 1 lightweight **`entity-reconciler`** + scoped **`entity-investigator`** (for uncertain `entity-reconciler` logical clusters via Watchdog snippet anchors AND `needs_system2` disambiguations). *Manual fallback:* `entity-supervisor`.
- **Workflow:**
  1. **Supervised Watchdog v2 (`2a_watchdog`):**
     ```bash
     python3 .agents/scripts/query_chat.py -C <chat_id> --run-entity-watchdog --pause-on-escalation --defer-staging
     ```
     - **`watchdog-supervisor`:** Drives the scan loop and never searches other threads or returns extracted items in JSON.
     - **Process A (Parallel Cached Preflight + Uninterrupted Chronological Stream A):** Phase-1 Gate (`has_person_or_attr`) + LPT-ordered parallel Phase-2A (`extraction_model` (`qwen/qwen4-35b-a3b`, `no_reasoning`, with `MULTI-PART CHAIN CONTEXT` isolation) -> 3-zone System-1 verification -> **System-4 Retry #2** via `system4_retry.py` on gray-zone `0.35..accept` / `missed_*`) persist to `watchdog_preflight_cache`. Any escalated threads pause *before* Stream A so `watchdog-supervisor` resolves them in batches into `watchdog_preflight_cache` (`resolved_s2`), after which Stream A executes `1 -> N` uninterrupted with strict chronological order.
     - **Online Merge, Speculative Lookahead, System 3 & Wave-Based Consolidation (`online_merge_runner.py`, `online_merge_fast.py`, `pair_consolidation.py`, `transitive_links.py`):** Language-agnostic topological ordering -> intra-thread parallel + speculative lookahead `multi-noul` -> System 3 (`system3_model`, `LANGUAGE LOCK`) on new entities/aliases/early attrs -> 1 batched embedding round-trip per thread -> post-stream parallel System-3 polish (without `thread_summary` bleed), wave-based Union-Find + `cannot_link` + contested-entity ambiguity guard (`possible_same_as` when `X ~ A`, `X ~ B`, `A != B`), Weak-S1 transitive veto, and `propagate_transitive_links` (`>=0.70`).
     - **Process B (Retired from `run_watchdog_scan_v2`):** Standalone identifier extraction is disabled in `staging_prep.py` (`res_b["disabled"] = True`); ambiguous/contested mentions are handled directly via `Process A` + wave consolidation `possible_same_as` links.
     - **Pause-and-Resume Escalation & 8-Escalation Shift Rotation:** On `ESCALATION_REQUIRED`, `watchdog-supervisor` reads ONLY the isolated thread dialogue + multi-part chain summary printed by the CLI, commits directly to SQLite via `--resolve-watchdog-escalation <id> --resolution '<JSON>'` (or `--no-findings`), and rotates cleanly every **8 escalations** (`status="ROTATE"` -> fresh supervisor shift in `run_pipeline.py`).
     - **Provenance & Normalization (`normalization_model`):** Every person, attribute (`watchdog_attribute_evidence`), and identifier (`watchdog_identifier_evidence`) stores exact `(thread_id, msg_id)` provenance; `normalization_model` folds inflections/plurals across all four tables.
  2. **Direct Watchdog Staging (`2a_audit`):**
     - `watchdog-auditor` is retired; `--finalize-watchdog-staging` runs System-1 noise filter directly over Watchdog v2a candidates and stages them into `staging_entities` with `source_labels`, `possible_same_as_json`, `quotes_json` (`msg_id` anchors), and `seen_threads_json`.
  3. **Logical-Cluster Canonicalization & Snippet-First Handoff (`2a_reconcile`):**
     - `--consolidate-pending-duplicates` -> 1 `entity-reconciler` inspects `--pending-reconcile-groups --json` + `--entities` (without reading raw threads). Clear items/clusters are resolved immediately via `--resolve-entities-batch` (`approve`/`merge`/`reject`, setting `circle`).
     - Uncertain logical clusters / repeated roles are deferred (`"action": "investigate"`) to parallel `entity-investigator` workers, which start with Watchdog-marked `msg_anchors`/`seen_threads` snippets (`--around <msg_id> -n 5` / `-ts <tids> --mentions`) and submit `--submit-investigation-findings`. A final `entity-reconciler` pass commits `chat_entities`, persisting `ambiguity_status = 'ambiguous_identity'` + `possible_same_as_json` when an identity link remains genuinely `unresolved_ambiguous`.
  4. **Central Relational Dyad (`2b_dyad`):** `interlocutor-dyad-profiler` registers `Chat Subject`, `Primary Interlocutor`, and `Interlocutor_Dyad` in `chat_entities` + macro baselines in `discovered_facts`.
  5. **Mid-Pipeline Duplicate Flagging:** Any reader agent (Stages 3, 4) discovering an alias/duplicate across registered `chat_entities` (e.g., `Caleb` vs `CJ`) stages a flag via `--flag-duplicate-entity "<A>" "<B>" --reason "..."` into `entity_duplicate_flags`. In Stage 5A, `entity-reconciler` resolves `--pending-duplicate-flags` via `--merge-registered-entity` or `--record-distinct-pair`.
  6. `query_chat.py -t / -ts` automatically prints inline `🏷️ ENTITY MAP` / `⚠️ AMBIGUOUS REFERENCE` headers for any annotated thread.
- **Quality Gate #1 (Hard-Stop):**
  `python3 .agents/scripts/query_chat.py -C <chat_id> --check-watchdog-gate` exits `0` when `0` pending in `staging_entities`, `0` pending in `watchdog_escalations`, `0` `needs_system2` in `thread_identifier_resolutions`, `0` pending in `entity_duplicate_flags` (when `allow_late_staging=False`), and `0` unresolved `HARD_ANCHOR_OVERLAP` collisions.

---

### Stage 3: Thread-First Extraction (3A) & Life Spheres Synthesis (3B) (Hard-Stop Gate #2)

- **Owner:** `.agents/workflows/run_pipeline.py` (loads active spheres dynamically via `checklist.py --list-spheres --json` from `common/spheres.py` SSOT; deterministic init, Wave 3A unthrottled `parallel()` Thread-First extraction with `3a_extract` checkpoint, Wave 3B deterministic empty-sphere `no_data` fast-path + parallel synthesis for remaining spheres, Gate #2 check + targeted retry for incomplete spheres). *Manual fallback:* `sphere-supervisor`.
- **Workflow:**
  1. Initialize checklist:
     
     ```bash
     python3 .agents/scripts/checklist.py -C <chat_id> --init
     ```
  2. **Wave 3A — Thread-First Multi-Sphere Extraction (`3a_extract`):**
     - Python collects unique sphere-tagged threads from `thread_triage.covered_spheres` (skipping threads already fully audited for all target spheres in `inspected_threads`), partitions them into balanced batches of **45–50 threads/worker**, and dispatches `forensic-thread-investigator` (`model: inherit`) via unthrottled `await parallel(...)`.
     - Each worker processes `3` sequential turns of `15–17` threads via `-ts <tids> --sphere AUTO` (single merged SLM extraction call per multi-sphere thread, protected by `inspected_threads` cache + `thread_read_locks` single-flight lease), persists multi-sphere atomic facts via `--record-facts-batch`, marks each thread via `--record-thread-audit --stage stage3a --coverage full`, and stages late entities via `--stage-entity`.
  3. **Wave 3B — Pure Sphere Synthesis A–G (`3b_synthesize`, 0 sub-workers):**
     - **Empty-Sphere Fast-Path (0 tokens):** If Stage 1 triage ran and all triaged threads for a sphere were audited in Wave 3A (`coverage='full'`) with `0` `discovered_facts` and `0` `completed` criteria, `run_pipeline.py` deterministically resolves all pending criteria of that sphere as `no_data` via `checklist.py --batch-update` without spawning a subagent.
     - Spawn parallel `life-sphere-investigator` subagents (`model: inherit`, `invoke_subagent` removed) for remaining active clusters (SSOT in `common/spheres.py` + `checklist_engine/spheres_def.py`, currently A–G / 56 criteria):
       - Cluster A: Social Matrix & Friendship Dynamics
       - Cluster B: Professional Sphere, Work Ethic, Ambitions & Financial Psychology
       - Cluster C: Worldview, Politics & Technology Stance
       - Cluster D: Family Roots, Parental Imprints & Domestic Environment
       - Cluster E: Romantic Attachment & Relational Patterns
       - Cluster F: Leisure, Sports, Travel, Vacations & Relationship with Animals
       - Cluster G: Health, Somatics & Stress Regulation
     - Investigators pull `--facts-for-sphere <letter>`, `--entity-briefs`, and `checklist.py --list --sphere <letter> --detailed`. After full Wave 3A coverage, 0 facts for a criterion = expected `no_data` (NOT an unexplained gap); escalating to `-ts <tids> --sphere <letter>` or `-t <tid>` is restricted solely to specific contradictions or truncated context in existing facts (bulk re-reading of all chat threads to confirm `no_data` is forbidden).
     - **Ban on Redundant `--semantic` and `-s` Searches:** Redundant `--semantic` and `-s` searches are prohibited. Unmentioned dimensions are batch-resolved immediately via `checklist.py --batch-update ... --set-status no_data`.
  4. **Direct Atomic Batch Fact Persistence & System-1 Multi-Label Routing:**
     - Wave 3A (and any Wave 3B gap escalation) persists each distinct biographical/behavioral finding as atomic facts via `--record-facts-batch` (or `--record-fact`) with verbatim `--quote` citations (spheres with all `no_data` naturally record 0 facts).
     - `fact_router_decider.py` automatically classifies each fact via System-1 Decisions API (`noul >= 0.55`) into **all applicable spheres** (`sphere_id` CSV e.g. `B,G`) and **all applicable target agents** (`life-sphere-<letter>` + `chapter-drafter-*`). `fact_corroboration_decider.py` deduplicates across all agents/stages without `target_agent` isolation and unions `sphere_id`/`target_agent` tags on merge.
     - Unmapped human third parties **not in `chat_entities`** are staged via `--stage-entity` into `staging_entities` for Stage 5 reconciliation; suspected duplicates between already-registered `chat_entities` are flagged via `--flag-duplicate-entity` into `entity_duplicate_flags` (Stage 4 `thread_checklist.py --init` runs with `allow_late_staging=True`).
  5. **Anti-Evidence Graveyard Invariant:**
     - Wave 3B synthesizers draft modular chapter sections immediately in the same turn:
       `reports/<chat_id>_sections/03_<sphere_letter>_<canonical_name>.md` (skipped only if 100% `no_data` or `mode="vextra"`).
- **Quality Gate #2 (Hard-Stop):**
  
  ```bash
  python3 .agents/scripts/checklist.py -C <chat_id> --check
  ```
  
  *Requirement:* Exit code 0 (all active life sphere criteria evaluated and verified). Immediately after Gate #2 passes, `run_pipeline.py` refreshes the Subject Master Brief (`query_chat.py -C <chat_id> --refresh-subject-brief --stage post_stage3 --brief-mode profiling` via `scaledown/summarize`) so Stage 4 investigators have holistic context.

---

### Stage 4: Thread Delta Audit, Snipers & Evidence Curation (Hard-Stop Gate #3)

- **Owner:** `.agents/workflows/run_pipeline.py` (deterministic init, `--auto-triage-delta`, parallel `<=10`-thread forensic batches, curator dispatch, Gate #3 check). *Manual fallback:* `thread-supervisor`.
- **Workflow:**
  1. Initialize checklist:
     
     ```bash
     python3 .agents/scripts/thread_checklist.py -C <chat_id> --init
     ```
  2. **Phase 4.1: Delta Triage (Redundancy vs. Novelty):**
     - **Primary Path (System-1 Automated Triage):**
       
       ```bash
       python3 .agents/scripts/thread_checklist.py -C <chat_id> --auto-triage-delta
       ```
       
       Evaluates residual threads against 5 domain baseline fact packets (`family`, `romantic`, `health_psychodynamics`, `career_values`, `conflict_playbook`) with cross-packet corroboration audit to prevent false positives. Automatically closes redundant threads with saturation notes.
  3. **Phase 4.2: Forensic Deep Dives (`forensic-thread-investigator`):**
     - Dispatched in parallel batches of **up to 10 `novel` threads per worker** (1 worker if $\le 10$ novel threads; multiple parallel workers if $> 10$).
     - **Spotter Epicenter Anchor Reconnaissance:** Focuses on the pre-identified epicenter via extraction snippets (`-ts <thread_id> --anomaly`) or anchor lookup (`--around <anchor_id> -n 5`) with context audit.
     - **Autonomous Context Escalation:** If context requires, worker escalates autonomously to loading the full thread partition (`-t <tid>`) or tracing preceding threads (`--backward`).
     - Conducts adversarial post-check (`--anomaly-check`) and updates checklist.
  4. **Phase 4.3: Evidence Curation (`evidence-curator`):**
     - Evaluates evidentiary novelty and auto-shards if >5 evidence items.
     - Routes evidence to chapters:
       
       ```bash
       python3 .agents/scripts/thread_checklist.py -C <chat_id> --route-evidence <tid> --target-chapter <name>
       # or automated System-1 routing:
       python3 .agents/scripts/thread_checklist.py -C <chat_id> --auto-triage-evidence
       ```
     - Proposes dynamic custom sections for unexpected behavioral clusters (`--propose-custom-section`).
     - **System-1 Multi-Theme Custom Scanner:**
       
       ```bash
       python3 .agents/scripts/thread_checklist.py -C <chat_id> --scan-custom-sections-system1
       ```
       
       Discovers candidate corroborating threads across the archive into `custom_report_sections.associated_threads`.
       *(Epistemic Invariant: System 1 produces candidate discovery pointers ONLY; it NEVER commits unverified facts into `discovered_facts` without System-2 subagent verification by `forensic-thread-investigator`).*
- **Quality Gate #3 (Hard-Stop):**
  
  ```bash
  python3 .agents/scripts/thread_checklist.py -C <chat_id> --check
  ```
  
  *Requirement:* Exit code 0 (100% of delta threads resolved and closed).

---

### Stage 5: Late-Discovery, Post-Stage-4 DB-First Deep Profiling & Triple Hard-Stop Gate

- **Owner:** `.agents/workflows/run_pipeline.py` (runs in both `full` and `vextra` modes).
- **Workflow:**
  1. **Late-Discovery & Deterministic Salience Gate (`5a_late_reconcile`):**
     - Runs `query_chat.py -C <chat_id> --entity-salience-report --subject "<Subject>" --json` computing `facts_count`, `total_threads` (including resolved identifier threads), `hot_threads`, `audited_threads`, and `unaudited_threads` from SQLite, plus `--pending-duplicate-flags`.
     - One `entity-reconciler` resolves any late-staged `staging_entities` and `entity_duplicate_flags` from Stages 3–4 (`--merge-registered-entity` with `merge_collapse` or `--record-distinct-pair`) AND selects `qualified_entities` (excluding `circle == 'interlocutor'` and one-off anecdotes).
  2. **DB-First + Residual Unaudited Deep Profiling (`5b_deep_profile`):**
     - `--plan-deep-profile-batches` generates per-entity `fact_reduce` indices (`reports/<chat_id>_entity_facts/<entity_id>_index.txt`) and Overlap-First batches + balanced shards (`<= 25`) over **ONLY `unaudited_threads`**.
     - `entity-deep-profiler` reads `fact_index_file` + `--export-facts` for already-audited threads (NEVER re-reading `inspected_threads` full-audited threads) and inspects raw chat ONLY for `unaudited_thread_ids`. Suspected duplicates trigger `post_phase_b_dedup`.
  3. **Triple Hard-Stop Verification (`5_gates`):** `--check-watchdog-gate`, `checklist.py --check`, `thread_checklist.py --check` all exit `0`, plus `--list-custom-sections` and `--refresh-subject-brief --stage pre_stage6`.

---

### Stage 6: Psychological Dossier Drafting & Final Assembly

- **Owner:** `.agents/workflows/run_pipeline.py` (parallel `chapter-drafter` for `02..06` + `portrait-prompter`, deterministic `audit_epistemic.py --db --strict --json` + `editorial_qa.py --strict --json` self-healing retry loop, **`dossier-editor`** synthesizing both `07_matrix.md` and `01_dossier.md` in one pass from pre-injected `--stats`/`--subject-brief`, SQLite baselines & `04_attachment_ocean.md` + QA/audit retry, final `editorial_qa.py --sections-dir`, and `assemble_report.py --check-gates`). *Manual fallback:* `dossier-supervisor`.
- **Workflow:**
  1. Roadmap Initialization:
     Establishes 7-chapter + Custom Chapters plan: Ch 1 (`01_dossier.md` — Karta Profilu i Synteza Wykonawcza), Ch 2 (`02_a_timeline.md` + `02_b_cast.md` — Oś Czasu i Obsada Postaci), Ch 3 (`03_a..g` — Sfery Życia + `03_custom_*` Rozdziały Specjalne), Ch 4 (`04_attachment_ocean.md` — Styl Przywiązania i Wielka Piątka OCEAN; ONLY chapter analyzing OCEAN), Ch 5 (`05_reliability_and_defenses.md` — Mechanizmy Obronne, Ślepe Plamki i Wiarygodność), Ch 6 (`06_tactical_playbook.md` — Praktyczny Playbook Komunikacyjny w tabelach/listach), Ch 7 (`07_matrix.md` — Zbiorcza Macierz Podsumowująca), Appendix (`08_portrait_prompt.md`).
  2. Scalable Knowledge Pre-Reduce & Lossless Progressive Disclosure:
     `run_pipeline.py` runs `plan_chapter_draft.py -C <chat_id> --chapter <name> --json`, which invokes `fact_reduce.pre_reduce_facts()` (deduplicating near-duplicate facts via `fact_embeddings` `vector`/`embedding` and same-`anchor_msg_id` collapse, with explicit Jaccard fallback disclosure).
     - **`INDEX_SINGLE_PASS` (`G <= 350` groups):** writes compact 1-line chapter-ranked group index (`_pattern_cards/<chapter>_index.txt`, 100% of groups) -> single `chapter-drafter` reads index + `--subject-brief` + `--entity-briefs` + `checklist.py --conclusions` and zooms in via `--export-facts --fact-ids ...`.
     - **`TARGETED_INDEX_WITH_TOC` (`G > 350` groups):** writes per-subsection balanced Top-K index (`_pattern_cards/<chapter>_index.txt`) + deterministic Global Cluster TOC (`_pattern_cards/<chapter>_toc.txt`) of all remaining groups -> single `chapter-drafter` drills down on demand via `--search-facts "<query>"` and `--export-facts --fact-ids ...` (0 `fact-reducer` subagents).
     - **Anti-Fluff & Formatting:** 3-part Polish analytical rhythm (`#### 📌 Teza` -> `#### 🧠 Omówienie` -> `#### 🔍 Cytaty`, no `Key Takeaway`), no word-count caps, repeated `#ID` quotes allowed when substantively relevant.
  3. **SQLite-Staged Cast Table & System-1 Verification (Ch 2 `02_b_cast.md`):**
     - Drafters are strictly prohibited from hand-writing the Cast of Characters Markdown table or reading `reports/*_entities/*.md` one-by-one.
     - Workflow pre-injects eligible entity briefs (excluding `[circle:interlocutor]`) and drafter executes atomic `cast_table.py --commit-batch '<JSON>' --strict-coverage -o <sections_dir>/02_b_cast.md` (upserting into `cast_table_drafts`, verifying via SQLite + System-1 Decisions API, and rendering deterministically in one step).
  4. **Citation Discipline & Anti-Re-Hunting Invariant:**
     - Evidence selection is strictly restricted to compiled SQLite tables (`discovered_facts`, `report_citations`).
     - **Strict Ban on Chat Re-Hunting:** Drafters are strictly forbidden from executing exploratory searches or reading raw threads (`query_chat.py -s / -t`) solely to find alternative quotes.
     - Quotes are tracked in SQLite table `report_citations`.
  5. **System-1 Epistemic Invariants Audit:**
     
     ```bash
     python3 .agents/scripts/audit_epistemic.py \
       -f reports/<chat_id>_sections/<chapter_filename>.md
     ```
     
     Executes System-1 Decider audit directly on each drafted chapter file against constitutional epistemic invariants (irrealis/aspirational leakage, ungrounded medical slurs, evidence fit).
  5. Final Assembly & QA Gate:
     
     ```bash
     python3 .agents/scripts/assemble_report.py \
       --sections-dir reports/<subject>_sections/ \
       -o reports/<subject>_personality_analysis.md \
       --check-gates
     ```
- **Output:** Monolithic final report `reports/<subject>_personality_analysis.md`.

---

## 3. Subagent Catalog & Operational Contracts

| Subagent Role                      | Direct Caller          | Stage   | Concurrency / Sharding Rules         | Primary Action & CLI Tools                                                                             | Output Artifact                        |
|:---------------------------------- |:---------------------- |:------- |:------------------------------------ |:------------------------------------------------------------------------------------------------------ |:-------------------------------------- |
| **Root Coordinator**               | User                   | 0–6     | 1 instance (Root)                    | Launches `run_workflow(.agents/workflows/run_pipeline.py)` for deterministic Stages 0–6; presents final report | `reports/..._personality_analysis.md`  |
| **`watchdog-supervisor`**          | `run_pipeline.py`      | 2A      | 1 supervisor per shift (rotates every 8 escalations) | Drives `--run-entity-watchdog --pause-on-escalation --defer-staging`; resolves `watchdog_escalations` via `--resolve-watchdog-escalation` using ONLY isolated thread + chain summary; returns `ROTATE` after 8 escalations | `watchdog_extracted_people`, `watchdog_identifiers`, provenance tables |
| **`entity-reconciler`**            | `run_pipeline.py`      | 2A, 2C, 5A | 1 narrow LLM judge per call      | 2A: `--pending-reconcile-groups` (`--resolve-entities-batch`, 0 raw reads; defers uncertain clusters via `action: investigate` & commits `ambiguity_status='ambiguous_identity'`); 2C/5A: `--pending-duplicate-flags` (`--merge-registered-entity` w/ `merge_collapse` or `--record-distinct-pair`); 5A: `--entity-salience-report` -> `qualified_entities` | SQLite `chat_entities`, closed `entity_duplicate_flags`, Stage 5B JSON |
| **`dossier-editor`**               | `run_pipeline.py`      | 6       | 1 narrow LLM synthesizer             | Synthesizes BOTH `07_matrix.md` (Ch 7) and `01_dossier.md` (Ch 1) in one pass at end of Stage 6 from pre-injected `--stats`/`--subject-brief`, SQLite baselines (`--entity-briefs`, `--conclusions`) + `04_attachment_ocean.md`; zero full-chapter reads | `07_matrix.md`, `01_dossier.md`, exec summary JSON |
| **`entity-supervisor`** *(Fallback)* | Root Coordinator     | 2, 5    | 1 instance (Manual Fallback)         | Legacy LLM supervisor for Stage 2 & Stage 5 Late-Discovery when `run_workflow` is unavailable          | SQLite `chat_entities`, Gate 1: 0      |
| **`candidate-triage`** *(Fallback)* | `entity-supervisor`   | 2.1     | 1 worker (Legacy Fallback)           | SLM candidate screening, noise filter, 0 chat reads (superseded by Watchdog v2 Process A/B + System-1) | Filtered candidate list                |
| **`entity-investigator`**          | `run_pipeline.py`      | 2A, 2C  | Parallel scoped clusters / `needs_system2` | 2A: snippet-first around Watchdog `msg_anchors` -> `--submit-investigation-findings` (`resolved_*` or `unresolved_ambiguous`); 2C: `-ts <tids> --mentions "<id>"` -> `--resolve-disambiguations-batch`; `--flag-duplicate-entity` | `staging_entities` verdicts, `thread_identifier_resolutions`, `entity_duplicate_flags` |
| **`interlocutor-dyad-profiler`**   | `run_pipeline.py`      | 2B      | 1 instance                           | Central Dyad & Participants; `--stats --gaps --timeline --burning-days --participant-grounding --dyad-episodes` | `chat_entities` (`Chat Subject`, `Primary Interlocutor`, `Interlocutor_Dyad`), `discovered_facts` |
| **`entity-deep-profiler`**         | `run_pipeline.py`      | 5B      | Parallel DB-First + Overlap-First clusters (`<=25` unaudited direct; `>25` shards) | Reads `fact_reduce` index + `--export-facts` for audited threads; raw audit ONLY on `unaudited_threads`; `--pending-staged-facts` & `--resolve-staged-facts-batch`; Module A + B -> `discovered_facts` + `--update-entity-notes` + `--flag-duplicate-entity` | `discovered_facts`, `fact_quotes`, `chat_entities.notes` |
| **`entity-shard-auditor`**         | `entity-deep-profiler` | 5B      | Parallel balanced shards (`<=25` unaudited threads/worker, `inherit`) | Snippet-first audit on `unaudited_threads` with `NOT <Other>` attribution; stages Module A + B via `--stage-facts-batch`; compact `<=5`-line `send_message` receipt | `staging_facts`, compact `send_message` receipt |
| **`sphere-supervisor`** *(Fallback)* | Root Coordinator     | 3       | 1 instance (Manual Fallback)         | Legacy LLM supervisor for Stage 3 when `run_workflow` is unavailable                                   | Gate 2: 0, sphere sections             |
| **`life-sphere-investigator`**     | `run_pipeline.py`      | 3B      | Parallel for non-empty active spheres A–G (0 sub-workers; empty spheres auto-resolved via fast-path) | Pure DB-First synthesis from `--facts-for-sphere` + `--entity-briefs` (no bulk `-ts` on `no_data`), `--flag-duplicate-entity`, updates `checklist.py`, drafts section | `reports/<chat_id>_sections/03_<sphere_letter>_*.md` |
| **`thread-supervisor`** *(Fallback)* | Root Coordinator     | 4       | 1 instance (Manual Fallback)         | Legacy LLM supervisor for Stage 4 when `run_workflow` is unavailable                                   | Gate 3: 0, routed evidence bank        |
| **`forensic-thread-investigator`** | `run_pipeline.py`      | 3A, 4.2 | Stage 3A: unthrottled `parallel()` (45–50w/worker in 3 turns of 15–17 via `-ts --sphere AUTO`); Stage 4.2: `<=10` novel threads/worker | Stage 3A: multi-sphere extraction + `--record-facts-batch` + `--record-thread-audit`; Stage 4.2: spotter `--around`, escalation, `--anomaly-check`; `--stage-entity` & `--flag-duplicate-entity` | Anchor-verified SQLite evidence        |
| **`evidence-curator`**             | `run_pipeline.py`      | 4.3     | Auto-shards if >5 items              | `--route-evidence`, `--propose-custom-section`, `--scan-custom-sections-system1`                       | Routed evidence & custom sections      |
| **`dossier-supervisor`** *(Fallback)* | Root Coordinator    | 6       | 1 instance (Manual Fallback)         | Legacy LLM supervisor for Stage 6 when `run_workflow` is unavailable                                   | `reports/..._personality_analysis.md`  |
| **`chapter-drafter`**              | `run_pipeline.py`      | 6       | Parallel chapters (`02..06`; `INDEX_SINGLE_PASS` G<=350 vs `TARGETED_INDEX_WITH_TOC` G>350) | Uses `plan_chapter_draft.py --json`; reads chapter-ranked index or Top-K + Global Cluster TOC + live `--search-facts` + `--export-facts --fact-ids`; atomic `cast_table.py --commit-batch` with pre-injected briefs for `02_b_cast.md`; hard OCEAN isolation (Ch. 4 only); `audit_epistemic.py` + `editorial_qa.py` | `reports/.../0X_<name>.md`             |
| **`subsection-drafter`**           | `chapter-drafter`      | 6       | Optional logical-split helper only | Scoped `--subject-brief` + `--export-facts --fact-ids <ids>`; 3-part Polish rhythm (`#### 📌 Teza` -> `#### 🧠 Omówienie` -> `#### 🔍 Cytaty`) | `reports/..._subsections/0X_*.md`      |
| **`portrait-prompter`**            | `run_pipeline.py`      | 6       | 1 leaf worker (no child subagents)   | `portrait_context.py` (`F <= 100` direct facts; `F > 100` `scaledown/summarize` per chapter + `07_matrix.md` + `appearance` facts) | `reports/.../08_portrait_prompt.md`    |

---

## 4. The 5 Verification Gates & Hard-Stops

```
[Gate #1: Entity Watchdog]
   Command: query_chat.py -C <chat_id> --check-watchdog-gate
   Condition: Exit code == 0 (0 pending in staging_entities, 0 pending in watchdog_escalations, 0 needs_system2 in thread_identifier_resolutions, 0 pending in entity_duplicate_flags [when allow_late_staging=False], AND 0 unresolved HARD_ANCHOR_OVERLAP collisions)
        │
        ▼
[Gate #2: Life Spheres Baseline]
   Command: checklist.py -C <chat_id> --check
   Condition: Exit code == 0 (All active life sphere criteria from common/spheres.py verified & sections 03_* drafted)
        │
        ▼
[Gate #3: Thread Delta Audit]
   Command: thread_checklist.py -C <chat_id> --check
   Condition: Exit code == 0 (All delta threads triaged, novel ones sniped, evidence routed)
        │
        ▼
[Gate #4: Coordinator Triple Hard-Stop Verification (Stage 5)]
   Command: Coordinator executes Gate #1, #2, #3 sequentially
   Condition: All exit codes == 0 + custom sections reviewed
        │
        ▼
[Gate #5: Dossier Epistemic, Cast Table & Assembly QA (Stage 6)]
   Command: cast_table.py --verify && stitch_chapter.py --audit-epistemic --strict-epistemic && assemble_report.py --check-gates
   Condition: All cast_table_drafts verified, zero duplicate citations, zero epistemic breaches (p < 0.5), all code fences valid
```

---

## 5. Architectural Guardrails & Invariants

1. **Coordinator Context Protection:**
   - Root Coordinator never reads raw chat lines linearly.
   - All thread exploration is strictly delegated to supervisors and leaf snipers.
2. **Supervisory Staging & Sole Write Authority:**
   - In Stage 2, workers DO NOT write directly to `chat_entities`. They stage proposals into `staging_entities` via `--stage-entity`.
   - Only the `entity-supervisor` approves, merges, or rejects entity proposals.
3. **Strict Thread Boundary & Scoped Search Invariant:**
   - `entity-investigator` subagents investigate ONLY their assigned thread IDs (`-ts <tids>`). Global searches (`-s`, `--semantic`) across the entire archive are strictly banned.
   - `life-sphere-investigator` subagents scope searches strictly to assigned sphere threads (`--sphere <letter>`) or specific thread IDs for both vector semantic and lexical FTS (`-s`) queries. Desperate out-of-scope keyword hunting to avoid `no_data` is prohibited; unmentioned dimensions are validly resolved to `no_data` with explanatory notes.
4. **Spotter Epicenter & Autonomous Escalation:**
   - `forensic-thread-investigator` begins at the spotter target epicenter (`--around <anchor_id> -n 5`) with context audit ($N-5 \dots N+5$).
   - The sniper possesses analytical autonomy to escalate to loading the full thread partition (`-t <tid>`) or preceding threads (`--backward`) if necessary.
5. **Anti-Evidence Graveyard Rule:**
   - In Stage 3, `life-sphere-investigator` drafts its final narrative section directly in the same turn it discovers evidence (`03_<sphere>_*.md`, skipped only if 100% `no_data`).
   - Discovered facts are directly persisted to SQLite (`--record-fact --quote`) with System-1 automated corroboration.
6. **Citation Discipline & Absolute Ban on Chat Re-Hunting:**
   - All citations are tracked in SQLite table `report_citations`.
   - Drafters must select evidence exclusively from compiled database tables (`discovered_facts`, `report_citations`).
   - Drafters are strictly forbidden from searching raw chat archives (`-s`, `-t`) solely to find replacement quotes.
7. **System-1 Epistemic Invariants Audit:**
   - `stitch_chapter.py --audit-epistemic` enforces automated checks on irrealis/aspirational leakage, ungrounded medical slurs, and evidence fit before chapter compilation.
8. **Relational Conflicts as First-Class Facts (`conflict_playbook`):**
   - Relational conflict episodes are indexed and evaluated as distinct baseline facts, preventing false-positive novelty triggers during delta triage.
9. **Negative Formatting Constraints:**
   - No Mermaid diagrams.
   - No ASCII tree diagrams or vertical-pipe pseudo-timelines.
   - All code fences must be cleanly closed.
10. **Absolute Prohibition on Direct System-1 Writes to `discovered_facts`:**
    - System-1 deciders and scanners produce candidate discovery pointers ONLY. Under no circumstances may System-1 commit unverified facts directly into `discovered_facts`.
    - All candidate findings must undergo System-2 verification by a scoped subagent (such as `forensic-thread-investigator`) with chronological context audit ($N-5 \dots N+5$) before fact persistence.
11. **Decisions API Primitives & Downstream Quote Retrieval:**
    - OpenRouter Decisions API (`/api/alpha/decisions`) rejects `"locate"` with HTTP 400. Deciders operate strictly via supported primitives: `noul`, `choice`, and `score` (with criteria rubrics).
    - Verbatim quote extraction is performed downstream from SQLite via CLI tools (`query_chat.py -t <thread_id>` or `-ts <tid> --mentions "<alias>"`), ensuring anchored `[#<msg_id> | YYYY-MM-DD]` citations.
12. **Database-First IPC & Ultra-Compact Handshake Protocol:**
    - Subagents persist all discoveries, entities, criteria evaluations, and chapter drafts directly to SQLite (`staging_entities`, `inspected_threads`, `checklist.py`, `thread_checklist.py`, `discovered_facts`) or chapter files on disk (`reports/<chat_id>_sections/`).
13. **Verification Inheritance & Pure Closed Synthesis (Stage 6):**
    - The 3-point contextual audit ($N-5 \dots N+5$) is executed exactly once during fact registration by System-2 agents in Stages 2–5.
    - Once recorded in SQLite (`discovered_facts`), facts and their attached quotes are pre-verified epistemic axioms.
    - Drafters in Stage 6 operate in pure closed synthesis mode upon database facts and are strictly forbidden from querying chat context via CLI (`--around`, `-t`, `-s`, `--semantic`).
    - Investigators in Stages 2–5 must reuse pre-extracted facts (`--facts-for-thread`) instead of re-reading threads or re-auditing already verified facts.
    - Conversational prose essays, quote dumps, or raw transcripts in subagent return messages are strictly forbidden. Subagents return exclusively ultra-compact status handshakes ($\le 5$ lines, $\le 150$ tokens).
    - Supervisors review state directly from SQLite via CLI commands (`--pending-entities`, `checklist.py --status`, `thread_checklist.py --status`).
    - Multi-agent sweep batch size: 10–20 threads per worker (hard ceiling 20, `!FORBID` micro-shards $\le 5$ unless $< 10$ remain; intentional exception: Stage 4 `forensic-thread-investigator` caps at $\le 10$ threads/worker due to heavy full-thread forensic depth).
14. **SLM Thread/Chain Context Summaries (`SLM-SUMMARIES`):**
    - `query_chat.py` displays non-imperative `🧭 SLM CONTEXT (unverified)` / `🧭 SLM CHAIN CONTEXT (unverified; not evidence)` below transcripts/snippets (omitted on 1-part full reads and `--full` chains; deduplicated per chain in `-ts` batches).
    - Zero evidentiary weight: citing, quoting, or recording facts from SLM summaries is prohibited; default is NO escalation (`-t <part>` only when a summary detail directly contradicts or materially alters interpretation of the current excerpt).
