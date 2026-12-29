---
name: connect-services
description: Workers, webhooks, API calls. Open this first, even if the task looks routine, before writing, reviewing or answering questions about a background worker, message queue, webhook, scheduled job, data sync, or any code that calls a third-party API or another service. Makes those calls survive slowness, duplicates and partial failure. Covers timeouts, retries, idempotency, paging through an API, OAuth token refresh, duplicate processing and data that disagrees between services. For billing webhooks and subscriptions use payments-and-access.
---

# Connect services

Every call over a network can be slow, fail, or succeed without telling you. Decide what happens in each case. This applies to a 3-tier app calling a payment or email provider just as much as to microservices.

## Rules

### Put a time limit on every outside call
Keep it shorter than the limit of whoever is calling you.
- **Breaks when:** a provider hangs, requests pile up behind it and unrelated pages stop loading.
- **Seen:** price and address lookups ran with no limit until an audit added one.
- **Check:** point the call at an address that never answers. The page should still respond.

### Retry carefully
Retry timeouts, 429s, 5xx errors and a 409 that says your first attempt is still running. Retry only when repeating the request is safe, and send the same idempotency key each time. Wait longer each time, add randomness, obey `Retry-After`, and stop after a few tries. Retry at one layer only: three layers making three attempts each is 27 calls.

### Expect every message more than once
Queues and webhooks redeliver. Record the message id and its effect in one transaction, so neither happens alone.

```sql
-- needs PRIMARY KEY (consumer, message_id)
BEGIN;
INSERT INTO processed_messages (consumer, message_id) VALUES ('billing', $1)
ON CONFLICT (consumer, message_id) DO NOTHING;           -- 0 rows: already handled, so stop here
UPDATE accounts SET credit = credit + $2 WHERE id = $3;  -- 0 rows: ROLLBACK and fail the message
COMMIT;
```

- **Breaks when:** the message arrives before the account exists. If you commit anyway, it's marked as handled, nothing is credited, and every retry is skipped.

A transaction can't cover an email or a card charge. For those, pass the message id as the provider's idempotency key. If the provider has none, decide which is worse after a crash, sending twice or not at all, and write the choice down.
- **Check:** deliver the same message twice, and once more after stopping the worker halfway. The result should match delivering it once.

### Don't rely on order
Treat an event as "something changed", then read the current state from its owner. If you must apply events directly, carry a version number and ignore older ones.

### Save the change and its event together
Writing to the database and then publishing can fail in between. Write the event to an `outbox` table in the same transaction, and have a worker publish from there.

### Plan how to undo multi-step work
A process that spans services can't be one transaction. Store its state, define the undo for each step (release the stock, refund the payment), and make each undo safe to repeat.

### Contain a failing dependency
Limit how many requests can wait on it, stop calling for a while after repeated failures, and choose what users see meanwhile: a cached value, a reduced page or a clear message.

### Send credentials only where they belong
Check the host before following a redirect, a next-page link or a callback address that came from another system.
- **Seen:** an audit found a client that would follow a provider's next-page link to any host, with the access token attached.

### Cap how much you'll accept
Limit pages, rows, bytes and run time for any sync.
- **Breaks when:** a paging bug on the other side becomes an endless loop on yours.

### Let one worker refresh a shared token
Lock that connection, read the token again, refresh only if it's still expired, save the new one, then unlock.
- **Breaks when:** two workers send the same refresh token. Providers that issue a new one each time can treat the second use as theft and cancel both, so the customer is disconnected at random. Checking only when you save is too late.
- **Check:** expire a token and start two syncs together. The provider sees one refresh.

### Re-check before saving slow work
In the transaction that saves the results, lock the connection's row and stop if it's gone or disconnected. A check made before that transaction leaves a gap.
- **Seen:** a sync that was already running could write its results back after the user had disconnected the account.
- **Check:** disconnect during a sync. Nothing should come back.

### Give failed messages somewhere to go
After a set number of attempts, move a message to a dead-letter queue with its error. Alert on it, and have a tested way to replay.

## Between your own services

- Authenticate every call. Being on the internal network isn't proof of identity.
- Pass the user's identity as a signed token each service verifies, not a plain header.
- Pass the request id and trace context on every call and message.
- Use a waiting call only when the caller needs the answer now. Otherwise send an event.
- Run a regular check that compares both sides' data and reports differences.

## Finish

For each connection you touched, report: time limit, retry rule, what happens on a duplicate, and what users see when it's down. Say which of these you tested and which you only read in the code. If the project says not to run tests, give the commands instead.
