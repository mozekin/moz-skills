---
name: payments-and-access
description: Stripe, billing, paid access. Open this first, even if the task looks routine, before writing or reviewing any code for Stripe, checkout, subscriptions, free trials, billing webhooks, app store purchases or features limited to paying customers, including middleware that checks a plan. Keeps what people paid for and what they can use in step. Also use when someone paid but has no access, has two subscriptions or got a second trial. For general sign-in and roles use accounts-and-input.
---

# Payments and access

Two things must always agree: what the customer has paid for, and what the app lets them do. Provider names below are examples. Check the provider's current docs for exact fields.

## Rules

### Keep one record of access, on the server
Every client (web, mobile, API) reads the same record, and only billing code and an admin tool write to it.
- **Breaks when:** web and mobile work out access separately and disagree.
- **Seen:** free access given by listing an email in the code never reached the mobile app, which read a different source. An admin setting on the account did.

### Set access from the live subscription, not the event
Events arrive late, twice and out of order. Use one as a signal, then fetch the current state. Keep one row per subscription, because an account can have an old one and a new one.

```ts
async function onBillingEvent(event) {
  const id = await subscriptionIdFor(event);                  // refunds and disputes: find it through the invoice
  if (!id) return;
  await withExclusiveLock(id, { timeoutMs: 5000 }, async () => { // in the database or Redis, not process memory
    const live = await billing.getSubscription(id, { timeoutMs: 3000 });
    const accountId = live.metadata.accountId;
    if (!accountId) throw new Error(`Subscription ${id} has no account id`); // fail, so it's retried and noticed
    await saveSubscription({
      id, accountId, source: 'stripe',
      allowed: hasAccess(live) && !(await onHold(id)),        // the state table below, plus your own refund and dispute records
      accessUntil: await paidUntil(id),                       // end of the trial or last PAID period, plus a day for late renewals
    });
  });
}
// An account has access while ANY of its subscription rows allows it, or an admin grant is on.
```

- **Refunds and disputes** don't show on the subscription, which can stay active through both. Record them yourself when their events arrive, and read that record in `onHold`.
- **In Stripe,** period dates are on the subscription's items, not the subscription. They show the current period even if its payment failed, so move `accessUntil` forward only when an invoice is paid.

- **Breaks when:** an old "active" event lands after a cancellation and turns access back on. Or someone cancels, subscribes again, and a late event for the first subscription switches off the one they're paying for.
- **Fetch inside the lock, not before it.** If two events each fetch and then wait their turn, the one holding older data can save last.
- **Check:** replay an old event on a cancelled account; access stays off. Then cancel, subscribe again and replay an event for the first subscription; access stays on.

### Answer the provider quickly, and catch what you miss
Verify the event, store it, reply with a 2xx, then do the work from a queue. Slow replies time out and get resent. Providers also stop trying in the end (Stripe after about three days), so compare every subscription with the provider once a day and report differences.
- **Check:** stop the worker for ten minutes during a purchase, then start it. Access catches up without help.

### Decide what each state means
Write it down before coding.

| State | Access |
|---|---|
| Active, trialing | Yes |
| Payment failed, still retrying | Your choice; set a limit and tell the customer |
| Unpaid, paused, incomplete, cancelled | No |
| Cancelled but paid until a date | Yes, until that date |
| Refunded | Your choice, for full and partial refunds. A refund doesn't cancel the subscription by itself |
| Disputed | Your choice; many pause access until it's settled |

### Prove an event is genuine
Verify the signature against the raw request body before parsing it, compare secrets in constant time, and reject anything unsigned.

### Match the payer by your own account id
Set the id when you create the checkout and read it back from the subscription. People often pay with a different email address.
- **In Stripe:** put it in `subscription_data.metadata`. Metadata on the Checkout Session itself isn't copied to the subscription, so the webhook would find nothing.
- **Check:** pay using an email that isn't the account's. The right account gets access.

### Allow one open checkout per account
Lock the account, then ask the provider, not your own record, for open checkouts and live subscriptions. Your record can be seconds behind. Reuse the open checkout, close any extras, and refuse a new one while a subscription is live.
- **Seen:** two browser tabs could start two subscriptions for the same person.
- **Check:** open checkout in two tabs and try to pay in both.

### Cover the gap between paying and being told
The customer returns seconds before the event arrives. Show "confirming your payment", poll the server, and give a way forward if it takes too long.
- **Seen:** people who had just paid were sent straight back to the pricing page.
- **Check:** delay the webhook by 30 seconds and complete a payment.

### Give a trial once, and say what happens next
In the code that creates the checkout, look for any earlier subscription, in any state, under the stored customer and under other customers with the same verified email. Add the trial only if there is none. Stripe leaves cancelled subscriptions out of its list unless you ask for `status: 'all'`. Without a trial, say the card is charged today.
- **Check:** cancel during a trial and subscribe again. The second checkout has no trial.

### Never trust a price from the browser
The client sends a plan name. The server looks up the price. Store money as whole minor units (cents) with its currency.

### Keep test purchases separate, but don't block App Review
Mark each purchase as real or test, and leave test ones out of revenue. With a web provider, production refuses test-mode events. Apple is the exception: its reviewers buy in the sandbox using your live app, so a sandbox purchase there must still unlock the features.
- **Breaks when:** production ignores every sandbox purchase, the reviewer pays, nothing unlocks and the update is rejected.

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
