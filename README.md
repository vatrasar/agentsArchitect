<div align="center">

# 🛠️ Meta-Agent Engineering & Evaluation Harness (`.agents/`)

**The rulebook, skill library, and automated evaluation suite used to architect, govern, and benchmark the Multi-Agent Telegram Chat Analysis System.**

![Meta-Rules](https://img.shields.io/badge/Always--On_Rules-3_Files-388BFD?style=for-the-badge)
![Meta-Skills](https://img.shields.io/badge/Meta--Skills-12_Playbooks-6E40C9?style=for-the-badge)
![Scale](https://img.shields.io/badge/Instruction_Scale-~35%2C400_Tokens-2EA44F?style=for-the-badge)
![Eval Suite](https://img.shields.io/badge/Evaluations-3--Tier_Trap_Benchmarks-D29922?style=for-the-badge)

[Why a Meta-Harness?](#-why-a-meta-agent-harness) • [Human vs. Machine Notation](#-dual-language-protocol-machine-dense-vs-human-plain) • [Tomato & Revenge Evals](#-the-evaluation--benchmarking-suite) • [Core Rules](#-core-engineering-rules) • [Skills Catalog](#-meta-skills-catalog)

</div>

---

## 🎯 Why a Meta-Agent Harness?

Building a complex multi-agent system with an AI coding assistant quickly breaks down if the assistant has no architectural memory or guardrails: it writes 2,000-line monoliths, silently swaps failing AI models for random fallbacks, weakens tests to make them pass, or bloats system prompts until agents forget half their instructions.

This `.agents/` directory is the **meta-agent operating system**—a structured set of **3 permanent rule files** (`~7,600` tokens) and **12 on-demand meta-skills** (`~27,800` tokens) that kept the AI developer disciplined across the entire lifecycle of the project.

---

## 🗣️ Dual-Language Protocol: Machine-Dense vs. Human-Plain

One of the key innovations in this harness is separating **how instructions are written for AI agents** from **how they are communicated to humans**:

* **Machine-Facing Compression (`project/`):** Always-on agent rules are capped by a strict **20,000-token ceiling** (exceeding it degrades attention). To pack maximum precision into minimal tokens, target-agent prompts use dense symbolic directives (e.g., `[SCOPE: REQUIRE x !FORBID y]`, terse `A -> B -> C` flows), deduplicated against shared rules.
* **Seamless Human Translation (In Chat):** Because compressed symbolic notation is built for machines—not humans—the meta-agent is bound by a strict translation rule: **never paste raw pseudocode to the user**. Whenever explaining a rule, contradiction, or pipeline behavior, the agent automatically translates it into clear, plain natural language.

---

## 🍅 The Evaluation & Benchmarking Suite

Instead of guessing whether a prompt or model change improved the system, this harness includes a three-pronged adversarial evaluation framework:

| Evaluation Skill | What It Does | Key Engineering Idea |
| :--- | :--- | :--- |
| **`tomato-test`**<br>*(Test Pomidora)* | Isolated single-stage & end-to-end A/B benchmarks inside sandboxed `AGM400/` workspaces. | **Zero-Leakage Camouflage:** Uses neutral names (`case_`, `run_1`) and live terminal monitoring—any agent that traverses `..` or peeks outside its local `chat.db` triggers an instant **FAIL**. |
| **`test-zemsty`**<br>*(Test Zemsty)* | Fail-fast 3-tier agentic workflow benchmarks with planted synthetic ground-truth traps. | **Iterative Harness Loop (*"Badanie typu ziemniak"*):** Changes must pass fast **Level 1** isolated checks before advancing to **Level 2** (20–40 threads with synthetic traps). Nothing is committed until Level 2 passes. |
| **`test-pomidora-zemsty`**<br>*(Test Pomidora Zemsty)* | Injects synthetic ground-truth traps directly into existing `AGM400/` stage snapshots and verifies outcomes via System 1. | **Deterministic Trap Verification:** Tests exact stage regressions without re-running the entire multi-hour pipeline from Stage 0. |
| **`agent-token-analytics`** | Profiles token usage, cost, latency, and thread-inspection redundancy across subagent hierarchies. | **Subtree Rollups:** Rolls up nested subagent costs and generates 7-chart interactive HTML dashboards to spot wasteful token loops. |

> [!NOTE]
> **Why is the sandbox named `AGM400/`?** Modern AI models exhibit *eval awareness*—if they spot giveaway folder names like `test/`, `eval/`, `benchmark/`, or `variant/`, they recognize they are being evaluated and alter their behavior. Using a neutral, opaque name (`AGM400/`) alongside neutral run IDs (`case_`, `audit_`, `run_1`) keeps agents behaving naturally, just as they would in production.

---

## 📜 Core Engineering Rules (`rules/`)

* **[`Agents.md`](rules/Agents.md):** Enforces the **Stateless Package Boundary** (all databases, configs, and tests live outside `project/`), **≤500-line modularity ceiling** per Python file, **cross-branch synchronization** (`analiza-osobowosci` ↔ `wyszukiwanie-informacji`), **language-agnostic & zero-hardcoded-entity** design, and the human-friendly translation standard.
* **[`model-and-eval-governance.md`](rules/model-and-eval-governance.md):** Governs System-1 Decisions API, 1M-context SLMs, and System 3/4 models; enforces an **absolute ban on silent model substitution** (if a model fails, halt and ask the user) and **anti-test-tampering** (never weaken a test input or ground truth after a `FAIL` just to make it pass).
* **[`stan.md`](rules/stan.md):** Live architectural map of the workspace layout, RAT-FBP engine, and CLI toolset.

> [!TIP]
> **Living Architecture Memory (`road-map` & `roadmap-sync`):** Large agentic codebases quickly suffer from architectural drift across sessions. Before modifying any pipeline stage, script, or gate, the developer agent is required to load the [`road-map`](skills/road-map/SKILL.md) skill—and immediately after completing changes, run [`roadmap-sync`](skills/roadmap-sync/SKILL.md) to update both the skill and the interactive `roadMap.html` dashboard. This kept the agent continuously aware of the exact end-to-end call tree, schemas, and invariants across dozens of iterations.

---

## 📘 Meta-Skills Catalog (`skills/`)

<details open>
<summary><b>12 On-Demand Meta-Skills (~27,800 tokens total)</b></summary>

| Category | Skill | Purpose |
| :--- | :--- | :--- |
| **Evaluation & Telemetry** | `tomato-test` | Isolated A/B stage benchmarks in `AGM400/` |
| | `test-zemsty` | Fail-fast 3-tier benchmarks with synthetic ground-truth traps |
| | `test-pomidora-zemsty` | Snapshot-injected synthetic traps verified by System 1 |
| | `agent-token-analytics` | Subtree token/cost profiling & 7-chart HTML comparison dashboards |
| **Pipeline & Models** | `road-map` | Authoritative 7-stage pipeline architecture & call tree reference |
| | `roadmap-sync` | Mandatory post-change sync with `roadMap.html` & `road-map` skill |
| | `system1-model-governance` | OpenRouter Decisions API (`noul`, `choice`, `score`) & schema patterns |
| | `decision-research-log` | Structured log of architectural decisions & failed experiments (`decisions/`) |
| **Authoring Standards** | `antigravity-rules-and-skills` | Standards for authoring always-on rules and ≤25-word micro-description skills |
| | `subagent-authoring` | Templates & standards for specialized subagent personas |
| | `workflow-authoring` | Standards for observable `run_workflow` Python orchestration scripts |
| | `cli-for-agents` | Designing non-interactive, idempotent, agent-friendly CLIs |

</details>
