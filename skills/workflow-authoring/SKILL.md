---
name: workflow-authoring
description: >-
  Standards for authoring readable, observable `run_workflow` Python scripts in `project/workflows/`.
  Use whenever creating or modifying a `run_workflow` orchestration script.
---

# Workflow Script Authoring & Observability Standard

Use this skill whenever creating or modifying a `run_workflow` Python script (e.g. `project/workflows/*.py`).

## 1. Live UI Observability & Readable Logging
Workflow `phase()` and `log()` messages render in the Antigravity workflow card UI (not a raw terminal), and `print()` returns into the parent agent's context. Keep every workflow script immediately readable at a glance:

- **Phase Headings (`phase()`):** Use a clear icon + stage number + `·` separator (e.g. `⚙️ Stage 0 · Pre-Flight & Database Discovery`, `👥 Stage 2 · Entity Discovery, Reconciliation & Profiling`).
- **Substep Hierarchy (`log()`):** Prefix substeps with `▸`, decisions with `⚖️`, warnings/retries with `⚠️`, triggered conditional loops with `🔔`, fixes with `🔧`, and passed gates/completions with `✅`.
- **Concrete Live Metrics:** Log actual counts and names from SQLite/CLI at every milestone (messages, threads, cluster names, approved/merged/rejected counts, criteria `completed` vs `no_data`, novel vs corroborating delta threads, epistemic audit pass/retry per file, total facts/quotes/words).
- **Per-Stage & Total Timers:** Track `t_s = time.monotonic()` per stage and `PIPELINE_START = time.monotonic()` globally, formatting durations as `[14s]` or `[1m 42s]`.
- **Final Summary Line:** End with a single `🏁 DONE · ...` line showing output path, word count, key entity/fact/quote counts, and total wall-clock time.
- **No Raw ANSI Escape Codes:** Use clean Unicode/emoji only. Never use `rich` ANSI colors or terminal escape sequences in `phase()`/`log()`/`print()`, as they break in the workflow UI and waste agent tokens.

## 2. Structural & Reliability Standards
- **Line Limit Exception:** `project/workflows/*.py` scripts are explicitly exempt from the global 500-line file limit in `Agents.md` because `run_workflow` runs self-contained without default local-module imports and binds `agent`/`parallel`/`pipeline`/`phase`/`log` directly in the script. Prefer keeping a workflow clean and self-contained over forcing artificial `sys.path` splits.
- **Bounded Concurrency:** Wrap high-fan-out agent batches in a `run_batched(..., batch_size=6)` helper (`pipeline` over chunks + `parallel` inside each chunk) to avoid API rate-limit bursts.
- **Strict JSON Schemas:** Pass explicit JSON schemas (`schema=...`) to every `agent()` call so workers return compact structured receipts instead of prose.
- **Deterministic CLI & Gates:** Execute sanctioned CLI scripts (`.agents/scripts/*.py`) via `subprocess.run(..., capture_output=True, text=True)` and verify exit codes explicitly. Note: while workflow files are authored at `project/workflows/*.py` in this dev repo, every runtime CLI call and subagent prompt inside the script MUST use `.agents/scripts/*.py`.
- **Syntax Verification:** Because `run_workflow` supports top-level `await`, verify script syntax before committing by wrapping in `async def _wf():` and running `ast.parse()`.
