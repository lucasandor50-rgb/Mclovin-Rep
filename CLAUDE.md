# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Repository Overview

**Mclovin-Rep** is a new, empty repository currently in its initial setup phase. No application code, frameworks, or dependencies have been added yet. This document will be updated as the project evolves.

- **Repository**: lucasandor50-rgb/Mclovin-Rep
- **Default branch**: `master`
- **Remote**: GitHub (proxied)

## Current State

The repository contains only:
- `README.md` — minimal project header
- `CLAUDE.md` — this file

No language, framework, package manager, or project structure has been established.

## Development Workflow

### Branching

- Development happens on feature branches prefixed with `claude/` for AI-assisted work
- Merge feature branches into `master` via pull requests
- Branch naming: `claude/<short-description>-<session-id>` for AI sessions

### Git Commits

- Write clear, imperative commit messages (e.g., "Add authentication module", not "Added auth")
- Keep commits focused and atomic — one logical change per commit
- Never commit secrets, credentials, or sensitive data

### Git Push

- Always push with tracking: `git push -u origin <branch-name>`
- Never force-push to `master`

## Conventions for AI Assistants

### Before Making Changes

1. Read and understand existing files before modifying them
2. Understand the project structure before adding new files
3. Prefer editing existing files over creating new ones
4. Avoid over-engineering — implement only what is asked

### Code Quality

- Keep solutions simple and focused on the task at hand
- Do not add unnecessary abstractions, helpers, or utilities
- Do not add error handling for scenarios that cannot occur
- Do not add docstrings, comments, or type annotations to unchanged code

### Security

- Never introduce command injection, XSS, SQL injection, or other OWASP Top 10 vulnerabilities
- Validate input at system boundaries (user input, external APIs) only
- Never commit `.env` files or files containing credentials

### File Management

- Do not create documentation files (`.md`) unless explicitly requested
- Do not create configuration stubs or boilerplate without a clear purpose
- Remove unused code entirely rather than commenting it out

## Future Setup

When the project stack is decided, update this file with:

- **Language & runtime** — e.g., Node.js 20, Python 3.12, Go 1.22
- **Framework** — e.g., Express, FastAPI, Gin
- **Package manager** — e.g., npm, pip, cargo
- **Install command** — e.g., `npm install`
- **Run command** — e.g., `npm start`
- **Test command** — e.g., `npm test`
- **Build command** — e.g., `npm run build`
- **Lint/format** — e.g., `npm run lint`
- **Environment variables** — list of required `.env` keys
- **Directory structure** — description of `src/`, `tests/`, etc.
