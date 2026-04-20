# Pitfalls Research

**Domain:** Local terminal consensus harness for coding agents
**Researched:** 2026-04-20
**Confidence:** HIGH

## Critical Pitfalls

### Pitfall 1: Implicit "latest session" resume

**What goes wrong:**
The app resumes the wrong agent session because it trusted a runtime's global "last session" behavior instead of repo-specific state.

**Why it happens:**
Resume UX differs between runtimes and can be broader than one repository.

**How to avoid:**
Persist explicit runtime session identifiers per repo workspace and only fall back to implicit resume when there is no better signal.

**Warning signs:**
The resumed context references another repository, another task, or stale prompt history.

**Phase to address:**
Phase 1 and Phase 2

---

### Pitfall 2: PTY scraping as the main contract

**What goes wrong:**
A runtime update changes screen layout, and the broker stops understanding what happened.

**Why it happens:**
Terminal UIs are optimized for humans, not machines.

**How to avoid:**
Use structured CLI output where available, and limit PTY handling to launching, viewing, or narrow control operations.

**Warning signs:**
Parser rules mention color codes, cursor movement, or exact screen positions.

**Phase to address:**
Phase 2 and Phase 3

---

### Pitfall 3: Frozen or laggy TUI during runtime calls

**What goes wrong:**
The app blocks while waiting for runtime output, making the interface feel broken.

**Why it happens:**
Subprocess and PTY reads are easy to perform on the main UI thread by accident.

**How to avoid:**
Run runtime calls in Textual workers and update widgets from the main thread only.

**Warning signs:**
Typing stalls, keypresses lag, or the screen stops repainting during runtime activity.

**Phase to address:**
Phase 3

---

### Pitfall 4: Ambiguous sign-off semantics

**What goes wrong:**
The app says both runtimes approved a summary, but there is no clear record of what they approved or how approval was detected.

**Why it happens:**
Approval is treated as a vague status instead of a concrete artifact-linked result.

**How to avoid:**
Define sign-off as an explicit runtime response against a specific draft path and store that response with the artifact metadata.

**Warning signs:**
Statuses like "approved" appear in memory only, with no linked prompt, response, or artifact revision.

**Phase to address:**
Phase 4 and Phase 5

---

### Pitfall 5: Summary artifacts drift from the actual decision

**What goes wrong:**
The saved markdown file no longer reflects the human tie-break or the version both runtimes signed off on.

**Why it happens:**
Draft generation, tie-break notes, and final file writes are handled in different ad hoc places.

**How to avoid:**
Use one artifact service that owns draft creation, revision, final write, and artifact metadata.

**Warning signs:**
Different screens show different draft text, or the saved file lacks tie-break context.

**Phase to address:**
Phase 4 and Phase 5

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Store workspace state in unversioned loose JSON files | Faster initial coding | Resume bugs and brittle migrations | Only for a throwaway spike, not for v1 |
| Mix adapter logic into Textual screens | Feels quick while building UI | Hard-to-test state and regressions | Never |
| Treat sign-off as a boolean flag only | Minimal schema | No audit trail and hard-to-debug disagreements | Never |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| Codex resume | Assume `--last` is always the right repo session | Prefer stored session IDs and repo workspace mapping |
| Claude continue | Assume current directory state alone is enough for every recovery path | Keep stored session references as a stronger recovery path |
| Pexpect | Forget it is POSIX-first | Keep local v1 expectations on Unix-like systems and document the constraint |

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Blocking subprocess reads on UI thread | Frozen TUI, delayed input | Use Textual workers and message-based updates | Immediately under normal use |
| Re-reading full transcript history every cycle | Slow compare and sign-off screens | Persist structured summaries and targeted metadata | After a modest number of runs |
| Excessive markdown rewrites during draft editing | Flicker and accidental data loss | Draft in memory, write once per stable state transition | As soon as sign-off loops appear |

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Writing secrets or host-specific details into consensus docs | Leaks sensitive local context into repo history | Keep artifacts public-safe and redact by default |
| Storing auth tokens in workspace metadata | Credential exposure | Store only runtime session references and repo metadata |
| Letting v1 trigger arbitrary code edits during consensus | Expands blast radius and approval risk | Keep v1 summary-only |

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| Unclear ownership of each response | Operator cannot compare confidently | Label runtime output clearly and keep prompts identical |
| Hidden disagreement detection | User misses why the app paused | Show concrete difference summary before asking for tie-break |
| No persistent history view | Operator cannot reuse prior decisions | Keep summary docs visible and browseable in-app |

## "Looks Done But Isn't" Checklist

- [ ] **Workspace resume:** Often missing explicit repo-to-session mapping - verify a repo can be reopened deterministically
- [ ] **Consensus screen:** Often missing runtime metadata - verify each answer shows source runtime and session reference
- [ ] **Tie-break flow:** Often missing persisted operator notes - verify the saved artifact records the decision
- [ ] **Sign-off:** Often missing artifact linkage - verify both approvals point to one exact draft

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| Wrong session resumed | MEDIUM | Stop the run, select the right repo workspace, refresh stored session references |
| Structured output unavailable | LOW | Fall back to a narrower PTY path and log the degraded mode clearly |
| Draft and sign-off mismatch | HIGH | Regenerate the draft, invalidate previous approvals, and re-run sign-off against the new artifact |

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| Implicit "latest session" resume | Phase 1-2 | Resume uses stored workspace session references |
| PTY scraping as the main contract | Phase 2-3 | Runtime adapters prefer structured modes and tests cover degraded paths |
| Frozen or laggy TUI | Phase 3 | Runtime calls execute in workers without locking the interface |
| Ambiguous sign-off semantics | Phase 5 | Artifact metadata links both approvals to one draft |
| Summary artifacts drift | Phase 4-5 | Final markdown matches tie-break notes and approval record |

## Sources

- Local CLI inspection for Codex and Claude Code
- https://textual.textualize.io/guide/workers/
- https://pypi.org/project/pexpect/

---
*Pitfalls research for: local terminal consensus harness*
*Researched: 2026-04-20*
