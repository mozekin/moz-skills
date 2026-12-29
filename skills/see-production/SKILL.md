---
name: see-production
description: Logs, metrics, alerts. Open this first, even if the task looks routine, before setting up logging, metrics, monitoring, alerts or health checks, and before adding a service, scheduled job or integration. Adds observability (structured logging, metrics, OpenTelemetry traces, health checks and alerts) so you can tell what a live system is doing and why something failed. Also use after an incident that was hard to explain. For a failure happening now use find-the-cause; for releases use prove-the-deploy.
---

# See production

Imagine a customer writes: "It didn't work yesterday around four." Could you find out what happened? Build until the answer is yes.

## Follow one customer's request

Give each request an id when it arrives. Carry it through every log line, outgoing call and queued job, and show it on the error page so a customer can quote it.

Record these moments, one structured line each:

| Moment | Worth recording |
|---|---|
| A request ends | Route pattern, result, time taken, request id |
| Another system answers badly | Its name, status code, its own request id, which attempt this was |
| Something the business cares about | `booking_confirmed`, `refund_sent`, with record ids |
| A job starts and ends | How many it handled, skipped and failed |

- **Seen:** failed AI chats were logged without the provider's status code. That one field separates a bad key from a rate limit or an outage.

Choose each field you log. Whole requests, tokens, passwords and bank details don't belong there, and other companies' error messages may contain them, so clean those first.

## Let the system describe itself

Give every running copy an address that reports:

- **Which version:** commit and build time
- **Which settings:** a fingerprint of the values in use, never the values. Use a keyed hash (HMAC), because a plain hash of a short value can be guessed
- **Where:** region or instance
- **Whether it can work:** can it reach what it needs?

- **Seen:** after a release, some servers ran new code with old settings. Comparing fingerprints is how the app now catches it.

Keep "restart me" separate from "send me no traffic". If a database outage counts as "restart me", every server restarts at once and makes it worse.

## Count what customers would notice

Track how many requests failed and how slow the slowest ones were. An average hides the unlucky few. For queues, watch the age of the oldest waiting item; length alone tells you little.

Don't break counts down by customer, email or full address. Each new value creates another series to store, and costs climb quickly. Look individuals up in the logs.

## Wake someone only for a reason

Before adding an alert, finish this sentence: "When this fires, the person on call should ___." If you can't, make it a chart.

- Good reasons: customers are seeing errors, payments have stopped, the backlog is growing.
- Weak reasons: a processor is busy, one server restarted.

Watch for silence as well. A nightly backup that stops running doesn't produce an error, so alert when the "finished" line is missing.

## By architecture

**3-tier, at least:** error reporting from browser and server, request ids in structured logs, a slow query log, and an outside check that loads a page needing the database.

**Microservices, at least:** all of that, plus traces that continue through queues (OpenTelemetry works with most vendors), identical field names in every service, and an alert when messages land in a dead-letter queue.

## Finish

Break something on purpose, somewhere safe, and explain it using only what the system recorded. Paste the line that gave it away. Set off every alert you added and confirm it reached a person. Say what you couldn't try. If the project's rules say not to run commands or trigger live alerts, list the steps for the person to run instead.
