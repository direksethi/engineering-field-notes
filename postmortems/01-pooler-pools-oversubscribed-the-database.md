# Per-role pooler pools oversubscribed the database

**Impact:** about two minutes of HTTP 500s across several internal apps that shared one Postgres instance.
**Stack:** managed Postgres on the smallest instance size, a transaction-mode connection pooler in front of it, four apps each connecting as its own database role.

## What it looked like

One app's pages crashed with "the identity service is temporarily unavailable". Its logs pointed at the sign-in service. There had been no deploy and the vendor reported no incident.

The real error was further down, in the database driver:

```
53300 remaining connection slots are reserved for roles with the SUPERUSER attribute
```

## Cause

The instance allowed 60 direct connections. The pooler ran with its default pool size of 15, and that limit is **per database role**, not per database. Four app roles could therefore hold 4 x 15 = 60 server connections between them, before counting the roughly 20 connections the platform keeps for its own services.

Each app was well inside "its" pool. The sum was not inside the database. Under a normal burst of traffic the apps filled their pools at the same moment and Postgres refused the next connection, which happened to belong to the sign-in service every other app depends on.

## Why it was hard to see

- The failing app was not the one that caused the pressure.
- Pool size was never set by anyone. It was a default, so it appeared in no config file and no review.
- Each team reasoned about its own role in isolation, and each was right.

## Fix

- Set the pool size explicitly, sized from the total: `(max_connections - reserved) / number_of_roles`, rounded down.
- Move the service everything depends on off the shared ceiling first.
- Alert on `numbackends` against `max_connections`, not on per-app pool usage.

```sql
select usename, count(*) from pg_stat_activity group by 1 order by 2 desc;
show max_connections;
```

## Lessons

1. A limit that is "per something" needs the multiplication written down next to it.
2. When an auth service fails with no deploy and no vendor incident, look at what it shares with its neighbours before looking at auth.
3. Splitting apps into separate roles is good isolation for permissions and bad isolation for capacity unless the pool is sized for it.
