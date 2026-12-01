# [ADJUST: nom du projet]

[ADJUST: description du projet en 2 lignes]

## Commands

- [ADJUST] `uv sync` - install dependencies
- [ADJUST] `uv run pytest` - the whole suite
- [ADJUST] `make run` - run the application (once the Makefile exists)

## Rules

- Dependencies are added in [ADJUST: pyproject.toml / package.json]. Do not add one without asking
- Make focused, regular commits and explain your decisions in the commit messages so we can use them as logs
- One branch per issue, never push directly to main (see `_docs/process.md`)

## Documents

- `_docs/process.md` - how work is organized (roles, git workflow, orchestrator)
- `_docs/plan.md` - product specification
- Before writing tests, read `_docs/testing-guidelines.md` (if it exists)
- For anything touching the UI, read `_docs/design-system.md` (if it exists)
