# Architecture Research

**Domain:** Local terminal consensus harness for coding agents
**Researched:** 2026-04-20
**Confidence:** HIGH

## Standard Architecture

### System Overview

```text
┌─────────────────────────────────────────────────────────────┐
│                        Textual TUI                          │
├─────────────────────────────────────────────────────────────┤
│  Workspace Screen  Consensus Screen  Tie-Break  History    │
└───────────────┬───────────────────────────────┬────────────┘
                │                               │
┌───────────────▼───────────────────────────────▼────────────┐
│                    Application Services                     │
├─────────────────────────────────────────────────────────────┤
│  WorkspaceService  ConsensusService  SignoffService        │
│  ArtifactService   HealthCheckService                      │
└───────────────┬───────────────────────────────┬────────────┘
                │                               │
┌───────────────▼───────────────┐   ┌──────────▼─────────────┐
│        Runtime Adapters        │   │        Persistence      │
├────────────────────────────────┤   ├─────────────────────────┤
│ CodexAdapter  ClaudeAdapter    │   │ SQLite workspace store  │
│ Prompt builder Normalizer      │   │ Markdown summary writer │
└───────────────┬────────────────┘   └──────────┬─────────────┘
                │                               │
         ┌──────▼──────┐                 ┌──────▼─────────────┐
         │ codex CLI   │                 │ docs/consensus/    │
         │ claude CLI  │                 │ .agent-bridge/     │
         └─────────────┘                 └────────────────────┘
```

### Component Responsibilities

| Component | Responsibility | Typical Implementation |
|-----------|----------------|------------------------|
| TUI screens | Collect operator input and show status, comparisons, and history | Textual screens, widgets, and modal flows |
| Runtime adapters | Translate app intent into Codex and Claude CLI invocations | Thin Python classes wrapping subprocess or PTY execution |
| Consensus service | Normalize runtime responses, detect divergence, and build draft summaries | Pure application service with explicit data models |
| Persistence layer | Store repo workspace state and write signed artifacts | sqlite3 for metadata plus markdown files for outputs |

## Recommended Project Structure

```text
src/
└── agent_bridge/
    ├── app.py               # Textual app entrypoint
    ├── screens/             # Workspace, consensus, tie-break, history
    ├── adapters/            # Codex and Claude runtime adapters
    ├── services/            # Consensus, sign-off, health, artifact logic
    ├── models/              # Shared request, response, session, and artifact models
    ├── storage/             # SQLite registry and filesystem writers
    └── prompts/             # Shared prompt templates for question and sign-off flows
tests/
├── adapters/
├── services/
└── tui/
docs/
└── consensus/              # Final approved summary documents
.agent-bridge/
└── workspace.db            # Repo-scoped runtime/session metadata
```

### Structure Rationale

- **screens/**: keeps UI concerns separate from adapter and business logic so the broker can evolve without tangling subprocess code into widgets.
- **adapters/**: isolates runtime-specific CLI quirks and makes future runtime expansion possible without pretending all runtimes behave the same.
- **services/**: central place for comparison, tie-break, sign-off, and artifact rules.
- **storage/**: separates durable workspace state from visible summary docs.

## Architectural Patterns

### Pattern 1: Adapter boundary per runtime

**What:** One adapter per runtime with the same internal interface.
**When to use:** Always, because Codex and Claude expose different resume and output surfaces.
**Trade-offs:** Slight upfront structure cost, but much safer than runtime-specific conditionals spread through the app.

**Example:**
```python
class RuntimeAdapter(Protocol):
    def ensure_session(self, workspace: Workspace) -> RuntimeSession: ...
    def ask(self, session: RuntimeSession, prompt: str) -> RuntimeAnswer: ...
    def request_signoff(self, session: RuntimeSession, draft_path: Path) -> SignoffResult: ...
```

### Pattern 2: Explicit workflow state machine

**What:** Model the consensus cycle as ordered states: workspace -> question -> compare -> tie-break -> draft -> sign-off -> complete.
**When to use:** From the first implementation.
**Trade-offs:** Slightly more ceremony, but it prevents invalid transitions and makes the UI easier to reason about.

**Example:**
```python
class ConsensusStage(StrEnum):
    READY = "ready"
    ASKING = "asking"
    REVIEW = "review"
    TIE_BREAK = "tie_break"
    SIGNOFF = "signoff"
    COMPLETE = "complete"
```

### Pattern 3: Background workers for runtime I/O

**What:** Run runtime calls and file work in background workers so the TUI stays responsive.
**When to use:** For all subprocess, PTY, and sign-off operations that can block.
**Trade-offs:** Requires thread-safe UI update discipline, but avoids frozen screens.

## Data Flow

### Request Flow

```text
User question
    -> Workspace context lookup
        -> Codex adapter ask
        -> Claude adapter ask
            -> Response normalization
                -> Alignment check
                    -> Human tie-break if needed
                        -> Summary draft
                            -> Dual sign-off
                                -> Markdown artifact write
```

### State Management

```text
SQLite workspace store
    <-> services
        <-> Textual screens
            -> markdown artifact writer
```

### Key Data Flows

1. **Workspace flow:** repo path -> preflight -> stored runtime session references -> resume hints for later runs.
2. **Consensus flow:** shared prompt -> two runtime answers -> normalized comparison -> operator decision -> final draft.
3. **Sign-off flow:** final draft path -> runtime approval prompts -> approval states -> completed artifact metadata.

## Scaling Considerations

| Scale | Architecture Adjustments |
|-------|--------------------------|
| 0-1 user | Single-process app with local SQLite and markdown docs is enough |
| Several local repos | Keep one workspace record per repo and avoid global "last session" assumptions |
| Many runtimes or remote workers | Add a broker service later, but only after the local adapter contract is stable |

### Scaling Priorities

1. **First bottleneck:** subprocess and PTY handling - solve with adapters and worker isolation.
2. **Second bottleneck:** state drift between runtime sessions and stored metadata - solve with explicit session refresh and artifact-based checkpoints.

## Anti-Patterns

### Anti-Pattern 1: Treating runtime sessions as generic shells

**What people do:** Read whatever happens to be on screen and infer state from it.
**Why it's wrong:** CLI UX changes break parsing and error handling fast.
**Do this instead:** Prefer structured output modes and explicit stored session references.

### Anti-Pattern 2: Letting UI widgets own consensus rules

**What people do:** Put comparison and sign-off logic directly in event handlers.
**Why it's wrong:** Makes the app hard to test and easy to deadlock.
**Do this instead:** Keep TUI thin and push rules into services with typed models.

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| Codex CLI | `codex exec --json`, `codex resume`, explicit session IDs | Best used through a dedicated adapter that stores repo-scoped session metadata |
| Claude Code CLI | `claude -p --output-format json|stream-json`, `claude --continue`, `claude --resume` | Current-directory resume is useful, but explicit session references remain safer |
| tmux (optional) | Visible session hosting only | Treat as operator convenience, not the core contract |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| screens <-> services | typed method calls and events | Keep UI rendering separate from business rules |
| services <-> adapters | request and response models | Central place to normalize runtime quirks |
| services <-> storage | repository and writer interfaces | Makes state and artifact testing easy |

## Sources

- Local CLI inspection for Codex and Claude Code
- https://textual.textualize.io/guide/workers/
- https://docs.anthropic.com/s/claude-code-sdk

---
*Architecture research for: local terminal consensus harness*
*Researched: 2026-04-20*
