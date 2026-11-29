# Rubric: unit testing (agent-services)

Owns how tests are run, what they exercise, and how they are named. Command
ids: `playbooks/review-agent-services/commands.md`.

## Running tests

When asked to run or verify tests, run `make test` from `agent-services/`
(ruff check, ruff format --check, ty check, full pytest). Narrower commands only
when the user explicitly asks (`CMD-TEST-01`).

## What to test

- Exercise the public API / higher-level happy path. Do not call private methods
  from tests; if needed, use a package-visible helper with a clear comment, not
  `_private` reach-ins (`CMD-TEST-02`).
- Prefer one meaningful path plus real edges over parameterized matrices of
  unlikely product combinations (`CMD-TEST-03`).
- Skip pure Pydantic-default asserts and constant==constant tests
  (`CMD-TEST-05`).

## Naming

Use short behaviour labels, **maximum 7 words**, matching the file’s existing
`test_` / `should_` prefix style (`CMD-TEST-04`).
