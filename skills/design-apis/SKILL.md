---
name: design-apis
description: Designs and changes HTTP APIs, events and the contracts between a frontend and backend or between services, without breaking the callers. Use when adding or changing endpoints, choosing request, response, error or event formats, adding paging, or retiring an old API. For retries, queues and timeouts use connect-services.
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
- **Breaks when:** the update rules are derived from the create rules and bring their defaults along.
- **Seen:** renaming a savings goal reset its balance.
- **Check:** change one field, then compare all the others with their earlier values.

### Reject values that look right and aren't
Correct shape isn't enough. Check that the date exists, the number is finite and the currency is one you handle.
- **Seen:** `2026-13-45` passed a date check, was stored, and then broke every summary that read it.
- Do the same for data arriving from other companies' APIs.

### Never return an unlimited list
Set a default and a maximum size. If rows are added while people read, hand back a marker for "continue after this row". Page numbers will repeat or miss rows.

### Make a repeated request harmless
Accept a key with anything that creates a record or moves money. Same key, same answer, one effect.

### Return chosen fields, not database rows
Pick each field you send. Otherwise the next private column added to the table is public by default.

## Changing something people already use

Safe today: a new endpoint, a new optional input, a new output field.

Everything else breaks someone, so do it in stages:

1. Offer the new form next to the old.
2. Log who still uses the old one, by app version.
3. Move them, or tell them the date and the replacement.
4. Remove the old one when the log is quiet. Installed mobile apps can take months.

## By architecture

**3-tier:** the web tier is your only caller at first, so it's tempting to skip the contract. Mobile apps, partners and browser tabs opened before your last release are callers too.

**Microservices:**
- Store each contract with the service that owns it.
- Have every consumer list the parts it depends on, and check that list in the owner's pipeline.
- Consumers skip fields they don't recognise, so either side can release first.
- Name events for what happened, such as `booking.cancelled`. Include an event id, the time, a format version and the record's id. Leave out secrets, and include personal details only if a consumer needs them.

## Finish

List each endpoint or event you added or changed, who calls it today, and whether anything breaks for them. Say which checks you ran. If the project says not to run something, give the command instead.
