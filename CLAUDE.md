# CLAUDE.md

This file provides guidance to AI assistants (Claude Code and similar tools) working in this repository.

## Repository Overview

**Name**: llm-try  
**Purpose**: Experimental repository for trying out LLM-related workflows and tooling.  
**Current state**: Early-stage / starter — only a README exists; no source code has been written yet.  
**Owner**: janvrot  
**Remote**: `janvrot/llm-try` on GitHub

## Repository Structure

```
llm-try/
├── README.md       # Project title only
└── CLAUDE.md       # This file
```

No source code, dependencies, tests, or configuration files exist yet. This file will need to be updated as the project grows.

## Git Workflow

### Branches

- `main` — stable, production-ready branch; do not push directly without review
- `claude/<description>-<id>` — Claude Code automation branches (e.g. `claude/add-claude-documentation-kt6Z7`)

### Development conventions

- All feature work goes on a dedicated branch, never directly on `main`
- Branch names should be kebab-case and descriptive
- Always push with `-u` to set the upstream: `git push -u origin <branch-name>`
- Commit messages should be concise, imperative mood (e.g. "Add OpenAI client wrapper")
- Do not force-push to `main`

### Commit style

```
<short imperative summary under 72 chars>

<optional body explaining why, not what>
```

## Development Principles

Since the project has not started yet, these are the guiding conventions to apply when code is added:

- Keep the codebase minimal — add only what is needed for the current task
- Prefer small, focused files over large monolithic ones
- Avoid premature abstractions; three similar lines of code is better than a premature helper
- Do not add error handling or validation for scenarios that cannot actually occur
- Do not create new files unless absolutely necessary; prefer editing existing ones
- Never add docstrings, comments, or type annotations to code you didn't change

## AI Assistant Guidelines

When working in this repository as an AI assistant:

1. **Read before editing** — always read a file before modifying it
2. **Match the existing style** — if/when code exists, follow its conventions exactly
3. **Stay in scope** — implement only what was asked; do not add unrequested features or refactors
4. **Prefer targeted changes** — edit specific lines rather than rewriting whole files
5. **Commit clearly** — write commit messages that explain *why*, not just *what*
6. **Push to the right branch** — use the `claude/<description>-<id>` branch for Claude Code sessions; never push to `main` without explicit instruction
7. **Do not create PRs** unless the user explicitly requests one

## Adding a Tech Stack

When a language/framework is chosen, update this file with:

- Language and version
- Package manager and install command
- How to run the project locally
- How to run tests
- Linting/formatting commands
- Environment variable requirements (with a `.env.example`)

## Notes for Future Updates

- Update the `Repository Structure` section whenever new top-level directories are created
- Add a `Testing` section once a test framework is introduced
- Add a `CI/CD` section once GitHub Actions or similar is configured
