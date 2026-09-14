# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository status

This repository is currently a bare scaffold. It contains only a `README.md`
(a single line: `# Mclovin-Rep`) — there is no source code, no build
configuration, no dependency manifest (e.g. `package.json`, `pyproject.toml`,
`go.mod`), and no test suite yet.

Because of this, there are no build/lint/test commands to document and no
architecture to describe — both will need to be added here once real code
lands in the repository.

## Working in this repository

- When adding the first real code, establish the project's language/framework
  and tooling deliberately, then update this file with the actual commands
  (build, lint, test, run a single test) and a description of the resulting
  architecture.
- Keep this file in sync with the codebase as it grows — update it whenever
  the structure, workflows, or conventions change materially.
