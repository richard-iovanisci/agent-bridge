# Stack Research

**Domain:** Local terminal consensus harness for coding agents
**Researched:** 2026-04-20
**Confidence:** HIGH

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| Python | 3.12 | Main implementation language | Strong subprocess, TUI, filesystem, and packaging support with low ceremony for a local tool |
| Textual | 8.2.4 | Primary TUI framework | Purpose-built for modern Python TUIs, supports async work, testing, and structured widgets for side-by-side review flows |
| Pexpect | 4.9.0 | PTY and interactive process control | Reliable way to spawn and manage terminal-native CLIs on POSIX systems when interactive control is needed |

### Supporting Libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| Rich | 15.0.0 | Markdown, tables, and console rendering | Use for transcript formatting, summary previews, and shared renderables outside primary Textual widgets |
| sqlite3 | stdlib | Workspace and session metadata storage | Use when repo-scoped resume state must survive process restarts without inventing a custom file format |
| pathlib / json | stdlib | Repo-local artifact and config handling | Use for deterministic filesystem writes and portable path handling |

### Development Tools

| Tool | Purpose | Notes |
|------|---------|-------|
| uv | Environment and package management | Good fit for a small Python app with pinned dependencies and fast installs |
| pytest | Test runner | Pairs well with Textual tests plus adapter and storage unit tests |
| ruff | Linting and formatting checks | Fast enough to keep iteration tight |
| mypy | Static type checking | Useful once adapter and state-machine boundaries settle |
| tmux | Optional visible session host | Useful as an operator convenience layer, but not the primary integration contract |

## Installation

```bash
# Core
uv add textual==8.2.4 pexpect==4.9.0 rich==15.0.0

# Dev dependencies
uv add --dev pytest ruff mypy
```

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| Textual | prompt_toolkit | Use prompt_toolkit if the app stays extremely simple and widget-heavy layouts never materialize |
| Pexpect | tmux pane scraping | Use tmux only as a convenience shell host; avoid making pane output parsing the main integration layer |
| sqlite3 | ad hoc JSON files | Use JSON only for tiny prototypes that do not need multi-run consistency or queryable history |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| Full-screen buffer scraping as the primary runtime interface | Brittle across CLI updates and hard to test | Structured CLI output where available, with PTY control only where needed |
| Global "resume latest" behavior without stored IDs | Not deterministic enough across multiple repos and sessions | Repo-scoped workspace registry with explicit runtime session references |
| Code-edit orchestration in v1 | Expands surface area far beyond the summary consensus goal | Keep v1 focused on question, tie-break, artifact, and sign-off |

## Stack Patterns by Variant

**If runtime supports structured print mode:**
- Use non-interactive JSON or stream output for consensus turns
- Because it reduces terminal scraping and makes normalization much easier

**If operator wants to inspect native sessions:**
- Keep explicit session IDs and offer a jump-to-resume action
- Because the TUI should broker consensus without taking away native runtime workflows

## Version Compatibility

| Package A | Compatible With | Notes |
|-----------|-----------------|-------|
| Python 3.12 | Textual 8.2.4 | Textual declares Python >=3.9 support, so 3.12 is a safe modern baseline |
| Python 3.12 | Pexpect 4.9.0 | Best fit on POSIX systems where PTY support exists |
| Textual 8.2.4 | Rich 15.0.0 | Textual builds on Rich concepts, and the pairing is straightforward in current releases |

## Sources

- Local CLI inspection (`codex --help`, `codex resume --help`, `codex exec --help`) - verified current Codex session and structured-output surfaces
- Local CLI inspection (`claude --help`, `claude -p --help`) - verified current Claude Code resume and print-mode surfaces
- https://textual.textualize.io/guide/workers/ - verified worker model and thread-safety guidance
- https://pypi.org/project/textual/ - verified current Textual release and Python support
- https://pypi.org/project/pexpect/ - verified current Pexpect release and POSIX constraints
- https://pypi.org/project/rich/ - verified current Rich release

---
*Stack research for: local terminal consensus harness*
*Researched: 2026-04-20*
