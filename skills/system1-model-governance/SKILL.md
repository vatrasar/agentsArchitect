---
name: system1-model-governance
description: >-
  Guides System-1 models via OpenRouter Decisions API. Activate when discussing, planning, consulting, or implementing System-1 deciders, schemas, triage, or multi-label architectures.
---

# System-1 Model Governance & OpenRouter Integration Guide

This skill governs model selection, API endpoint routing, and error escalation across the project. It establishes non-negotiable architectural invariants to prevent silent model substitutions, endpoint mismatches, and synthetic fallback degradations.

---

## 1. Core Epistemic Invariants & Model Governance

### 1.1 Absolute Ban on Silent Model Substitutions (Rule 6.3)
- **Zero Fallback Tolerance:** Under NO circumstances may any script, tool, or subagent silently substitute, replace, or hardcode fallbacks for an unavailable, failing, or unconfigured model (e.g. falling back to `google/gemini-2.5-flash` or `openrouter/auto`).
- **Fail Loud & Fast:** If an OpenRouter model returns HTTP 400, 401, 402, 404, 429, or 5xx after retries, the code **must raise a `RuntimeError` immediately**.
- **No Masked Discard Data:** Never swallow exceptions to return synthetic "safe" classifications (e.g. returning fake `target_chapter: 'discard_noise'` or `"justification": "Decider fallback"`). This corrupts scientific database state silently.
- **Immediate User Escalation:** Stop execution immediately, inform the user of the exact model ID and provider error message, and request user instructions.

### 1.2 Single Source of Truth
- Models must be configured exclusively in `config/embeddings_config.json`.
- Standard keys:
  - `triage_model`: Native System 1 Decider (e.g. `~perplexity/pplx-decider-latest`).
  - `summary_model`: Long-context summarizer (e.g. `scaledown/summarize`).
  - `extraction_model`: Structured JSON extractor (e.g. `qwen/qwen4-35b-a3b` with `reasoning: {"enabled": false}` + `json_object`; legacy `scaledown/extract` via `json_schema`).
  - `model`: Embedding model (e.g. `qwen/qwen3-embedding-8b`).
- Code must load models via `common.config.load_config()` and raise a `ValueError` if the required key is missing or blank. **Never provide arbitrary fallback model names in `dict.get()`.**

---

## 2. System 1 (Decisions API) vs. Generative Models (Chat API)

OpenRouter serves two fundamentally distinct model paradigms that use different endpoints and request schemas:

| Attribute | System 1 Models (Decisions API) | Generative / SLMs (Chat API) |
| :--- | :--- | :--- |
| **Primary Models** | `~perplexity/pplx-decider-latest`, `pplx-decider-v1.3`, `typesafe/jev-router` | `qwen/qwen4-35b-a3b`, `scaledown/summarize`, Gemini, Claude, Llama |
| **Endpoint** | `https://openrouter.ai/api/alpha/decisions` | `https://openrouter.ai/api/v1/chat/completions` |
| **Nature** | Non-generative, mathematical decision/extraction engine | Generative token generator (text/JSON) |
| **Input Format** | `{"state": "<text>", "questions": {<schema>}}` | `{"messages": [{"role": "user", ...}], ...}` |
| **Output Primitives** | `noul` (probability), `choice` (discrete enum), `score` (calibrated rubric with `criteria`) | `content` string (parsed as JSON via `response_format`) |
| **Context Window** | Up to 262,000 tokens (Perplexity) / 1,000,000 tokens (Jev) | Up to 1,048,576 tokens (1M: Qwen4 / Scaledown) |

---

## 3. The 8 Critical Anti-Patterns & Post-Mortem Lessons

### Anti-Pattern 1: Calling Chat Endpoint with a Decider Model
- **Failure:** Sending `~perplexity/pplx-decider-latest` to `/api/v1/chat/completions`.
- **Error:** `HTTP 400: Model perplexity/pplx-decider-latest does not exist`.
- **Fix:** Always inspect model name using `_is_decision_model()` and route to `/api/alpha/decisions`.

### Anti-Pattern 2: Stripping the Tilde (`lstrip("~")`)
- **Failure:** Code doing `model = raw_model.lstrip("~")`.
- **Error:** OpenRouter requires the `~` prefix for community/author-routed models (`~perplexity/pplx-decider-latest`). Stripping it causes HTTP 400 / 404 errors.
- **Fix:** Preserve the exact string from `config/embeddings_config.json`. Only apply `.strip()`.

### Anti-Pattern 3: Silent `try/except` Returning Dummy Discards
- **Failure:**
  ```python
  except Exception:
      return {"is_valuable": False, "target_chapter": "discard_noise"} # BUG!
  ```
- **Consequence:** Corrupts the dataset by silently dropping valid evidence threads when network or API credentials fail.
- **Fix:** Re-raise specific errors or `RuntimeError(f"OpenRouter API HTTP {e.code}: {err_msg}")`.

### Anti-Pattern 4: Hardcoding Fallback Models in `.get()`
- **Failure:** `model = cfg.get("triage_model", "openrouter/auto")` or `cfg.get("triage_model", "perplexity/pplx-decider-v1.2")`.
- **Consequence:** Silently bypasses user config changes and hides broken environments.
- **Fix:**
  ```python
  model = (cfg.get("triage_model") or "").strip()
  if not model:
      raise ValueError("Missing triage_model in config/embeddings_config.json")
  ```

### Anti-Pattern 5: Expecting System 1 to Generate Free-Form Text
- **Failure:** Asking System 1 Deciders to output conversational explanations, custom summaries, or arbitrary markdown.
- **Fix:** Use System 1 strictly for discrete classification (`choice`), calibrated probabilities (`noul`), and rubric rating (`score`). Perform verbatim quote extraction downstream via SQLite CLI tools. For abstractive summaries, use `scaledown/summarize`.

### Anti-Pattern 6: Ad-Hoc Throwaway Scripts in Scratch Folders
- **Failure:** Subagents generating ad-hoc Python scripts in scratch folders to perform clustering, pairwise disambiguation, or evidence routing.
- **Fix:** Provide reusable, tested CLI entrypoints in `project/scripts/` (e.g. `--auto-triage-conflation`, `--resolve-cluster`, `--auto-triage-evidence`, `--batch-route`).

### Anti-Pattern 7: Using Single `choice` for Multi-Label Categorization
- **Legitimate Use of `choice`:** `choice` remains the recommended primitive for strictly mutually exclusive categories (single-label classification, e.g. status enums `["completed", "no_data"]`, triage outcome `["redundant", "novel"]`, or discrete polarity).
- **Failure:** Using a single `"type": "choice"` question when an input state can legitimately belong to multiple categories simultaneously (e.g. classifying dialogue into Life Spheres where a thread involves both Career/Finances and Family/Domestic roots).
- **Consequence:** `choice` forces the model to pick exactly one option, permanently dropping secondary/tertiary categories and blinding downstream investigative pipelines.
- **Fix:** Decompose multi-label categorization into programmatic binary `noul` propositions (one per category), generated automatically by a Python script/harness. Apply calibrated probability threshold ($P \ge 0.60$) to assign multiple tags.

### Anti-Pattern 8: The Reference Partitioning Fallacy in Novelty Detection (Sub-Batch False Positives)
- **Failure:** Partitioning a reference set of known facts $K$ into sub-batches $K_1, K_2, \dots$ and asking System 1 whether a candidate thread contains facts *not present in $K_i$*.
- **Consequence:** If a thread contains Fact A (present in $K_1$) and Fact B (present in $K_2$), testing against $K_1$ reports novelty (due to Fact B), and testing against $K_2$ reports novelty (due to Fact A). Both sub-batches falsely flag the thread as containing unmapped novel facts, causing expensive false positives.
- **Fix:**
  1. *Single-Window Invariant:* System 1 supports up to 262k context tokens. For any domain/sphere, keep the full fact register ($\le 50$ facts, $\le 2.5\text{k}$ tokens) in a single unified prompt reference block without partitioning.
  2. *Fact-Coverage Inversion (if batching is strictly required):* Invert from testing negation to testing positive coverage: ask which facts from $K_i$ are confirmed in the thread, collect the union $\text{Covered} = \bigcup \text{Covered}(K_i)$, and assert that thread facts are a subset of Covered.
  3. *Programmatic Question Generation:* All question schemas must be generated programmatically by Python scripts/harnesses, NEVER handcrafted by an agent in conversation turns (e.g. never forcing an agent to manually write 50 questions for 50 checklist items).

### Anti-Pattern 9: Using Unsupported `locate` Primitive on OpenRouter Decisions API
- **Failure:** Sending `"type": "locate"` questions in OpenRouter Decisions API payloads.
- **Error:** `HTTP 400 Bad Request: Invalid discriminator value. Expected 'noul' | 'choice' | 'score' | 'box'`. The live OpenRouter endpoint (`/api/alpha/decisions`) schema strictly restricts the question type discriminator to `noul`, `choice`, `score`, and `box`. Any payload containing `"type": "locate"` is instantly rejected with HTTP 400.
- **Fix:** Never include `"type": "locate"` in `questions`. Use System 1 solely for discrete categorization (`choice`), calibrated probabilities (`noul`), and rubric scoring (`score` with mandatory `criteria: [...]`). Verbatim quote extraction belongs strictly downstream in SQLite CLI tools (`query_chat.py -t <thread_id>` or `-ts <tid> --mentions "<alias>"`), where subagents read the localized dialogue directly and preserve exact `[#<msg_id> | YYYY-MM-DD]` metadata.

---

## 4. Standard Implementation Reference

### 4.1 Model Type Discriminator
```python
def is_decision_model(model: str) -> bool:
    """Check if model targets the native OpenRouter Decisions API."""
    return any(k in (model or "").lower() for k in ["decider", "decision", "jev", "systemone"])
```

### 4.2 Canonical Decisions API Client
```python
import json
import time
import urllib.request
import urllib.error
from typing import Dict, Any

def call_openrouter_decisions(
    state: str,
    questions: Dict[str, Any],
    api_key: str,
    model: str,
    max_retries: int = 3
) -> Dict[str, Any]:
    """Execute decision schema query via OpenRouter Decisions API."""
    url = "https://openrouter.ai/api/alpha/decisions"
    headers = {
        "Authorization": f"Bearer {api_key.strip()}",
        "Content-Type": "application/json",
        "HTTP-Referer": "https://github.com/vatrasar/telegramAnalysis",
        "X-Title": "System-1 Decider Engine"
    }
    payload = {
        "model": model.strip(),
        "state": state,
        "questions": questions
    }
    req_data = json.dumps(payload).encode("utf-8")
    for attempt in range(max_retries):
        try:
            req = urllib.request.Request(url, data=req_data, headers=headers, method="POST")
            with urllib.request.urlopen(req, timeout=35) as resp:
                data = json.loads(resp.read().decode("utf-8"))
                return data.get("answers", {})
        except urllib.error.HTTPError as e:
            err_msg = e.read().decode("utf-8", errors="ignore")
            if e.code == 429 and attempt < max_retries - 1:
                time.sleep(2.0 ** attempt)
                continue
            raise RuntimeError(f"OpenRouter Decisions API HTTP {e.code}: {err_msg}")
        except Exception as e:
            if attempt < max_retries - 1:
                time.sleep(1.5 ** attempt)
                continue
            raise e
    raise RuntimeError(f"Decisions API request failed after {max_retries} attempts.")
```

### 4.3 Canonical Question Schemas
```python
# 1. Binary proposition (noul):
"are_duplicates_present": {
    "type": "noul",
    "instructions": "Are any two or more entities in this cohort duplicate aliases of the same person?"
}

# 2. Discrete classification (choice):
"cohort_status": {
    "type": "choice",
    "instructions": "Cohort classification",
    "criteria": {
        "all_distinct": "All entities in this cohort are distinct individuals with unique roles",
        "duplicates_detected": "One or more entities in this cohort plausibly refer to the same person"
    }
}

# 3. Rubric depth score (score) - MANDATORY: requires criteria list!
"salience": {
    "type": "score",
    "instructions": "Rate psychological diagnostic depth",
    "criteria": ["Noise", "Low", "Moderate", "High", "Critical"]
}

# Note: "type": "locate" is NOT supported on OpenRouter /api/alpha/decisions (HTTP 400).
# Discriminator accepts only 'noul', 'choice', 'score', 'box'.
```

### 4.4 Programmatic Multi-Label Binary Question Generator
When classifying text into multiple non-mutually-exclusive categories (e.g. Life Spheres A–F, topic tags, or checklist items), **never ask the agent to handcraft questions in conversation turns**. A script must generate them programmatically:

```python
def build_multilabel_sphere_questions(sphere_definitions: Dict[str, str]) -> Dict[str, Any]:
    """Generate discrete binary noul questions for multi-label classification."""
    questions = {}
    for sphere_code, criteria_desc in sphere_definitions.items():
        questions[f"sphere_{sphere_code.lower()}"] = {
            "type": "noul",
            "instructions": f"Does this dialogue provide substantive evidence regarding {criteria_desc}?"
        }
    return questions
```

### 4.5 Evidence Anchoring: Downstream SQLite & Subagent Reconnaissance
> [!IMPORTANT]
> **No `locate` on OpenRouter:** The OpenRouter Decisions endpoint does NOT accept `"type": "locate"` (returns HTTP 400 `Invalid discriminator value. Expected 'noul' | 'choice' | 'score' | 'box'`).

- **Decider Role:** System 1 identifies relevant threads (`thread_id`), category matches (`choice`/`noul`), and diagnostic intensity (`score`).
- **Verbatim Evidence Anchoring:** Downstream subagents (investigators/profilers) use targeted CLI tools to read localized dialogue from SQLite:
  - `query_chat.py -C <chat_id> -ts <tid> --mentions "<alias>"`: extracts snippet around targeted mentions.
  - `query_chat.py -C <chat_id> -t <tid>`: loads the full bounded thread dialogue (15–35 messages) with exact timestamps and IDs (`[#<msg_id> | YYYY-MM-DD]`).
- **Selective Micro-Chunking:** Salient threads identified by System 1 can be micro-vectorized in small sliding windows (e.g. 5-message chunks) on demand, enabling high-precision vector search without indexing noise.

---

## 5. Pre-Flight Verification Checklist

Before running large-scale pipeline triage or agent workflows:
1. Run preflight connectivity test:
   ```bash
   python3 project/scripts/setup_config.py --triage
   ```
2. Verify `config/embeddings_config.json` contains a valid OpenRouter API key and model slug.
3. Confirm that no file in `project/scripts/` exceeds 500 lines:
   ```bash
   wc -l project/scripts/**/*.py
   ```
4. Confirm zero grep hits for unauthorized fallback models (`grep -rn "gemini-2.5" project/`).
5. Ensure watchdog gate passes before proceeding to profiling stages:
   ```bash
   python3 project/scripts/query_chat.py -C <chat_id> --check-watchdog-gate
   ```
