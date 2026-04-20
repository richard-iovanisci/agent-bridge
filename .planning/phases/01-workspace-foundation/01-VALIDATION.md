---
phase: 1
slug: workspace-foundation
status: draft
nyquist_compliant: false
wave_0_complete: false
created: 2026-04-20
---

# Phase 1 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | pytest 8.x + Textual `app.run_test()` Pilot harness |
| **Config file** | pyproject.toml `[tool.pytest.ini_options]` (Wave 0 installs) |
| **Quick run command** | `pytest tests/ -x --tb=short` |
| **Full suite command** | `pytest tests/ -v` |
| **Estimated runtime** | ~10 seconds |

---

## Sampling Rate

- **After every task commit:** Run `pytest tests/ -x --tb=short`
- **After every plan wave:** Run `pytest tests/ -v`
- **Before `/gsd-verify-work`:** Full suite must be green
- **Max feedback latency:** 15 seconds

---

## Per-Task Verification Map

> Filled in by gsd-planner during step 8. Stubs below match the four phase requirements.

| Task ID | Plan | Wave | Requirement | Threat Ref | Secure Behavior | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|------------|-----------------|-----------|-------------------|-------------|--------|
| 01-01-XX | 01 | 1 | WORK-01 | — | App opens against a chosen repo path | integration | `pytest tests/integration/test_workspace_open.py -x` | ❌ W0 | ⬜ pending |
| 01-02-XX | 02 | 1 | WORK-02 | — | Reopening the most recent workspace returns the same record | integration | `pytest tests/integration/test_workspace_reopen.py -x` | ❌ W0 | ⬜ pending |
| 01-02-XX | 02 | 1 | WORK-03 | — | Repo path + per-runtime session IDs round-trip through SQLite | unit | `pytest tests/unit/test_persistence.py -x` | ❌ W0 | ⬜ pending |
| 01-03-XX | 03 | 1 | RT-01 | — | `codex` and `claude` PATH + `--version` probe surfaces actionable errors | unit + integration | `pytest tests/unit/test_preflight.py tests/integration/test_preflight_screen.py -x` | ❌ W0 | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

- [ ] `pyproject.toml` — pytest + textual dev deps, `[tool.pytest.ini_options]` block
- [ ] `tests/conftest.py` — shared fixtures (`tmp_xdg_data_home`, `fake_codex_bin`, `fake_claude_bin`)
- [ ] `tests/unit/test_persistence.py` — stubs for D-01..D-05 schema and round-trip
- [ ] `tests/unit/test_preflight.py` — stubs for D-06..D-08 PATH + version probe
- [ ] `tests/integration/test_workspace_open.py` — Pilot stub for WORK-01 (cwd default + typed-path screen)
- [ ] `tests/integration/test_workspace_reopen.py` — Pilot stub for WORK-02 (reopen returns same row)
- [ ] `tests/integration/test_preflight_screen.py` — Pilot stub for RT-01 (missing-runtime badge)

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| TUI visual layout (entry screen, workspace screen, preflight badge) reads correctly in a real terminal | WORK-01, RT-01 | Pilot tests cover behavior but not visual readability in a real terminal | Run `agent-bridge` against a known repo path; verify entry screen, typed-path validation, preflight badge wording |
| `agent-bridge open <path>` CLI shortcut behavior | WORK-01 (D-11) | Console-script entry-point invocation is awkward to assert in pytest without a subprocess fixture; treat as smoke until we have a CLI test harness | Run `pip install -e .` then `agent-bridge open /tmp/some-repo` and confirm the workspace screen opens |

---

## Validation Sign-Off

- [ ] All tasks have `<automated>` verify or Wave 0 dependencies
- [ ] Sampling continuity: no 3 consecutive tasks without automated verify
- [ ] Wave 0 covers all MISSING references
- [ ] No watch-mode flags
- [ ] Feedback latency < 15s
- [ ] `nyquist_compliant: true` set in frontmatter

**Approval:** pending
