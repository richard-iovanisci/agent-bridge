# Phase 1: Workspace Foundation - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-04-20
**Phase:** 01-workspace-foundation
**Areas discussed:** All 5 gray areas accepted as recommended (user selected `none` to discuss further)

---

## Workspace persistence format

| Option | Description | Selected |
|--------|-------------|----------|
| SQLite | Stdlib, queryable, supports Phase 5 history browsing | ✓ |
| Flat JSON files | Maximally inspectable, no schema migrations | |
| TOML | Human-editable, read-only friendly | |

**User's choice:** Recommended (SQLite)
**Notes:** Phase 5 browse-history requirement makes a real query layer worth the small upfront cost. Inspectability via `sqlite3` CLI is acceptable.

---

## Workspace identity & resume key

| Option | Description | Selected |
|--------|-------------|----------|
| One workspace per absolute repo path | Deterministic resume; matches WORK-02 semantics | ✓ |
| One workspace per (repo, branch) | Useful for branch-scoped sessions | |
| Named workspaces (multiple per repo) | Maximum flexibility, more identity-resolution complexity | |

**User's choice:** Recommended (one per absolute repo path)
**Notes:** Named workspaces moved to deferred ideas.

---

## Where workspace state lives on disk

| Option | Description | Selected |
|--------|-------------|----------|
| User-global config (XDG data dir) | Doesn't dirty the target repo; matches single-user v1 scope | ✓ |
| Inside the target repo (gitignored `.agent-bridge/`) | Portable across machines if committed; teammate handoff | |
| Inside the target repo, committed | Maximum sharing; conflicts with single-user constraint | |

**User's choice:** Recommended (user-global, XDG data dir)
**Notes:** Final consensus artifacts still go in-repo via `docs/consensus/`. Multi-user concerns moved to deferred ideas.

---

## Preflight depth for RT-01

| Option | Description | Selected |
|--------|-------------|----------|
| PATH check + `--version` probe | Phase-1 deliverable; doesn't depend on adapter code | ✓ |
| PATH check only | Minimal; weakest "ready" signal | |
| PATH + version + auth probe (e.g. `codex whoami`) | Strongest signal; couples Phase 1 to adapter behavior | |

**User's choice:** Recommended (PATH + version)
**Notes:** Auth probe moved to Phase 2 alongside the adapters.

---

## Repo selection UX (WORK-01)

| Option | Description | Selected |
|--------|-------------|----------|
| `cwd` default + typed-path override screen + CLI arg shortcut | Covers default, explicit, and power-user flows | ✓ |
| Textual file picker screen only | Heavier UI, more code to maintain | |
| CLI arg only (`agent-bridge open <path>`) | Minimal UI; weaker first-run discoverability | |
| Text-input with autocomplete | Single mode; less ergonomic for first run | |

**User's choice:** Recommended (cwd default + typed-path override + CLI arg)
**Notes:** Validates `(path / ".git").exists()` with confirm prompt for non-git directories.

---

## Claude's Discretion

- Exact Textual screen layout (widget choice, color, key bindings)
- SQLite file permissions (stdlib defaults)
- Logging library and verbosity (stdlib `logging` to file in XDG data dir)
- Error message wording for preflight failures

## Deferred Ideas

- Named workspaces (multiple per repo)
- Workspace registry inside the target repo
- Auth probe in preflight (belongs to Phase 2 adapters)
- Repo auto-discovery
- Preflight for additional runtimes beyond Codex and Claude
