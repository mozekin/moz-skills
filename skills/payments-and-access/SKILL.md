---
name: payments-and-access
description: Builds or reviews subscriptions, checkout, free trials, billing webhooks and paid access so customers get exactly what they paid for. Use when adding Stripe, app store purchases or any payment provider, gating features by plan, or fixing people who paid but have no access, double subscriptions or repeated trials. For general sign-in and roles use accounts-and-input.
---

# Payments and access

Two things must always agree: what the customer has paid for, and what the app lets them do. Provider names below are examples. Check the provider's current docs for exact fields.

## Rules

### Keep one record of access, on the server
Every client (web, mobile, API) reads the same record, and only billing code and an admin tool write to it.
- **Breaks when:** web and mobile work out access separately and disagree.
- **Seen:** free access given by listing an email in the code never reached the mobile app, which read a different source. An admin setting on the account did.

### Set access from the live subscription, not the event
Events arrive late, twice and out of order. Use one as a signal, then fetch the current state.

```ts
async function onBillingEvent(event) {
  const id = await subscriptionIdFor(event);                  // resolve via invoice/charge for refunds & disputes
  if (!id) return;
  await withSharedLock(id, { timeoutMs: 5000 }, async () => { // DB or Redis lock, not process memory
    const live = await billing.getSubscription(id, { timeoutMs: 3000 });
    await setAccess(live.metadata.accountId, {
      subscriptionId: id,
      allowed: hasAccess(live),                               // matches the state table below
      accessUntil: live.currentPeriodEnd,
    });
  });
}
```

- **Breaks when:** an old "active" event lands after a cancellation and turns access back on.
- **Check:** replay an old event on a cancelled account. Access stays off.

### Decide what each state means
Write it down before coding.

| State | Access |
|---|---|
| Active, trialing | Yes |
| Payment failed, still retrying | Your choice; set a limit and tell the customer |
| Unpaid, paused, incomplete, cancelled | No |
| Cancelled but paid until a date | Yes, until that date |

### Prove an event is genuine
Verify the signature against the raw request body before parsing it, compare secrets in constant time, and reject anything unsigned.

### Match the payer by your own account id
Set the id when you create the checkout and read it back from the event. People often pay with a different email address.
- **Check:** pay using an email that isn't the account's. The right account gets access.

### Allow one open checkout per account
Reuse the open one, close any extras, and refuse a new one while a subscription is live.
- **Seen:** two browser tabs could start two subscriptions for the same person.
- **Check:** open checkout in two tabs and try to pay in both.

### Cover the gap between paying and being told
The customer returns seconds before the event arrives. Show "confirming your payment", poll the server, and give a way forward if it takes too long.
- **Seen:** people who had just paid were sent straight back to the pricing page.
- **Check:** delay the webhook by 30 seconds and complete a payment.

### Give a trial once, and say what happens next
Look for earlier subscriptions by stored customer and by verified email. Without a trial, say the card is charged today.

### Never trust a price from the browser
The client sends a plan name. The server looks up the price. Store money as whole minor units (cents) with its currency.

### Keep test purchases out of production on purpose
Ignore sandbox events by default, with a named setting for when testers need them and a date to switch it off.

### Leave the exits open
Someone whose payment lapsed must still reach billing, cancellation, their data and account deletion.
- **Seen:** a paywall blocked the profile page, so people without a plan couldn't delete their account.

### With more than one store, record who bills whom
Save the source (web, Apple, Google) with the access. An event from one store must not end a subscription held in another, and "manage subscription" must open the right place.

## By architecture

**3-tier:** the webhook handler and access record live in the application tier. Check access on the server for every paid endpoint, not just in the page.

**Microservices:** one billing service talks to the provider and owns subscriptions. It publishes `access.changed`. Other services keep a short-lived copy and ask billing again before anything expensive.

## Try these before calling it done

1. Two tabs, both paying
2. The same event twice, then an old one last
3. The webhook delayed, then failing and retried
4. A payer email that differs from the account email
5. A second trial on the same account, then on a new account with the same verified email
6. A failed renewal, then a successful retry
7. Cancel, then use the app before and after the paid period ends
8. A refund and a dispute

## Finish

Report each scenario as passed, failed or not tried. Use the provider's test mode only, and never a real card. If the project's rules say not to run tests, list the steps for the person to run.
