# Decision Log

## 2026-12-06 — Gate G0 check 6: API count queries unreliable

**Dataset:** `v6vf-nfxy` at `data.cityofchicago.org/resource/v6vf-nfxy.json`

### Observations

- Fetch of 2 records with app token: HTTP 200, expected fields returned.
- Count of all rows with token: hung, was stopped with Ctrl+C; a retry returned HTTP 503 in 0.25s; a third try got no response in 120s (curl HTTP 000).
- Count since 2026-11-01 with token: HTTP 503 in 0.29s.
- Fetch of 1 record with token: HTTP 200 in 8.08s once, then HTTP 503 in 0.35s later.
- Count since 2026-12-05:
  - With token: HTTP 503 in 0.21s.
  - Without token: HTTP 200 in 7.42s, count 7271.
- Alternating test, same one-day count, 3 rounds:

  | Round | With token     | Without token  |
  |-------|----------------|----------------|
  | 1     | 200 in 18.6s   | 200 in 11.7s   |
  | 2     | 503 in 0.28s   | 200 in 18.2s   |
  | 3     | 200 in 3.8s    | 200 in 2.6s    |

- Across all one-day-count tests: with token 2 of 4 succeeded; without token 4 of 4 succeeded. Sample too small to name a cause.

### Status

G0 check 6 (full count near 13.8 million) is **OPEN** because no full-dataset count has succeeded yet. Nothing in the plan is changed.

### Next action

Retry the full count on 2026-12-07 at several times of day.

### Note for Phase 1

The loader must retry on 503 with waits, load month by month, and be safe to re-run.

## 2026-12-06 (late) — Addendum: more API results, and docs/source_columns.txt

### Observations
- Metadata endpoint (api/views/v6vf-nfxy.json), no token: HTTP 200 in 0.37s and in 0.36s (two calls).
- Fetch of 1 record, no token: HTTP 503 in 0.26s and in 0.22s (two calls). Then 6 tries, 20s apart, no token: no response in 90s (000), 503, 503, 503, 000, 503. None succeeded.
- This differs from the earlier tally in which the no-token one-day count succeeded 4 of 4 times. Cause still unknown.

### source_columns.txt
- Written from the portal's dataset metadata. 45 columns listed: 39 named fields plus 6 portal-generated region columns (names start with ":@computed_region_").
- All 34 field names seen in the two-record pull are in the list.
- Five listed fields were not in those two records: city, state, legacy_sr_number, electrical_district, sanitation_division_days. Not yet known whether they were empty in those rows or are not returned.
- The ":@computed_region_" columns were also not in those records. Not yet known whether the API returns them.

### Status
- G0 check 6 remains OPEN (no full-dataset count has succeeded).
- G0 check 7: file exists and covers all 34 fields seen; repeating the check against a fresh one-record pull is pending until the API answers.
