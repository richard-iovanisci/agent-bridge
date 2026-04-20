<!-- GSD:project-start source:PROJECT.md -->
## Project

Agent Bridge is a local TUI utility for coordinating Codex and Claude Code on the same repo-scoped question.

Core value:
- Ask both runtimes the same question and get one signed-off summary without manual copy/paste.

Current v1 boundary:
- Local single-user workflow only
- Codex and Claude Code only
- Written summary consensus only
- Human tie-break required on disagreement
<!-- GSD:project-end -->

<!-- GSD:stack-start source:STACK.md -->
## Technology Stack

- Python 3.12
- Textual 8.2.4 for the app UI
- Pexpect 4.9.0 for PTY and interactive runtime control where needed
- Rich 15.0.0 for markdown, tables, and terminal rendering
- sqlite3 for repo-scoped workspace state

Implementation preference:
- Prefer structured CLI output modes over full-screen terminal scraping
- Keep explicit runtime session references per repo workspace
<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->
## Conventions

Conventions not yet established. Favor typed Python, thin Textual screens, isolated runtime adapters, and repo-local markdown artifacts.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->
## Architecture

Primary boundaries:
- TUI screens for workspace, consensus, tie-break, and history
- Services for consensus, sign-off, artifacts, and health checks
- Runtime adapters for Codex and Claude Code
- Persistence split between sqlite workspace state and `docs/consensus/` markdown artifacts
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->
## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, or `.github/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->
## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `$gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `$gsd-debug` for investigation and bug fixing
- `$gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->

<!-- GSD:profile-start -->
## Developer Profile

> Profile not yet configured. Run `$gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` - do not edit manually.
<!-- GSD:profile-end -->
