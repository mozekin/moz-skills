---
name: design-apis
description: API endpoints and formats. Open this first, even if the task looks routine, before writing or changing HTTP endpoints, request or response formats, events, or any contract between a backend and its web, mobile or service callers. Covers partial updates, errors, paging, idempotency keys and versioning without breaking callers. Also use when renaming a field or retiring an old API. For retries, queues and timeouts use connect-services.
---

# Design APIs

Judge an API from the caller's side: can they use it correctly without reading your code, and will it still work after your next release?

## Before the code

Write one real request and response for each operation, including a failure. Show it to whoever will call it. Problems are obvious in an example and hidden in a diagram.

```http
POST /invoices/inv_81/payments
Idempotency-Key: 5f0c...

{ "amount": 12500, "currency": "AUD" }

409 Conflict
Content-Type: application/problem+json

{ "type": "/problems/already-paid", "title": "Invoice already paid",
  "status": 409, "detail": "Paid in full on 3 March 2026." }
```

Then turn the examples into a schema both sides generate types from.

## Rules

### Fail the same way everywhere
Choose one error format for the whole system. The standard one (RFC 9457, above) saves inventing your own. Callers should branch on `type`, and `title` should make sense to a person.

### Refuse API callers in their own language
A redirect to a sign-in page suits a browser page, not a data request.
- **Breaks when:** the client follows the redirect and tries to read a web page as data.
- **Seen:** a mobile app and a web client both failed with a JSON parse error whenever a session was missing.
- **Check:** call an endpoint while signed out. Expect a 401 with a JSON body.

### An update touches only what was sent
Treat "left out", "set to empty" and "set to zero" as three different things.
- **Breaks when:** the update rules are derived from the create rules and bring their defaults along. In Zod 4, `.partial()` still fills in defaults for missing fields; Zod 3 left them out.
- **Seen:** renaming a savings goal reset its balance.
- **Check:** change one field, then compare all the others with their earlier values.

### Reject values that look right and aren't
Correct shape isn't enough. Check that the date exists, the number is finite and the currency is one you handle.
- **Seen:** `2026-13-45` passed a date check, was stored, and then broke every summary that read it.
- Do the same for data arriving from other companies' APIs.

### Never return an unlimited list
Set a default and a maximum size. If rows are added while people read, hand back a marker for "continue after this row". Page numbers will repeat or miss rows. Sort by something unique, such as `(created_at, id)`, or rows with the same time get skipped.

### Make a repeated request harmless
Accept a key with anything that creates a record or moves money. Same key, same answer, one effect. Store keys per account, so nobody can be sent another customer's saved answer. The same key with different contents gets a 422, and a repeat while the first is still running gets a 409. Save the key and its effect in one transaction, or let a key left behind by a crash be picked up again. Otherwise every retry gets that 409.

### Return chosen fields, not database rows
Pick each field you send. Otherwise the next private column added to the table is public by default.

## Changing something people already use

Safe today: a new endpoint, a new optional input, a new output field.

Everything else breaks someone, so do it in stages:

1. Offer the new form next to the old.
2. Log who still uses the old one, by app version. For an old request field or endpoint you can see each use. For an old response field you can't, so wait until the versions that read it are gone.
3. Move them, or tell them the date and the replacement.
4. Remove the old one when the log is quiet. Installed mobile apps can take months.

## By architecture

**3-tier:** the web tier is your only caller at first, so it's tempting to skip the contract. Mobile apps, partners and browser tabs opened before your last release are callers too.

**Microservices:**
- Store each contract with the service that owns it.
- Have every consumer list the parts it depends on, and check that list in the owner's pipeline.
- Consumers skip fields they don't recognise, so the owner can add a field first.
- Name events for what happened, such as `booking.cancelled`. Include an event id, the time, a format version and the record's id. Leave out secrets, and include personal details only if a consumer needs them.

## Finish

List each endpoint or event you added or changed, who calls it today, and whether anything breaks for them. Say which checks you ran. If the project says not to run something, give the command instead.
