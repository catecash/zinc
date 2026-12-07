# Developer best practices: catecash-zinc

Read [Catecash developer best practices](https://github.com/catecash/.github/blob/main/docs/DEVELOPER_BEST_PRACTICES.md) first. Ask the coding agent for the full task list, review and split vague tasks into atomic leaves, and execute the approved dependency tree. For any build or test, instruct the agent to start it without active monitoring. The developer will prompt a result check; that check reports only passed, failed, or still running and triggers no follow-up action.

## Project checks

`npm test`

## Review and release

Keep normative wire rules and reference implementation aligned. Add vectors for malformed memos and size limits.

## Naming

Follow [CONTRIBUTING.md](CONTRIBUTING.md) for specification and library changes. Use `camelCase` for JavaScript values and functions, `PascalCase` for classes, and the local filename pattern in `src/`, `bin/`, and `test/`. Keep normative field names and casing exact.

Use the shared [repository naming conventions](https://github.com/catecash/.github/blob/main/docs/REPOSITORY_NAMING.md). The shared naming document will be expanded as new conventions are defined. Read local `AGENTS.md` and `CONTRIBUTING.md` when present before editing.
