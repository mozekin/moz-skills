---
name: accounts-and-input
description: Sign-in, forms and uploads. Open this first, even if the task looks routine, before writing, changing or reviewing sign-in, sign-up, middleware that guards pages or APIs, sessions, email confirmation, password reset, roles, admin features, forms, file uploads or imports, or AI features. Secures accounts and outside input against misuse (XSS, CSRF, SQL injection, SSRF, RBAC, prompt injection). For subscriptions and paid access use payments-and-access; for a security review or a vulnerability use secure-code.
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

### Opening an email link changes nothing; pressing a button does
Mail scanners open links before people do. Let the link show a page whose button sends the change.
- **Check:** request the link with `curl`. The account is still unconfirmed.

### Don't let an unproven password survive confirmation
A button doesn't stop this one, because the victim presses it too.
- **Breaks when:** someone signs up with your email address and a password they chose. You confirm the address, and their password now opens your account.
- **Do:** ask for the password on the confirmation page, or have the person set a new one there. Do the same when a Google or Apple sign-in matches an unconfirmed account, and end its older sessions.
- **Seen:** a sign-up flow had this hole. Part of the fix was tying each emailed link to the password it was sent for.
- **Check:** sign up as someone else, confirm from their inbox, without knowing the first password. Either you're refused, or that password stops working.

### Emailed links are temporary passwords
Keep only a hash and let each work once, marking it used in the same statement that checks it. Sign-in and reset links last minutes; a confirmation link can last a day. After a password reset, sign out every session.

### Store passwords with a slow hash
Use Argon2id or scrypt, never plain text or a fast hash like SHA-256. If you already have bcrypt, it can stay, but it ignores everything after 72 bytes, so cap the length. Never log or return the password or its hash.

### Slow down guessing without punishing the owner
Count failures two ways: per account, and per source. As an account's count rises, add growing delays or a challenge wherever the guesses come from. Don't lock it outright, and keep password reset working. Give each source a looser cap, since a whole office can share one address. Take that address from your own proxy, because visitors can forge `X-Forwarded-For`.
- **Breaks when:** you count only one of them. With a hard lock per account, a stranger can lock the owner out. Counting only per source, someone with many addresses gets unlimited guesses.
- **Check:** send 20 wrong passwords for one account from 20 addresses. Guessing slows down, and the owner can still get in.

### Follow your auth library's security notices
- **Seen:** two serious flaws came from a library, not the app. Its sign-in callback accepted a mismatched `state` value until an update, and it stored magic-link tokens unhashed until a setting was changed.
- **Check:** read the library's advisories, then its settings for `state`, PKCE and token storage.

### Guard everything, then list what's public
When middleware requires sign-in, answer `/api` requests with a 401 in JSON instead of a redirect, and let through every file the public pages use, including video and fonts. Also let through sign-in, sign-up, reset and emailed-link routes, health checks, and webhooks, which prove themselves by signature. Middleware is only the first gate, so check again where the data is read.
- **Check:** open each public page in a private window and look for redirected files.

## Input

### Limit the work, not only the file size
Cap rows, columns, unpacked size and time while the file is being read.
- **Seen:** a 1.4 KB spreadsheet could claim 17 billion cells and take the server down.
- **Check:** upload a tiny file that declares a huge size. It should be refused quickly.

### Don't let uploads run on your site
Choose the stored filename yourself, check the real file type, and serve uploads from a separate domain or as downloads with `X-Content-Type-Options: nosniff`.
- **Breaks when:** someone uploads an HTML or SVG file, and opening it runs their script as the visitor.
- **Check:** upload an SVG containing a script and open its link. Nothing runs on your site's own domain.

### Check the address the router sees
- **Seen:** a security check compared the raw address, so `/%61pi/...` reached an `/api/...` route without it.
- **Check:** repeat a blocked request with one letter percent-encoded.

### Cover the known holes

| Hole | Close it by |
|---|---|
| Database commands hidden in text | Bound parameters (`$1`), never joined strings. Column names and sort order come from a fixed list |
| Commands or file paths built from text | Arguments passed as a list (`execFile`), never a shell string. Resolve a path, then check it's still inside the allowed folder |
| Scripts hidden in text | The framework's own escaping; a sanitiser where HTML is allowed |
| Another site sending requests as your user | Refusing cookie-signed requests that change something unless `Sec-Fetch-Site` is `same-origin` or `none`. If that header is missing, `Origin` must be your own address. Add `SameSite` cookies, and allow a sibling subdomain only by its exact origin |
| Scripts reading the session | `HttpOnly` and `Secure` cookies, nothing in local storage |
| Your server fetching internal addresses | A fixed list of allowed hosts and no redirects. If people can enter any address, see secure-code |
| Floods of requests | Limits on sign-in, sign-up, reset and anything that costs money, counted across all servers |
| Errors that explain your system | A plain message to the user and the detail in a private log, without passwords or tokens |

## AI features

An email, web page or saved note can contain text written to steer the model. Plan for it working.

- Let the model suggest and let code decide. Permission checks never live in the prompt.
- Mark outside text clearly as quoted material, and keep other customers' data out of the conversation entirely.
- Check what comes back before using it. One reply-drafting tool refuses any draft that brings in a link or address from its private notes.
- Give its tools the rights of the person asking, not an admin key, or a prompt can fetch another customer's records.
- Don't load images or links from its replies automatically. Their addresses can carry private data out.
- A person approves anything that sends, pays, publishes or deletes.
- Set a ceiling on message length, history and spend for each user.

## By architecture

**3-tier:** hiding a button isn't a permission check; the application tier must refuse the request too. Run the app as a database user that can't alter tables.

**Microservices:** don't stop at the gateway. Every service confirms the token is genuine and meant for it, then applies its own rows of the permission table. Separate database users and secrets keep one breach from becoming several.

## Finish

Show the permission table with the enforcing code beside each "no", and what happened when you tried to get past it. Separate what you tried from what you only read. If the project says not to run something, give the command instead.
