# Phase 1: Workspace Foundation - Context

**Gathered:** 2026-04-20
**Status:** Ready for planning

<domain>
## Phase Boundary

A Python Textual TUI shell that creates or reopens a per-repo "Agent Bridge workspace," persists repo path plus runtime session references across launches, and verifies that `codex` and `claude` are available before any consensus work begins.

In scope:
- Textual app shell + entry screens
- Workspace creation, reuse, and on-disk persistence
- Storage of explicit per-repo runtime session references for later resume
- CLI runtime preflight checks with operator-facing status

Out of scope (later phases):
- Actually launching or resuming Codex/Claude sessions (Phase 2)
- Sending consensus questions or comparing answers (Phase 3+)
- Writing or signing off on consensus artifacts (Phase 4-5)

</domain>

<decisions>
## Implementation Decisions

### Workspace persistence

- **D-01:** Workspace registry uses **SQLite** (stdlib `sqlite3`), single file. One row per workspace. Inspectability via `sqlite3 <file>` is acceptable; queryability is needed for Phase 5 history browsing so the format choice should not change later.
- **D-02:** Schema includes at minimum: `id` (autoincrement), `repo_path` (absolute, unique in v1), `created_at`, `last_opened_at`, `codex_session_id` (nullable), `claude_session_id` (nullable). Schema migrations handled via a simple `schema_version` row; no Alembic for v1.

### Workspace identity

- **D-03:** **One workspace per absolute repo path** in v1. Opening Agent Bridge against an already-known repo path reuses the existing workspace row instead of creating a new one. This satisfies WORK-02 ("reopen the latest") deterministically.
- **D-04:** Named workspaces (multiple per repo, e.g. per branch or per task) are deferred — noted under Deferred Ideas.

### Where state lives on disk

- **D-05:** Workspace registry and runtime session references live in **user-global config**, not inside the target repo. Path: `${XDG_DATA_HOME:-$HOME/.local/share}/agent-bridge/workspaces.db`. Rationale: v1 is single-user, final consensus artifacts already land in `docs/consensus/` inside the repo, and we don't want running Agent Bridge to dirty the target repo or require gitignore edits.

### Runtime preflight (RT-01)

- **D-06:** Phase 1 preflight = **PATH check + `--version` probe** for both `codex` and `claude`. Stores detected version per runtime in workspace state for diagnostics.
- **D-07:** **Auth probe is deferred to Phase 2** (it lives with the adapters, not the shell). Phase 1 RT-01 is "the binaries are runnable"; Phase 2 owns "the sessions are usable." This keeps Phase 1 deliverable without coupling to adapter code that does not exist yet.
- **D-08:** Preflight failure is non-blocking for app startup but **blocks consensus actions** later — the workspace screen surfaces a "runtime missing" badge with the exact failing command and remediation hint.

### Repo selection UX (WORK-01)

- **D-09:** Default invocation `agent-bridge` opens against **`os.getcwd()` by default**. If a workspace already exists for that path, it is reopened (D-03).
- **D-10:** Typed-path override is exposed via a "New / Open Workspace" screen with a path text input, `~` and env-var expansion, and inline validation that the path exists and contains a `.git/` directory.
- **D-11:** CLI argument shortcut: `agent-bridge open <path>` skips the picker and opens (or creates) the workspace for that path. Power-user convenience; not required for v1 acceptance.

### Claude's Discretion

- Exact Textual screen layout (widget choice, color, key bindings) — pick consistent defaults; surface in Phase 1 review.
- SQLite file permissions — use stdlib defaults unless platform issues arise.
- Logging library and verbosity — use stdlib `logging` to a file under the same XDG data dir.
- Error message wording for preflight failures — keep actionable and copy-pasteable.

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Project ground truth
- `.planning/PROJECT.md` — Vision, constraints, locked v1 scope, key decisions table
- `.planning/REQUIREMENTS.md` — WORK-01..03, RT-01 acceptance criteria
- `.planning/ROADMAP.md` §"Phase 1: Workspace Foundation" — Goal and success criteria

### Research artifacts
- `.planning/research/SUMMARY.md` — Stack recommendation, architecture, top pitfalls (HIGH confidence)
- `.planning/research/STACK.md` — Specific library versions and rationale
- `.planning/research/ARCHITECTURE.md` — Component boundaries (UI / adapter / consensus / persistence)
- `.planning/research/PITFALLS.md` — "Implicit latest-session resume" and "frozen TUI during runtime calls" specifically inform this phase

### External docs (verify during planning, do not assume from training data)
- https://textual.textualize.io/guide/workers/ — Background work pattern that future phases need; Phase 1 should not block on it but the app shell should be structured to accept worker-based screens later
- Local: `codex --help`, `codex --version`, `claude --help`, `claude --version` — preflight contract surface

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- None — greenfield phase. No existing Python source.

### Established Patterns
- None in-repo. Project conventions will be established by Phase 1 itself (package layout, screen base class, persistence module shape).

### Integration Points
- This phase defines the integration surface that Phase 2 (adapters) will plug into: the workspace record exposes `codex_session_id` and `claude_session_id` fields that adapters read/write.
- The preflight result shape established in D-06/D-08 is the contract Phase 2 will extend with auth probes.

</code_context>

<specifics>
## Specific Ideas

- Use `sqlite3.Row` row factory so columns are accessible by name in the persistence module — keeps the read path readable without an ORM.
- Prefer `pathlib.Path` over string paths throughout; canonicalize via `Path.resolve(strict=True)` before using as the workspace key.
- The `New / Open Workspace` screen should validate `(path / ".git").exists()` — this catches "user pointed at a non-repo directory" early. Not a hard block (the user may want to bridge a non-git directory), but should produce a confirm prompt.

</specifics>

<deferred>
## Deferred Ideas

- **Named workspaces** (multiple workspaces per repo, e.g. per branch or per task) — useful but adds identity-resolution complexity that v1 does not need. Revisit when WORK-02 friction becomes real.
- **Workspace registry inside the target repo** (e.g. committed `.agent-bridge/`) — would enable teammate handoff but PROJECT.md scopes v1 to a single local operator. Reconsider if multi-user comes back.
- **Auth probe in preflight** — useful but belongs with adapters (Phase 2).
- **Watching for new repos / auto-discovery** — out of scope; explicit user action only.
- **Preflight for additional runtimes** beyond Codex and Claude — locked out by PROJECT.md constraint, here only as a reminder for v2.

</deferred>

---

*Phase: 01-workspace-foundation*
*Context gathered: 2026-04-20*
