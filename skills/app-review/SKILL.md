---
name: app-review
description: Whole-app health check. Open this first, even if the task looks routine, before auditing, reviewing or health checking a whole web app, 3-tier system or set of microservices. Returns a short ranked list of real problems with evidence. Also use before a launch or when taking over a codebase. Not for reviewing a single change, or for redesigning how an app looks. For security alone use secure-code or secure-platform.
---

# App review

Find the few problems that matter, prove them, and leave the person knowing what to do first. Don't change anything during the review.

## 1. Learn what it is

Read the readme, settings, routes, schema, pipeline and recent history. Then state:
- What it does, for whom, and what would hurt most if it broke
- Its shape: 3-tier, modular monolith or microservices
- What you can and can't see, such as production, billing or logs

Agree the scope if it's large. Money, accounts and stored data come first.

## 2. Work through the areas

Don't load every skill at once. Pick the 3 to 5 highest-risk areas for this app first (accounts, money and stored data before speed or public pages), work through them in passes or separate subagents, and load the rest only if the scope calls for it. If a sibling skill isn't installed, fall back to the checklist below.

| Area | Skill |
|---|---|
| Permissions, sign-in, uploads, AI | `accounts-and-input` |
| Weaknesses in the code itself | `secure-code` |
| Servers, containers, cloud, pipelines, packages | `secure-platform` |
| Subscriptions and paid features | `payments-and-access` |
| Schema, queries, backups | `data-and-migrations` |
| Calls to other systems | `connect-services` |
| Contracts and errors | `design-apis` |
| Release and rollback | `prove-the-deploy` |
| Logs and alerts | `see-production` |
| Screens when things go wrong | `failure-states` |
| Speed | `fast-pages` |
| Public pages | `site-launch`, `true-claims` |
| Boundaries and ownership | `choose-the-architecture` |

Two checks belong to no single skill, so always do them: run the package manager's audit for known flaws, and search the full git history, not only current files, for keys and passwords. A key found there must be replaced, because deleting the line leaves it in the history.

Then run the checklist for its shape: [3-tier](references/three-tier.md) or [microservices](references/microservices.md).

## 3. Test each finding against yourself

Keep it only if you can name the file and line, the steps that trigger it, and who is affected. Look for the code that already prevents it. Many first impressions end there.

Label what's left:
- **Confirmed:** you made it happen, somewhere safe
- **Likely:** the code shows it, but you haven't triggered it
- **Question:** it depends on something you can't see

Never test against production or real customer data without permission.

## 4. Rank by harm

| Rank | Means |
|---|---|
| Now | Money, data or accounts are exposed or being lost |
| Next | Customers hit it in normal use |
| Later | It will hurt as the app grows, or slows the team |

Leave out style preferences. If an area is sound, say so in one line.

## 5. Report

```markdown
## Verdict
Two sentences: is it safe to run or launch, and what decides that.

## Now
### Any customer can read another's invoices (confirmed)
**Where:** api/invoices/[id].ts:14
**How:** sign in as A, request B's invoice id
**Fix:** add the owner to the query. Small change

## Next / Later
...

## Checked and fine
## Couldn't check
```

## Finish

Recommend what to fix first and stop. Once the person agrees, fix one group at a time, starting with "Now", and repeat the steps that showed each problem.
