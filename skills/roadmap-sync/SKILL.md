---
name: roadmap-sync
description: >-
  Mandatory synchronization protocol to update roadMap.html and the road-map skill whenever the analysis pipeline or process changes.
---

# Analysis Pipeline Roadmap Synchronization Protocol (`roadmap-sync`)

This skill defines the mandatory protocol for maintaining absolute synchronization between the actual codebase, the interactive process dashboard ([`roadMap.html`](file:///home/vatrasar/projekty/telegramAnalysis/roadMap.html)), and the machine-readable architecture specification ([`road-map` skill](file:///home/vatrasar/projekty/telegramAnalysis/.agents/skills/road-map/SKILL.md)).

---

## 1. Golden Invariants & Triggers

### 1.1 Pre-Change Invariant (Mandatory Reading)
**BEFORE** initiating any modification, refactoring, or extension to the analysis process (adding/modifying scripts, subagents, CLI flags, decider schemas, or pipeline stages):
- The agent **MUST** read the `road-map` skill (`.agents/skills/road-map/SKILL.md`) to thoroughly understand the current global call tree, caller-callee contracts, and epistemic boundaries.

### 1.2 Post-Change Invariant (Mandatory Synchronization)
**IMMEDIATELY AFTER** completing any functional change to the analysis pipeline:
- The agent **MUST** update both:
  1. [`roadMap.html`](file:///home/vatrasar/projekty/telegramAnalysis/roadMap.html) (interactive visual dashboard)
  2. [`.agents/skills/road-map/SKILL.md`](file:///home/vatrasar/projekty/telegramAnalysis/.agents/skills/road-map/SKILL.md) (authoritative specification)
- Leaving `roadMap.html` or `road-map/SKILL.md` out of sync with actual scripts or subagent configurations is strictly prohibited.

---

## 2. Synchronization Checklist

When the analysis pipeline changes, verify and update the following components:

- [ ] **Call Tree:** Did any agent's caller, concurrency, or subagent children change?
- [ ] **Stages & Gates:** Were any stages added, merged, or reordered? Were verification gate commands or thresholds altered?
- [ ] **CLI Flags & Tooling:** Were new CLI arguments added to `query_chat.py`, `checklist.py`, `thread_checklist.py`, `stitch_chapter.py`, or `assemble_report.py`?
- [ ] **Subagent Catalog:** Were any subagents introduced, renamed, or retired?
- [ ] **Epistemic Invariants:** Were new constitutional guardrails or data constraints established?

---

## 3. How to Update `roadMap.html`

- **File Path:** [`/home/vatrasar/projekty/telegramAnalysis/roadMap.html`](file:///home/vatrasar/projekty/telegramAnalysis/roadMap.html)
- **Technology:** Pure HTML5, Tailwind CSS (via CDN), Phosphor Icons, and Vanilla JS (no build step or dependencies).

### 3.1 Updating the Visual Call Tree (`#tab-hierarchy-view`)
1. **DOM Nodes:** Each subagent or supervisor node in `#tab-hierarchy-view` must have:
   ```html
   <div id="node-<key>" onclick="inspectNode('<key>')" class="node-box p-3 rounded-xl border border-surface-700 bg-surface-850 hover:border-brand-500 cursor-pointer transition">
     <div class="font-mono text-xs font-semibold text-slate-200"><key-display-name></div>
     <div class="text-[11px] text-slate-400 mt-1"><short-role-description></div>
   </div>
   ```
2. **Data Dictionary (`nodeDetails`):** In the `<script>` section at the bottom, update or add the entry for `<key>`:
   ```javascript
   nodeDetails['<key>'] = {
     title: "Subagent / Stage Name",
     badge: "Stage X",
     callerBadge: "Invoked by CallerName",
     caller: "Exact invoking agent or user",
     action: "Detailed description of actions, tools executed, and invariants",
     output: "Direct output artifacts (SQLite table, Markdown section, Gate status)"
   };
   ```

### 3.2 Updating Stages View (`#tab-stages-view`)
- Update the stage cards and gate criteria in `#tab-stages-view` to match the exact terminal verification commands and required exit codes.

### 3.3 Updating Roster View (`#tab-roster-view`)
- Update or add role cards in `#tab-roster-view` detailing the subagent's role, model tier, concurrency rules, and tool capabilities.

### 3.4 Color Conventions
- **Amber:** Identity, entities, watchdog, conflation (`border-amber-500`, `text-amber-400`).
- **Emerald:** Life spheres, baseline probing, facts recording (`border-emerald-500`, `text-emerald-400`).
- **Sky / Cyan:** Early triage, Scaledown SLM, thread delta snipers (`border-sky-500`, `text-sky-400`).
- **Rose / Red:** Quality gates, hard-stops, blocking invariants (`border-rose-500`, `text-rose-400`).
- **Indigo / Purple:** Root coordinator, drafting, final dossier synthesis (`border-indigo-500`, `text-indigo-400`).

---

## 4. How to Update `road-map/SKILL.md`

- **File Path:** [`.agents/skills/road-map/SKILL.md`](file:///home/vatrasar/projekty/telegramAnalysis/.agents/skills/road-map/SKILL.md)
- Ensure all sections remain tightly aligned with the implementation:
  1. **Section 1 (Global Call Tree):** Update the ASCII tree diagram.
  2. **Section 2 (Chronological Pipeline Stages):** Update workflows, CLI commands, owners, and expected outputs.
  3. **Section 3 (Subagent Catalog & Operational Contracts):** Update the summary markdown table.
  4. **Section 4 (Verification Gates & Hard-Stops):** Update the gate checklist and terminal verification commands.
  5. **Section 5 (Architectural Guardrails & Invariants):** Add or update negative constraints and operating rules.
