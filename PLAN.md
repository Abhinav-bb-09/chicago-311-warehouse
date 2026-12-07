# PLAN.md – Project 1 scope (frozen)

Sections 3 and 10 of the approved build plan, copied unchanged in content on 2026-12-06. This is the scope. Anything not here is not built. New ideas go on a "Later" list and need a written change request (what, why, hours, what gets dropped).

## Section 3 – Frozen scope: four questions, five rules, a non-goals list

The project answers exactly four questions. Each has a written definition now, so no number can be redefined after we see it.

**Who the answers are for.** Every question is asked for one reader: an operations manager in a city service department deciding where to put attention next month. Q1 says which request types are slow, Q2 where, Q3 how much work is coming, and Q4 whether the data can be trusted for that decision. The Phase 8 memo ends with three to five recommendations, each tied to one number in `results/` with its interval and one caveat. A recommendation that no number supports is not written.

| # | Question | Exact definition | Output | Limit we state in public |
|---|---|---|---|---|
| Q1 | How long does each request type take to close? | For the 15 most common request types, by creation year: the share closed within 7 days, the share closed within 30 days, and the median and 90th-percentile days to close among closed requests. | One table and one dashboard page | Medians among closed requests look faster than reality, because slow requests are still open. The share-closed numbers fix this. |
| Q2 | Where is it slower? | Within each of the top 15 types, the share closed within 30 days in each area compared with the citywide share for that type. Areas with fewer than 500 requests of that type are not shown. Each share carries a 95% Wilson confidence interval. | A ranked gap table and a map-free dashboard page | Descriptive only. We make no claim about why a gap exists. |
| Q3 | Can weekly demand be forecast? | Weekly request counts: citywide total plus the top 5 types. A rolling backtest forecasts 1 to 8 weeks ahead from every week since the start of 2025, using only earlier data. Error is measured as WAPE (total absolute error divided by total actual). | A results table with the model against two baselines, including how many backtest weeks it beats each one | A model that loses to the baselines is reported as losing. |
| Q4 | How far can we trust the data? | A scorecard of nine checks: row-count match to the source, key uniqueness, closed-before-created timestamps, status and closed-date mismatches, missing area, duplicate share, legacy-record share, information-only-call share, and how often old records change on a re-pull. | A scorecard table and a dashboard page | Every failure is listed, not hidden. |

**The five rules**

1. **Analysis window.** Requests created from 2019-01-01 up to the snapshot date. 2018 is a partial year, so it is loaded but not analysed.
2. **Exclusions.** Rows flagged as duplicates, rows flagged as legacy records, and "311 INFORMATION ONLY CALL" rows are kept in the warehouse but excluded from Q1 to Q3. The counts excluded are reported.
3. **Maturity.** Share-closed numbers use only requests created at least 60 days before the snapshot date, so recent requests are not counted as slow just because they are young.
4. **Snapshot.** All published numbers carry one named snapshot date, with the query results saved in the repo. The live dashboard shows its own "data as of" date.
5. **Geography decision rule, set now.** Q2 uses community area if at least 95% of analysed rows have one. If not, it uses ward. I recall that Chicago's ward map was redrawn in 2023 but have not verified it, so if we use ward we compare only requests created since the new map took effect. Phase 1 profiling applies this rule. We do not choose by looking at results.

**Non-goals.** No maps or GIS, no census or income join, no claims about discrimination, no text or LLM analysis, no streaming, no Snowflake, Databricks or Spark, no public API, and no model other than the one forecast in Q3. These go on the "Later" list.

## Section 10 – Phases 1 to 8, gates, acceptance criteria and budget

The build is nine phases (0 to 8), about 57 focused hours by my estimate, and each phase ends at a gate that must pass before the next one starts. The resume-ready cut is Phases 0 to 5, about 37 hours.

| Phase | We build | You learn | Gate: must pass to continue | Est. hours |
|---|---|---|---|---|
| 0 | Mac setup, Git, GitHub repo, first API call | Terminal, Git, GitHub | G0 in section 9 | 3 |
| 1 | Pull script that writes one Parquet file per creation month, with retries and a manifest, plus a profile of the raw data. pytest covers the pull code | API, pagination, rate limits, ELT, Parquet, idempotence | Every month's row count equals the API's count for that month. Reloading one month gives the same row count and the same set of `SR_NUMBER`s. Null rates and `SR_NUMBER` uniqueness are recorded | 8 |
| 2 | dbt sources and `stg_service_requests`: typed columns, latest version of each request, flags | Staging, primary keys, data tests | Structural tests (unique key, no missing created date) pass with no exceptions. Data-reality tests (closed before created, status and closed-date mismatches) run as warnings with their counts saved | 6 |
| 3 | Star schema: `fct_service_request` plus request-type, date, area, department and status dimensions, and the analysis marts | Grain, star schema, lineage | Fact rows equal distinct staging keys. Every foreign key finds its dimension row. A raw-to-staging-to-fact reconciliation file is saved | 8 |
| 4 | Incremental fact model, daily workflow, CI on a synthetic fixture, source-freshness test | Incremental loads, watermark and lookback, CI, secrets | Replaying a slice week by week equals a full rebuild. A second run changes nothing. CI is green. A manual run of the daily workflow passes against the live API | 6 |
| 5 | Q1, Q2 and Q4 as SQL, results saved with the snapshot date | Censoring, percentiles, window functions, confidence intervals | Five requests hand-checked against raw data. Each headline share reproduced by a second, independent query. Every result file traces to a query file | 6 |
| 6 | Q3 forecast: weekly series, direct models for 1 to 8 weeks ahead, rolling backtest | Backtests, leakage, baselines, WAPE | A leakage test passes. Model and both baselines are scored at every horizon. The honest verdict is written down, with the number of backtest weeks the model beat each baseline at each horizon | 6 |
| 7 | Five-page Tableau Public dashboard from small CSV extracts: a front page with three headline findings, then one page per question | BI dashboards, filters, attribution | The front page shows three headline findings, each with a plain-English caption. Five dashboard values match saved results. "Data as of" and the City attribution show on every page | 7 |
| 8 | README, architecture diagram, one-page decision memo, posts, interview Q&A | Explaining your work, writing for a decision-maker | A fresh clone rebuilds from the fixture and from one real month by following the README alone. Every number in the memo traces to a file in results/ | 7 |

**The daily workflow, stated plainly.** A GitHub runner starts empty and is deleted after each run, so it cannot hold your 13.8M-row warehouse. The daily workflow pulls the last 7 days of changed requests, runs the incremental build and tests on that slice, checks freshness, and commits a small run summary. Your full warehouse lives on your Mac. You rebuild the dashboard extracts there, which is a manual step. So the claims we may make are "a scheduled job validates the incremental pipeline against the live API every day", and nothing about a daily-refreshed dashboard. We say "runs daily" only after seven consecutive scheduled runs show green. Whether GitHub pauses scheduled workflows in quiet public repos is not verified, and Phase 4 checks it in GitHub's docs.

**Acceptance criteria.** Each is a measured fact, recorded in `results/` with its query or script.

| # | Criterion | Phase |
|---|---|---|
| A1 | Rows loaded equal the API's row count at pull time, per month and in total; any difference from requests created during the pull is listed | 1 |
| A2 | `SR_NUMBER` is unique after keeping the latest version of each request; raw duplicate versions are counted | 2 |
| A3 | Loading any month twice gives identical row counts and key sets | 1 |
| A4 | A week-by-week incremental replay equals a full rebuild in row count and a hash of all columns | 4 |
| A5 | The dbt suite's total test count is stated; structural tests 100% pass; every warning is listed with its count | 2 |
| A6 | CI is green on the fixture and the badge shows in the README | 4 |
| A7 | The daily workflow passes a manual run; "runs daily" is claimed only after 7 consecutive scheduled green runs | 4 |
| A8 | Q1 table is complete for 15 types by year, with exclusion counts | 5 |
| A9 | Q2 gap table has intervals and obeys the 500-request minimum | 5 |
| A10 | Q3 scores the model and both baselines at horizons 1 to 8; the verdict is stated whichever way it falls, with the number of backtest weeks the model beat each baseline at each horizon | 6 |
| A11 | The Q4 scorecard shows all nine checks with their values | 5 |
| A12 | Five mart values and five dashboard values are verified by hand | 5, 7 |
| A13 | A fresh clone rebuilds from the README alone | 8 |
| A14 | The decision memo has three to five recommendations. Each gives the finding with its number and interval, the action, and one caveat. Every number traces to a file in results/, and no sentence claims a cause for an area gap | 8 |
| A15 | The dashboard's front page shows three headline findings with plain-English captions, the snapshot date and the City's disclaimer, and the findings match the memo | 7 |

**Time and token budget.** The 57 hours is my estimate, not a measurement: roughly 3 to 4 weeks at 2 to 3 hours a day. Token use cannot be predicted reliably. Claude Code's docs give an average of about $13 per developer per active day on API billing, and on a Pro or Max plan usage counts against the same five-hour and weekly limits as chat. Run `/usage` after Phase 1 and we will extrapolate from your real number. Use Sonnet at medium effort for building, the `opusplan` alias for planning steps, and a larger model only for a bug that Sonnet cannot fix.

**The ritual for every phase.**

1. Before coding, I explain the phase's concepts in plain words and you say them back in your own words.
2. Claude Code builds in small commits, each with a message saying why.
3. You run the gate checks yourself and paste the output to me.
4. We write the phase's result and any surprise into `DECISIONS.md` before starting the next phase.
