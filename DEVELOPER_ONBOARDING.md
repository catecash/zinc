# Developer onboarding: catecash-zinc

## Start here

This repository contains the zinc specification and javascript reference library. Start with [README](README.md) for the current behavior and operating instructions. Read any local `AGENTS.md`, `CONTRIBUTING.md`, `CODEX.md`, and security guidance before changing code. This workspace contains independent Git repositories; run Git commands inside this repository.

Run `npm ci`; read [CONTRIBUTING.md](CONTRIBUTING.md) before editing the standard in `spec/` or library in `src/`.

## Shared development workflow

Follow the [Catecash development workflow](https://github.com/catecash/.github/blob/main/docs/DEVELOPMENT_WORKFLOW.md) for project item selection, solution and step planning, parallel work, verification, pushes, and status updates. Apply the repository-specific checks and release instructions below.

## Local verification

`npm test`

## Naming conventions

Follow [CONTRIBUTING.md](CONTRIBUTING.md) for specification and library changes. Use `camelCase` for JavaScript values and functions, `PascalCase` for classes, and the local filename pattern in `src/`, `bin/`, and `test/`. Keep normative field names and casing exact.

## Review and release

Keep normative wire rules and reference implementation aligned. Add vectors for malformed memos and size limits.
