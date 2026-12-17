---
name: subagent-authoring
description: Fast standards and template for authoring Antigravity subagents.
---

# Subagent Authoring Guide

## 1. Critical Warning: Customization Inheritance

> [!CAUTION]
> **DO NOT USE `inheritCustomizations: false`!**
> Setting `inheritCustomizations: false` cuts off the subagent from the entire environment configuration: it prevents the agent from seeing available subagent definitions (`available subagents`), blocking supervisors and orchestrators from discovering or invoking child workers. Keep default inheritance active so multi-agent orchestration works properly.

---

## 2. Standard Subagent Template

Create subagents in `project/agents/<name>.md`:

```markdown
---
name: worker-name
description: What the subagent does and when to invoke it.
subagent: true
mainAgent: false
model: flash
tools: [read_file, run_command]
---

# Worker Name (System-2 Subagent)

[INVARIANTS: rules 01+02 apply in full]
[ROLE: REQUIRE <role-specific scope & outputs> !FORBID <role-specific negative boundaries>]

## Workflow
1. Ingest task input.
2. Execute tool operations (keep CLI commands, flags, thresholds, and handshake templates verbatim).
3. Return structured results to supervisor via send_message.
```

> [!IMPORTANT]
> **Fact-Consuming Subagents:** If the new subagent consumes facts from `discovered_facts`, register its target ID and System-1 `routing_instructions` in `project/scripts/common/chapters.py` (or `project/scripts/common/spheres.py`) and verify with `python3 -m unittest tests/test_ssot_routing_parity.py`.

---

## 3. Sharing Rules Across Subagents (Baking / Compilation Pattern)

> [!NOTE]
> **Subagent Rules vs. Main Agent Rules:**
> - **Main Agent:** Follows standard global rules in `project/rules/*.md` (`trigger: always_on`).
> - **Subagents:** Specialized operational rules should live physically inside their markdown body to guarantee hard system prompt enforcement and prevent context dilution.

To keep subagent-specific rules single-sourced (DRY) without polluting the main agent or other subagents:
1. Store subagent rule modules in `project/rules/<rule>.md` with `trigger: manual` (or a dedicated `subagent-rules/` folder) so the main agent never loads them.
2. Store base agent definitions in `agent-templates/<name>.md`.
3. Compile them into `project/agents/<name>.md` (stripping YAML frontmatter from rule files):

```python
from pathlib import Path
import re

TARGETS = {
    "entity-investigator": ["strict-evidence.md", "quote-anchoring.md"],
    "thread-auditor": ["strict-evidence.md"],
}

for agent, rule_files in TARGETS.items():
    head = Path(f"agent-templates/{agent}.md").read_text(encoding="utf-8").rstrip()
    rules = [
        re.sub(r"\A---\s*\n.*?\n---\s*\n", "", Path(f"project/rules/{rf}").read_text(encoding="utf-8"), count=1, flags=re.S).strip()
        for rf in rule_files
    ]
    Path(f"project/agents/{agent}.md").write_text(head + "\n\n" + "\n\n".join(rules) + "\n", encoding="utf-8")
```

Running this (e.g. via script or pre-commit hook) bakes the exact shared invariants directly into the system prompts of selected subagents without any manual duplication or unwanted cross-agent contamination.
