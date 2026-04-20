---
phase: 1
phase_name: Workspace Foundation
mapped: 2026-04-20
greenfield: true
internal_analogs_found: 0
external_analogs_cited: 7
files_classified: 22
---

# Phase 1: Workspace Foundation - Pattern Map

**Mapped:** 2026-04-20
**Files analyzed:** 22 new files (0 modified — greenfield)
**Internal analogs found:** 0 / 22
**External analogs cited:** 7 canonical references

## Greenfield Notice

This is the **first Python code in the repository**. The working directory contains only `AGENTS.md` and `.planning/`. There are **zero in-repo analogs** to copy from. Every pattern below references an **external canonical source** (official Textual docs, Python stdlib docs, or Textual repo examples), plus the verbatim code excerpts already captured in `01-RESEARCH.md` "Code Examples" section.

**Planner guidance:** For each file below, the "external analog" column is the authoritative reference the implementer should open alongside the planner's PLAN.md action. The RESEARCH.md "Code Examples" section contains adapted excerpts (numbered 1-7) — prefer those excerpts as the copy source, and use the URL only to verify currency or fetch additional detail the excerpt omits.

## File Classification

Files drawn from RESEARCH.md "Recommended Project Structure" (lines 216-250) plus the `pyproject.toml` / `README.md` root-level additions.

### Source files (src/agent_bridge/)

| New File | Role | Data Flow | External Analog | Match Quality |
|----------|------|-----------|-----------------|---------------|
| `pyproject.toml` | config (build + deps + entry point) | config | RESEARCH Example 6 + [Textual package-with-hatch guide](https://github.com/textualize/textual/blob/main/docs/how-to/package-with-hatch.md) | exact |
| `README.md` | docs | — | N/A (keep minimal per project conventions) | N/A |
| `src/agent_bridge/__init__.py` | package marker + `__version__` | — | [PEP 396 / standard Python package init](https://peps.python.org/pep-0396/) | role-match |
| `src/agent_bridge/__main__.py` | module entry point (`python -m agent_bridge`) | request-response (stdin argv → stdout TUI) | RESEARCH Example 4 (cli.py section) + [Python `__main__.py` docs](https://docs.python.org/3.12/library/__main__.html) | exact |
| `src/agent_bridge/cli.py` | CLI entry (argparse subcommand dispatch) | request-response (argv → App) | RESEARCH Example 4 (cli.py block, lines 290-318) + [Python argparse docs](https://docs.python.org/3.12/library/argparse.html#sub-commands) | exact |
| `src/agent_bridge/app.py` | Textual App shell (owns DB conn, services, preflight worker) | event-driven (Textual message loop) | RESEARCH Example 1 + Example 5 + [Textual App class docs](https://textual.textualize.io/api/app/) + [pass-args-to-app question](https://github.com/textualize/textual/blob/main/questions/pass-args-to-app.question.md) | exact |
| `src/agent_bridge/models.py` | dataclasses (Workspace, PreflightResult) | data model | RESEARCH Example 4 (`@dataclass(frozen=True) PreflightResult`, lines 551-557) + [Python dataclasses docs](https://docs.python.org/3.12/library/dataclasses.html) | exact |
| `src/agent_bridge/logging_setup.py` | cross-cutting logging config (file sink under XDG dir) | file-I/O | [Python `logging.handlers.RotatingFileHandler` docs](https://docs.python.org/3.12/library/logging.handlers.html#rotatingfilehandler) | role-match |

### Screens (src/agent_bridge/screens/)

| New File | Role | Data Flow | External Analog | Match Quality |
|----------|------|-----------|-----------------|---------------|
| `src/agent_bridge/screens/__init__.py` | package marker | — | standard | N/A |
| `src/agent_bridge/screens/welcome.py` | Textual Screen (landing, shows cwd + Open/New buttons) | event-driven | [Textual screens guide](https://github.com/textualize/textual/blob/main/docs/guide/screens.md) + `Screen` + `Button` widgets | role-match |
| `src/agent_bridge/screens/new_open.py` | Textual `Screen[Path]` (typed-path input + validation) | event-driven (Input.Submitted → dismiss(Path)) | RESEARCH Example 2 (full block, lines 440-482) + [Textual screens guide](https://github.com/textualize/textual/blob/main/docs/guide/screens.md) (Screen[T] + dismiss pattern) | exact |
| `src/agent_bridge/screens/workspace.py` | Textual Screen (header: repo_path, body: preflight badge + session placeholders, footer: Ctrl+Q) | event-driven (listens for `PreflightCompleted` message) | RESEARCH Example 5 (`on_preflight_completed` handler, lines 621-624) + [Textual widgets: Header, Footer, Static](https://textual.textualize.io/widgets/) | role-match |

### Services (src/agent_bridge/services/)

| New File | Role | Data Flow | External Analog | Match Quality |
|----------|------|-----------|-----------------|---------------|
| `src/agent_bridge/services/__init__.py` | package marker | — | standard | N/A |
| `src/agent_bridge/services/workspace.py` | service (ensure_workspace, touch_last_opened, set_session_id) | CRUD (SQLite via Registry) | RESEARCH Example 3 (`ensure_workspace`, lines 524-539) + [Python sqlite3 docs](https://docs.python.org/3.12/library/sqlite3.html) (Connection + parameterized queries) | exact |
| `src/agent_bridge/services/preflight.py` | service (shutil.which + subprocess --version probe) + `PreflightResult` dataclass | request-response (subprocess fork/exec) | RESEARCH Example 4 (full `probe` function, lines 544-577) + [Python subprocess.run docs](https://docs.python.org/3.12/library/subprocess.html#subprocess.run) + [Python shutil.which docs](https://docs.python.org/3.12/library/shutil.html#shutil.which) | exact |

### Storage (src/agent_bridge/storage/)

| New File | Role | Data Flow | External Analog | Match Quality |
|----------|------|-----------|-----------------|---------------|
| `src/agent_bridge/storage/__init__.py` | package marker | — | standard | N/A |
| `src/agent_bridge/storage/paths.py` | utility (`xdg_data_dir() -> Path`) | file-I/O (read env, build Path) | [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html) + [Python os.environ / pathlib.Path.home()](https://docs.python.org/3.12/library/pathlib.html) | exact (one-liner per RESEARCH line 108) |
| `src/agent_bridge/storage/registry.py` | persistence (SQLite schema, migrations, Row factory, SQL) | CRUD | RESEARCH Example 3 (full block, lines 485-540) + [Python sqlite3 docs](https://docs.python.org/3.12/library/sqlite3.html) (Row factory, `with conn:` transaction, UPSERT) | exact |

### Tests (tests/)

| New File | Role | Data Flow | External Analog | Match Quality |
|----------|------|-----------|-----------------|---------------|
| `tests/conftest.py` | pytest fixtures (tmp_xdg autouse, fake_repo, app_factory) | test fixtures | RESEARCH Example 7 (fixtures, lines 670-681) + [pytest monkeypatch.setenv docs](https://docs.pytest.org/en/stable/how-to/monkeypatch.html) | exact |
| `tests/test_cli.py` | unit test (argparse subcommand dispatch: WORK-01) | test | [Python argparse testing pattern](https://docs.python.org/3.12/library/argparse.html) + [pytest capsys](https://docs.pytest.org/en/stable/how-to/capture-stdout-stderr.html) | role-match |
| `tests/test_storage_registry.py` | unit test (migrations, upsert, UNIQUE constraint, session_id roundtrip: WORK-02, WORK-03) | test | [Python sqlite3 docs](https://docs.python.org/3.12/library/sqlite3.html) + pytest tmp_path | role-match |
| `tests/test_services_workspace.py` | unit test (set_session_id survives reopen: WORK-03) | test | mirror `test_storage_registry.py` pattern | role-match |
| `tests/test_services_preflight.py` | unit test (probe happy, missing, timeout: RT-01) via subprocess mocking | test | [unittest.mock.patch('subprocess.run') pattern](https://docs.python.org/3.12/library/unittest.mock.html#patch) + [pytest monkeypatch](https://docs.pytest.org/en/stable/how-to/monkeypatch.html) | role-match |
| `tests/test_app_boot.py` | integration test (Pilot: cwd happy path, reopen, non-blocking missing runtimes: WORK-01/02, RT-01+D-08) | test (async Pilot) | RESEARCH Example 7 (full block, lines 660-695) + [Textual testing guide](https://github.com/textualize/textual/blob/main/docs/guide/testing.md) | exact |
| `tests/test_new_open_screen.py` | integration test (Pilot: typed path + `~` expansion + validation: WORK-01) | test (async Pilot) | [Textual testing guide](https://github.com/textualize/textual/blob/main/docs/guide/testing.md) + `Pilot.press`, `Pilot.click` | role-match |

## Pattern Assignments

For each file the planner will generate a PLAN.md action for, copy the referenced RESEARCH.md excerpt verbatim as the implementation starting point. Detailed excerpt pointers:

### `pyproject.toml`

**External analog:** `docs/how-to/package-with-hatch.md` in the Textual repo.
**Canonical excerpt:** RESEARCH.md Example 6 (lines 626-657) — copy as-is. Verify `textual==8.2.4` still current at implementation time; if not, planner should note a version bump decision.
**Key fields:** `[project]` with `requires-python = ">=3.12"`, `[project.scripts] agent-bridge = "agent_bridge.cli:main"`, `[project.optional-dependencies] dev = [...]`, `[build-system] hatchling`, `[tool.hatch.build.targets.wheel] packages = ["src/agent_bridge"]`.
**Add for Phase 1:** `[tool.pytest.ini_options] asyncio_mode = "auto"` (RESEARCH Wave 0 Gap #1).

### `src/agent_bridge/cli.py`

**External analog:** Python argparse `add_subparsers()` docs.
**Canonical excerpt:** RESEARCH.md Example 4 cli.py block (lines 290-318) — copy the full `main()` function.
**Key patterns:**
- `parser.add_subparsers(dest="command")` with optional `open` subparser.
- `os.path.expanduser(os.path.expandvars(args.path))` for tilde+env expansion (RESEARCH "Don't Hand-Roll" table, line 345).
- Default branch: `initial = Path(os.getcwd())`.
- Dispatch: `AgentBridgeApp(initial_repo_path=initial).run(); return 0`.

### `src/agent_bridge/__main__.py`

**External analog:** Python `__main__.py` module docs.
**Canonical excerpt:** RESEARCH.md Example 4 trailing block (lines 321-325):
```python
from .cli import main
import sys
sys.exit(main())
```

### `src/agent_bridge/app.py`

**External analog:** Textual App class + pass-args-to-app question + workers guide.
**Canonical excerpts:**
- RESEARCH Example 1 (lines 410-435) — `__init__(initial_repo_path)` + `on_mount` screen dispatch.
- RESEARCH Example 5 (lines 596-624) — `@work(thread=True)` preflight + `PreflightCompleted` Message + `on_preflight_completed`.
**Composition:**
- Override `__init__` to accept `initial_repo_path: Path | None` (store before `super().__init__()` — Textual pass-args-to-app guidance).
- `BINDINGS = [("ctrl+q", "app.quit", "Quit")]` (RESEARCH Pitfall 6).
- Own a single `sqlite3.Connection` via `storage.registry.open_registry(...)` (RESEARCH Pattern 1).
- Own `WorkspaceService(conn)` and `PreflightService` instances.
- Run preflight from `on_mount` with `@work(thread=True)` (RESEARCH Pitfall 5).

### `src/agent_bridge/screens/new_open.py`

**External analog:** Textual screens guide (Screen[T] + dismiss pattern).
**Canonical excerpt:** RESEARCH Example 2 (full block, lines 439-482) — copy as starting point for the class.
**Key patterns:**
- `class NewOpenWorkspaceScreen(Screen[Path])` — typed Screen generic.
- `on_input_submitted` with validation chain: expand → exists check → resolve(strict=True) → `.git` check → `dismiss(resolved)`.
- Non-fatal `.git` warning with second-Enter-to-accept (RESEARCH lines 472-480, implements CONTEXT.md Specifics).
- Applies RESEARCH Pitfall 2 (call `.exists()` before `resolve(strict=True)`) and Pitfall 3 (`.exists()` not `.is_dir()` for `.git`).

### `src/agent_bridge/screens/welcome.py`

**External analog:** Textual screens guide + widget catalog.
**Canonical excerpt:** No verbatim block in RESEARCH — planner-composed from Claude's Discretion (CONTEXT.md line 55). Use `Header` + `Footer` + `Vertical` container + `Static` (cwd display) + `Button` × 2 (Open / New).
**Match quality:** role-match — borrow structure from RESEARCH Example 2's `compose()` (Vertical container + Static + inputs), substitute Buttons.

### `src/agent_bridge/screens/workspace.py`

**External analog:** Textual widgets catalog + RESEARCH Example 5 completion handler.
**Canonical excerpt:** RESEARCH Example 5 `on_preflight_completed` (lines 621-624) for the message-receive side.
**Key patterns:**
- `Header` + body (`Static(repo_path)` + preflight badge `Static` + session_id placeholders `Static` × 2) + `Footer`.
- `on_preflight_completed(PreflightCompleted)` updates badge text from `event.results: list[PreflightResult]`.
- Per D-08: if any `PreflightResult.found_on_path is False`, render "runtime missing" badge with `result.error` as remediation hint (CONTEXT.md line 45).

### `src/agent_bridge/services/workspace.py`

**External analog:** Python sqlite3 docs.
**Canonical excerpt:** RESEARCH Example 3 `ensure_workspace` function (lines 524-539).
**Key patterns:**
- Service wraps a `sqlite3.Connection`; no ORM.
- `ensure_workspace(repo_path: Path) -> sqlite3.Row` — INSERT … ON CONFLICT … DO UPDATE (UPSERT), returns row.
- `touch_last_opened(id: int)` — UPDATE with `datetime.now(timezone.utc).isoformat()`.
- `set_session_id(id: int, runtime: Literal["codex","claude"], session_id: str)` — UPDATE single column selected by `runtime`.
- All writes funneled here for future `threading.Lock` (RESEARCH Pitfall 4).

### `src/agent_bridge/services/preflight.py`

**External analog:** Python subprocess.run + shutil.which docs.
**Canonical excerpt:** RESEARCH Example 4 (full block, lines 544-577) — copy `PreflightResult` dataclass and `probe(runtime, timeout)` function.
**Key patterns:**
- `@dataclass(frozen=True) class PreflightResult` with `runtime: str, found_on_path: bool, version: str | None, error: str | None`.
- `shutil.which(runtime)` → early return with `found_on_path=False` if missing (RT-01 PATH check).
- `subprocess.run([runtime, "--version"], capture_output=True, text=True, timeout=5, check=False)`.
- Catch `subprocess.TimeoutExpired` (RESEARCH Pitfall 1) and `FileNotFoundError` separately.
- Store **raw stdout** as `version` — do not parse (RESEARCH line 591-592 + Assumption A3).

### `src/agent_bridge/storage/paths.py`

**External analog:** XDG Base Directory Specification + Python os/pathlib.
**Canonical excerpt:** RESEARCH "Don't Hand-Roll" table row (line 339) — one-liner:
```python
def xdg_data_dir() -> Path:
    base = os.environ.get("XDG_DATA_HOME") or str(Path.home() / ".local" / "share")
    return Path(base) / "agent-bridge"
```
**Must be a function (not a module-level constant)** so tests can monkeypatch `XDG_DATA_HOME` at call time (RESEARCH Pitfall 7 + Assumption A4).

### `src/agent_bridge/storage/registry.py`

**External analog:** Python sqlite3 docs.
**Canonical excerpt:** RESEARCH Example 3 (full block, lines 485-540).
**Key patterns:**
- Module-level `SCHEMA_V1` string (CREATE TABLE workspaces + schema_version).
- `open_registry(db_path: Path) -> sqlite3.Connection`:
  - `db_path.parent.mkdir(parents=True, exist_ok=True)`
  - `sqlite3.connect(db_path, check_same_thread=False)` (RESEARCH Pitfall 4).
  - `conn.row_factory = sqlite3.Row`.
  - Call `_migrate(conn)`.
- `_migrate(conn)` — idempotent; reads `schema_version` row, applies ordered upgrades. v1 inserts `(1,)` when absent.
- All mutations inside `with conn:` transaction block.

### `src/agent_bridge/models.py`

**External analog:** Python dataclasses.
**Canonical excerpt:** Move `PreflightResult` from RESEARCH Example 4 (lines 551-557) here; also define a `Workspace` dataclass mirroring the SQLite row columns for service-layer return values if the planner chooses typed returns over `sqlite3.Row`.

### `src/agent_bridge/logging_setup.py`

**External analog:** Python logging.handlers + XDG path from `storage/paths.py`.
**Canonical excerpt:** None in RESEARCH — Claude's Discretion (CONTEXT.md line 57). Recommendation: `logging.basicConfig(handlers=[RotatingFileHandler(xdg_data_dir() / "logs" / "agent-bridge.log", maxBytes=1_000_000, backupCount=3)], level=logging.INFO)`.

### `tests/conftest.py`

**External analog:** pytest monkeypatch + tmp_path.
**Canonical excerpt:** RESEARCH Example 7 fixtures (lines 670-681).
**Key patterns:**
- `tmp_xdg` fixture — `monkeypatch.setenv("XDG_DATA_HOME", str(tmp_path / "xdg"))`. Mark **autouse=True** to enforce RESEARCH Pitfall 7 (no tests pollute real `~/.local/share`).
- `fake_repo` fixture — `(tmp_path / "repo" / ".git").mkdir(parents=True); return repo`.
- `app_factory` fixture — returns a callable that builds `AgentBridgeApp(initial_repo_path=...)` for Pilot tests.

### `tests/test_storage_registry.py`

**External analog:** sqlite3 + pytest tmp_path.
**Pattern:**
- `test_ensure_workspace_is_idempotent` — call `ensure_workspace` twice with same path, assert `row.id` matches and `last_opened_at` advances (WORK-02).
- `test_unique_repo_path_constraint` — verify UNIQUE constraint at schema level.
- `test_session_ids_roundtrip` — set codex/claude session ids, close connection, reopen, assert values persist (WORK-03).
- `test_migrate_is_idempotent` — call `_migrate` twice, assert single `schema_version` row.

### `tests/test_services_workspace.py`

**External analog:** RESEARCH Example 3 patterns applied through `WorkspaceService`.
**Pattern:** `test_set_session_id_survives_reopen` — WorkspaceService writes session id, connection closes, new connection opens via `open_registry`, `ensure_workspace` returns row with session id intact.

### `tests/test_services_preflight.py`

**External analog:** unittest.mock.patch + subprocess.TimeoutExpired.
**Pattern:**
- `test_probe_happy_path` — patch `shutil.which` → return path; patch `subprocess.run` → return CompletedProcess with stdout `"codex-cli 0.121.0"`, returncode 0. Assert `PreflightResult(found_on_path=True, version="codex-cli 0.121.0", error=None)`.
- `test_probe_missing_binary` — patch `shutil.which` → None. Assert `found_on_path=False`, error contains "not on PATH".
- `test_probe_times_out` — patch `subprocess.run` → raise `subprocess.TimeoutExpired("codex", 5)`. Assert `error` contains "timed out".

### `tests/test_app_boot.py`

**External analog:** Textual testing guide + Pilot.
**Canonical excerpt:** RESEARCH Example 7 test function (lines 683-695).
**Pattern:**
- `test_cwd_creates_and_reopens_workspace` — Pilot run → assert `app.current_workspace is not None`; re-run → assert same `id` (WORK-02).
- `test_app_boots_with_missing_runtimes` — monkeypatch `shutil.which` → None for both runtimes; assert app mounts successfully and WorkspaceScreen renders (D-08 non-blocking).

### `tests/test_new_open_screen.py`

**External analog:** Textual testing guide + Pilot input/press simulation.
**Pattern:**
- `test_typed_path_creates_workspace` — push screen, `pilot.type(str(fake_repo))`, `pilot.press("enter")`, assert `Screen.dismiss` called with resolved Path.
- `test_tilde_expansion` — type `"~"`, verify expanded to `Path.home()`.
- `test_missing_git_shows_warning` — type path without `.git`, assert first Enter shows warning, second Enter dismisses.

### `tests/test_cli.py`

**External analog:** argparse docs + capsys.
**Pattern:**
- `test_default_command_uses_cwd` — call `main([])` with `monkeypatch.chdir(fake_repo)`; assert `AgentBridgeApp` instantiated with `initial_repo_path == fake_repo` (use `monkeypatch.setattr` on `AgentBridgeApp.run` to avoid starting the TUI).
- `test_open_subcommand_expands_path` — `main(["open", "~"])` → instantiated with `Path.home()`.

## Shared Patterns

Cross-cutting patterns the planner should apply to every file in the relevant category.

### Shared 1: `pathlib.Path` everywhere

**Apply to:** Every file that handles filesystem paths (cli.py, app.py, screens/new_open.py, services/workspace.py, storage/paths.py, storage/registry.py, services/preflight.py via shutil.which).
**Pattern:**
```python
from pathlib import Path
# accept Path parameters, never raw str
# canonicalize with .resolve(strict=True) before using as workspace key
```
**Source:** CONTEXT.md Specifics (line 103) + RESEARCH.md line 88.
**Pitfall to avoid:** RESEARCH.md Pitfall 2 — call `path.exists()` before `resolve(strict=True)`.

### Shared 2: Transaction scoping with `with conn:`

**Apply to:** `storage/registry.py`, `services/workspace.py`.
**Pattern:**
```python
with conn:
    conn.execute("INSERT/UPDATE ...", (params,))
# auto-commits on clean exit, rolls back on exception
```
**Source:** [Python sqlite3 docs](https://docs.python.org/3.12/library/sqlite3.html) + RESEARCH.md Pattern 1 (lines 258-266) + Example 3.

### Shared 3: `@work(thread=True)` for sync I/O from the UI

**Apply to:** `app.py` (preflight worker) and any future background work.
**Pattern:**
```python
from textual import work

@work(thread=True)
def _run_preflight(self) -> None:
    results = [probe("codex"), probe("claude")]
    self.post_message(PreflightCompleted(results))
```
**Source:** RESEARCH.md Example 5 (lines 596-624) + [Textual workers guide](https://github.com/textualize/textual/blob/main/docs/guide/workers.md).
**Pitfall to avoid:** RESEARCH.md Pitfall 5 — never use bare `@work` for sync functions; always `thread=True`.

### Shared 4: Frozen dataclasses for value objects

**Apply to:** `models.py`, `services/preflight.py` (PreflightResult lives in models.py, imported by preflight).
**Pattern:**
```python
from dataclasses import dataclass

@dataclass(frozen=True)
class PreflightResult:
    runtime: str
    found_on_path: bool
    version: str | None
    error: str | None
```
**Source:** RESEARCH.md Example 4 (lines 551-557) + "Don't Hand-Roll" table (line 343).

### Shared 5: XDG-safe test isolation

**Apply to:** Every test file via `conftest.py` autouse fixture.
**Pattern:**
```python
@pytest.fixture(autouse=True)
def tmp_xdg(monkeypatch, tmp_path):
    monkeypatch.setenv("XDG_DATA_HOME", str(tmp_path / "xdg"))
```
**Source:** RESEARCH.md Pitfall 7 (lines 398-402) + Example 7 (lines 670-673).
**Enforcement:** `xdg_data_dir()` in `storage/paths.py` MUST be a function (not a module constant cached at import time) so monkeypatching at test setup takes effect.

### Shared 6: Actionable error messages

**Apply to:** `services/preflight.py` error fields, `screens/new_open.py` inline error Static, `screens/workspace.py` preflight badge.
**Pattern:** Include the exact failing command and a remediation hint in user-visible errors (CONTEXT.md Claude's Discretion line 58 + D-08 line 45).
**Examples:**
- `"codex not on PATH — install from https://... or add to $PATH"` (preflight).
- `"Path does not exist: {path}"` (new_open screen).

### Shared 7: Quit binding on every screen

**Apply to:** `app.py` (via `App.BINDINGS`), or per-screen if overriding.
**Pattern:** `BINDINGS = [("ctrl+q", "app.quit", "Quit")]`.
**Source:** RESEARCH.md Pitfall 6 (lines 390-395) + Example 1 (line 419).

## No Analog Found (Internal)

**All 22 files.** This is greenfield — no internal Python code exists. Every file's pattern source is external (RESEARCH.md Code Examples + Textual/Python official docs). The planner should reference RESEARCH.md excerpt line numbers directly when writing per-file actions.

## Metadata

**Analog search scope:** Attempted — confirmed no Python files in `/home/rich/code/gsd/test/` (only `AGENTS.md`, `.git/`, `.planning/` exist at workdir root).
**Files scanned:** 0 source files (there are none).
**External references consulted:** 7 canonical URLs cited in the file table.
**Pattern extraction date:** 2026-04-20.
**Planner input:** Every file action in PLAN.md can cite a RESEARCH.md example line range as the copy source. For the handful of files with no exact RESEARCH excerpt (welcome.py, logging_setup.py, models.py `Workspace` class), the planner defers to Claude's Discretion with the structural hints listed above.
