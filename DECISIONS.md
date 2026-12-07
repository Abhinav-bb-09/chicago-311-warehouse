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
