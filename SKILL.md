---
name: layered-project-memory
description: Maintain layered project memory files and deterministic project-level hooks for software projects. Use when a user asks to initialize, set up hooks, checkpoint, resume, hand off, compact, or audit project memory. Do not use for ordinary code changes unless the user explicitly wants implementation to continue.
metadata:
  short-description: Layered project memory and hooks across handoffs
---

# Layered Project Memory

Use this skill for repository-scoped memory and hook workflows.

- Disk code, config, tests, and git diff are the source of truth; memory files only summarize them.
- Re-read the target files, current `git status`, and relevant `git diff` before editing.
- Never overwrite, delete, or roll back user changes.
- If a fact cannot be confirmed from the repository, write `待确认`.
- Default to no business-code changes unless the user explicitly asks to continue implementation.
- Keep the memory layers separate: `AGENTS.md`, `docs/PROJECT_CONTEXT.md`, `PLANS.md`, and `docs/HANDOFF.md`.
- Hook workflows must stay local, deterministic, and free of transcript parsing, secret reading, network calls, or UI automation.

## Modes

- `initialize`: create or minimally update the four memory files from the templates.
- `setup-hooks`: install or minimally merge project-level hooks and memory-state tracking.
- `checkpoint`: refresh `PLANS.md` and `docs/HANDOFF.md` before compaction or pause.
- `resume`: read memory first, then compare it with the real workspace and stop on conflict.
- `handoff-new-chat`: refresh memory and produce a short recovery prompt for a fresh session.
- `audit`: remove stale or conflicting memory content while keeping the latest effective checkpoint.

See `references/modes.md` for workflow details, `references/hooks.md` for hook-specific requirements, and `assets/` for the templates.
