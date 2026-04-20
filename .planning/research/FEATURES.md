# Feature Research

**Domain:** Local terminal consensus harness for coding agents
**Researched:** 2026-04-20
**Confidence:** HIGH

## Feature Landscape

### Table Stakes (Users Expect These)

Features users assume exist. Missing these means the tool does not solve the manual copy/paste problem.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Repo selection and workspace resume | The operator needs to anchor work to one repository | LOW | Must support starting new or reopening latest workspace for a repo |
| Dual runtime launch or resume | The whole point is coordinating two agents | MEDIUM | Codex and Claude need separate adapter behavior |
| Shared question dispatch | Both runtimes must see the same ask | MEDIUM | Prompt normalization matters for fair comparison |
| Side-by-side response review | The operator needs to compare outputs quickly | MEDIUM | Core TUI screen for the product |
| Human tie-break on disagreement | V1 intentionally keeps the user in control | MEDIUM | Must persist the choice, not only display it |
| Repo-local markdown summary | The result has to survive beyond the terminal session | LOW | Best surfaced in a visible repo path such as `docs/consensus/` |
| Dual sign-off before completion | The artifact is only trustworthy if both runtimes approve it | HIGH | Requires a clear definition of what counts as approval |

### Differentiators (Competitive Advantage)

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Explicit repo-scoped session registry | Makes cross-runtime resume deterministic despite differing CLI semantics | MEDIUM | Strong differentiator over relying on global "last session" behavior |
| One-key jump back into native runtime sessions | Lets the operator inspect or continue outside the broker | MEDIUM | Keep optional in UI but grounded in stored session IDs |
| Signed summary audit trail | Turns each consensus cycle into reusable project memory | LOW | Useful for future GSD planning and runtime handoff |

### Anti-Features (Commonly Requested, Often Problematic)

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|-----------------|-------------|
| Code change brokering in v1 | Feels like the "real" automation win | Blows up safety, diff handling, and approval surface area too early | Keep v1 to written summaries only |
| Third judge agent | Seems like a neat path to automatic consensus | Adds more ambiguity before the base workflow is proven | Use a human tie-break first |
| Full runtime abstraction layer for many providers | Feels future-proof | Slows the first release and hides Codex/Claude specifics that matter now | Build two adapters cleanly, then generalize later |

## Feature Dependencies

```text
Repo selection
    -> workspace registry
        -> runtime launch or resume
            -> shared question dispatch
                -> response comparison
                    -> tie-break
                        -> summary draft
                            -> dual sign-off
                                -> history view
```

### Dependency Notes

- **Workspace registry requires repo selection:** the app cannot offer deterministic resume until a repository is chosen.
- **Runtime launch or resume requires workspace registry:** stored runtime session references are the safest way to reconnect.
- **Tie-break requires response comparison:** the human should only be interrupted when the app can show a concrete disagreement.
- **Dual sign-off requires summary draft:** both runtimes need a stable artifact to approve, not transient UI text.

## MVP Definition

### Launch With (v1)

- [ ] Repo-scoped workspace creation and resume - essential for reliable handoff
- [ ] Codex and Claude runtime adapters - the product is not valid without both
- [ ] Side-by-side comparison screen - core operator workflow
- [ ] Human tie-break flow - v1 control point
- [ ] Markdown summary doc creation - persistent output
- [ ] Dual runtime sign-off - definition of done for a consensus cycle

### Add After Validation (v1.x)

- [ ] Jump back into native runtime resume from the TUI - add after core broker loop is stable
- [ ] Better disagreement highlighting or diff views - add once basic comparison is proven

### Future Consideration (v2+)

- [ ] Code change brokering - defer until summary-only workflow is solid
- [ ] Third judge or revise-toward-consensus agent - defer until human tie-break pain is understood
- [ ] Additional runtime adapters - defer until Codex plus Claude usage is smooth
- [ ] Distributed or Kubernetes execution - defer until local orchestration is battle-tested

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Repo-scoped workspace resume | HIGH | LOW | P1 |
| Codex adapter | HIGH | MEDIUM | P1 |
| Claude adapter | HIGH | MEDIUM | P1 |
| Shared question dispatch | HIGH | MEDIUM | P1 |
| Side-by-side review | HIGH | MEDIUM | P1 |
| Human tie-break | HIGH | MEDIUM | P1 |
| Summary doc write | HIGH | LOW | P1 |
| Dual sign-off | HIGH | HIGH | P1 |
| Native session jump-back | MEDIUM | MEDIUM | P2 |
| Rich disagreement diffs | MEDIUM | MEDIUM | P2 |
| Third judge agent | LOW | HIGH | P3 |

## Competitor Feature Analysis

| Feature | Competitor A | Competitor B | Our Approach |
|---------|--------------|--------------|--------------|
| Resume semantics | Codex supports `resume` and explicit session IDs, but "last" behavior is not enough on its own | Claude Code supports repo-aware `--continue` plus `--resume` by session ID | Persist explicit session references per repo and do not trust implicit global state |
| Structured question mode | Codex supports non-interactive `exec --json` | Claude Code supports `-p` with `json` and `stream-json` output | Normalize both into a shared response model for comparison and sign-off |
| Native session access | Each runtime has its own CLI entrypoints | Each runtime has its own resume flow | Keep the broker opinionated while preserving a route back to native sessions |

## Sources

- Local CLI help for Codex and Claude Code
- https://docs.anthropic.com/s/claude-code-sdk
- https://textual.textualize.io/guide/workers/

---
*Feature research for: local terminal consensus harness*
*Researched: 2026-04-20*
