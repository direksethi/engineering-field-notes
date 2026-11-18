# A test teardown stalled production authentication

**Impact:** several minutes during which token lookups hung, the key endpoint returned 500, and every app behind single sign-on showed an error page.
**Trigger:** the end of an ordinary test run.

## Background

The product was young, and its test suite ran against the production database instance. Each working copy got its own schema, named for the worktree, created at the start of a run and dropped at the end. That had been convenient for months. By the time of the incident there were about fifty such schemas on a 2 GB disk, and one earlier run had already failed with a disk-full error.

## What happened

A test run finished and executed its teardown:

```sql
drop schema if exists test_schema_x cascade;
```

Dropping a schema with many tables takes locks and does real catalog work. On a small instance that was already short of disk and I/O, it stalled. Queries from the sign-in service against its token table waited behind it for more than 160 seconds. The endpoint that serves signing keys timed out, and every dependent app failed to verify sessions.

## Fix during the incident

Stop the test process, then end the stuck queries:

```sql
select pid, state, wait_event_type, now() - query_start as waiting, left(query, 80)
from pg_stat_activity
where state <> 'idle' order by waiting desc;

select pg_terminate_backend(pid) from pg_stat_activity where ...;
```

## What changed

- Tests no longer run against the production instance. That was made a rule on the day, before a separate database existed, which meant accepting a period with no integration tests rather than a period with another outage.
- Leftover test schemas were removed deliberately, one at a time, in a quiet window.
- Migrations are applied as an explicit, recorded step before a merge. Deploying code had never run them, and applying one had quietly applied three older ones that the main branch had carried for a week.

## Lessons

1. "Separate schema" is isolation for names. It is not isolation for locks, disk, I/O or connections.
2. The cost of sharing an instance with production is invisible until the instance is under pressure, which is exactly when it is paid.
3. Choosing no tests for a while over unsafe tests is a legitimate call. Say it out loud and put a date on fixing it.
4. If merging does not migrate, print what the migration step applied and read it. Stragglers are findings.
