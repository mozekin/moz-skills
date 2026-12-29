---
name: data-and-migrations
description: Migrations, columns, backups. Open this first, even if the task looks routine, before writing a migration, adding, renaming or removing a column, adding an index, importing files into a database, or planning backup and restore. Changes schemas and moves data without losing any or taking the app down. Also use for schema drift and index tuning. Covers one shared database and one database per service. For slow pages or API responses as a whole, start with fast-pages.
---

# Data and migrations

Code can be rolled back. Lost data can't.

## Changing the schema

### Use one route to production
Every change is a migration file that runs in the deploy. No hand edits, and no second tool that "syncs" the schema.
- **Breaks when:** production drifts from what the files describe, and a later migration fails on the difference.
- **Check:** build an empty database from the migrations and compare it with production's structure.

### Prove the migration ran
Don't trust the exit code. Read the recorded version, or look for the new column, and fail the deploy if it isn't there.
- **Seen:** a migration file was never registered, so the deploy skipped it and shipped code that used missing columns.
- **Seen:** a schema tool stopped at a question it couldn't ask in CI and still reported success.

### Rename and remove in stages
During a deploy, old and new code run side by side, and you may need to go back. To replace a column:
1. Add the new one, optional.
2. Release code that writes both and still reads the old one. Wait until **every** instance runs it.
3. Copy older rows in small batches, then count mismatches until there are none. Compare with `IS DISTINCT FROM`, because `<>` skips rows where either side is null.
4. Release code that reads the new one and still writes both, so you can roll back.
5. Make the old one optional, then release code that stops writing it.
6. Drop it in a later release.

- **Breaks when:** the copy runs while an old instance is still writing, so its rows are missed. Or the column is dropped while running code still writes to it, and every insert fails.
- If a short planned outage is acceptable, stopping the app and changing it directly is simpler. Say so and let the person choose.

### Don't block a busy table
Give migrations their own connection, without the app's query limit, and set a lock timeout so they fail quickly instead of queueing everyone else. In PostgreSQL:
- **Indexes:** use `CREATE INDEX CONCURRENTLY`. It can't run in a transaction, so give it its own step in the deploy. A failed build leaves an invalid index behind, so look for `NOT indisvalid` in `pg_index`, drop it and retry.
- **Foreign keys and checks:** add them `NOT VALID`, then run `VALIDATE CONSTRAINT` in a separate transaction. Some tools, including Drizzle, run all waiting migrations in one transaction, so put the two in separate releases.
- **Not null on a large table:** validate a `CHECK (col IS NOT NULL)` first, so the change doesn't scan the table while holding the lock.

## Everyday queries

### Let the database do the filtering
- **Seen:** several pages loaded every transaction a user had, then filtered in code.
- **Check:** compare rows read with rows used, on an account with years of data.

### Index the questions you ask
Match the index to the filter and the sort, such as `(user_id, date)`. Look at the query plan with realistic data before and after.

### Put rules in the database too
Unique, foreign key, not-null and check constraints hold when two requests arrive together. A check in code doesn't.

### Protect against simultaneous edits
Lock the row, or update it only if it's unchanged:

```sql
UPDATE invoices SET total = $3, version = version + 1 WHERE id = $1 AND version = $2;
```

Without `version = version + 1` the check always passes. When no row matches, tell the user instead of overwriting.

### Set limits
Give connections and queries a time limit. Size the pool so all instances together stay under the database's maximum.

## Imports

- For small imports, write inside one transaction so a failure leaves nothing half done. For large ones, commit per batch into a staging table or tag rows with an `import_id` so locks stay short and a failed run cleans up cleanly.
- Decide what makes a row a duplicate, and enforce it with a unique constraint. If one of its columns can be empty, use `UNIQUE NULLS NOT DISTINCT` (PostgreSQL 15 and later), or empty values never count as duplicates. In PostgreSQL one constraint error cancels the whole transaction, so insert with `ON CONFLICT (...) DO NOTHING RETURNING ...` and report the rows that didn't come back. Check everything else before inserting.
- Treat dates as ambiguous. `03/04/2026` is April or March depending on the source.
  - **Seen:** an importer read day-first dates correctly in one format and wrongly in two others.
- Show what was skipped, and why.

## Backups

- Keep a copy somewhere the main server's failure or a stolen login can't reach, and where nobody can delete it early.
- Restore it on a schedule and compare row counts. An untested backup is a guess.
- Match how long you keep them to what your privacy policy says.
- Write down what isn't included, such as secrets, uploads and server settings.

## By architecture

**3-tier:** one database, one migration history. Run migrations as a single step, not from each instance as it boots: additions before the new code starts, removals only after no running code uses them.

**Microservices:**
- Each service has its own database, migrations and backups.
- No joins across services. Keep a local copy of what you need, fed by events, and know how to rebuild it.
- Restoring one service puts it behind the others. Plan how to replay or compare what it missed.

## Finish

Report what changes, how long it could lock, how to undo it, and how you proved it applied. Ask before anything that deletes or rewrites existing data, and confirm there's a recent backup first.
