# Hook Integration

This reference is for `setup-hooks`, `checkpoint`, `resume`, and `handoff-new-chat` when project-level hooks are involved.

## Scope and safety

- Hooks are project-level trusted code.
- Keep them local and deterministic.
- Do not read or store secrets, environment variable contents, or transcript tokens.
- Do not call model APIs, network services, or UI automation.
- Do not create new chats, switch branches, commit, push, or archive anything automatically.
- Keep all runtime state under `.codex/memory-state/` and out of Git.

## Files created by setup-hooks

- `.codex/hooks.json`
- `.codex/hooks/pre_compact.py`
- `.codex/hooks/post_compact.py`
- `.codex/hooks/session_start.py`
- `.codex/memory-state/`

## Template contract

The templates in `assets/` assume a simple local contract:

- `pre_compact.py` captures a mechanical snapshot before compaction.
- `post_compact.py` increments the session counter and emits a restore reminder or stop message.
- `session_start.py` injects a short recovery context after compaction.
- `hooks.json` stores the local hook wiring and the compact threshold.

If the exact Codex hook runtime differs, adapt only the adapter layer; keep the state schema and the safety rules intact.

## setup-hooks details

1. Explain the three hook responsibilities before writing anything.
2. Make the trust boundary explicit: project-level hooks run local code and should only be installed when the user accepts that boundary.
3. If `.codex/hooks.json` already exists, merge only the new memory-hook entries.
4. Preserve any unrelated existing hook definitions.
5. Ensure `.codex/memory-state/` is ignored by Git.
6. Do not overwrite user-maintained hook logic.

## Snapshot state

`pre_compact.py` should write `.codex/memory-state/pre-compact.json` with only mechanical facts such as:

- capture time
- current branch
- `git status --short`
- `git diff --stat`
- last known test status, read only from existing state files
- whether the current directory is inside a Git repository

It must not summarize transcript content or infer user intent.

## Restore reminder

`post_compact.py` should maintain `.codex/memory-state/session.json` with a compact counter and threshold.

- First and second compactions: emit a restore reminder.
- Third compaction: emit a stop message that tells the user to update `PLANS.md` and `docs/HANDOFF.md`, stop business-code changes, and open a new chat.
- The threshold defaults to `3` and should remain configurable in `.codex/hooks.json`.
- The hook should never create a new chat or perform UI actions.

## Session start context

`session_start.py` should inject a short `additionalContext` that reminds the model to read, in order:

1. `AGENTS.md`
2. `docs/PROJECT_CONTEXT.md`
3. `PLANS.md`
4. `docs/HANDOFF.md`
5. `.codex/memory-state/pre-compact.json`
6. `git status`
7. `git diff`
8. the next relevant source files

It must explicitly say that actual code and `git diff` outrank memory files and that conflicts should be reported before editing.
