# Chapter 063: Capstone — Build a Recurring SaaS Billing Flow

This capstone designs a recurring billing flow for a small SaaS product. A customer chooses a monthly plan, completes a Stripe-hosted Checkout session, receives product access, and can later update payment details or cancel. The application must keep access synchronized with asynchronous subscription and invoice events.

Subscriptions are not simply payments that repeat. A subscription has a lifecycle: it can be incomplete, trialing, active, past due, paused, canceled, or otherwise changed. Invoices and payment attempts have their own states. Stripe's current Billing documentation and the configured product/price determine the exact behavior; this lesson focuses on a clear integration pattern.

## Project requirements

Build a SaaS app with a Basic monthly plan and a Pro monthly plan. The system must:

- keep plan prices and Stripe Price IDs on the server;
- let an authenticated user select a plan;
- create a subscription-mode Checkout Session;
- store the mapping between the local account and Stripe customer/subscription;
- grant features based on verified current subscription/entitlement state;
- respond to subscription and invoice webhooks;
- handle failed renewal and customer authentication;
- let customers manage billing through the Stripe Customer Portal;
- test trials, renewal, upgrade, cancellation, and payment failure using a sandbox and test clocks.

## Architecture

~~~text
Authenticated user selects plan
  -> application validates plan from server catalog
  -> application creates Checkout Session in subscription mode
  -> customer completes hosted Checkout
  -> signed webhook updates local subscription/entitlement state
  -> app grants plan features
  -> customer later uses Customer Portal to update or cancel
  -> signed billing events update access and notifications
~~~

The browser initiates a request but does not decide the amount, Stripe Price ID, subscription status, or access level. The server and verified provider state own those decisions.

## 1. Define plans and entitlements

Create a server-side catalog:

| Local plan | Stripe Price ID | Example features |
| --- | --- | --- |
| basic_monthly | price_basic_monthly | 3 projects, standard support |
| pro_monthly | price_pro_monthly | 25 projects, team sharing |

Do not accept a Price ID or amount from the browser without checking it against this catalog. A malicious user could otherwise request a cheaper price or a plan they are not allowed to buy.

Separate the billing plan from product permissions. A plan describes what Stripe bills for; an entitlement describes what the application allows. You can map Stripe's active entitlements or subscription/price data to internal feature flags. Make that mapping explicit and version-controlled.

Example:

| Provider state | Local access policy |
| --- | --- |
| trialing | Grant trial features until configured trial end |
| active and invoice paid as required | Grant paid plan features |
| incomplete or requires action | Do not grant paid features; guide customer to finish payment |
| past_due | Apply documented grace-period policy and notify customer |
| canceled at period end | Keep access until the effective end date if policy allows |
| canceled immediately or unpaid | Revoke according to product policy |

Do not assume that every state called active means every latest invoice has been paid in every possible flow. Check the relevant subscription and invoice state and define policy for trials, grace periods, and asynchronous payments.

## 2. Start checkout from the authenticated account

The browser sends a local plan key such as basic_monthly. The server:

1. authenticates the user;
2. verifies the user can start a subscription;
3. resolves the plan key to an approved Stripe Price ID;
4. finds or creates the corresponding Stripe customer;
5. creates a local pending checkout/subscription record;
6. creates a Checkout Session with subscription mode and the approved recurring price;
7. stores the returned Session ID and redirects the browser.

Conceptual request:

~~~json
{ "plan": "pro_monthly" }
~~~

Conceptual session:

~~~javascript
const plan = catalog.getAllowedPlan(request.body.plan);
const account = await requireAuthenticatedAccount(request);
const customer = await findOrCreateStripeCustomer(account);
const localAttempt = await billing.createPendingAttempt(account.id, plan.key);

const session = await stripe.checkout.sessions.create({
  mode: "subscription",
  customer: customer.id,
  line_items: [{ price: plan.stripePriceId, quantity: 1 }],
  success_url: APP_URL + "/billing/complete?session_id={CHECKOUT_SESSION_ID}",
  cancel_url: APP_URL + "/billing/cancelled",
  client_reference_id: account.id,
  metadata: { billing_attempt_id: localAttempt.id }
}, {
  idempotencyKey: "billing-attempt:" + localAttempt.id
});

await billing.attachSession(localAttempt.id, session.id);
return { url: session.url };
~~~

This is illustrative. Use your SDK version's supported parameter shapes, authenticate and authorize every request, and avoid putting sensitive personal details in metadata. Use a stable idempotency key for retries of the same logical attempt. Avoid creating multiple subscriptions when the customer double-clicks or refreshes.

## 3. Never grant durable access from the redirect alone

Checkout redirects the customer to a success or cancellation URL. The success page can tell the customer that signup is being finalized and can retrieve the account's current billing state from your server. It should not grant paid access merely because a URL contains a Session ID.

The server should verify that the Session belongs to the authenticated local account, then display the current local status. If the webhook has not arrived yet, show a pending state and refresh or invite the customer to check again. Do not expose a session's private data to anyone who guesses the ID.

## 4. Handle subscription and invoice webhooks

Subscription activity is asynchronous, so a production integration needs webhooks or an equivalent event destination. Verify the signature from the raw body, store the event ID, and process duplicates safely. Return a successful response after durable acceptance and perform slow work asynchronously.

Common event families include:

| Event family | Example use |
| --- | --- |
| customer.subscription.created/updated/deleted | Track subscription status, plan changes, cancellation |
| invoice.paid | Confirm a successful billing period and update access where appropriate |
| invoice.payment_failed | Notify customer and start configured recovery policy |
| invoice.payment_action_required | Ask customer to complete authentication |
| customer.subscription.trial_will_end | Send a trial-ending reminder |
| entitlements.active_entitlement_summary.updated | Synchronize feature access when using Stripe Entitlements |

Listen only to events that your integration needs and confirm exact event names and semantics in the current docs. Do not rely on receiving them in a particular order. Store provider IDs and event IDs, then apply idempotent state transitions.

Example event processing outline:

~~~text
verify signed request
save event ID with a uniqueness constraint
queue event for processing
return 2xx

worker:
  load the related subscription/invoice
  map Stripe customer to local account
  check current state and configured policy
  update billing snapshot and entitlement state atomically
  enqueue a deduplicated email/notification if required
~~~

If you use Stripe Entitlements, decide whether your application treats the entitlement summary event as the access source or maps subscription/price state itself. Avoid maintaining two independent systems that can grant conflicting access.

## 5. Handle failed renewals and authentication

When an invoice payment fails, the subscription may move through a configured recovery path. Use Stripe Billing settings such as automatic collection and Smart Retries where suitable, and define what the customer sees. Do not implement an uncontrolled loop that repeatedly creates charges.

A failure workflow can:

1. record invoice and subscription status;
2. notify the customer with a safe link to update the payment method;
3. allow any required authentication to be completed;
4. follow the configured retry schedule;
5. apply a documented grace-period or access policy;
6. alert support if the subscription becomes past_due or unpaid;
7. update entitlements from verified subsequent events.

The customer should not need to send card details to support. Use the hosted billing portal or another secure payment update flow. Authentication-required events need a customer action; silently retrying in the background cannot complete that action.

## 6. Add the Customer Portal carefully

The Stripe Customer Portal can let customers update payment methods, view invoices, change plans, or cancel, depending on your configuration. Create a portal session only for the authenticated local account and the matching Stripe customer. Never accept an arbitrary customer ID from the browser.

Decide:

- whether customers can cancel immediately or at period end;
- which plan changes are allowed;
- whether proration applies and how it is explained;
- whether customers can update billing details;
- whether invoice history should be visible;
- how portal changes update local entitlements.

Test changes from the portal in a sandbox and confirm your webhook handlers update the local application. Portal configuration is part of product policy, not just a settings page.

## 7. Test the subscription lifecycle with test clocks

Real months are too slow for testing monthly or annual billing. Stripe Billing test clocks let you simulate time in a sandbox and inspect renewals, trial endings, invoice creation, payment failures, and schedule changes. Test clocks are for lifecycle simulation; use ordinary unit tests for local business rules and test event triggers for individual handlers.

Create scenarios such as:

| Scenario | Verify |
| --- | --- |
| New monthly subscription | Customer, subscription, first invoice, local mapping |
| Trial starts | Trialing state and trial end date |
| Trial ends with successful payment | Invoice paid and correct plan access |
| Trial ends without a valid method | Reminder/failure/pause policy |
| Monthly renewal | New invoice and continued entitlement |
| Failed renewal | Retry configuration, notification, grace period |
| Authentication required | Customer action path works |
| Upgrade | Correct plan, proration, and feature mapping |
| Cancel at period end | Access remains only until the effective end |
| Immediate cancellation | Access updates according to policy |
| Duplicate/out-of-order events | No duplicate emails or inconsistent access |

Use synthetic test data and confirm the Dashboard is showing the intended sandbox. Stripe documents that synthetic CLI-triggered events test a handler but do not validate a complete subscription lifecycle; create actual sandbox subscriptions and advance test clocks for end-to-end billing behavior.

## 8. Store a local billing snapshot

Your application often needs a local snapshot for fast authorization and display:

| Field | Example |
| --- | --- |
| local_account_id | acct_17 |
| stripe_customer_id | cus_... |
| stripe_subscription_id | sub_... |
| plan_key | pro_monthly |
| status | active |
| current_period_end | provider timestamp |
| cancel_at_period_end | false |
| entitlement_version | 4 |
| last_event_id | evt_... |

Treat this as a synchronized view, not the only source of provider truth. Store when it was last updated, monitor stale records, and reconcile a sample or all active subscriptions according to your scale and operational needs. Keep customer personal data to a minimum.

## 9. Operate and support billing

Support should be able to find a local account by its internal ID, inspect the associated customer/subscription/invoice references, see the last event processed, and explain whether access is active, in trial, past due, or canceled. Do not make support staff infer status from a payment screenshot.

Monitor:

- new subscription completion rate;
- active subscriptions and renewals;
- invoice payment success/failure;
- action-required subscriptions;
- failed webhook delivery and processing lag;
- stale local billing snapshots;
- cancellations and churn reasons if collected appropriately.

Keep API keys and webhook secrets out of logs. Record event IDs and local account references for investigation.

## Exercises with answers

### Exercise 1: Browser selects the price

The browser sends a Stripe Price ID and an amount for the Pro plan. What should the server trust?

**Answer:** The server should map an approved local plan key to a server-configured Stripe Price ID and ignore the client amount. It should verify the user and prevent unauthorized plan selection.

### Exercise 2: Success URL

A user returns from Checkout, but the subscription webhook has not arrived. Should your app immediately unlock all Pro features?

**Answer:** No. Show a pending confirmation state and update access after verified provider state/webhook processing. The return URL alone is not proof.

### Exercise 3: Renewal fails

An invoice payment fails and requires customer authentication. What is a suitable next step?

**Answer:** Notify the customer using a secure link or portal flow to complete authentication/update payment details, follow configured Billing retries, and apply the documented access/grace policy. Do not create repeated uncontrolled charges.

### Exercise 4: Cancel at period end

Should the application revoke access the moment a customer schedules cancellation for the end of the billing period?

**Answer:** Not necessarily. If the policy is access through the paid period, retain access until the effective end date, then process the verified subscription update/deletion event and revoke.

### Exercise 5: Webhook order

Can the integration assume subscription.updated always arrives after invoice.paid?

**Answer:** No. Events can be retried or delivered out of order. Make handlers idempotent, inspect current provider state when needed, and avoid order-dependent state updates.

## Challenge: Complete a SaaS billing design

Design the monthly Pro plan flow. Include the data stored locally, Checkout Session behavior, webhook events, failed-payment policy, portal capabilities, test-clock scenarios, and what happens if a webhook worker is down.

### Worked solution

**Local data:** account ID, Stripe customer ID, subscription ID, plan key, status, period end, cancellation settings, last processed event ID, and entitlement snapshot/version.

**Checkout:** authenticated endpoint accepts only the local plan key. The server resolves a Price ID, creates or reuses the customer, creates a pending attempt, and creates a subscription-mode Checkout Session with an idempotency key tied to the attempt. The success page reads local state and may show pending.

**Events:** handle subscription creation/update/deletion, invoice paid/payment failed/action required, trial-ending notification, and entitlement changes if using Stripe Entitlements. Verify signatures, deduplicate, queue durably, and map the Stripe customer to the correct local account.

**Failure policy:** notify the customer, use configured retries, offer secure payment update/authentication, and apply an explicitly approved grace period. Do not grant or revoke access from an unverified redirect.

**Portal:** allow invoice history, payment-method updates, and cancellation at period end; enable plan changes only after defining proration and feature mapping. Create portal sessions only for the authenticated account's mapped customer.

**Test clock:** create an actual sandbox subscription, advance through trial end and renewal, test a failed renewal and a plan change, and verify event delivery and local access.

**Worker outage:** the endpoint verifies and durably queues events before returning success. Queue age and dead letters are monitored. When workers recover, they process events idempotently. A reconciliation job finds subscriptions whose local snapshot is stale; it reports mismatches for safe repair rather than silently granting access.

## Completion checklist

- [ ] Plan keys map to server-controlled recurring Price IDs.
- [ ] Checkout requires an authenticated account and uses subscription mode.
- [ ] Local account/customer/subscription mapping is stored securely.
- [ ] Success redirect is not the access-control decision.
- [ ] Webhooks verify signatures, deduplicate events, and tolerate retries/order variation.
- [ ] Entitlement policy covers trial, active, past_due, paused, canceled, and unpaid states used by the product.
- [ ] Failed payments and authentication-required invoices have customer recovery paths.
- [ ] Customer Portal is restricted to the correct authenticated customer.
- [ ] Test clocks cover trial, renewal, failure, upgrade, cancellation, and webhook behavior.
- [ ] Support, monitoring, and reconciliation procedures are documented.

## Key takeaways

- Subscriptions combine recurring invoices, payment attempts, subscription status, and application entitlements.
- The server maps local plan keys to trusted Stripe Price IDs.
- Use verified webhooks for asynchronous lifecycle updates; a Checkout redirect does not grant access.
- Define access for trial, active, past-due, canceled, paused, and unpaid states.
- Use the Customer Portal for secure billing self-service when its configuration matches your product policy.
- Test lifecycle changes with actual sandbox subscriptions and test clocks, not only isolated synthetic events.
- Make event queues, retries, notifications, and entitlements idempotent and observable.

## Official references

- [Build a subscriptions integration](https://docs.stripe.com/billing/subscriptions/build-subscriptions)
- [Using webhooks with subscriptions](https://docs.stripe.com/billing/subscriptions/webhooks)
- [Test your Billing integration](https://docs.stripe.com/billing/testing)
- [Stripe Customer Portal](https://docs.stripe.com/customer-management)
- [Stripe Entitlements](https://docs.stripe.com/billing/entitlements)
- [Stripe Checkout](https://docs.stripe.com/payments/checkout)
