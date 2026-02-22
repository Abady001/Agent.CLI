# CLAUDE.md — Agent.CLI

This file provides context, conventions, and workflow guidance for AI assistants (Claude and others) working in this repository.

---

## Project Overview

**Agent.CLI** is a command-line interface for interacting with AI agents. The project is currently in its initial setup phase — the repository has been initialized but no source code exists yet.

Use this file as the authoritative reference for decisions about structure, tooling, and conventions as the project grows.

---

## Repository Status

| Item | Status |
|------|--------|
| Source code | Not yet added |
| Tests | Not yet added |
| CI/CD | Not yet configured |
| Documentation | This file (initial) |

This document will be updated as the codebase evolves.

---

## Expected Project Structure

Once development begins, the repository should follow this layout (adjust as needed once stack decisions are finalized):

```
Agent.CLI/
├── CLAUDE.md               # This file
├── README.md               # User-facing documentation
├── package.json            # Project manifest (if Node.js/TypeScript)
├── tsconfig.json           # TypeScript config (if applicable)
├── .eslintrc.json          # Linting rules
├── .prettierrc             # Formatting rules
├── .gitignore
├── src/
│   ├── index.ts            # Main entry point / CLI entrypoint
│   ├── commands/           # Individual CLI commands
│   ├── agents/             # Agent logic and orchestration
│   ├── config/             # Configuration loading and defaults
│   └── utils/              # Shared utilities
├── tests/
│   ├── unit/               # Unit tests
│   └── integration/        # Integration tests
└── .github/
    └── workflows/          # CI/CD pipelines
```

---

## Development Setup

### Prerequisites

Confirm the stack with the project owner before installing. Likely candidates:

- **Node.js** >= 18 (LTS) with **TypeScript** — common for CLI tools
- **Python** >= 3.10 — alternative if a Python CLI framework (e.g., Typer, Click) is chosen

### Initial Setup (Node.js / TypeScript assumed)

```bash
npm install          # Install dependencies
npm run build        # Compile TypeScript
npm run dev          # Run in development/watch mode
npm test             # Run test suite
npm run lint         # Check code style
npm run format       # Auto-format with Prettier
```

> Update this section with actual commands once `package.json` is defined.

---

## Git Workflow

### Branching Convention

| Branch prefix | Purpose |
|---------------|---------|
| `main` | Stable, production-ready code |
| `claude/` | AI-assistant working branches |
| `feature/` | Human-authored feature work |
| `fix/` | Bug fixes |
| `chore/` | Maintenance, dependency updates |

**Current working branch:** `claude/add-claude-documentation-mSA8h`

AI assistants must **never push directly to `main`**. All changes go through feature/claude branches and pull requests.

### Commit Message Format

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short description>

[optional body]
```

**Types:** `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `ci`

**Examples:**

```
feat(cli): add --verbose flag to agent run command
fix(config): handle missing API key with clear error message
docs: add CLAUDE.md with project conventions
```

Keep the subject line under 72 characters.

### Pull Request Process

1. Push your branch: `git push -u origin <branch-name>`
2. Open a PR against `main`
3. Ensure CI passes before requesting review
4. Squash-merge preferred to keep history clean

---

## Code Conventions

### General

- **Clarity over cleverness** — write code that is easy to read and reason about
- **No magic globals** — pass configuration explicitly through function arguments or dependency injection
- **Fail loudly at startup** — validate all required config/env vars on boot, not at runtime
- **Error messages must be actionable** — include what failed and how to fix it

### TypeScript (if applicable)

- Enable `strict: true` in `tsconfig.json`
- Prefer `interface` over `type` for object shapes
- No `any` — use `unknown` and narrow with type guards
- Export types explicitly; do not rely on inferred exports for public APIs

### CLI Design

- Commands use **kebab-case**: `agent run`, `agent config set`
- Flags use **kebab-case** with `--` prefix: `--output-format`, `--dry-run`
- Short flags (`-v`, `-o`) only for the most common options
- Always support `--help` and `--version`
- Exit codes: `0` = success, `1` = general error, `2` = misuse/bad arguments

### File Naming

| Context | Convention |
|---------|------------|
| TypeScript source | `camelCase.ts` |
| Test files | `<module>.test.ts` |
| CLI command files | `kebab-case.ts` |
| Config files | `kebab-case.json` / `.rc` |

---

## Testing

### Philosophy

- Unit test pure functions and business logic
- Integration tests for CLI command end-to-end behavior
- Do not mock what you can test for real with reasonable effort

### Running Tests

```bash
npm test                  # All tests
npm test -- --watch       # Watch mode during development
npm test -- --coverage    # Generate coverage report
```

Maintain test coverage above **80%** for `src/` files. Update this threshold in CI once a baseline is established.

---

## Environment Variables

Document all required and optional environment variables here as they are introduced. Format:

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `ANTHROPIC_API_KEY` | Yes | — | API key for Claude (Anthropic) |
| `LOG_LEVEL` | No | `info` | Logging verbosity (`debug`, `info`, `warn`, `error`) |

> Add new variables to this table in the same PR that introduces them.

---

## AI Assistant Guidelines

When an AI assistant (Claude or similar) works in this repository:

1. **Read this file first** before making any changes
2. **Do not assume the stack** — check `package.json`, `pyproject.toml`, or equivalent before writing code
3. **Follow existing patterns** — match the style of files already present; do not introduce new conventions unilaterally
4. **Keep changes focused** — one concern per commit; avoid large, mixed-purpose diffs
5. **Update documentation** — if you add a command, flag, or env var, update `README.md` and this file
6. **Run tests before committing** — never commit code that breaks the test suite
7. **Ask before refactoring** — do not restructure existing code unless explicitly requested
8. **Branch naming** — AI branches must follow the `claude/<short-description>-<session-id>` format

---

## Key Files to Read Before Modifying

As the project grows, maintain this list:

| File | Why it matters |
|------|---------------|
| `src/index.ts` | CLI entrypoint — understand command registration before adding commands |
| `src/config/` | Config schema — changes here affect every command |
| `CLAUDE.md` | This file — update whenever conventions change |

---

## Changelog

| Date | Author | Change |
|------|--------|--------|
| 2026-02-22 | Claude (AI) | Initial CLAUDE.md created for empty repository |
