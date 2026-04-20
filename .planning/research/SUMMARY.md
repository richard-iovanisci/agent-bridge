# Project Research Summary

**Project:** Agent Bridge
**Domain:** Local terminal consensus harness for coding agents
**Researched:** 2026-04-20
**Confidence:** HIGH

## Executive Summary

Agent Bridge fits a narrow but useful domain: a local operator-facing broker that runs the same repo-scoped question through Codex and Claude Code, then turns the result into one approved markdown artifact. The best current approach is a Python TUI with explicit runtime adapters, a repo-scoped workspace registry, and a clear workflow state machine.

Research points away from raw terminal scraping as the main contract. Claude Code currently exposes repo-aware `--continue` plus structured `-p` output, and Codex currently exposes `resume` plus non-interactive `exec --json`. That means the first release should preserve native sessions where useful, but lean on structured runtime surfaces and stored session references for deterministic orchestration.

The main risks are wrong-session resume, blocked UI during runtime calls, and unclear sign-off semantics. Those are manageable if the roadmap starts with workspace state, runtime adapters, and artifact-linked sign-off before any broader automation ambitions.

## Key Findings

### Recommended Stack

The recommended stack is Python 3.12 with Textual 8.2.4 for the broker UI, Pexpect 4.9.0 for narrow PTY control when needed, and Rich 15.0.0 for rendering shared markdown and transcript views. SQLite from the standard library is enough for repo-scoped workspace metadata, while markdown files in `docs/consensus/` keep final artifacts visible and reusable.

**Core technologies:**
- Python 3.12: main app runtime and subprocess orchestration layer
- Textual 8.2.4: TUI framework with worker support for non-blocking runtime calls
- Pexpect 4.9.0: PTY control for terminal-native flows that cannot stay fully structured

### Expected Features

The must-have feature set is tight: repo selection and resume, dual runtime launch or resume, shared question dispatch, side-by-side review, human tie-break, repo-local markdown summary creation, and explicit sign-off from both runtimes. The strongest differentiator for this project is deterministic repo-scoped session tracking across two CLIs with different resume semantics.

**Must have (table stakes):**
- Repo-scoped workspace resume - users expect deterministic continuity
- Dual runtime question flow - the core product promise
- Human tie-break plus markdown artifact - the definition of a usable consensus loop

**Should have (competitive):**
- Explicit runtime session registry - stronger than relying on native "latest" behavior
- Native session jump-back - useful escape hatch without forcing manual copy/paste

**Defer (v2+):**
- Code change brokering
- Third judge or revise-toward-consensus loops
- Additional runtimes and distributed orchestration

### Architecture Approach

The system should separate UI, runtime adapters, consensus logic, and persistence. That allows the Textual app to stay responsive, keeps runtime-specific behavior contained, and makes it easier to test the hardest parts of the workflow without a live terminal in every test.

**Major components:**
1. Workspace and history UI - choose repo, reopen runs, inspect previous artifacts
2. Runtime adapter layer - launch, resume, ask, and sign off with Codex and Claude
3. Consensus services - normalize answers, detect divergence, draft summaries, and manage sign-off

### Critical Pitfalls

1. **Implicit "latest session" resume** - avoid by storing explicit repo-scoped session references
2. **PTY scraping as the main contract** - avoid by preferring structured runtime output modes
3. **Frozen TUI during runtime calls** - avoid with Textual workers and thread-safe UI updates
4. **Ambiguous sign-off semantics** - avoid by linking every approval to one exact draft artifact
5. **Summary artifact drift** - avoid by centralizing draft and final write logic

## Implications for Roadmap

Based on research, suggested phase structure:

### Phase 1: Workspace Foundation
**Rationale:** Repo anchoring and stored session state must exist before any reliable resume logic.
**Delivers:** App shell, workspace model, repo selection, stored runtime session references, runtime preflight.
**Addresses:** Workspace continuity and deterministic resume.
**Avoids:** Wrong-session resume bugs.

### Phase 2: Runtime Adapters
**Rationale:** Adapter boundaries come before comparison logic because Codex and Claude differ at the CLI layer.
**Delivers:** Codex and Claude launch or resume flows plus failure handling.
**Uses:** Structured CLI output modes and explicit session references.
**Implements:** Runtime adapter layer.

### Phase 3: Consensus Loop
**Rationale:** Once runtime calls are reliable, the app can dispatch one shared question and compare results.
**Delivers:** Question entry, dual dispatch, side-by-side answers, and alignment detection.

### Phase 4: Tie-Break and Drafting
**Rationale:** Human intervention only matters after both answers can be reviewed clearly.
**Delivers:** Divergence workflow, tie-break capture, and markdown summary drafting.

### Phase 5: Dual Sign-Off and History
**Rationale:** Artifact completion needs explicit approval semantics and a way to review prior results.
**Delivers:** Runtime sign-off flow, artifact metadata, and summary history browsing.

### Phase 6: Hello-World Validation
**Rationale:** The project exists to prove a cross-runtime handoff workflow, so the final phase should demonstrate it directly.
**Delivers:** Repeatable demo, smoke tests, and operator docs.

### Phase Ordering Rationale

- Workspace state comes first because resume reliability depends on it.
- Runtime adapters come before comparison because response normalization depends on consistent adapter outputs.
- Tie-break and sign-off come after the core question loop so the app has a concrete artifact to manage.
- Demo validation comes last because the product promise is cross-runtime workflow continuity, not only internal code structure.

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 2:** Runtime edge cases and fallback behavior when a CLI surface changes
- **Phase 5:** Sign-off prompt design and auditability details

Phases with standard patterns (skip research-phase):
- **Phase 1:** Workspace state and local storage are standard
- **Phase 3:** Textual worker-backed data entry and result screens are conventional

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | Verified against current library and CLI surfaces |
| Features | HIGH | Closely matches the user's stated v1 boundary |
| Architecture | HIGH | Standard local TUI plus adapter design for this kind of tool |
| Pitfalls | HIGH | Directly tied to current CLI and TUI constraints |

**Overall confidence:** HIGH

### Gaps to Address

- Exact sign-off prompt wording may need refinement once the first draft artifact flow exists.
- Codex and Claude session edge cases should be verified with integration tests against the installed CLIs, not assumed from help text alone.

## Sources

### Primary (HIGH confidence)
- Local CLI inspection (`codex --help`, `codex resume --help`, `codex exec --help`)
- Local CLI inspection (`claude --help`, `claude -p --help`)
- https://textual.textualize.io/guide/workers/

### Secondary (MEDIUM confidence)
- https://docs.anthropic.com/s/claude-code-sdk
- https://pypi.org/project/textual/
- https://pypi.org/project/pexpect/
- https://pypi.org/project/rich/

---
*Research completed: 2026-04-20*
*Ready for roadmap: yes*
