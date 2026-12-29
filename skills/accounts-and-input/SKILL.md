---
name: accounts-and-input
description: Secures sign-up, sign-in, permissions, user input, file uploads and AI features against misuse (XSS, CSRF, SQL injection, SSRF, RBAC, prompt injection). Use when building or changing authentication, security, roles, admin features, forms, uploads, password reset, email links or anything that accepts outside data. For subscriptions and paid access use payments-and-access.
---

# Accounts and input

Most break-ins don't defeat the lock. They find the request nobody thought to check. For a small edit to an existing route or form, check only the rows and rules it touches.

## Write the permission table first

One row per action, one column per kind of person, before any code.

| Action | Signed out | Customer | Staff | Admin |
|---|---|---|---|---|
| Read an invoice | No | Own only | Own branch | Yes |
| Change an invoice's owner | No | No | No | Yes |

Then find the line of server code that enforces each "no". An empty cell or a missing line is the bug.

## Accounts

### Only the server sets protected fields
Name the fields a client may send, and refuse the rest.
- **Breaks when:** a library copies any submitted field onto the user record.
- **Seen:** anyone could sign up as an admin, or give themselves a paid plan, by adding a field to the sign-up request.
- **Check:** sign up, then edit your profile, with `isAdmin: true` and a paid plan added. Neither should stick.

### Put the owner in the query
Look records up by id **and** signed-in user. Don't accept an owner from the request.
- **Seen:** an update endpoint accepted a user id, so a record could be moved into another account.
- **Check:** as one user, try to read, change and delete another user's record. All three should fail.

### Opening an email link shouldn't do anything yet
Mail scanners open links before people do. Show a page with a button, and tie the link to the request that created it.
- **Breaks when:** someone registers your email address with their own password. You click "confirm", and their password now opens your account.

### Emailed links are temporary passwords
Keep only a hash, let them work once, and expire them in minutes. After a password reset, sign out every session.

### Store passwords with a slow hash
Use Argon2id, scrypt or bcrypt—never plain text or a fast hash like SHA-256. Never log or return the password or its hash.

### Slow down guessing without punishing the owner
- **Breaks when:** failures lock only the account (a stranger locks you out on purpose) or only the IP (everyone behind a shared office or mobile network is blocked, while a botnet bypasses it).
- **Fix that worked:** count failures by `(IP, account)` with a looser IP cap, and add progressive delays or a challenge instead of a hard account lockout.

### Follow your auth library's security notices
- **Seen:** two serious sign-in flaws came from the library, not the app. One needed an update, the other a change of setting.

## Input

### Limit the work, not only the file size
Cap rows, columns, unpacked size and time while the file is being read.
- **Seen:** a 1.4 KB spreadsheet could claim 17 billion cells and take the server down.
- **Check:** upload a tiny file that declares a huge size. It should be refused quickly.

### Check the address the router sees
- **Seen:** a security check compared the raw address, so `/%61pi/...` reached an `/api/...` route without it.
- **Check:** repeat a blocked request with one letter percent-encoded.

### Cover the known holes

| Hole | Close it by |
|---|---|
| Database commands hidden in text | Query parameters only |
| Scripts hidden in text | The framework's own escaping; a sanitiser where HTML is allowed |
| Another site sending requests as your user | Checking the origin on every request that changes something, plus `SameSite` cookies |
| Scripts reading the session | `HttpOnly` and `Secure` cookies, nothing in local storage |
| Your server fetching internal addresses | A list of allowed hosts, no redirects, and a check on the address DNS returns |
| Floods of requests | Limits on sign-in, sign-up, reset and anything that costs money, counted across all servers |
| Errors that explain your system | A plain message to the user and the detail in a private log, without passwords or tokens |

## AI features

An email, web page or saved note can contain text written to steer the model. Plan for it working.

- Let the model suggest and let code decide. Permission checks never live in the prompt.
- Mark outside text clearly as quoted material, and keep other customers' data out of the conversation entirely.
- Check what comes back before using it. One reply-drafting tool refuses any draft that brings in a link or address from its private notes.
- A person approves anything that sends, pays, publishes or deletes.
- Set a ceiling on message length, history and spend for each user.

## By architecture

**3-tier:** hiding a button isn't a permission check; the application tier must refuse the request too. Run the app as a database user that can't alter tables.

**Microservices:** don't stop at the gateway. Every service confirms the token is genuine and meant for it, then applies its own rows of the permission table. Separate database users and secrets keep one breach from becoming several.

## Finish

Show the permission table with the enforcing code beside each "no", and what happened when you tried to get past it. Separate what you tried from what you only read. If the project says not to run something, give the command instead.
