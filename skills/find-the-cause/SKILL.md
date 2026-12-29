---
name: find-the-cause
description: Errors, crashes, wrong data. Open this first, even if the task looks routine, before trying a fix for an error, crash, wrong data, stack trace, a bug that only happens in production, or anything an earlier fix didn't solve. Debugs across the browser, server, database and other services, and fixes the cause instead of the symptom. For adding monitoring use see-production; for setting up deploys or proving a release went live use prove-the-deploy.
---

# Find the cause

A bug is a difference between what you believe and what's true. Find the belief that's wrong.

## First, stop the damage

If customers are affected now, roll back or switch the feature off before investigating. Save the logs and the failing request first, because a restart can erase them.

## 1. Pin down the report

Write one sentence: who did what, what they expected, what they got, since when. Read the whole error, including the first one in the log. Later errors are often echoes. Then list what changed since it last worked: releases, settings, data, other companies' services.

## 2. See it happen

Reproduce it, or find the recorded request. If you can't do either, add the logging that would catch it next time and say that's where you are.

## 3. Find the edge between right and wrong

Follow the data and check it at each handover:

`screen → request → server → query → stored row → response → screen`

The cause lies between the last place it was right and the first place it was wrong. Check the middle first.

With microservices, use the request id to see which services took part. Then ask of each: did it get the right input? did it give the right output? A service that answered correctly with old data is still part of the answer.

## 4. If it works in one place and not another

List the differences and test them one at a time:

| Difference | Typical surprise |
|---|---|
| Build | Production checks types, removes code, sets other flags |
| Settings | Missing, empty, or left over from the last release |
| Data | Older rows that predate today's rules |
| Path in between | A proxy, cache or sign-in check changed the request |
| Copies | Two servers, each with its own memory |
| Client | An old tab or an old app version |
| Version | The fix was never live. Check before anything else |

## 5. Prove the cause before fixing it

Say: "If I'm right, changing X will make Y happen." Try it. If Y doesn't happen, undo the change and drop the theory. Stacked guesses leave code nobody can explain.

After three wrong theories, stop. Write down what you know for certain, and question the thing you haven't checked because it "can't be that".

## 6. Fix it where it starts

- Removing duplicates on screen hides a query that returns them.
- Retrying hides a request that shouldn't fail.
- **Seen:** free access was granted by adding an email address in three files. It still failed on mobile, which read the plan from somewhere else. The cause was having two sources, and the fix was one setting on the account.

## 7. Look for its relatives

Search for the same mistake elsewhere. A bad pattern has usually been copied.

## 8. Keep it fixed

Repeat the original steps and watch it work. If the project wants tests, add one that catches this bug when the fix is removed. Repair any data the bug damaged; fixing the code doesn't fix the rows.

## Finish

Report the cause in one sentence, the evidence for it, the change, and what you saw afterwards. If you're not certain, say how sure you are and what would settle it.
