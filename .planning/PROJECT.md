# Agent Bridge

## What This Is

Agent Bridge is a small local TUI utility for coordinating Codex and Claude Code on the same repo-scoped question. It launches or resumes one session per runtime, captures both responses, asks for a human tie-break when they diverge, and only closes the loop after both runtimes sign off on a shared summary document.

## Core Value

Ask Codex and Claude Code the same repo-scoped question and get one signed-off summary without manual copy/paste.

## Requirements

### Validated

(None yet - ship to validate)

### Active

- [ ] Start against a repo or resume the latest Agent Bridge workspace for that repo.
- [ ] Run the same consensus question through Codex and Claude Code with shared repo context.
- [ ] Show agreement or disagreement clearly and stop for human tie-break when needed.
- [ ] Persist a repo-local consensus summary document with runtime session references.
- [ ] Require explicit sign-off from both runtimes before a summary is considered complete.

### Out of Scope

- Direct code edits or patch application - v1 is only about written summaries and sign-off.
- Autonomous judge agents or revise-toward-consensus loops - interesting, but a later experiment after the human tie-break flow works.
- Distributed or Kubernetes-based orchestration - future direction, not part of local hello-world validation.
- General runtime plugin ecosystems - v1 should focus on Codex and Claude Code only, while keeping an internal adapter boundary.

## Context

- This project exists to validate GSD workflow continuity across multiple runtimes in one repository.
- The primary user is the repo owner only; there is no multi-user collaboration requirement in v1.
- Happy path: choose repo or resume workspace, ask one question, compare responses, resolve differences, write summary doc, get both approvals.
- Native runtime behavior differs: Claude Code exposes current-directory `--continue` plus structured `-p` output, while Codex exposes `resume` and `exec --json`, so Agent Bridge should persist explicit session IDs rather than rely on "latest session" semantics alone.
- Consensus output must stay public-safe and repo-local so it can act as future project memory for later GSD phases and runtime handoffs.

## Constraints

- **Scope**: Local single-user TUI only - this is a small hello-world validation, not a general orchestration platform.
- **Runtime support**: Codex and Claude Code only in v1 - keep integration deterministic before adding more adapters.
- **Artifact discipline**: Consensus output must land in repo-local markdown - the goal is inspectable project memory, not only terminal output.
- **Safety**: Summary-only workflow - code change coordination is intentionally deferred to v2.
- **Cross-runtime workflow**: Handoff between Codex and Claude should work in the same repository without requiring manual copy/paste of agent responses.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Build v1 as a Python Textual application | Strong fit for a local TUI with background workers and testable screen logic | Pending |
| Keep explicit runtime adapters and a repo-scoped session registry | Native resume semantics differ between Codex and Claude, so stored IDs are safer than "last session" shortcuts | Pending |
| Require a human tie-break on disagreement | Keeps the first release deterministic and auditable | Pending |
| Store final consensus artifacts as markdown in `docs/consensus/` | Makes outcomes reviewable and useful to future sessions | Pending |
| Limit v1 to summary consensus only | Keeps the hello-world scope small enough to validate runtime handoff first | Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `$gsd-transition`):
1. Requirements invalidated? -> Move to Out of Scope with reason
2. Requirements validated? -> Move to Validated with phase reference
3. New requirements emerged? -> Add to Active
4. Decisions to log? -> Add to Key Decisions
5. "What This Is" still accurate? -> Update if drifted

**After each milestone** (via `$gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check - still the right priority?
3. Audit Out of Scope - reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-04-20 after initialization*
