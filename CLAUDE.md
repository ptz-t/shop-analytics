# CLAUDE.md

## Project
E-commerce analytics platform based on the Olist dataset.
Pipeline: dlt -> DuckDB (local) -> dbt -> Data Studio. BigQuery later.

## Commands
- Dependencies: `uv sync`
- Load data: `uv run python ingestion/load_olist.py`
- dbt: `cd transform && uv run dbt build`
- Lint: `uv run ruff check . && uv run ruff format --check .`

## Conventions
- Language: all code, comments, docstrings, docs, commit messages and
  PR descriptions in English.
- Python 3.12; add dependencies only via `uv add`, never via pip.
- dbt layers: staging (1:1 with source, rename and cast only),
  intermediate, marts. Naming: `stg_olist__<table>`.
- Every model has a primary key with `unique` and `not_null` tests.
- SQL in lowercase, one CTE per logical step.
- Commit messages follow Conventional Commits (feat:, fix:, docs:, ci:).

## Boundaries
- Never modify data/raw/ and never commit data except data/sample/.
- Claude only proposes the data model and metric definitions; the author
  decides and records the decision in docs/decisions.md.
- Run lint and `dbt build` before every commit.
- Claude may implement models and code after the author approves the design.
  Claude never edits docs/decisions.md.
- Write SQL that is portable to BigQuery; prefer dbt cross-database macros
  over DuckDB-specific functions.
- Never read, print or commit secrets (.env, .dlt/secrets.toml, service account keys).
- Raw data in data/raw/ is downloaded manually by the author; never download it.


## Status
Paths not yet present (transform/, data/sample/, docs/, ingestion/load_olist.py)
are planned and will be created in later sessions.


## Git
- Never commit directly to main; work on branches (feat/, fix/, ci/, docs/).
- Claude may commit locally but never pushes or opens PRs.
- Conventional Commits types: feat, fix, docs, ci, chore, refactor, test.