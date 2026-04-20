---
phase: 1
reviewers: [codex]
reviewed_at: 2026-04-20T14:22:49-04:00
plans_reviewed: [01-00-PLAN.md, 01-01-PLAN.md, 01-02-PLAN.md, 01-03-PLAN.md]
---

# Cross-AI Plan Review — Phase 1

> Reviewer: `codex exec` (OpenAI Codex CLI v0.121.0, model gpt-5.4, reasoning xhigh).
> Self-CLI `claude` skipped per workflow (running inside Claude Code CLI).
> `gemini`, `opencode`, `qwen`, `coderabbit` not installed; `cursor` available but not requested in `--codex` invocation.

## Codex Review

## Overall
The phase is decomposed well and the dependency order is mostly right: `01-00` establishes a usable test harness, `01-01` creates the app shell, `01-02` adds durable workspace state, and `01-03` adds runtime checks. The main weakness is a cross-plan gap: the locked decision in D-06 says runtime versions should be stored in workspace state, but none of the plans persist them. There is also a flow bug in `01-03`: if preflight finishes while the user is still on the New/Open screen, the later Workspace screen never receives those results.

## 01-00
**Summary**  
Strong wave-0 plan. It creates a clean test harness, isolates XDG state correctly, and gives later plans a disciplined RED-state target. The biggest issue is metadata drift between the front matter and the actual files/tasks.

**Strengths**
- Good XDG isolation via an autouse fixture; this directly addresses a real contamination risk.
- Good alignment with the validation map; downstream plans have concrete test placeholders to turn green.
- Keeps scope tight: build config, fixtures, stubs, no premature app logic.
- Security posture is appropriate for fixture/setup work.

**Concerns**
- [MEDIUM] `files_modified` is incomplete/inaccurate relative to the tasks (`test_cli.py`, `test_new_open_screen.py`, `src/agent_bridge/__init__.py` are created but not declared).
- [LOW] Success criteria mix “exit 0 or 5” with “tests skip cleanly”; those imply different outcomes and can confuse automation.
- [LOW] It installs a console entry point before `agent_bridge.cli` exists, which can leave a temporarily broken CLI in dev environments.

**Suggestions**
- Make the front matter inventory match the tasks exactly.
- Pick one expected pytest outcome for Wave 0: either “collected with skips” or “no tests collected,” not both.
- If the editable install must stay in Wave 0, add a placeholder `cli.py`; otherwise move CLI smoke checks to `01-01`.

**Risk Assessment**  
LOW-MEDIUM. The plan is fundamentally solid, but small inventory/verification mismatches could create avoidable execution friction.

## 01-01
**Summary**  
Good functional breakdown for WORK-01, with clear CLI/screen/app boundaries and sensible forward hooks for later plans. The main risk is UX/control-flow inconsistency: the plan says Esc returns to the previous screen, but in the primary non-git startup path there may be no meaningful previous screen.

**Strengths**
- Clean modular split across `cli`, `app`, `screens`, `models`, and logging.
- Good validation intent: expand `~`/`$VAR`, then existence check, then `.git` check.
- Leaves useful extension hooks for persistence and preflight instead of forcing a refactor later.
- Test coverage targets the main path entry modes.

**Concerns**
- [MEDIUM] Esc/back behavior is underspecified or wrong for the “app starts on New/Open” case; dismissing that screen can strand the user on an empty base app.
- [MEDIUM] `WelcomeScreen` is mild scope creep for a plan whose real goal is just WORK-01.
- [MEDIUM] The plan has two current-directory entry paths (`cli` default and Welcome button), but only one clearly honors the non-git warning flow.
- [LOW] App-level and screen-level header/footer ownership looks duplicated, which can create awkward Textual composition.

**Suggestions**
- Either remove `WelcomeScreen` from Phase 1 or make it the real fallback root so Esc always lands somewhere valid.
- Define one canonical “open current directory” path and make it reuse the same validation/confirm logic as typed paths.
- Choose whether chrome belongs to the `App` or to each `Screen`; do not do both.

**Risk Assessment**  
MEDIUM. It likely lands WORK-01, but the navigation model is not fully coherent yet.

## 01-02
**Summary**  
This is the strongest plan technically: good SQLite scope, good XDG placement, good canonicalization, and good service-layer separation. The key gap is requirements completeness: it persists session IDs but not runtime version diagnostics, even though D-06 says those should be stored in workspace state.

**Strengths**
- Strong schema and CRUD coverage, especially idempotent reopen behavior and session-id round-trip.
- Canonical path storage is the right choice for WORK-02.
- `WorkspaceService` as the single write choke point is a good forward-looking decision.
- Explicit SQL-safety checks are a good addition.

**Concerns**
- [HIGH] D-06 says detected runtime versions should be stored for diagnostics; this schema does not include them.
- [MEDIUM] No plan for DB-open or migration failure; a corrupt user-global DB can block app startup entirely.
- [LOW] `schema_version` is effectively a singleton table but has no constraint enforcing singleton behavior.
- [LOW] Repeated `push_screen` behavior can accumulate workspace screens instead of replacing state cleanly.

**Suggestions**
- Extend the schema now with runtime diagnostic fields, or explicitly update the phase contract to defer that storage.
- Add an operator-facing recovery path for bad/corrupt `workspaces.db`.
- Make `schema_version` structurally singleton.
- Clarify whether workspace transitions replace or stack screens.

**Risk Assessment**  
MEDIUM. The persistence core is well designed, but it does not fully satisfy the locked diagnostic-storage behavior as written.

## 01-03
**Summary**  
Good plan for non-blocking runtime checks: the worker model, timeout handling, and subprocess hygiene are all sound. The two real issues are that diagnostics remain ephemeral instead of persisted, and preflight results can be lost visually if they complete before the Workspace screen is shown.

**Strengths**
- Correct use of `@work(thread=True)` for synchronous subprocess calls.
- Strong error-path testing: missing binary, timeout, non-zero exit, race after `which`.
- Good security stance: list argv, explicit `shell=False`, no shell-out from the app layer.
- Retry flow is covered and useful.

**Concerns**
- [HIGH] If preflight finishes while `NewOpenWorkspaceScreen` is active, opening a workspace later leaves runtime badges stuck at `CHECKING` until manual retry.
- [HIGH] Runtime versions/errors are not written back to workspace state, so D-06 is still unmet.
- [MEDIUM] Preflight is app-global, but the requirement language says diagnostics belong in workspace state; the ownership model is inconsistent.
- [LOW] UI status is functional but under-specified relative to the stated UI contract.

**Suggestions**
- Apply `last_preflight` immediately when a `WorkspaceScreen` is opened after preflight has already completed.
- Persist runtime version/error/checked-at data via `WorkspaceService`.
- Add a test for: start on New/Open, wait for preflight, then choose repo, badges already populated.
- Decide explicitly whether preflight state is workspace-scoped or app-scoped.

**Risk Assessment**  
HIGH if D-06 is treated as binding; otherwise MEDIUM. The runtime probe itself is sound, but the plan misses a required persistence path and has a real startup-path UI bug.

## Bottom Line
The plan set is close, but I would not call it fully complete until two changes are made:

- Add persisted runtime diagnostics to `01-02`/`01-03`.
- Fix the `01-03` handoff so preflight results survive the New/Open-to-Workspace transition.

---

## Consensus Summary

Only one external reviewer (`codex`) participated, so this section reports Codex's findings rather than cross-reviewer consensus. To get true consensus, install another CLI (e.g. `gemini`) and re-run with `--all`.

### Top concerns Codex flagged
1. **[HIGH] D-06 not honored** — Plans 01-02 and 01-03 do not persist runtime versions/errors to the workspace registry, even though CONTEXT.md D-06 says "Stores detected version per runtime in workspace state for diagnostics."
2. **[HIGH] Preflight handoff bug in 01-03** — If `@work` preflight completes while user is still on `NewOpenWorkspaceScreen`, badges on the later `WorkspaceScreen` stay stuck at `CHECKING` until manual retry.
3. **[MEDIUM] 01-00 frontmatter drift** — `files_modified` doesn't list `test_cli.py`, `test_new_open_screen.py`, `src/agent_bridge/__init__.py` even though Wave 0 creates them.
4. **[MEDIUM] 01-01 navigation incoherence** — `Esc returns to previous screen` is underspecified for the case where `NewOpenWorkspaceScreen` is the first screen pushed (no meaningful previous).
5. **[MEDIUM] No DB-corruption recovery** — Plan 01-02 has no operator path if `workspaces.db` is corrupt; a bad user-global file would block app startup.

### Strengths Codex confirmed
- Wave structure (00→01→02→03) and dependency ordering are correct.
- 01-02 schema/CRUD design and idempotent-reopen behavior are strong.
- 01-03 worker model + subprocess hygiene (`shell=False`, list argv, timeout) is sound.
- 01-00 XDG isolation via autouse fixture directly addresses real contamination risk.
