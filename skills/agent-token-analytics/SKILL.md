---
name: agent-token-analytics
description: >-
  Profiles token usage, cost, execution latency, and thread inspection redundancy across agent hierarchies and subagents.
---

# Agent Token Analytics, Redundancy Auditor & Search Benchmark

This skill provides operational procedures and analytical runbooks for profiling token consumption, execution speed, cache efficiency, subagent hierarchies, and thread access redundancy across agent workflows.

---

## 1. Overview & Architecture

Long-running agent workflows (such as entity watchdog sweeps, relational profiling, and multi-thread investigation) frequently spawn deep trees of subagents and make hundreds of CLI tool calls. Without granular telemetry, identifying cost explosions, cache misses, and redundant investigations is difficult.

The analytical toolchain consists of:
- **CLI Entrypoint:** [`project/scripts/analyze_tokens.py`](file:///home/vatrasar/projekty/telegramAnalysis/project/scripts/analyze_tokens.py)
- **Analytical Engine:** [`project/scripts/agent_analytics/`](file:///home/vatrasar/projekty/telegramAnalysis/project/scripts/agent_analytics/)
  - `transcript_parser.py`: Recursively resolves session transcripts and subagent UUIDs from `~/.gemini/antigravity/brain/<conv_id>/.system_generated/logs/transcript.jsonl`.
  - `token_profiler.py`: Computes raw input, cache read, output, billable tokens, cache hit rate %, cost estimation ($USD), and execution durations (wall-clock vs parallel active time).
  - `thread_redundancy.py`: Audits thread re-reads, measuring intra-agent loops and cross-agent thread contention.
  - `benchmark.py`: Evaluates entity discovery methods (Lexical regex, Scaledown SLM, Hybrid tiered pipeline) across speed, tokens, and accuracy.
  - `formatter.py`: Formats ASCII trees, summary cards, and JSON/Markdown reports.

---

## 2. Command Reference & Usage Playbook

All commands are executed from the workspace root or `project/`:

### 2.1 Profiling the Latest Active Session
Inspect the most recently modified conversation in the brain store:
```bash
python3 project/scripts/analyze_tokens.py --latest
```

### 2.2 Deep Agent Hierarchy Tree (`--tree`)
Recursively traverse and display the complete coordinator $\to$ supervisor $\to$ worker hierarchy with token breakdowns and costs per subagent:
```bash
python3 project/scripts/analyze_tokens.py --conv <CONVERSATION_UUID> --tree
```

### 2.3 Auditing Thread Re-Reads & Redundancy (`--threads`)
Inspect how many times the same dialogue threads were read, highlighting avoidable re-reads and cross-subagent contention:
```bash
python3 project/scripts/analyze_tokens.py --conv <CONVERSATION_UUID> --threads
```

### 2.4 Searching Past Sessions by Subagent Role (`--search-role`)
Locate previous conversation UUIDs where specific subagents ran (e.g. `entity-supervisor`, `entity-investigator`):
```bash
python3 project/scripts/analyze_tokens.py --search-role "entity-supervisor"
```

### 2.5 Turn-by-Turn Timeline & Cache Diagnostics (`--timeline`)
Examine the sequence of turns to diagnose prompt cache hits and misses:
```bash
python3 project/scripts/analyze_tokens.py --conv <CONVERSATION_UUID> --timeline --limit-turns 30
```

### 2.6 Method Benchmarking Suite (`--benchmark`)
Run comparative performance benchmarks on a target chat database to test search methods:
```bash
python3 project/scripts/analyze_tokens.py --benchmark -C c_1027532109
```

### 2.7 Structured JSON Export (`--json`)
Export complete metric payload for automated evaluation or script chaining:
```bash
python3 project/scripts/analyze_tokens.py --conv <CONVERSATION_UUID> --json
```

### 2.8 Automatic Analysis Export to `analysis/` (`--save` / `--export`)
Save the structured telemetry JSON directly into `analysis/json_analysis/` with the session date automatically prefixed in the filename:
```bash
# Save analysis for the latest session:
python3 project/scripts/analyze_tokens.py --latest --save

# Save analysis for a specific session:
python3 project/scripts/analyze_tokens.py --conv <CONVERSATION_UUID> --save
```
**File Organization Standard in `analysis/`:**
All telemetry, token audit artifacts, and HTML dashboards must be placed directly inside the workspace root `analysis/` directory using the **session start date and time** (`start_time` in `YYYY-MM-DD_HH-MM` UTC format):
- **Telemetry JSON:** `analysis/json_analysis/analiza_tokenow_YYYY-MM-DD_HH-MM.json` (or `_YYYY-MM-DD_HH-MM_<short_uuid>.json` if multiple sessions start in the same minute).
- **Interactive HTML Dashboards:** `analysis/analiza_YYYY-MM-DD_HH-MM.html` (matching the session start timestamp of the JSON).
- **Session Comparisons:** `analysis/porownanie_analiz_YYYY-MM-DD_HH-MM_vs_YYYY-MM-DD_HH-MM.html`

### 2.9 Standard Visual & Structural Blueprint for HTML Reports
Whenever the user or task requests generating an interactive HTML analysis report (e.g. for session telemetry, A/B benchmarks, or Tomato Tests), the report **MUST strictly adopt the visual architecture, components, and interactive charts demonstrated in `analysis/analiza_2026-11-19.html`**:
- **Design System:** Dark-mode surface palette (`#090a0f` to `#1c1f2b`), Tailwind CSS CDN, Phosphor Icons (`@phosphor-icons/web`), and JetBrains Mono / Inter typography.
- **Top Executive KPIs:** 6 key metric cards with colored gradient indicators (Total Tokens, Raw Input, Cache Read Tokens, Output Tokens, Cache Hit Rate %, Total Cost $ USD, Active vs Nominal Duration, Concurrency Speedup).
- **Interactive Snippet & Inspection Audit Section:**
  - Real-time Chart.js timeline showing partial snippet extraction (`-ts`, `-w`) vs. full-thread dumps (`-t`) over session minutes.
  - Doughnut distribution of inspection tiers per pipeline phase.
  - Live filterable/searchable table of all thread inspection tool calls with colored pill badges (`snippet-pill-window`, `snippet-pill-full`, `snippet-pill-search`).
- **Phase Breakdown Cards:** Visual phase cards (Coordinator, Phase 1 Entities, Phase 2 Life Spheres, Phase 3 Delta Audit, Phase 4 Dossier Assembly) with interactive one-click phase filtering.
- **Full Chart.js Visualizations Suite (7 Charts):**
  1. Phase Donut Chart (`phaseDonutChart`)
  2. Token Composition Stacked Bar (`tokenCompositionChart`)
  3. Minute-by-Minute Velocity Timeline (`velocityTimelineChart`) with concurrency surges.
  4. Top 15 Subagents by Token Consumption Bar (`topAgentsChart`).
  5. Tool Invocations Distribution (`toolCallsChart`).
  6. Snippet vs. Full Timeline (`snippetTimelineChart`).
  7. Snippet Phase Distribution (`snippetPhaseChart`).
- **Three Analytical Perspectives Explorer (Tri-Modal Tabs):**
  - *Single Agents View:* Filterable/sortable table of all individual subagents.
  - *Role Groups View:* Aggregated metrics grouped by agent operational archetype.
  - *Subtree Rollup / Parent Bags View ("Worek Poddrzewa"):* Hierarchical subtree token and cost rollups showing total tokens and cost burned by any superagent together with all its descendants combined (Supervisor + all delegated workers down to leaves; Root Coordinator reflects 100% of all session tokens and cost).
- **Mandatory Subtree Column in Tabular Explorer:** The main agent table MUST include a dedicated sortable column "Z potomkami (Worek)" (`subtree_total_tokens`) alongside "Solo (Własne)", showing cumulative token consumption and `+N subagentów ($cost)` for any parent node.
- **Dynamic Tree & Table Dual-Explorer:** Seamless switching between tabular view (with column sorting) and expandable/collapsible hierarchical tree view (`buildTreeNode`), where parent nodes prominently feature their subtree rollup badge (`Worek z potomkami: X tokens (Y% / $Z)`).
- **Embedded `analyticsData` Payload:** All metrics, velocity buckets, classified logs, and tree structures are serialized into `const analyticsData = {...};` in the HTML script tag for zero external network dependency.

---

## 3. Metric Interpretation & Diagnostic Heuristics

When evaluating an agent's execution profile, use these heuristics to identify performance bottlenecks:

### 3.1 Token Consumption & Cache Diagnostics
- **Cache Hit Rate $\ge 85\%$:** Normal and healthy for iterative workflows. Prompt caching is amortizing the conversation context.
- **Cache Hit Rate $< 60\%$ or Cache Drops to 0:** Indicates cache misses. Common causes include:
  - Excessive variation in tool call arguments or system instructions between turns.
  - Exceeding the 4–5 minute TTL between user/agent steps.
  - Large file insertions causing context resets.
- **Billable vs Total Tokens:**
  $$\text{Billable Tokens} = \text{Input Tokens} + \text{Output Tokens}$$
  $$\text{Total Processed} = \text{Input} + \text{Cache Read} + \text{Output}$$
  $$\text{Cache Hit Rate} = \frac{\text{Cache Read}}{\text{Input} + \text{Cache Read}} \times 100\%$$

### 3.2 Thread Redundancy & Contention Analysis
- **Global Redundancy Ratio ($R$):**
  $$R = \frac{\text{Total Thread Read Commands}}{\text{Unique Threads Accessed}}$$
  - **$R \approx 1.0$:** Optimal. Each thread is inspected at most once.
  - **$R \ge 1.5$:** Excessive redundancy. Agents are repeatedly querying the same threads.
- **Cross-Agent Overlap:** When two subagents (e.g. `Cluster Suitors` and `Cluster Exes`) read the same threads, it signals a failure in pre-clustering or missing mutual exclusion. Fix by enforcing exclusive thread assignments before spawning workers.
- **Intra-Agent Loops:** When a single agent inspects the same thread multiple times within its own turn loop, it indicates memory loss or context flooding. Fix by saving structured findings into SQLite (`inspected_threads` / `discovered_facts`) immediately after first inspection.

### 3.3 Thread Inspection Tiers (Full vs. Cache Hit vs. Partial vs. Metadata)
Not every thread query carries the same token weight. The tool classifies successful inspections (`exit_code == 0` or unknown) into 4 distinct tiers, while excluding failed CLI invocations (`exit_code != 0`, e.g., `argparse` usage errors) into `Excluded Failed Commands`:
1. **`FULL_READ` (`-t <id>` / `--thread <id>`):**
   - Dumps the entire thread dialogue text into context.
   - **Cost impact:** Very high (1,500 – 10,000+ tokens per read). Multiple full reads of the same thread represent massive token waste.
2. **`CACHE_HIT` (`-t <id>` intercepted by SQLite `THREAD AUDIT CACHE`):**
   - Blocked from dumping full dialogue; returns only pre-verified anchors/facts already stored in SQLite (`💡 CACHE HIT:`).
   - **Cost impact:** Low (200 – 600 tokens). Indicates the cache prevented a redundant full dump.
3. **`PARTIAL_READ` (`--thread-snippets`, `--inspect-context`, `-w 5`):**
   - Retrieves only a focused slice (e.g. 5–10 messages around a specific mention or boundary).
   - **Cost impact:** Low (200 – 500 tokens). Ideal for targeted entity verification without flooding context.
4. **`METADATA_READ` (`--summary-only`, `--watchdog-check`, `--status`):**
   - Retrieves only thread metadata, 1-sentence summaries, or status flags without dialogue bodies.
   - **Cost impact:** Near zero (50 – 100 tokens). Safe for bulk scans and coordinator checks.

### 3.4 Speed & Parallelization Efficiency
- **Wall-Clock Time:** Real elapsed time experienced by the user.
- **Active Work Time:** Sum of individual runtimes across all parallel subagents.
- **Concurrency Speedup Factor ($S$):**
  $$S = \frac{\text{Active Work Time}}{\text{Wall-Clock Time}}$$
  - A higher $S$ (e.g. $S \ge 3.0$) confirms effective parallelization across subagents.
