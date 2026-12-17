---
name: antigravity-rules-and-skills
description: >-
  Provides standards, templates, and procedures for authoring Antigravity rules and skills.
  Use whenever creating or modifying rules (such as adding `trigger: always_on` frontmatter)
  or skills (`SKILL.md` with YAML frontmatter, directory layout, progressive disclosure) for either
  the developer agent (.agents/) or the target project (project/).
---

# Antigravity Rules and Skills Authoring Guide

This skill provides reference specifications and best practices for creating, structuring, and configuring Antigravity rules and skills.

---

## 1. Antigravity Rules

Rules provide persistent guidelines, constraints, and operational principles for the agent.

### 1.1 File Location
- **Project rules:** `project/rules/<rule-name>.md`
- **Developer agent rules:** `.agents/rules/<rule-name>.md`
- **Directory-scoped rules:** `GEMINI.md` or `AGENTS.md` in any directory.

### 1.2 Mandatory Frontmatter
Rules in `.agents/rules/` or `project/rules/` require YAML frontmatter to control their activation. **Without `trigger: always_on`, rules will not be injected unconditionally into context!**

```markdown
---
trigger: always_on
---

# Rule Title

Rule content and instructions go here...
```

### 1.3 Available Triggers
- `trigger: always_on`: Injected unconditionally into every conversation turn (subject to the 20,000-token aggregate rules budget). **Use this for core operating principles, project architecture, and coding standards.**
- `trigger: model_decision`: Loaded on demand when the agent decides the rule is relevant to the task.
- `trigger: manual`: Loaded only when explicitly invoked.

### 1.4 Rules Best Practices & Constraints
- **File Size Limit:** Keep each rule file under 24 KB (24,000 bytes).
- **Tone & Format:** For `project/rules/` and `project/skills/`, use dense, prescriptive notation (`[SCOPE: REQUIRE x !FORBID y]`, terse bullets, `A -> B -> C` flows), deduplicating shared invariants against `rules/01`+`02` while preserving CLI commands/flags, thresholds, templates, and taxonomies verbatim. When explaining these rules to the user in chat, always translate them into clear, plain natural language.
- **Language:** All rules in `project/rules/` and `.agents/rules/` must be written in English.

---

## 2. Antigravity Skills

Skills are modular, on-demand packages containing procedures, runbooks, scripts, and reference documentation that extend the agent's capabilities.

### 2.1 Directory Structure
Every skill must reside in its own subdirectory inside a `skills/` folder:

```text
skills/<skill-name>/
├── SKILL.md          # MANDATORY: Main entry point with YAML frontmatter
├── scripts/          # Optional: Helper CLI scripts and automation tools
├── references/       # Optional: Detailed manuals, API specs, deep documentation
├── examples/         # Optional: Reference inputs, outputs, and sample files
└── resources/        # Optional: Templates, prompts, static data
```

### 2.2 Main Instruction File (`SKILL.md`)
The `SKILL.md` file must start with a YAML frontmatter block containing `name` and `description`:

```markdown
---
name: kebab-cased-skill-name
description: >-
  Third-person description explaining WHAT the skill does and WHEN the agent should activate it.
  Include key trigger keywords (e.g. "Use this skill when the user asks to analyze...").
---

# Skill Title

## Overview
Brief description of the workflow.

## When to Use
Explicit trigger scenarios and task types.

## Step-by-Step Procedure
1. Step one...
2. Step two...

## Verification & Output Checklist
Checklist to verify task completion.
```

### 2.3 Critical Frontmatter Fields
- **`name`** (string, required): Lowercase, hyphen-separated identifier (e.g. `telegram-chat-filter`, `personality-analysis`).
- **`description`** (string, required): **Most critical element.** Antigravity uses progressive disclosure: initially, only skill `name` and `description` are loaded into the agent's context. The full `SKILL.md` is loaded only when the agent recognizes relevance based on this description.
  - Write in the third person.
  - State both **what** the skill accomplishes and **when** to trigger it.
  - Include domain-specific keywords.

### 2.4 Skills Best Practices
1. **Progressive Disclosure:** Keep `SKILL.md` lean. Put bulky reference text, large prompt templates, or long checklists into `references/` or `resources/`, and link to them using relative links (`[Manual](./references/manual.md)`).
2. **Deterministic Scripts:** Wrap repetitive, complex, or token-heavy data transformations into Python/Bash scripts in `scripts/`. Instruct the agent to run `--help` or execute the script rather than manually processing raw data.
3. **Verification Steps:** Always end the skill workflow with explicit verification or sanity checks.

---

## 3. Workspace Disambiguation (Developer vs Target Project)

When authoring or modifying customizations in this repository:

1. **Target Project (`project/`)**:
   - Skills for the chat analysis agent go to: `project/skills/<skill-name>/`
   - Rules for the chat analysis agent go to: `project/rules/<rule-name>.md`
   - Subagents for the chat analysis agent go to: `project/agents/<agent-name>.md` (see `subagent-authoring` skill)
   - Default assumption: User requests to create/edit skills or rules target `project/`.

2. **Developer Agent (`.agents/`)**:
   - Rules for this pair-programming agent go to: `.agents/rules/`
   - Skills for this pair-programming agent go to: `.agents/skills/`
   - **Protection:** Never edit `.agents/` unless the user explicitly requests it or gives direct permission.
