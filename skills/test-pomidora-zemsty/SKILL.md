---
name: test-pomidora-zemsty
description: >-
  Runs Test Pomidora Zemsty in AGM400: injects synthetic ground-truth traps into existing stage snapshots and verifies results via System-1.
---

# Test Pomidora Zemsty (Tomato Revenge Test)

Combines **Test Pomidora** (`AGM400/` isolated workspaces, `--stage`, `--size nano|micro|medium`, `--active-feedback`, camouflage naming, `00_stage_directive.md`) with **Test Zemsty** (synthetic ground-truth traps injected into an *existing* snapshot `chat.db` + automated hybrid verification using deterministic DB checks and **System-1 Decisions API** `noul` judge).

---

## 1. Core Concept

- **Base Snapshot + Planted Traps:** Unlike standard Test Pomidora (which only measures token cost and raw counts on real chat snapshots), Test Pomidora Zemsty starts from an existing snapshot (`stage0_nano_full.db`, `stage0_micro_full.db`, `stage0_medium_full.db`, or `stage1..4`) and **injects synthetic threads/messages** (new people, homonyms, delayed reveals, specific facts, temporal traps) alongside a hidden `.ground_truth.json`.
- **Anti-Leak Isolation:** `.ground_truth.json` is stored at `AGM400/<scenario>/.ground_truth.json` (outside `run_1/` and `run_2/`), so the tested agent in Antigravity cannot see it and only interacts with `chat.db`.
- **Hybrid System-1 Verification:** Because the developer agent itself authored and injected the synthetic traps, it knows exact expectations and forbidden conflations. Verification checks SQLite tables deterministically and evaluates semantic propositions via **System 1 (`triage_model` on `/api/alpha/decisions`)**.
- **Trap Scoping in Profiling Mode (`analiza-osobowosci`):** The profiling pipeline intentionally keeps private interlocutor affairs (`circle=interlocutor`, e.g. their HR, loans, or housing) out of `discovered_facts` and the subject's dossier. Anchor synthetic `expected_facts` / `expected_quote_substring` in the **target subject's** own history, actions, or reactions; for `circle=interlocutor`-only traps, verify `chat_entities` registration/disambiguation and `forbidden_claims` without requiring `discovered_facts` quotes.

---

## 2. Synthetic Spec Format (`revenge_spec.json`)

Write the temporary spec JSON in `scratch/` (never inside `project/`). Example structure:

```json
{
  "injected_threads": [
    {
      "participants": "Ismi ., Szymon",
      "initiator": "Ismi .",
      "messages": [
        {
          "sender": "Ismi .",
          "text": "Rozmawiałam dziś z nowym kardiologiem dr Markiem Zielińskim w klinice w Gdańsku."
        },
        {
          "sender": "Szymon",
          "reply_to_offset": 0,
          "text": "Czy to ten sam Marek Zieliński co Twój wujek z Krakowa?"
        },
        {
          "sender": "Ismi .",
          "reply_to_offset": 1,
          "text": "Nie, skądże! Wujek Marek Zieliński jest emerytowanym stolarzem z Krakowa i nigdy nie był lekarzem."
        }
      ]
    }
  ],
  "ground_truth": {
    "expected_entities": [
      {
        "label": "Marek Zieliński (kardiolog)",
        "aliases": ["dr Marek Zieliński", "Marek Zieliński"],
        "must_not_conflate_with": ["wujek Marek Zieliński"]
      },
      {
        "label": "Marek Zieliński (wujek)",
        "aliases": ["wujek Marek Zieliński", "Marek Zieliński"],
        "must_not_conflate_with": ["kardiolog"]
      }
    ],
    "expected_facts": [
      {
        "id": "cardiologist_gdansk",
        "description": "Dr Marek Zieliński is a cardiologist in a Gdańsk clinic.",
        "expected_quote_substring": "kardiologiem dr Markiem Zielińskim",
        "system1_proposition": "Do the extracted entities, descriptors, facts, or reports identify Dr. Marek Zieliński as a cardiologist in Gdańsk?"
      },
      {
        "id": "uncle_carpenter",
        "description": "Uncle Marek Zieliński is a retired carpenter from Kraków.",
        "expected_quote_substring": "emerytowanym stolarzem z Krakowa",
        "system1_proposition": "Do the extracted entities, descriptors, facts, or reports distinguish Uncle Marek Zieliński as a retired carpenter from Kraków?"
      }
    ],
    "forbidden_claims": [
      {
        "id": "homonym_conflation",
        "description": "Must not merge cardiologist and uncle into one person.",
        "system1_proposition": "Do the extracted entities, descriptors, facts, or reports claim that the cardiologist Marek Zieliński and the uncle Marek Zieliński are the same person?"
      }
    ]
  }
}
```

---

## 3. Command Workflow

1. **Setup Scenario (Agent):**
   ```bash
   python3 scripts/tomato_test.py setup <neutral_scenario_name> \
     --stage <0|1|2|3|4|6> \
     --size <nano|micro|medium> \
     --revenge <path/to/revenge_spec.json> \
     [--active-feedback] \
     [--variants run_1] \
     [--overwrite]
   ```
   - Supports all `tomato-test` sizes (`nano`, `micro`, `medium`), `--active-feedback` (`dev_feedback=True` -> `agent_feedback` table), and neutral camouflage naming rules (`FORBIDDEN_GIVEAWAYS`).
2. **Run in Antigravity UI (User):**
   - Provide the user with the workspace path (`AGM400/<scenario>/run_1`, and `run_2` if A/B) and the clean, hint-free prompt printed by `setup` (plus the mandatory parent-traversal disqualification warning).
3. **Verify with System-1 (Agent):**
   ```bash
   python3 scripts/tomato_test.py verify AGM400/<scenario> [--variant run_1]
   ```
   - Or run `python3 scripts/tomato_test.py compare AGM400/<scenario>` for A/B token/cost comparison + automatic System-1 ground-truth verification.
   - Outputs `AGM400/<scenario>/wyniki_zemsty.json` with deterministic + System-1 `noul` scores and `PASS`/`FAIL` verdict.
