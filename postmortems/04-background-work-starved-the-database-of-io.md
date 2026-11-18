# Background work starved the shared database of I/O

**Impact:** a user-facing dashboard timed out for its whole team. The report that reached engineering was "the AI system is down".
**Stack:** one small managed Postgres instance (1 GB RAM) holding 12 GB of data for several apps.

## What it looked like

One page failed with a statement timeout on a query that had always been fast. The natural move was to optimise that query. It was not the problem: every query on the instance was slow, because the disk was saturated.

## Finding the real readers

`pg_stat_statements` shows who is spending the instance's time. On some managed platforms the view lives in a dedicated schema, so the unqualified name fails:

```sql
select calls, round(total_exec_time) as ms, shared_blks_read, left(query, 120)
from extensions.pg_stat_statements
order by shared_blks_read desc limit 15;
```

Three statements, all from background work in other apps, dominated:

1. A pacing check for a backfill ran a sequential scan to count pending rows, every 15 seconds, once per running job. Up to nine jobs overlapped.
2. A status banner computed an aggregate over the same large table on every page view.
3. A matching routine rewrote every unmatched row on every sync and every webhook: 176 million updates against a table of 51 thousand rows.

## Fix

- Two partial indexes so the count and the banner became index-only.
- The pacing check runs only when a backfill is actually queued.
- A lease row so only one pipeline run claims work at a time, with an explicit rate (2 concurrent, 60 per hour).
- The matching routine updates only rows whose match actually changed.

The dashboard query went from 15 seconds to 0.1 seconds without being touched.

## Traps met on the way

- The app role had a two-minute statement timeout, and the pooler drops connection startup parameters. `create index concurrently` needs a direct session and `set statement_timeout = 0` in that session.
- A concurrent index build that times out leaves an invalid index behind. Drop it concurrently before retrying.
- The platform's own query API started timing out. That was a symptom, not a second problem.
- Setting the job's "budget" to zero did not pause it. Know what your pause control actually gates before you need it.

## Lessons

1. On a shared instance, the query that fails is the victim more often than the culprit. Rank by blocks read before optimising anything.
2. Polling loops multiply: interval x concurrency x table size. A cheap check per run is expensive across nine runs.
3. "Update everything, every time" is correct and ruinous. Write idempotent updates that do nothing when nothing changed.
4. Every background pipeline needs a real off switch that someone has tested.
