---
name: secure-code
description: Code security, vulnerabilities. Open this first, even if the task looks routine, before reviewing code for security, answering whether an app or some code can be attacked, fixing a vulnerability, or writing server code that fetches an address a user typed, uses secrets, applies limits, shares data between teams, or uses something up once (invites, coupons, codes). Finds and fixes missing permission checks, IDOR, SSRF, race conditions, unsafe defaults and leaked secrets, with proof for each finding and few false alarms. For building sign-in, uploads and AI features use accounts-and-input; for servers, containers, cloud and pipelines use secure-platform.
---

# Secure the code

Write everything as if strangers can use it today. Most serious holes aren't clever. They're a check that exists on one route and is missing from the next.

## While writing

### A weakness you noticed is unfinished work
Fix it, or make that path refuse until it's fixed. Mentioning it in a comment or your summary leaves the hole open.
- **Check:** search your changes for `TODO`, `for now`, `demo` and `in production`, and look at each one near sign-in, money or private data.

### Give a guard to every sibling
When you add a check to one route, find every other way to the same thing: older routes, exports, search, background jobs, WebSockets, and routes that a library adds. Give each the same check.
- **Seen:** an auth library brought its own "update user" route, which had to be switched off.
- **Check:** list every route, job and socket beside the line that guards it. Call each one signed out.

### Make "no" the default
Write rules as "allow if", so a role nobody thought of is refused. An error inside a check is also a no.
- **Breaks when:** ownership is checked only `if (role === 'customer')`, so every other role skips it. Or a `catch` logs the failure and carries on.
- **Check:** repeat one request as each role, signed out, and with the permission lookup failing. All the wrong ones are refused.

### Check again beside the data
Middleware is the first gate, not the only one. Put the owner or team in the query that reads or changes the record.
- **Breaks when:** a framework bug or a renamed route skips the middleware.
- **Check:** switch middleware off locally. Private data is still refused.

### Carry ownership through the side doors
`/teams/1/projects/9` must prove that project 9 belongs to team 1. Search, exports, file links, caches and jobs need the same proof, and often lose it.
- **Check:** use your own team's id with another team's project id.

### A missing secret stops the app
- **Breaks when:** `process.env.JWT_SECRET || 'secret'` runs without the variable. Anyone can then make their own valid session.
- **Check:** unset each secret and start the app. It refuses to start and names the missing one.

### Don't fix an error by opening a door
An error about CORS, permissions, certificates or row rules usually means a control is working. Allow the exact site, role or host that needs it, never a wildcard, a bypass or a switched-off check.
- **Check:** read your diff for new wildcards, disabled checks and admin keys.

### Limit values by meaning, not only by type
Refuse negative quantities, zero prices, discounts over 100% and lists with a million entries. Insist on a string where you expect one, because some databases run an object such as `{"$ne": null}` as a query.
- **Check:** send `-1`, `0`, a huge number and an object to every field that affects money or access.

### Use up one-time things in one statement

```sql
UPDATE coupons SET used_at = now(), used_by = $2
WHERE code = $1 AND used_at IS NULL
RETURNING id;   -- no row: already used, so refuse
```

For "only a few left", lock the parent row as the first statement of the transaction, then count in a separate one. In MySQL, reading anything before the lock can make the count use old data.
- **Breaks when:** code reads, checks and then writes. Two requests at the same moment both pass the check.
- **Seen:** two people accepting invitations together could both take a group's last seat. Locking the group's row closed it.
- **Check:** send the same request 20 times at once. One succeeds.

### Prove that a limit works
Count across all servers. Take the visitor's address from your own proxy, never straight from `X-Forwarded-For`, which anyone can send.
- **Breaks when:** the limiter is written but never attached, or a new forged address resets it.
- **Check:** send 30 attempts, each with a different `X-Forwarded-For`. They still get slowed.

### End access straight away
Signing out, removing a member and lowering a role must work on the next request, so look membership up instead of trusting a long-lived token. Ask for the password or second factor again before changing the email, password or second factor.
- **Check:** save a session, remove that person from the team, then replay it.

### Block private addresses when you connect
Fetching an address a user typed can reach your own network. Checking the text of the address first isn't enough, because a public name can point inside or redirect there. Check the address at the moment of connecting, on every redirect. [Tested Node code and addresses to try](references/fetching-user-urls.md).

### If browsers can reach your database
With Supabase and similar services, every visitor has the public key. Turn on row rules for every table, for writes as well as reads. In PostgreSQL 15 and later, create views with `security_invoker = true`, or they skip those rules.
- **Check:** with only the public key, and again signed in as a brand-new user, try to read and change someone else's row in every table and view. Call every function too. Row rules don't apply to functions, so allow each one only to the roles that need it.

### Vet a package before you install it
Confirm that it exists, that it's the one you mean, who publishes it and how old it is. AI assistants sometimes invent names, and attackers register them.
- **Check:** `npm view <name> time.created repository.url maintainers`

## When reviewing

1. **Map the ways in:** every route, job, socket, webhook and upload, and who may use each.
2. **Compare siblings.** A route without the check its neighbours have is the best lead you'll get.
3. **Follow the input** from the request to what it reads, changes or runs. A comment that says "safe" isn't evidence.
4. **Ask what's missing.** No line of code points to a limit nobody wrote.
5. **Try to prove yourself wrong.** Look for the framework default, database rule or earlier check that already stops it. For anything serious, have a fresh subagent test the claim from the code alone.
6. **Look for the same mistake elsewhere** each time you confirm one.

A finding needs all five: who the attacker is, what they send, the lines it passes through, the missing control, and what they gain. Rank by what they gain, how many people it affects and how hard it is to reach.

Leave out:
- Good practice with no harm anyone can reach
- What the framework already prevents
- What an admin may do anyway, or harm people can only do to themselves
- Test code, and guesses about hosting. Ask those as questions.

Do report missing limits on sign-in, codes and anything that costs money. Also say which code you checked and found sound.

## By architecture

**3-tier:** the application tier makes every decision. Assume the browser and mobile app are written by the attacker.

**Microservices:** each service checks who is calling and what they may do, even on the internal network. A message from a queue is outside input too.

## Finish

Show each guard or finding with how you tried to get past it and what happened. Separate what you tried from what you only read, and say what you didn't read, because one pass doesn't find everything. Test only against a local or test copy unless the person says otherwise. If the project says not to run something, give the command instead.
