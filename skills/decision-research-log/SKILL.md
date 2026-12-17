---
name: decision-research-log
description: >-
  Writes a structured decision, motivation, and failed-experiments log to `decisions/` when explicitly requested by the user.
---

# Decision & Research Log (`decisions/`)

## When to Activate
- **ONLY** when the user explicitly asks to save motivations, design rationale, architectural decisions, or failed experiments to a Markdown log for future conversations or model handoffs.
- **NEVER** create a log automatically at the end of normal tasks.

## Output Location & Naming
- Directory: `decisions/` in the workspace root (`/home/vatrasar/projekty/telegramAnalysis/decisions/`), **never** inside `project/`.
- Filename: `YYYY-MM-DD_<short_kebab_topic>.md` (e.g., `2026-12-14_watchdog-v2-online-merge.md`).
- Language: match the user's conversation language (e.g., Polish when prompted in Polish).

## Required Sections
1. **Context & Motivations:** What problem we were solving, user constraints, and core hypotheses.
2. **Adopted Decisions & Rationale:** Each key architectural/design decision, where it lives (`file://` links), and *why* it was chosen.
3. **Failed / Rejected Approaches (Anti-Patterns):** Every speedup or design attempt that failed or was discarded, including *exact observed reasons* (errors, latency, recall/precision drops) so future models do not repeat the same dead ends.
4. **Open Questions / Next Steps:** Unresolved thresholds, pending follow-ups, or handoff notes for the next session.
