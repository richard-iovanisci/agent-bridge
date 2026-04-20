# Requirements: Agent Bridge

**Defined:** 2026-04-20
**Core Value:** Ask Codex and Claude Code the same repo-scoped question and get one signed-off summary without manual copy/paste.

## v1 Requirements

### Workspace

- [ ] **WORK-01**: User can choose a local repository path when creating an Agent Bridge workspace
- [ ] **WORK-02**: User can reopen the most recent Agent Bridge workspace for a repository
- [ ] **WORK-03**: Agent Bridge persists repo path and explicit runtime session identifiers for future resume

### Runtime Control

- [ ] **RT-01**: Agent Bridge verifies `codex` and `claude` are available before starting a consensus run
- [ ] **RT-02**: Agent Bridge can start or resume one Codex session for the active repository
- [ ] **RT-03**: Agent Bridge can start or resume one Claude Code session for the active repository
- [ ] **RT-04**: Agent Bridge shows actionable runtime launch or resume errors to the user

### Consensus Workflow

- [ ] **CONS-01**: User can enter one consensus question that is sent to both runtimes with the same repository context
- [ ] **CONS-02**: Agent Bridge shows both runtime answers side-by-side with clear runtime labels
- [ ] **CONS-03**: Agent Bridge highlights whether the two answers appear aligned or divergent
- [ ] **CONS-04**: When answers diverge, Agent Bridge prompts the user for a tie-break decision before continuing
- [ ] **CONS-05**: Agent Bridge uses the chosen tie-break guidance to assemble a final summary draft

### Summary Artifacts

- [ ] **DOC-01**: Agent Bridge writes the final consensus result to a markdown summary doc in the repository
- [ ] **DOC-02**: Each summary doc records the question, repository, runtime session references, tie-break notes, and timestamp
- [ ] **DOC-03**: Agent Bridge requests explicit approval from both runtimes on the draft summary before marking it complete
- [ ] **DOC-04**: User can review previous consensus summaries from within the app

### Operations

- [ ] **OPS-01**: Project includes a repeatable hello-world demo that proves Codex initialization plus Claude follow-on consensus in the same repository

## v2 Requirements

### Future Expansion

- **V2-01**: Agent Bridge can broker code-change proposals, not only written summaries
- **V2-02**: Agent Bridge can ask one or more additional judge agents to propose or evaluate consensus
- **V2-03**: Agent Bridge supports runtimes beyond Codex and Claude Code through pluggable adapters
- **V2-04**: Agent Bridge can scale to remote or Kubernetes-backed orchestration

## Out of Scope

| Feature | Reason |
|---------|--------|
| Applying or merging code changes | Intentionally deferred until summary consensus works reliably |
| Automatic third-judge arbitration | Human tie-break is the simpler and safer v1 control path |
| Multi-user collaboration | Current scope is one local operator |
| Broad runtime plugin marketplace | V1 is intentionally opinionated around Codex and Claude Code |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| WORK-01 | Phase 1 | Pending |
| WORK-02 | Phase 1 | Pending |
| WORK-03 | Phase 1 | Pending |
| RT-01 | Phase 1 | Pending |
| RT-02 | Phase 2 | Pending |
| RT-03 | Phase 2 | Pending |
| RT-04 | Phase 2 | Pending |
| CONS-01 | Phase 3 | Pending |
| CONS-02 | Phase 3 | Pending |
| CONS-03 | Phase 3 | Pending |
| CONS-04 | Phase 4 | Pending |
| CONS-05 | Phase 4 | Pending |
| DOC-01 | Phase 4 | Pending |
| DOC-02 | Phase 5 | Pending |
| DOC-03 | Phase 5 | Pending |
| DOC-04 | Phase 5 | Pending |
| OPS-01 | Phase 6 | Pending |

**Coverage:**
- v1 requirements: 17 total
- Mapped to phases: 17
- Unmapped: 0

---
*Requirements defined: 2026-04-20*
*Last updated: 2026-04-20 after initial definition*
