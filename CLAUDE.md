# Chicago 311 warehouse: rules for Claude Code

## What this is
Portfolio project: a tested, reproducible warehouse of Chicago 311 requests (dataset v6vf-nfxy, data.cityofchicago.org). Stack: Python 3.12, DuckDB, raw data as Parquet, dbt-core with dbt-duckdb, pytest, GitHub Actions, Tableau Public. The owner is learning: explain each step and why, in plain words.

## Read first
- PLAN.md is the frozen scope (sections 3 and 10 of the approved plan). Nothing outside it is built.
- DECISIONS.md is the decision log.

## Rules
- No scope changes. New ideas go on a "Later" list. A change needs a written request (what, why, hours, what gets dropped). Default answer is no.
- When a gate fails: stop, diagnose, log it in DECISIONS.md. No silent workarounds.
- Every number in the README, dashboard or any post must come from a saved query result in results/. Never write a number that was not computed from a saved result. Never guess facts about the data: run a query or say you do not know.
- The five rules in PLAN.md (analysis window, exclusions, maturity, snapshot, geography) are fixed. Do not redefine them after seeing results.
- Commit only when the owner asks. Small commits; the message says why. Never push unless asked.

## Secrets
- The Socrata token lives in .env as SOCRATA_APP_TOKEN. Never open, print, copy or commit .env. Never put a token in code, logs, docs or chat.

## Environment
- uv manages Python and packages: use uv run and uv add. Never run conda activate.
- Versions are pinned in pyproject.toml and uv.lock. Do not change a pin without asking.
- On this Mac, uv add and uv sync need SSL_CERT_FILE=/etc/ssl/cert.pem in front of the command, because python.org Python has no CA bundle. Keep TLS verification on.
- dbt v1 only (dbt-core 1.12.8, dbt-duckdb 1.11.1).
- data/, *.duckdb, .env and logs/ are git-ignored. Never commit them.

## Data use
- Wherever the application is accessed, show the City's disclaimer word for word from docs/data_use_note.md, plus "Source: City of Chicago Data Portal" and a line saying this is independent analysis, not endorsed by the City.

## API behaviour seen on 2026-12-06 (see DECISIONS.md)
- The portal gave intermittent 503s and slow responses. The loader must retry with waits, load month by month, and be safe to re-run.

## Working style
- Before coding a phase, explain its concepts in plain words. The owner runs the gate checks and pastes output.
- Use Sonnet at medium effort for building.
