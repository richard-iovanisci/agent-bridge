# Phase 1: Workspace Foundation - Research

**Researched:** 2026-04-20
**Domain:** Python Textual TUI shell + SQLite workspace registry + runtime preflight
**Confidence:** HIGH

## Summary

Phase 1 is a conventional Python 3.12 + Textual 8.2.4 TUI shell backed by stdlib `sqlite3` for a single-file workspace registry at `${XDG_DATA_HOME:-$HOME/.local/share}/agent-bridge/workspaces.db`. All major pieces (Textual app + screen stack + `@work` decorator, argparse subcommands, `subprocess.run` with timeout, `pathlib.Path` for XDG resolution, `sqlite3.Row` row factory with `with conn:` transaction scoping) are stdlib or current-release library patterns verified against official docs for this phase. No custom data formats or third-party helpers are required.

The research did not surface any open technical unknowns for the locked v1 scope — the only real design freedoms left are exact screen layout (CONTEXT.md marks this as Claude's Discretion) and whether the persistence layer opens a single long-lived connection or a fresh connection per operation. Recommendation below: open once in the `App`, keep thread-safety guardrails, and run all runtime-facing work under `@work(thread=True)` so the UI thread never blocks on subprocess or SQLite I/O.

**Primary recommendation:** Ship a minimal `src/agent_bridge/` package with an `App` subclass that owns one `sqlite3.Connection` (Row factory, `check_same_thread=False` for worker writes), a `WorkspaceService` that encapsulates schema-version migrations, and a `PreflightService` that runs `codex --version` and `claude --version` via `subprocess.run(..., timeout=5)` inside a Textual worker on first mount. Install as a console script named `agent-bridge` via `[project.scripts]` in `pyproject.toml`, with argparse subcommands so `agent-bridge` (cwd default) and `agent-bridge open <path>` share one thin CLI.

## Architectural Responsibility Map

| Capability | Primary Tier | Secondary Tier | Rationale |
|------------|--------------|----------------|-----------|
| CLI argv parsing (`agent-bridge`, `agent-bridge open <path>`) | CLI entry (stdlib argparse) | — | argv is a process-boundary concern; must resolve before the TUI starts [CITED: Textual package-with-hatch guide shows entry-point function pattern] |
| Textual app shell + screen stack (Welcome, New/Open Workspace, Workspace) | Frontend (Textual `App` + `Screen`) | — | Locked by D-10; Screen is Textual's native unit for modal path-input flows [CITED: textual/docs/guide/screens.md] |
| Repo path validation (`Path.resolve(strict=True)`, `(path / ".git").exists()`) | Frontend service (called from New/Open Workspace screen) | — | Validation must precede persistence; CONTEXT.md D-10 puts it in the screen's validate step |
| Workspace registry (schema, insert, query by `repo_path`, touch `last_opened_at`) | Persistence (`agent_bridge.storage`) | — | D-01, D-02: one SQLite file, one row per repo |
| Runtime preflight (PATH + `--version` probe for `codex` / `claude`) | Service called from TUI in a Worker | CLI (subprocess) | D-06 scope; must run off the UI thread to honor the "never freeze TUI" pitfall [CITED: textual/docs/guide/workers.md] |
| XDG data dir resolution (`${XDG_DATA_HOME:-$HOME/.local/share}/agent-bridge/`) | Persistence init | — | D-05 pinpoints the exact path; stdlib `os.environ` + `pathlib.Path` covers it [CITED: freedesktop XDG Base Directory Specification] |
| Logging (stdlib `logging` to XDG data dir) | Cross-cutting | — | CONTEXT.md Claude's Discretion; file sink keeps logs out of the repo and off the TUI |

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

**Workspace persistence**
- **D-01:** Workspace registry uses **SQLite** (stdlib `sqlite3`), single file. One row per workspace. Inspectability via `sqlite3 <file>` is acceptable; queryability is needed for Phase 5 history browsing so the format choice should not change later.
- **D-02:** Schema includes at minimum: `id` (autoincrement), `repo_path` (absolute, unique in v1), `created_at`, `last_opened_at`, `codex_session_id` (nullable), `claude_session_id` (nullable). Schema migrations handled via a simple `schema_version` row; no Alembic for v1.

**Workspace identity**
- **D-03:** **One workspace per absolute repo path** in v1. Opening Agent Bridge against an already-known repo path reuses the existing workspace row instead of creating a new one. This satisfies WORK-02 ("reopen the latest") deterministically.
- **D-04:** Named workspaces (multiple per repo, e.g. per branch or per task) are deferred — noted under Deferred Ideas.

**Where state lives on disk**
- **D-05:** Workspace registry and runtime session references live in **user-global config**, not inside the target repo. Path: `${XDG_DATA_HOME:-$HOME/.local/share}/agent-bridge/workspaces.db`. Rationale: v1 is single-user, final consensus artifacts already land in `docs/consensus/` inside the repo, and we don't want running Agent Bridge to dirty the target repo or require gitignore edits.

**Runtime preflight (RT-01)**
- **D-06:** Phase 1 preflight = **PATH check + `--version` probe** for both `codex` and `claude`. Stores detected version per runtime in workspace state for diagnostics.
- **D-07:** **Auth probe is deferred to Phase 2** (it lives with the adapters, not the shell). Phase 1 RT-01 is "the binaries are runnable"; Phase 2 owns "the sessions are usable." This keeps Phase 1 deliverable without coupling to adapter code that does not exist yet.
- **D-08:** Preflight failure is non-blocking for app startup but **blocks consensus actions** later — the workspace screen surfaces a "runtime missing" badge with the exact failing command and remediation hint.

**Repo selection UX (WORK-01)**
- **D-09:** Default invocation `agent-bridge` opens against **`os.getcwd()` by default**. If a workspace already exists for that path, it is reopened (D-03).
- **D-10:** Typed-path override is exposed via a "New / Open Workspace" screen with a path text input, `~` and env-var expansion, and inline validation that the path exists and contains a `.git/` directory.
- **D-11:** CLI argument shortcut: `agent-bridge open <path>` skips the picker and opens (or creates) the workspace for that path. Power-user convenience; not required for v1 acceptance.

### Claude's Discretion
- Exact Textual screen layout (widget choice, color, key bindings) — pick consistent defaults; surface in Phase 1 review.
- SQLite file permissions — use stdlib defaults unless platform issues arise.
- Logging library and verbosity — use stdlib `logging` to a file under the same XDG data dir.
- Error message wording for preflight failures — keep actionable and copy-pasteable.

### Deferred Ideas (OUT OF SCOPE)
- **Named workspaces** (multiple workspaces per repo, e.g. per branch or per task) — useful but adds identity-resolution complexity that v1 does not need. Revisit when WORK-02 friction becomes real.
- **Workspace registry inside the target repo** (e.g. committed `.agent-bridge/`) — would enable teammate handoff but PROJECT.md scopes v1 to a single local operator. Reconsider if multi-user comes back.
- **Auth probe in preflight** — useful but belongs with adapters (Phase 2).
- **Watching for new repos / auto-discovery** — out of scope; explicit user action only.
- **Preflight for additional runtimes** beyond Codex and Claude — locked out by PROJECT.md constraint, here only as a reminder for v2.
</user_constraints>

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|------------------|
| WORK-01 | User can choose a local repository path when creating an Agent Bridge workspace | D-09/D-10/D-11 covered by Textual `Screen[Path]` with `Input` + validation, plus argparse subcommand for `open <path>`. See "Code Examples > New/Open Workspace screen" below. |
| WORK-02 | User can reopen the most recent workspace for a repository | D-03: `SELECT * FROM workspaces WHERE repo_path = ?` with `UNIQUE(repo_path)` constraint returns at most one row; reopen == update `last_opened_at`. See "Code Examples > Workspace upsert". |
| WORK-03 | Agent Bridge persists repo path and explicit runtime session identifiers for future resume | D-02 schema includes `codex_session_id` and `claude_session_id` as nullable columns today; Phase 2 adapters will write to them. Phase 1 must demonstrate they survive an app restart. |
| RT-01 | Agent Bridge verifies `codex` and `claude` are available before starting a consensus run | D-06: `shutil.which("codex")` (PATH check) + `subprocess.run(["codex", "--version"], timeout=5, capture_output=True, text=True)` (execute check). Version output already recorded below. D-08: non-blocking on startup, blocking later for consensus. |
</phase_requirements>

## Standard Stack

### Core

| Library | Version | Purpose | Why Standard |
|---------|---------|---------|--------------|
| Python | 3.12.3 | Host interpreter | Locked by PROJECT.md. `sqlite3` stdlib module bundles SQLite 3.45.1 on this host [VERIFIED: python3 -c import sqlite3]. |
| Textual | 8.2.4 | TUI framework | Locked at project level. 8.2.4 is the current PyPI release as of 2026-04-19 [VERIFIED: pypi.org/project/textual/, pip index versions textual]. Supports Python >=3.9, <4 [CITED: pypi.org/project/textual/]. |
| sqlite3 | stdlib | Workspace registry | No external dependency; Row factory + context-manager transactions are first-class [CITED: docs.python.org/3.12/library/sqlite3.html]. |
| argparse | stdlib | CLI parsing for `agent-bridge` | Matches D-11's shape (`agent-bridge` default + `open <path>` subcommand) without adding a dependency. `ArgumentParser.add_subparsers()` handles the dispatch [VERIFIED: python3 -c import argparse; help]. |
| pathlib | stdlib | Path handling | Locked by CONTEXT.md Specifics: `Path.resolve(strict=True)` + `(path / ".git").exists()`. |
| shutil | stdlib | `shutil.which("codex")` PATH check | Stdlib, cross-platform, drops the shell-out needed for `command -v` [ASSUMED: standard Python recipe; well-documented]. |
| subprocess | stdlib | `--version` probe | Locked by D-06. `subprocess.run(..., timeout=5, capture_output=True, text=True)` is the canonical pattern [CITED: docs.python.org/3.12/library/subprocess.html#subprocess.run]. |

### Supporting (testing + dev)

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| pytest | latest | Test runner | Needed for Textual's `run_test()` and Pilot harness [CITED: textual/docs/guide/testing.md]. |
| pytest-asyncio | latest | Async test support | Textual tests are async; `run_test()` is an async context manager [CITED: textual/docs/guide/testing.md]. |
| pytest-textual-snapshot | 1.1.0 | Optional TUI visual regression | Snap tests for screen layout; recommended but not required for Phase 1 acceptance [VERIFIED: pypi.org/project/pytest-textual-snapshot/]. |
| ruff | latest | Lint + format | Project-level preference per STACK.md; no Phase 1 lock-in needed. |
| mypy | latest | Type checking | Useful once adapter and service boundaries settle (STACK.md). |

### NOT needed for Phase 1 (deferred to Phase 2+)

| Library | Why Deferred |
|---------|--------------|
| Pexpect | PTY control is Phase 2 adapter territory; Phase 1 only runs `--version` probes which are non-interactive. |
| Rich | Textual 8.2.4 renders with Rich internally; no direct Rich import needed until markdown artifact rendering (Phase 4+). |
| xdg-base-dirs | Third-party helper not required — `os.environ.get("XDG_DATA_HOME") or str(Path.home() / ".local" / "share")` is one line of stdlib and matches D-05 verbatim. [CITED: XDG Base Directory Specification] |
| Typer / Click | `argparse` already handles the shape CONTEXT.md asks for (`agent-bridge` + `agent-bridge open <path>`). Adding a CLI library would be scope creep. |
| Alembic | D-02 explicitly locks schema versioning to a `schema_version` row. |
| uv | Not available on this host [VERIFIED: `command -v uv` → not found]. `pip install -e .` against the generated `[project.scripts]` entry point is the local fallback [CITED: textual/docs/how-to/package-with-hatch.md]. Add `uv` support in Phase 6 packaging if desired. |

### Alternatives Considered

| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| `sqlite3` stdlib | `sqlalchemy` / `peewee` ORM | Overkill for one table with six columns; D-01 locks us to stdlib inspectability. |
| `argparse` | `typer` / `click` | Both would satisfy D-11 but add an install for zero new capability. Revisit if Phase 6 grows more subcommands. |
| One connection per app | Fresh connection per call | Fresh-per-call is safer but noisier for a long-running TUI. Stdlib `sqlite3` is thread-safe at the module level (threadsafety=1 on this build) but `Connection` defaults to `check_same_thread=True`. For worker writes, open with `check_same_thread=False` and funnel all writes through the service (Python-level lock if needed) [CITED: docs.python.org/3.12/library/sqlite3.html]. |
| `xdg-base-dirs` package | Stdlib one-liner | Extra dep for zero value; spec is stable since 2003. |

**Version verification (run 2026-04-20):**

```bash
$ pip3 index versions textual
textual (8.2.4)

$ python3 --version
Python 3.12.3

$ python3 -c "import sqlite3; print(sqlite3.sqlite_version)"
3.45.1
```

Published date for Textual 8.2.4: 2026-04-19 [VERIFIED: pypi.org/project/textual/].

**Installation (Phase 1 only):**

```bash
# Runtime (the only non-stdlib import Phase 1 uses)
pip install "textual==8.2.4"

# Dev (pin minor where helpful)
pip install pytest pytest-asyncio pytest-textual-snapshot

# Editable install exposes the `agent-bridge` console script
pip install -e .
```

## Architecture Patterns

### System Architecture Diagram

```text
                         ┌───────────────────────────────┐
  argv ───────────────── │ agent_bridge.cli:main         │
  (`agent-bridge` or     │  - argparse subparser         │
   `agent-bridge open    │  - resolve repo_path          │
    <path>`)             │  - hand off to App(...)       │
                         └──────────────┬────────────────┘
                                        │  initial_repo_path (Path | None)
                                        ▼
                   ┌────────────────────────────────────────┐
                   │ agent_bridge.app:AgentBridgeApp (App) │
                   │  - owns single sqlite3.Connection      │
                   │  - owns PreflightService               │
                   │  - owns WorkspaceService               │
                   └───┬────────────────┬──────────────┬────┘
                       │ push_screen()  │              │ @work(thread=True)
                       ▼                ▼              ▼
              ┌────────────────┐  ┌───────────────┐  ┌────────────────┐
              │ WelcomeScreen  │  │ NewOpenWS     │  │ PreflightWorker│
              │ (shows cwd,    │  │ Screen[Path]  │  │ shutil.which + │
              │  Open/New btn) │  │ Input + valid │  │ subprocess.run │
              └──────┬─────────┘  └──────┬────────┘  └────────┬───────┘
                     │                   │                    │
                     │ dismiss(Path)     │ dismiss(Path)      │ post_message(
                     ▼                   ▼                    │  PreflightDone)
              ┌──────────────────────────────────┐            │
              │ WorkspaceScreen                  │◄───────────┘
              │  - header: repo_path             │
              │  - body: preflight badge +       │
              │    session id placeholders       │
              │  - footer: Ctrl+Q quit           │
              └──────────────┬───────────────────┘
                             │ service calls
                             ▼
                   ┌────────────────────────────────────┐
                   │ agent_bridge.services.WorkspaceSvc │
                   │  - ensure_workspace(path) -> Row   │
                   │  - touch_last_opened(id)           │
                   │  - set_session_id(id, runtime, s)  │
                   └──────────────┬─────────────────────┘
                                  │
                                  ▼
                   ┌────────────────────────────────────┐
                   │ agent_bridge.storage.Registry      │
                   │  - migrate(conn)                   │
                   │  - sqlite3.Row factory             │
                   │  - SQL                             │
                   └──────────────┬─────────────────────┘
                                  │
                                  ▼
                   ${XDG_DATA_HOME:-$HOME/.local/share}/
                           agent-bridge/workspaces.db
```

Data flow (happy path, `agent-bridge` with cwd that has `.git/`):

1. CLI resolves `initial_repo_path` from argv or `os.getcwd()`.
2. App constructs `AgentBridgeApp(initial_repo_path=...)`, opens SQLite (running migrations), runs preflight in a worker.
3. If `initial_repo_path` validates (`(p / ".git").exists()`), App upserts a workspace row and pushes `WorkspaceScreen`.
4. If not, App pushes `NewOpenWorkspaceScreen` first; on `Screen.dismiss(resolved_path)`, app proceeds to step 3.
5. `PreflightWorker` completes and posts a `PreflightCompleted` message; `WorkspaceScreen` updates its badge.

### Recommended Project Structure

```text
agent-bridge/
├── pyproject.toml
├── README.md
├── src/
│   └── agent_bridge/
│       ├── __init__.py          # __version__
│       ├── __main__.py          # `python -m agent_bridge` -> cli.main()
│       ├── cli.py               # argparse entry: agent-bridge [open <path>]
│       ├── app.py               # AgentBridgeApp(App)
│       ├── screens/
│       │   ├── __init__.py
│       │   ├── welcome.py       # WelcomeScreen
│       │   ├── new_open.py      # NewOpenWorkspaceScreen (Screen[Path])
│       │   └── workspace.py     # WorkspaceScreen
│       ├── services/
│       │   ├── __init__.py
│       │   ├── workspace.py     # WorkspaceService
│       │   └── preflight.py     # PreflightService + PreflightResult model
│       ├── storage/
│       │   ├── __init__.py
│       │   ├── paths.py         # xdg_data_dir() -> Path
│       │   └── registry.py      # Registry (schema, migrate, CRUD)
│       ├── models.py            # dataclasses: Workspace, PreflightResult
│       └── logging_setup.py     # file handler under xdg_data_dir() / "logs"
└── tests/
    ├── conftest.py              # tmp_xdg fixture, app_factory fixture
    ├── test_cli.py              # argparse subcommand dispatch
    ├── test_storage_registry.py # migrations, upsert, unique constraint
    ├── test_services_preflight.py # mocked subprocess + PATH
    ├── test_app_boot.py         # Pilot: cwd happy path
    └── test_new_open_screen.py  # Pilot: typed path + ~ expansion + validation
```

**Structure rationale:**
- `screens/` separated so Phase 2's session launch UI can be added without touching storage.
- `services/` holds pure-Python classes with no Textual imports; unit-testable without a running app.
- `storage/paths.py` isolates XDG resolution so tests can monkey-patch one function (not every caller).
- `__main__.py` gives us `python -m agent_bridge` for free, matching Textual's packaging guide [CITED: textual/docs/how-to/package-with-hatch.md].

### Pattern 1: One connection, migrations on boot

**What:** Open one `sqlite3.Connection` in the `App` constructor, run a `migrate()` function that reads `schema_version` and applies idempotent upgrades, pass the connection to services.

**When to use:** Always, for a single-user TUI.

**Why:** Avoids per-call connection churn. The stdlib `Connection` supports being used as a transaction context manager (`with conn:`), which auto-commits on clean exit and rolls back on exception — this is the idiomatic transaction shape [CITED: docs.python.org/3.12/library/sqlite3.html].

**Thread-safety note:** Phase 1's preflight worker does not write to SQLite (it only reads after completion to update `last_opened_at`), but Phase 2 adapters will write session IDs from workers. Open with `check_same_thread=False` and funnel all writes through the service so we can add a `threading.Lock` later if needed [CITED: docs.python.org/3.12/library/sqlite3.html].

### Pattern 2: Screen-returns-value for typed path input

**What:** `NewOpenWorkspaceScreen(Screen[Path])` calls `self.dismiss(resolved_path)` on valid submit; the app-level handler continues the flow.

**When to use:** Any modal input step with a single return value. This is the Textual-sanctioned pattern [CITED: textual/docs/guide/screens.md].

**Example:** See "Code Examples > New/Open Workspace screen" below.

### Pattern 3: Background preflight via `@work(thread=True)`

**What:** Decorate the preflight call with `@work(thread=True)` so `subprocess.run(..., timeout=5)` runs on a worker thread, not the UI thread.

**When to use:** Any blocking I/O call from a Textual app, including subprocess and disk writes [CITED: textual/docs/guide/workers.md].

**Why not `@work` (async default)?** `subprocess.run` is synchronous and blocking; `thread=True` explicitly dispatches to the thread pool. `@work` without `thread=True` expects an async function.

### Pattern 4: argparse subcommand dispatch

**What:** One `ArgumentParser` with an optional positional argument that resolves to `agent-bridge open <path>` via `add_subparsers(dest="command")`. When no subcommand is given, default to "open cwd".

**Example:**

```python
# src/agent_bridge/cli.py
import argparse
import os
import sys
from pathlib import Path

from .app import AgentBridgeApp


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(prog="agent-bridge")
    subparsers = parser.add_subparsers(dest="command")
    open_parser = subparsers.add_parser("open", help="Open a workspace for <path>")
    open_parser.add_argument("path", type=str)

    args = parser.parse_args(argv)
    if args.command == "open":
        initial = Path(os.path.expandvars(os.path.expanduser(args.path)))
    else:
        initial = Path(os.getcwd())

    AgentBridgeApp(initial_repo_path=initial).run()
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

And `src/agent_bridge/__main__.py`:
```python
from .cli import main
import sys
sys.exit(main())
```

### Anti-Patterns to Avoid

- **Per-call `sqlite3.connect(...)`:** Opens the file on every query; unnecessary overhead in a TUI that can hold one connection for the process lifetime.
- **`subprocess.run(...)` on the UI thread:** Will freeze the TUI for 5 s on a slow start. Use `@work(thread=True)` [CITED: textual/docs/guide/workers.md, per PITFALLS.md Pitfall 3].
- **Storing `repo_path` without `resolve(strict=True)`:** Symlinks and relative paths will produce duplicate rows for the same repo, breaking WORK-02. CONTEXT.md Specifics pins this.
- **Hand-rolling XDG resolution with `~/.agent-bridge`:** Violates D-05 and the XDG spec; also misses `XDG_DATA_HOME` overrides.
- **Putting runtime status formatting in screen event handlers:** Push it into `PreflightService` so tests can assert status without a running TUI (PITFALLS.md Anti-Pattern 2).

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| XDG data dir resolution | Custom `~/.agent-bridge/` path | `os.environ.get("XDG_DATA_HOME") or str(Path.home() / ".local" / "share")` | Matches D-05 verbatim; respects user override; no dep. |
| Workspace "registry" | JSON file + homegrown locking | stdlib `sqlite3` + `UNIQUE(repo_path)` + context-manager transactions | Transactions, unique constraints, future queryability (Phase 5 history). |
| Schema migrations | Ad-hoc `try: CREATE TABLE` | One `schema_version` row + ordered migration functions | D-02 locks this. |
| CLI parsing | Hand-split `sys.argv` | `argparse` with `add_subparsers()` | Stdlib, no dep, supports `--help` for free. |
| Preflight result model | Dict in a dict | `@dataclass(frozen=True)` with `found: bool, version: str \| None, error: str \| None` | Dataclass gives us typed access and clean test fixtures. |
| "Open the TUI from background thread" plumbing | Thread + queue by hand | Textual's `@work(thread=True)` + `post_message()` | Framework already solves thread-safe UI updates. |
| Path expansion | Regex over `$VAR` and `~` | `os.path.expanduser(os.path.expandvars(raw))` then `Path(...).resolve(strict=True)` | CONTEXT.md D-10 requires env-var + `~` expansion; stdlib handles both. |

**Key insight:** Phase 1 has no domain where a custom solution outperforms the stdlib. Every "Don't Hand-Roll" item has a one-liner or ten-line stdlib equivalent.

## Runtime State Inventory

Not applicable — Phase 1 is greenfield. No rename, refactor, or migration. The workspace DB file does not yet exist on any operator machine; v1 creates it on first boot.

## Common Pitfalls

### Pitfall 1: `subprocess.run` with no timeout freezes the probe

**What goes wrong:** If `codex` or `claude` hangs (hypothetical, but possible on a slow network login check), the preflight probe blocks forever.
**Why it happens:** `subprocess.run` has no default timeout.
**How to avoid:** Always pass `timeout=5` to `subprocess.run(...)`. Catch `subprocess.TimeoutExpired` and map to a `PreflightResult(found=True, version=None, error="timed out")`.
**Warning signs:** Preflight worker never posts `PreflightCompleted`; status badge stuck on "Checking…".

### Pitfall 2: `Path.resolve(strict=True)` raises on missing paths

**What goes wrong:** Typing a non-existent path in the New/Open screen throws `FileNotFoundError` that bubbles out of the screen.
**Why it happens:** `strict=True` is a precondition, not a validator.
**How to avoid:** In the screen's validate step, first call `path.exists()` (non-raising), then `resolve(strict=True)` only after confirming existence. Show inline error otherwise.
**Warning signs:** Uncaught exceptions crashing the TUI when the user typos a path.

### Pitfall 3: `.git` is a file in submodules, not a directory

**What goes wrong:** `(path / ".git").exists()` passes for submodules (where `.git` is a file pointing to the parent repo's module storage), but `(path / ".git").is_dir()` fails.
**Why it happens:** Submodules don't have a real `.git/` directory.
**How to avoid:** Use `(path / ".git").exists()` (not `.is_dir()`), matching CONTEXT.md's exact wording. This correctly accepts submodule paths too.
**Warning signs:** Users in submodule checkouts see "not a git repo" when they're in a valid git working tree.

### Pitfall 4: SQLite `Connection` default is thread-local

**What goes wrong:** A worker thread writes `claude_session_id`; the thread-safety check raises `sqlite3.ProgrammingError: SQLite objects created in a thread can only be used in that same thread.`
**Why it happens:** `sqlite3.connect(...)` defaults to `check_same_thread=True` [CITED: docs.python.org/3.12/library/sqlite3.html].
**How to avoid:** Open the connection with `check_same_thread=False`. Phase 1 doesn't write from workers, but Phase 2 will — setting it now avoids a late rewrite. Document that all writes go through `WorkspaceService` so a future `threading.Lock` can be added at one choke point.
**Warning signs:** Works in unit tests, fails in manual smoke under heavy interaction.

### Pitfall 5: Textual's `run_worker` vs `@work` confusion

**What goes wrong:** Using `@work` on a sync subprocess call silently schedules it as async, breaking behavior.
**Why it happens:** `@work()` defaults expect an async def; subprocess.run is sync.
**How to avoid:** Decorate sync work with `@work(thread=True)`; use plain `@work` only for `async def` [CITED: textual/docs/guide/workers.md].
**Warning signs:** Workers report success instantly with no result, or coroutine-was-never-awaited warnings.

### Pitfall 6: Forgetting `app.exit()` in keyboard-driven quit

**What goes wrong:** Ctrl+Q on the workspace screen does nothing or hangs the terminal.
**Why it happens:** `BINDINGS` on a `Screen` needs an `action_quit` that calls `self.app.exit()`.
**How to avoid:** Define `("ctrl+q", "app.quit", "Quit")` — Textual resolves `app.quit` to the App's built-in quit action.
**Warning signs:** Manual testers reach for Ctrl+C and scare themselves.

### Pitfall 7: Tests that pollute the real XDG dir

**What goes wrong:** Running the test suite creates rows in `~/.local/share/agent-bridge/workspaces.db` on developer machines, leaking state between runs.
**Why it happens:** Tests call `xdg_data_dir()` which reads `HOME` / `XDG_DATA_HOME` from the real env.
**How to avoid:** `conftest.py` fixture: `monkeypatch.setenv("XDG_DATA_HOME", str(tmp_path))` before any app or service import-time work.
**Warning signs:** `workspaces.db` shows up under the real `~/.local/share/agent-bridge/` after `pytest`.

## Code Examples

Verified patterns from authoritative sources.

### Example 1: App with constructor argument (cwd default or CLI path)

```python
# Source: https://github.com/textualize/textual/blob/main/questions/pass-args-to-app.question.md
# Adapted for AgentBridgeApp
from pathlib import Path
from textual.app import App, ComposeResult
from textual.widgets import Header, Footer


class AgentBridgeApp(App[None]):
    BINDINGS = [("ctrl+q", "app.quit", "Quit")]

    def __init__(self, initial_repo_path: Path | None = None) -> None:
        self.initial_repo_path = initial_repo_path
        super().__init__()

    def compose(self) -> ComposeResult:
        yield Header()
        yield Footer()

    def on_mount(self) -> None:
        # Decide starting screen from initial_repo_path
        if self.initial_repo_path and (self.initial_repo_path / ".git").exists():
            self.push_screen("workspace")
        else:
            self.push_screen("new_open")
```

### Example 2: Modal path input screen (Screen[Path])

```python
# Source adapted from:
# https://github.com/textualize/textual/blob/main/docs/guide/screens.md
# (Screen[bool] ConfirmScreen pattern -> Screen[Path] for our use case)
import os
from pathlib import Path

from textual.app import ComposeResult
from textual.containers import Vertical
from textual.screen import Screen
from textual.widgets import Footer, Header, Input, Static


class NewOpenWorkspaceScreen(Screen[Path]):
    BINDINGS = [("escape", "app.pop_screen", "Cancel")]

    def compose(self) -> ComposeResult:
        yield Header()
        with Vertical(id="dialog"):
            yield Static("Enter a repository path (supports ~ and $VAR):")
            yield Input(placeholder="/path/to/repo", id="path-input")
            yield Static("", id="error")
        yield Footer()

    def on_input_submitted(self, event: Input.Submitted) -> None:
        raw = event.value.strip()
        expanded = os.path.expanduser(os.path.expandvars(raw))
        path = Path(expanded)
        error = self.query_one("#error", Static)
        if not path.exists():
            error.update(f"Path does not exist: {path}")
            return
        resolved = path.resolve(strict=True)
        if not (resolved / ".git").exists():
            # Non-fatal per CONTEXT.md Specifics; Phase 1 shows a warning
            error.update(f"Warning: {resolved} has no .git/ — press Enter again to accept.")
            # simplest v1: second submission with same text accepts
            if getattr(self, "_pending", None) == str(resolved):
                self.dismiss(resolved)
                return
            self._pending = str(resolved)
            return
        self.dismiss(resolved)
```

### Example 3: SQLite registry with migrations + Row factory

```python
# Source: https://docs.python.org/3.12/library/sqlite3.html
# - Row factory
# - context-manager transactions
# - parameterized queries
import sqlite3
from datetime import datetime, timezone
from pathlib import Path

SCHEMA_V1 = """
CREATE TABLE IF NOT EXISTS workspaces (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    repo_path TEXT NOT NULL UNIQUE,
    created_at TEXT NOT NULL,
    last_opened_at TEXT NOT NULL,
    codex_session_id TEXT,
    claude_session_id TEXT
);
CREATE TABLE IF NOT EXISTS schema_version (version INTEGER NOT NULL);
"""


def open_registry(db_path: Path) -> sqlite3.Connection:
    db_path.parent.mkdir(parents=True, exist_ok=True)
    conn = sqlite3.connect(db_path, check_same_thread=False)
    conn.row_factory = sqlite3.Row
    _migrate(conn)
    return conn


def _migrate(conn: sqlite3.Connection) -> None:
    with conn:
        conn.executescript(SCHEMA_V1)
        row = conn.execute("SELECT version FROM schema_version LIMIT 1").fetchone()
        if row is None:
            conn.execute("INSERT INTO schema_version (version) VALUES (?)", (1,))


def ensure_workspace(conn: sqlite3.Connection, repo_path: Path) -> sqlite3.Row:
    """Upsert-by-path; returns the row. Satisfies WORK-01 + WORK-02 together."""
    now = datetime.now(timezone.utc).isoformat()
    abs_path = str(repo_path.resolve(strict=True))
    with conn:
        conn.execute(
            """
            INSERT INTO workspaces (repo_path, created_at, last_opened_at)
            VALUES (?, ?, ?)
            ON CONFLICT(repo_path) DO UPDATE SET last_opened_at = excluded.last_opened_at
            """,
            (abs_path, now, now),
        )
    return conn.execute(
        "SELECT * FROM workspaces WHERE repo_path = ?", (abs_path,)
    ).fetchone()
```

### Example 4: Preflight probe with timeout

```python
# Source: https://docs.python.org/3.12/library/subprocess.html#subprocess.run
import shutil
import subprocess
from dataclasses import dataclass


@dataclass(frozen=True)
class PreflightResult:
    runtime: str
    found_on_path: bool
    version: str | None
    error: str | None


def probe(runtime: str, timeout: float = 5.0) -> PreflightResult:
    if shutil.which(runtime) is None:
        return PreflightResult(runtime, False, None, f"{runtime} not on PATH")
    try:
        cp = subprocess.run(
            [runtime, "--version"],
            capture_output=True,
            text=True,
            timeout=timeout,
            check=False,
        )
    except subprocess.TimeoutExpired:
        return PreflightResult(runtime, True, None, f"{runtime} --version timed out")
    except FileNotFoundError:
        return PreflightResult(runtime, False, None, f"{runtime} disappeared after PATH check")

    if cp.returncode != 0:
        return PreflightResult(runtime, True, None, f"{runtime} --version exited {cp.returncode}")
    return PreflightResult(runtime, True, cp.stdout.strip(), None)
```

**Real `--version` output recorded on the research host (2026-04-20):**

| Runtime | Command | stdout | Wall time |
|---------|---------|--------|-----------|
| codex | `codex --version` | `codex-cli 0.121.0` | 7 ms |
| claude | `claude --version` | `2.1.114 (Claude Code)` | 65 ms |

These timings confirm a 5-second timeout is ~70× the expected response, so spurious timeouts are unlikely on healthy installations.

**Version parsing guidance:**
- Codex format `codex-cli 0.121.0` → split on first space, take second token.
- Claude format `2.1.114 (Claude Code)` → split on first space, take first token.
- For Phase 1's "store detected version per runtime" requirement (D-06), **store the raw stdout string** rather than parsing. Parsed semver buys nothing today and forces a migration if a future CLI adds prerelease tags. Phase 2 or later can parse if it needs comparisons.

### Example 5: Textual worker for non-blocking preflight

```python
# Source: https://github.com/textualize/textual/blob/main/docs/guide/workers.md
# Thread-based worker (subprocess.run is sync)
from textual import work
from textual.app import App
from textual.message import Message

from .services.preflight import PreflightResult, probe


class PreflightCompleted(Message):
    def __init__(self, results: list[PreflightResult]) -> None:
        self.results = results
        super().__init__()


class AgentBridgeApp(App[None]):
    @work(thread=True)
    def _run_preflight(self) -> None:
        results = [probe("codex"), probe("claude")]
        self.post_message(PreflightCompleted(results))

    def on_mount(self) -> None:
        self._run_preflight()

    def on_preflight_completed(self, event: PreflightCompleted) -> None:
        # Update status badge on WorkspaceScreen from the UI thread
        ...
```

### Example 6: pyproject.toml entry point

```toml
# Source: https://github.com/textualize/textual/blob/main/docs/how-to/package-with-hatch.md
# + https://packaging.python.org/en/latest/specifications/entry-points/
[project]
name = "agent-bridge"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "textual==8.2.4",
]

[project.optional-dependencies]
dev = [
    "pytest",
    "pytest-asyncio",
    "pytest-textual-snapshot==1.1.0",
    "ruff",
    "mypy",
]

[project.scripts]
agent-bridge = "agent_bridge.cli:main"

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["src/agent_bridge"]
```

### Example 7: Pilot test for cwd happy path

```python
# Source: https://github.com/textualize/textual/blob/main/docs/guide/testing.md
# Tests WORK-02 (reopen) + WORK-03 (persistence round-trip)
import pytest
from pathlib import Path

from agent_bridge.app import AgentBridgeApp


@pytest.fixture
def tmp_xdg(monkeypatch, tmp_path):
    monkeypatch.setenv("XDG_DATA_HOME", str(tmp_path / "xdg"))
    return tmp_path


@pytest.fixture
def fake_repo(tmp_path):
    repo = tmp_path / "repo"
    (repo / ".git").mkdir(parents=True)
    return repo


@pytest.mark.asyncio
async def test_cwd_creates_and_reopens_workspace(tmp_xdg, fake_repo):
    app1 = AgentBridgeApp(initial_repo_path=fake_repo)
    async with app1.run_test() as pilot:
        await pilot.pause()
        assert app1.current_workspace is not None
        first_id = app1.current_workspace["id"]

    # Reopen same app against same path - should reuse row (WORK-02)
    app2 = AgentBridgeApp(initial_repo_path=fake_repo)
    async with app2.run_test() as pilot:
        await pilot.pause()
        assert app2.current_workspace["id"] == first_id
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact for Phase 1 |
|--------------|------------------|--------------|--------------------|
| `Screen` subclass returns via message | `Screen[T]` generic + `self.dismiss(value)` returns typed result | Textual 0.47+ popularized `Screen[T]` | Use `Screen[Path]` for the New/Open screen. |
| `self.call_later` for background work | `@work(thread=True)` decorator | Textual 0.28+ added workers, now the default | Use `@work(thread=True)` for subprocess; pattern in CONTEXT.md canonical refs. |
| Hand-rolled XDG resolution | Same one-liner; no new lib emerged | N/A | No change needed. |
| `setup.py` + `entry_points={"console_scripts": ...}` | `pyproject.toml` + `[project.scripts]` | PEP 621 (2021) | Use pyproject-only; no `setup.py`. |

**Deprecated / outdated things we will NOT do:**
- `setup.py` / `setup.cfg` style packaging.
- `asyncio.create_task` inside Textual event handlers (use `@work`).
- `.dismiss()` without a type parameter on `Screen` — losing the return type makes the call site less obvious.

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|---------------|
| A1 | `shutil.which("codex")` is the idiomatic cross-platform PATH check in Python stdlib | Stack / Preflight example | LOW — well-documented stdlib function; fallback is reading `PATH` manually. |
| A2 | `ON CONFLICT(repo_path) DO UPDATE` is supported by SQLite 3.45.1 as shipped with Python 3.12's stdlib | Code Example 3 | LOW — UPSERT support lands in SQLite 3.24 (2018); 3.45.1 is far beyond. Confirmed stdlib bundle on this host. |
| A3 | Claude Code's `--version` output will remain `<semver> (Claude Code)` and Codex's will remain `codex-cli <semver>` across point releases | Version parsing guidance | LOW if we follow the guidance and store **raw stdout** rather than parsing. If a future release changes format, preflight still succeeds (non-empty stdout, returncode 0); we just show the new literal string. |
| A4 | The test suite can safely set `XDG_DATA_HOME` via `monkeypatch.setenv` before app import | Pitfall 7 | MEDIUM — if any module reads `XDG_DATA_HOME` at import time (not at call time), monkeypatch must happen earlier. Mitigation: `xdg_data_dir()` is a function, not a module-level constant; tests are safe as long as no one caches it. |
| A5 | Single `sqlite3.Connection` with `check_same_thread=False` is sufficient for Phase 1 load (one preflight worker, mostly reads) | Architecture / Pitfall 4 | LOW — one local operator, one write per workspace open. Phase 2 should add a `threading.Lock` around writes when adapters arrive. |

If this table becomes longer than 5 items in a future research cycle, revisit via `/gsd-discuss-phase` to lock answers.

## Open Questions

1. **Should `New/Open Workspace` screen default-populate its input with `os.getcwd()`?**
   - What we know: D-09 says CLI default is cwd; the screen is an explicit override path.
   - What's unclear: Seeding the input with cwd shortens a keystroke but may confuse users who pushed the screen to escape from cwd.
   - Recommendation: Default empty, show cwd as placeholder ("Current directory: /x/y/z — press Enter to use"). Low-cost, no architectural impact.

2. **Do we surface the preflight badge on the Welcome screen too, or only after a workspace is open?**
   - What we know: D-08 says preflight is non-blocking for startup but blocks consensus later.
   - What's unclear: Whether to run preflight at App mount (before any screen) or on entering WorkspaceScreen.
   - Recommendation: Run at App mount (so it finishes while user picks a repo); render badge on WorkspaceScreen. No architectural change either way.

3. **How aggressively should we validate that `repo_path` stays valid across launches?**
   - What we know: Users can move or delete a repo between sessions.
   - What's unclear: Whether to skip broken rows silently or show a "workspace path missing" entry in a future history view (Phase 5 territory).
   - Recommendation: Phase 1 stores and returns them as-is; Phase 5 owns the "stale workspace" UX.

## Environment Availability

| Dependency | Required By | Available | Version | Fallback |
|------------|-------------|-----------|---------|----------|
| Python 3.12 | All of Phase 1 | ✓ | 3.12.3 | — |
| SQLite (via stdlib `sqlite3`) | Registry | ✓ | library 3.45.1, module 2.6.0 | — |
| `codex` CLI | RT-01 preflight target | ✓ | `codex-cli 0.121.0` | Preflight returns `found_on_path=False`; app still opens per D-08 |
| `claude` CLI | RT-01 preflight target | ✓ | `2.1.114 (Claude Code)` | Preflight returns `found_on_path=False`; app still opens per D-08 |
| `pip` | Dev install | ✓ | 24.0 | — |
| `uv` | Preferred per STACK.md | ✗ | — | `pip install -e .` (already works with `[project.scripts]`); add `uv` support later |
| `pipx` | Optional for end-user install | ✗ | — | Not required for Phase 1 development; document in README for end-user install later |

**Missing dependencies with no fallback:** None — Phase 1 can be fully developed and tested on this host.
**Missing dependencies with fallback:** `uv` (use `pip`), `pipx` (defer to README).

## Validation Architecture

Nyquist validation is enabled (`workflow.nyquist_validation: true` in `.planning/config.json`).

### Test Framework

| Property | Value |
|----------|-------|
| Framework | pytest + pytest-asyncio (Textual Pilot uses async test context) |
| Config file | `pyproject.toml` `[tool.pytest.ini_options]` — to be created in Wave 0 (see gaps) |
| Quick run command | `pytest -x -q` |
| Full suite command | `pytest -v` |

### Phase Requirements → Test Map

| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|--------------|
| WORK-01 | User can open a workspace for a chosen repo path (cwd default + typed path + `agent-bridge open <path>`) | unit (argparse) + integration (Pilot) | `pytest tests/test_cli.py -x` + `pytest tests/test_new_open_screen.py::test_typed_path_creates_workspace -x` | ❌ Wave 0 |
| WORK-02 | Same repo path reuses existing workspace row | integration | `pytest tests/test_storage_registry.py::test_ensure_workspace_is_idempotent -x` | ❌ Wave 0 |
| WORK-02 | Reopening the app against the same repo finds the same row with updated `last_opened_at` | integration (Pilot + SQLite round-trip) | `pytest tests/test_app_boot.py::test_cwd_creates_and_reopens_workspace -x` | ❌ Wave 0 |
| WORK-03 | `codex_session_id` and `claude_session_id` columns persist across restart | unit | `pytest tests/test_storage_registry.py::test_session_ids_roundtrip -x` | ❌ Wave 0 |
| WORK-03 | `WorkspaceService.set_session_id` writes and `ensure_workspace` returns the new value after reopen | integration | `pytest tests/test_services_workspace.py::test_set_session_id_survives_reopen -x` | ❌ Wave 0 |
| RT-01 | `PreflightService.probe("codex")` returns `found_on_path=True` + non-empty `version` when `codex` is on PATH | unit (mocked subprocess) | `pytest tests/test_services_preflight.py::test_probe_happy_path -x` | ❌ Wave 0 |
| RT-01 | Missing binary returns `found_on_path=False` with actionable error | unit (mocked `shutil.which`) | `pytest tests/test_services_preflight.py::test_probe_missing_binary -x` | ❌ Wave 0 |
| RT-01 | Probe times out cleanly and returns structured error | unit (mocked subprocess raising `TimeoutExpired`) | `pytest tests/test_services_preflight.py::test_probe_times_out -x` | ❌ Wave 0 |
| RT-01 + D-08 | App completes mount even if both binaries are missing (non-blocking) | integration (Pilot) | `pytest tests/test_app_boot.py::test_app_boots_with_missing_runtimes -x` | ❌ Wave 0 |
| D-05 (user-global storage) | Tests never write to real `~/.local/share/agent-bridge` | fixture enforcement | `pytest tests/ --rootdir=.` with `tmp_xdg` fixture applied session-wide via autouse | ❌ Wave 0 |

### Sampling Rate

- **Per task commit:** `pytest -x -q` (fast subset; fail on first failure).
- **Per wave merge:** `pytest -v` (full suite).
- **Phase gate:** Full suite green + manual smoke checklist below before `/gsd-verify-work`.

**Manual smoke checklist (Phase gate):**
- [ ] `agent-bridge` from inside a git repo → WorkspaceScreen, preflight badge shows both CLIs detected.
- [ ] `agent-bridge open /tmp/notagitrepo` → shows warning; second Enter accepts.
- [ ] Quit and relaunch → `last_opened_at` updates; same `id`.
- [ ] Rename `claude` off PATH, relaunch → badge shows claude missing; app still opens.

### Wave 0 Gaps

- [ ] `pyproject.toml` with `[project]`, `[project.scripts]`, `[project.optional-dependencies]`, `[tool.pytest.ini_options]` (asyncio_mode = "auto") — establishes the build + test harness.
- [ ] `tests/conftest.py` — shared fixtures: `tmp_xdg` (autouse), `fake_repo`, `app_factory`.
- [ ] `tests/test_cli.py` — covers WORK-01 argv dispatch.
- [ ] `tests/test_storage_registry.py` — covers WORK-02, WORK-03 at the SQL layer.
- [ ] `tests/test_services_workspace.py` — covers WORK-03 at the service layer.
- [ ] `tests/test_services_preflight.py` — covers RT-01 with subprocess mocking.
- [ ] `tests/test_app_boot.py` — Pilot-based integration for WORK-01 + WORK-02 + RT-01 non-blocking behavior.
- [ ] `tests/test_new_open_screen.py` — Pilot test for typed-path flow.
- [ ] Framework install: `pip install -e ".[dev]"` after `[project.optional-dependencies].dev` exists.

No existing tests to preserve — greenfield.

## Sources

### Primary (HIGH confidence)

- **Textual docs** (via Context7 library `/textualize/textual`):
  - `docs/guide/screens.md` — Screen stack, `Screen[T]`, `dismiss(value)` return pattern.
  - `docs/guide/workers.md` — `@work` decorator, `@work(thread=True)` for sync I/O, `Worker.StateChanged` event.
  - `docs/guide/testing.md` — `app.run_test()`, `Pilot`, async test pattern.
  - `docs/how-to/package-with-hatch.md` — `[project.scripts]` entry-point format.
  - `questions/pass-args-to-app.question.md` — Override `__init__` to accept CLI-derived args.
- **Python 3.12 docs** (`docs.python.org/3.12/library/sqlite3.html`):
  - `sqlite3.Row` row factory.
  - `with conn:` context-manager transactions.
  - `check_same_thread` parameter on `Connection`.
  - `subprocess.run(..., timeout=..., capture_output=True, text=True)` on the subprocess page.
- **pytest-textual-snapshot docs** (via Context7 `/textualize/pytest-textual-snapshot`) — optional SVG snapshot harness.
- **Local CLI inspection (2026-04-20):**
  - `codex --version` → `codex-cli 0.121.0` (7 ms wall).
  - `claude --version` → `2.1.114 (Claude Code)` (65 ms wall).
  - `python3 --version` → `Python 3.12.3`.
  - `python3 -c "import sqlite3; print(sqlite3.sqlite_version)"` → `3.45.1`.
- **PyPI version probes (2026-04-20 via `pip index versions`):**
  - `textual` current: 8.2.4.
  - `pytest-textual-snapshot` current: 1.1.0.
  - `pexpect` current: 4.9.0 (not needed in Phase 1).
  - `rich` current: 15.0.0 (not needed in Phase 1).

### Secondary (MEDIUM confidence)

- PyPI page for Textual (confirmed release date 2026-04-19 and Python >=3.9, <4 support) — [pypi.org/project/textual/](https://pypi.org/project/textual/).
- XDG Base Directory Specification — verified via WebSearch; default of `$HOME/.local/share` for `XDG_DATA_HOME` matches CONTEXT.md D-05.
- Python packaging guide — `[project.scripts]` syntax (`name = "module:function"`) confirmed via WebSearch against setuptools and packaging.python.org guidance.

### Tertiary (LOW confidence / defensive)

- None for Phase 1 — all factual claims above traced to either Context7 fetch, local verification, or official docs fetch.

## Metadata

**Confidence breakdown:**

- Standard stack: HIGH — every version verified against PyPI or local install today.
- Architecture: HIGH — patterns come directly from Textual's official guide; no novel composition.
- Pitfalls: HIGH — each has a cited mechanism and a concrete mitigation in the code examples.
- CLI version surface: HIGH — recorded from live `codex --version` and `claude --version` on this research host.
- Future CLI format stability: MEDIUM — noted in Assumptions Log A3 with a mitigation (store raw stdout, don't parse).

**Research date:** 2026-04-20
**Valid until:** 2026-05-20 (30 days — Textual 8.x and Python 3.12 are stable; revisit if a Textual 9.x release lands before planning consumes this, or if Codex/Claude CLI versions jump a major.)

---

*Phase 1 research complete. Ready for planner.*
