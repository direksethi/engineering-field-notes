# A session-level SET leaked through the transaction pooler

**Impact:** about 40 minutes during which a share of production writes failed: sign-ins, a background scheduler and ordinary form submissions.
**Trigger:** a read-only diagnostic script, written to be safe.

## What happened

A script that was only meant to read from production opened a connection through the pooler and began with a safety measure:

```sql
set default_transaction_read_only = on;
```

Shortly afterwards, unrelated production requests started failing:

```
25006 cannot execute UPDATE in a read-only transaction
```

Not all of them. Only the ones that happened to be handed a particular server connection.

## Cause

In transaction pooling mode, a client holds a server connection for one transaction and then gives it back. Session state is not reset between clients. A session-level `SET` therefore stays on that server connection and applies to whoever receives it next.

The script made the session read-only, finished, and returned a read-only connection to the pool. Every later request that drew that connection inherited the setting. The more times the script ran, the more connections were affected.

## Fix during the incident

Turning the setting off on one connection is not enough, because you cannot choose which pooled connection you get. The reliable fix was to recycle them:

```sql
set default_transaction_read_only = off;
select pg_terminate_backend(pid)
from pg_stat_activity
where usename = current_user and pid <> pg_backend_pid();
```

The pooler reopens clean connections. Verify by opening several fresh connections and running `show default_transaction_read_only` on each.

## Permanent fix

Scope every setting to a transaction, so it cannot outlive the statement that needed it:

```sql
begin read only;
set local search_path to app_schema;
select ...;
commit;
```

`SET LOCAL` and `BEGIN READ ONLY` end with the transaction. A bare `SET` on a transaction-mode pooler is a write to shared state.

## Lessons

1. On a transaction pooler, there is no such thing as "my session". Treat session settings as global.
2. A safety measure that is applied at the wrong scope becomes the incident.
3. Diagnostic scripts deserve the same review as migrations when they touch production, including the read-only ones.
4. The same trap applies to `set search_path`, `set role` and `set statement_timeout`. Audit for all of them, not only the one that bit.
