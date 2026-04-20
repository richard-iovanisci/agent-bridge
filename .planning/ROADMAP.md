# Roadmap: Agent Bridge

## Overview

Agent Bridge starts as a small local TUI for brokering written consensus between Codex and Claude Code in one repository. The roadmap builds from repo-scoped workspace state, to runtime adapters, to the operator-facing consensus loop, then closes with signed artifacts and a repeatable hello-world validation flow that proves cross-runtime handoff works.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

- [ ] **Phase 1: Workspace Foundation** - Create the TUI shell, repo selection flow, and persistent workspace state
- [ ] **Phase 2: Runtime Adapters** - Add deterministic Codex and Claude launch or resume behavior
- [ ] **Phase 3: Consensus Loop** - Dispatch one shared question and compare both runtime responses
- [ ] **Phase 4: Tie-Break and Drafting** - Turn divergence into a human-guided summary draft
- [ ] **Phase 5: Dual Sign-Off and History** - Require both runtimes to approve a saved artifact and expose prior results
- [ ] **Phase 6: Hello-World Validation** - Prove the full Codex-to-Claude workflow with docs and smoke checks

## Phase Details

### Phase 1: Workspace Foundation
**Goal**: Deliver a usable Textual shell that can open a repository, persist workspace state, and verify required runtimes before work begins
**Depends on**: Nothing (first phase)
**Requirements**: WORK-01, WORK-02, WORK-03, RT-01
**UI hint**: yes
**Success Criteria** (what must be TRUE):
1. User can open the app, choose a repository, and create a workspace record for it
2. User can reopen the latest workspace for a repository without re-entering basic repo metadata
3. App stores repo path plus runtime session references in durable local state
4. App reports whether `codex` and `claude` are available before the consensus loop starts
**Plans**: 4 plans

Plans:
- [ ] 01-00: Wave 0 test infrastructure (pyproject.toml, conftest fixtures, RED-state test stubs for WORK-01/02/03 + RT-01)
- [ ] 01-01: Create the Python package, Textual app shell, and workspace entry screen
- [ ] 01-02: Add repo-scoped workspace persistence and stored runtime session metadata
- [ ] 01-03: Add CLI preflight checks and operator-facing status feedback

### Phase 2: Runtime Adapters
**Goal**: Add runtime-specific adapter logic that can launch or resume Codex and Claude sessions reliably for the active repository
**Depends on**: Phase 1
**Requirements**: RT-02, RT-03, RT-04
**UI hint**: no
**Success Criteria** (what must be TRUE):
1. App can start or resume a Codex session for the current repository through a dedicated adapter
2. App can start or resume a Claude Code session for the current repository through a dedicated adapter
3. Runtime launch or resume failures are surfaced with actionable next steps
**Plans**: 3 plans

Plans:
- [ ] 02-01: Implement the Codex adapter with explicit session handling and structured output support
- [ ] 02-02: Implement the Claude adapter with repo-aware continue or resume behavior and structured output support
- [ ] 02-03: Add adapter failure handling, retries where appropriate, and integration tests

### Phase 3: Consensus Loop
**Goal**: Let the operator ask one shared question and review both runtime answers side-by-side without freezing the TUI
**Depends on**: Phase 2
**Requirements**: CONS-01, CONS-02, CONS-03
**UI hint**: yes
**Success Criteria** (what must be TRUE):
1. User can enter one question that is sent to both runtimes with the same repository context
2. Both answers appear in the TUI with clear runtime labels and session references
3. The app indicates whether the answers look aligned or divergent
4. Runtime calls do not block normal UI interaction
**Plans**: 2 plans

Plans:
- [ ] 03-01: Build shared prompt composition, dispatch, and response normalization
- [ ] 03-02: Build the side-by-side review screen with alignment detection and worker-backed updates

### Phase 4: Tie-Break and Drafting
**Goal**: Turn disagreement into a human-guided decision and save a draft markdown summary in the repository
**Depends on**: Phase 3
**Requirements**: CONS-04, CONS-05, DOC-01
**UI hint**: yes
**Success Criteria** (what must be TRUE):
1. Divergent answers trigger a tie-break screen instead of silently picking a winner
2. User can record tie-break guidance and continue the flow
3. App creates a markdown summary draft in the repository from the agreed outcome
**Plans**: 2 plans

Plans:
- [ ] 04-01: Build the tie-break workflow and persist operator decision notes
- [ ] 04-02: Build draft synthesis and markdown artifact writing in `docs/consensus/`

### Phase 5: Dual Sign-Off and History
**Goal**: Require both runtimes to approve the draft summary and make prior consensus artifacts easy to inspect
**Depends on**: Phase 4
**Requirements**: DOC-02, DOC-03, DOC-04
**UI hint**: yes
**Success Criteria** (what must be TRUE):
1. Final artifact records question, repo, runtime session references, tie-break notes, and timestamp
2. Both runtimes must explicitly approve the same draft before the cycle is marked complete
3. User can browse prior consensus summaries from inside the app
**Plans**: 2 plans

Plans:
- [ ] 05-01: Implement runtime sign-off prompts, approval tracking, and artifact metadata
- [ ] 05-02: Build the history browser for prior summary artifacts

### Phase 6: Hello-World Validation
**Goal**: Package the project with a repeatable demo and smoke checks that prove the cross-runtime workflow works in one repository
**Depends on**: Phase 5
**Requirements**: OPS-01
**UI hint**: no
**Success Criteria** (what must be TRUE):
1. A documented hello-world walkthrough proves Codex initialization plus Claude follow-on consensus in one repo
2. Smoke checks cover the happy path from workspace creation through signed summary artifact
3. Operator docs explain how to recover from common launch or sign-off failures
**Plans**: 2 plans

Plans:
- [ ] 06-01: Write the hello-world demo path and repo-local operator documentation
- [ ] 06-02: Add smoke tests for the end-to-end consensus flow

## Progress

**Execution Order:**
Phases execute in numeric order: 1 -> 2 -> 3 -> 4 -> 5 -> 6

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Workspace Foundation | 0/4 | Not started | - |
| 2. Runtime Adapters | 0/3 | Not started | - |
| 3. Consensus Loop | 0/2 | Not started | - |
| 4. Tie-Break and Drafting | 0/2 | Not started | - |
| 5. Dual Sign-Off and History | 0/2 | Not started | - |
| 6. Hello-World Validation | 0/2 | Not started | - |
