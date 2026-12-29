---
name: data-and-migrations
description: Changes database schemas, moves data, writes queries and sets up backups without losing data or taking the app down. Use when adding or altering tables, writing migrations, importing files, tuning indexes or fixing schema drift, or planning backup and restore. Covers one shared database and one database per service. For slow pages or API responses as a whole, start with fast-pages.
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

### Expand, migrate, contract
Old and new code run side by side during a deploy, so each step must suit both.
1. Add the new column or table, optional.
2. Write to both, and copy old rows across in batches.
3. Switch reads to the new one.
4. In a later release, remove the old one.

### Don't block a busy table
Know which changes lock a table in your database. In PostgreSQL, build indexes on live tables with `CREATE INDEX CONCURRENTLY`, which can't run inside a transaction. Give migrations their own connection, without the app's query limit, and set a lock timeout so they fail quickly instead of queueing everyone else.

## Everyday queries

### Let the database do the filtering
- **Seen:** several pages loaded every transaction a user had, then filtered in code.
- **Check:** compare rows read with rows used, on an account with years of data.

### Index the questions you ask
Match the index to the filter and the sort, such as `(user_id, date)`. Look at the query plan with realistic data before and after.

### Put rules in the database too
Unique, foreign key, not-null and check constraints hold when two requests arrive together. A check in code doesn't.

### Protect against simultaneous edits
Update only if the row is unchanged (`WHERE id = $1 AND version = $2`), or lock it. When no row matches, tell the user instead of overwriting.

### Set limits
Give connections and queries a time limit. Size the pool so all instances together stay under the database's maximum.

## Imports

- For small imports, write inside one transaction so a failure leaves nothing half done. For large ones, commit per batch into a staging table or tag rows with an `import_id` so locks stay short and a failed run cleans up cleanly.
- Decide what makes a row a duplicate, and enforce it with a constraint.
- Treat dates as ambiguous. `03/04/2026` is April or March depending on the source.
  - **Seen:** an importer read day-first dates correctly in one format and wrongly in two others.
- Show what was skipped, and why.

## Backups

- Keep a copy somewhere the main server's failure or a stolen login can't reach.
- Restore it on a schedule and compare row counts. An untested backup is a guess.
- Match how long you keep them to what your privacy policy says.
- Write down what isn't included, such as secrets, uploads and server settings.

## By architecture

**3-tier:** one database, one migration history. Run migrations as a single step before the new code starts, not from each instance as it boots.

**Microservices:**
- Each service has its own database, migrations and backups.
- No joins across services. Keep a local copy of what you need, fed by events, and know how to rebuild it.
- Restoring one service puts it behind the others. Plan how to replay or compare what it missed.

## Finish

Report what changes, how long it could lock, how to undo it, and how you proved it applied. Ask before anything that deletes or rewrites existing data, and confirm there's a recent backup first.
