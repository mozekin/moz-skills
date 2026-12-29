---
name: plan-the-build
description: Planning a new app. Open this first, even if the task looks routine, before planning or starting a new app, service or large feature. Turns an idea into an agreed brief, a small first version and a list of phases. Use when the request is vague, or when asked to plan, scope, spec or break down work. Not for small fixes that are already clear.
---

# Plan the build

The cheapest time to change your mind is before the code exists.

## Match the planning to the job

| Job | Planning it needs |
|---|---|
| Typo, wording, one-line fix | None. Do it. |
| One bug or a small feature in a few files | One sentence on the goal and the files you'll touch, then start |
| New feature across files, new service, or anything unclear | The brief below, then wait for a yes |

## Write the brief

Read the code before asking questions. Ask only what the code can't answer and what would change the plan.

```markdown
# Booking reminders
**Goal:** customers stop missing appointments
**It works when:** a reminder arrives the day before; a cancelled booking sends nothing;
nobody gets two
**Already here to reuse:** the email sender in lib/mail, the nightly job runner
**New, and why reuse won't do:** a sent-reminders table, so a re-run can't send twice
**Leaving out:** text messages, custom timing
**Not sure about:** which time zone applies when the shop and customer differ
```

"Already here to reuse" matters most in an existing codebase. Skipping it is how an app ends up with three date pickers.

## Ask what could go wrong

Walk each feature through these and note what should happen:

- **Nothing there:** no records, no permission, first ever visit
- **Twice:** double click, refresh, a job that runs again
- **At once:** two people, two tabs, two servers
- **Halfway:** the connection drops after step two of four
- **Someone else:** signed out, a different customer, an expired plan
- **Far too much:** ten years of data, a huge file

## Test the scary part by itself

If the design depends on something you haven't seen work, try that first in code you'll throw away.
- **Seen:** an app needed its traffic to leave from several regions. A temporary test in one region measured whether that really happened, before the others were built.

## Ship a thin first version, then add phases

The first version does the main job for one kind of user, from screen to stored data, with nothing extra. It exists to find out whether the direction is right.

Each phase after that can be released by itself. Write down:

```markdown
### Phase 2: cancelled bookings
Goal: cancelling stops the reminder
Files: jobs/reminders.ts, lib/bookings.ts
See it work: book, cancel, run the job. The log says "skipped, cancelled"
```

**In a 3-tier app,** a phase normally includes a database change, the server code and the screen that uses it.

**With microservices,** make the first version one real request passing through every service, deployed, before any service gets its full features. Wiring is where the surprises are.

For changes to data, settings or outside services, add how you'd undo it.

## Finish

Show the brief, the first version and the phases, then stop and wait. If the project has its own planning rules, use those.
