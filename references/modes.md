# Mode Procedures

This reference is loaded only when the skill needs the workflow details.

## Shared guardrails

- Read the repository root, the existing memory files, `git status`, and the relevant `git diff` before writing.
- If a memory file already exists, open it first and make the smallest necessary update.
- Do not overwrite, delete, or roll back user changes.
- Disk code, config, tests, and git diff are the source of truth.
- If a fact cannot be confirmed from the repository, write `待确认`.
- Do not modify business code unless the user explicitly asks to continue implementation.

## initialize

Use when the project has no memory files yet, or the existing ones are missing major sections.

1. Read the current repository state and the existing memory files, if any.
2. Identify the actual project purpose, tech stack, directories, key data flow, and stable decisions from the repository.
3. Create missing memory files from the templates in `assets/`.
4. Fill only confirmed facts; mark unknown items as `待确认`.
5. Keep the write set minimal and avoid touching unrelated files.
6. Report which files were created or updated.

## setup-hooks

Use when the user wants project-level hooks that preserve memory around compacting or handoff.

1. Explain the three hook responsibilities first: pre-compact snapshot, post-compact restore reminder, and session-start recovery context.
2. Remind the user that project-level hooks are trusted code and should only be installed when the repository owner accepts that trust boundary.
3. Read the existing `.codex/hooks.json` if it exists, then merge minimally instead of replacing user hooks.
4. Create or update `.codex/hooks.json`, `.codex/hooks/pre_compact.py`, `.codex/hooks/post_compact.py`, and `.codex/hooks/session_start.py`.
5. Create `.codex/memory-state/` and add it to `.gitignore` so session state stays out of Git.
6. Keep the hook scripts deterministic, local-only, and free of transcript parsing, secret access, network calls, and UI automation.
7. If the exact runtime contract is not known, mark it `待确认` in the skill output instead of inventing it.
8. Do not modify business code.

## checkpoint

Use before `/compact`, a pause, or a handoff.

1. Read the existing memory files.
2. Check the actual workspace with `git status` and relevant `git diff`.
3. Review any tests that were just run; if they cannot be confirmed, say so.
4. Update `PLANS.md` with the current task state.
5. Update `docs/HANDOFF.md` with the latest checkpoint, the actual file changes, tests, git state, and one clear next step.
6. Do not modify business code.
7. Tell the user whether it is safe to compact now.

## resume

Use after `/compact` or in a new session that needs to continue the same task.

1. Read, in order: `AGENTS.md`, `docs/PROJECT_CONTEXT.md`, `PLANS.md`, `docs/HANDOFF.md`, `git status`, `git diff`, then the next relevant source files and tests.
2. Compare the memory files with the actual workspace.
3. If memory conflicts with disk code or `git diff`, trust disk code and `git diff`.
4. If information is missing or inconsistent, stop and ask the user before editing.
5. If the user did not explicitly ask to continue implementation, do not modify business code.

## handoff-new-chat

Use when the user wants a clean recovery packet for a new conversation.

1. Re-read the actual code, `git status`, `git diff`, and all memory files.
2. Update `PLANS.md` and `docs/HANDOFF.md` from the latest confirmed state.
3. Do not modify business code.
4. Produce a short recovery prompt that names the project path, the current goal, the required read order, and the verification requirements.
5. Do not include large source excerpts or the full `git diff`.

## audit

Use when the memory needs a freshness or consistency check.

1. Compare the four memory files with the actual repository state.
2. Find stale, duplicated, contradictory, or cross-layer content.
3. Keep long-term rules in `AGENTS.md`.
4. Keep stable project knowledge in `docs/PROJECT_CONTEXT.md`.
5. Keep the current task in `PLANS.md`.
6. Keep only the latest effective checkpoint in `docs/HANDOFF.md`.
7. Before deleting content, confirm it is actually stale; if unsure, report it instead.
8. Keep the files concise and avoid copying large source snippets.

## Output format

After each run, report:

- Current mode
- Facts read
- Memory files created or updated
- Conflicts detected
- Current task state
- Next recommended action
- Whether it is safe to run `/compact` or continue development
