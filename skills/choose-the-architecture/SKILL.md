---
name: choose-the-architecture
description: Monolith or microservices. Open this first, even if the task looks routine, before deciding the overall shape of a system or splitting one up. Chooses between a 3-tier app, a modular monolith and microservices, and decides where boundaries and data ownership sit. Use when asked about microservices, monoliths, service boundaries or extracting a service, or when services have become tangled. To plan features and phases use plan-the-build.
---

# Choose the architecture

Start with the simplest shape that meets the need, and keep the option to split later.

## Pick a shape

| Shape | Choose it when | What it costs |
|---|---|---|
| **3-tier** (web, application, database) | One team, one product, normal load. This is the default. | One release affects everything |
| **Modular monolith** (3-tier with enforced internal modules) | Several product areas or a growing team | Discipline to keep modules apart |
| **Microservices** | At least one signal below is real and measured | Network failures, eventual consistency, much more to operate |

Signals that justify splitting out a service:
- One part needs very different scaling, hardware or runtime, and you have numbers.
- Teams regularly block each other's releases.
- A part must be isolated for security, compliance or failure reasons.

These are not signals: "the codebase feels big", "we might need to scale", "it's best practice".

## If it's 3-tier

| Tier | Owns | Must not |
|---|---|---|
| Web | Display, input, quick feedback | Be the only place a rule is checked |
| Application | Business rules, permissions, calls to other systems | Keep state in process memory |
| Database | Storage and integrity (unique, foreign key and check constraints) | Be reached directly by the browser, unless its own access rules are on and tested |

### Keep the application tier stateless
Sessions, uploads, rate limits, scheduled jobs and locks belong in shared storage.
- **Breaks when:** a second instance starts. People get signed out at random, jobs run twice and limits double.
- **Seen:** a gateway kept sessions in memory, so all traffic had to go to one instance to keep them consistent.
- **Check:** run two instances behind a balancer and use the app normally.

### Keep modules apart inside one codebase
Group by business area (`billing/`, `orders/`), not by type (`controllers/`, `models/`). A module calls another through its public functions and never touches its tables. That is what makes a later split cheap.

## If it's microservices

1. **Split by business capability, not by layer.** "Orders" is a service. "Database access" isn't.
2. **Each service owns its data.** No shared tables, and no reading another service's database. Others use its API or its events.
3. **Each service can be released alone.** If two must ship together, they are one service.
4. **Avoid long chains of waiting calls.** Five services in a row at 99.9% each give about 99.5% together. Use events for anything the caller doesn't need an answer to.
5. **One team owns each service**, including its alerts.

Have these in place before the first split: a pipeline per service, central logs, tracing, contract checks, secret storage and a way to run the system locally.

### Signs of a distributed monolith
- One feature needs changes in three or more services.
- Services share tables, or a library full of business rules.
- Releases must happen in a set order.
- One slow service stops everything.

The fix is usually to merge services, not to add more.

## Splitting an existing app

Move one capability at a time and keep the old path working:
1. Enforce the module boundary inside the existing app.
2. Give the module its own tables, reached only through its functions.
3. Put the new service behind the same interface.
4. Copy its data across and keep the copy in sync. The old database is still the one that counts.
5. Move reads over gradually and compare the answers.
6. Switch writes in one go, or one whole customer at a time. Pause writes, let the copy catch up, then switch. Keep copying new writes back to the old database until you're sure, or switching back loses them.
7. Delete the old path and tables once nothing uses them.

- **Breaks when:** a share of writes goes to the new service while the rest go to the old one. Each database then holds orders the other can't see.

## Record the decision

```markdown
# Decision: <title>
**Context:** the need and the limits
**Options:** at least two, with their costs
**Decision:** what, and why
**Consequences:** what gets harder
**Revisit when:** the measurement that would change this
```

## Finish

State the recommended shape, the signal that decided it, who owns which data, and what would make you change it.
