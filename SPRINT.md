# SPRINT (2026-11-28)

## Goal

(nháp, chờ user xác nhận)

Reproduce check of the open numpy issues on numpy 2.5.5: the user grades the rows by hand.

## Done when

(chờ user điền)

## Doing
- Reproduce check on numpy 2.5.5: all 1917 open issues processed (2026-11-18); the user grades rows by hand.

## Next
- Decide with the user: show repro results in the report? an `export.jsonl` (one line per item, SQLite stays the store)?
- Phase 4 (zero-setup, label axes for any repo, full UI) waits for the user.

## Stuck
- `~/.dev/data` was wiped on 2026-11-28, including the crawl database (`repo.db`, ~370 MB, numpy). Outputs in `reports/numpy__numpy/` are in the repo; a new run needs a full re-crawl (`run.py <link>`).
