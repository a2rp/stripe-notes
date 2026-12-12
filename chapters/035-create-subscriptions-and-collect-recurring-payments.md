# 35. Create subscriptions and collect recurring payments

Creating a subscription starts an ongoing billing relationship between a Stripe Customer and one or more recurring Prices. The initial invoice may require immediate payment, customer authentication, or other setup depending on the configuration. Renewals happen later according to the subscription's billing schedule.

This chapter shows a common Checkout-based subscription flow and the core decisions a product must make before collecting recurring payments.

## Learning goals

After this lesson, you should be able to:

- create a subscription checkout from a server-selected recurring Price;
- associate the subscription with the authenticated local user;
- explain why the initial invoice and subscription have separate states;
- plan for future renewals and customer authentication;
- track Stripe subscription IDs and local entitlements;
- test initial and recurring payment outcomes.

## Choose the creation path

You can build subscriptions using Stripe Checkout or create subscriptions through the API with a custom payment UI. Checkout can simplify initial subscription collection and customer authentication. A custom flow provides more control but requires careful handling of invoice PaymentIntents, client confirmation, trials, and errors.

Choose based on customer experience and supported features. Use the current Stripe subscription guide for your exact integration. Do not choose an API flow only because a short snippet looks simpler.

## Configure the offer before coding

Decide:

- which recurring Price the customer selects;
- the billing interval, currency, and amount;
- whether a trial or introductory term applies;
- whether a payment method is required at signup;
- when access begins and ends;
- how failed initial payment and renewal are handled;
- how the customer can cancel or change the plan.

Show the terms clearly before the customer confirms. Future recurring use and any trial conversion should be understandable at checkout.

## Server-selected Checkout Session

The browser should submit a local plan code or selection. The server authenticates the user, maps the selection to an active recurring Price, and creates a Checkout Session in subscription mode.

```js
app.post("/api/subscriptions/checkout", requireUser, async (req, res) => {
  const plan = await db.plans.findPurchasable(req.body.planCode);
  if (!plan || !plan.stripeRecurringPriceId) {
    return res.status(400).json({ error: "Plan is not available" });
  }

  const customerId = await ensureStripeCustomer(req.user);
  const signup = await db.subscriptionSignups.createPending({
    userId: req.user.id,
    planCode: plan.code,
    environment: "test",
  });

  const session = await stripe.checkout.sessions.create({
    mode: "subscription",
    customer: customerId,
    line_items: [{ price: plan.stripeRecurringPriceId, quantity: 1 }],
    success_url: `${APP_BASE_URL}/subscription/complete?session_id={CHECKOUT_SESSION_ID}`,
    cancel_url: `${APP_BASE_URL}/plans`,
    client_reference_id: signup.id,
  });

  await db.subscriptionSignups.attachSession(signup.id, session.id);
  res.json({ url: session.url });
});
```

This is illustrative. Add idempotency, safe retry, origin validation, error handling, and the correct customer/plan mapping. Do not trust browser-supplied Price IDs, amount, Customer IDs, or subscription state. Use current SDK and Checkout parameters.

## Initial payment is a separate outcome

Creating a Session or Subscription does not necessarily mean the first invoice has been paid. The customer may abandon checkout, require authentication, or have a failed payment. Your application should wait for the appropriate Stripe events and check the subscription and invoice/payment state before granting paid access.

An initial free trial can create a subscription before a payment is collected. Define whether the user gets trial access and what happens when the trial ends. If payment method collection is required for the trial, explain that future billing clearly.

## Store the local mapping

When Stripe creates the Subscription, map its ID to the local user, plan, and signup/order record. A Checkout Session can also be linked to the subscription and invoice. Persist identifiers as they become available through the verified event or server retrieval flow.

```text
app_subscription_id: apps_123
user_id: user_83
stripe_customer_id: cus_example
stripe_subscription_id: sub_example
stripe_checkout_session_id: cs_example
plan_code: team_monthly
status: pending
```

Store the environment/account context and enough purchase-time plan information to explain the customer's agreement. Do not grant access based only on a browser query parameter.

## Initial and renewal payments

The initial invoice and each renewal are separate billing cycles. A subscription may continue while an invoice is past due or requires customer action according to configuration. Decide how to handle each state:

- initial payment succeeds;
- initial payment requires authentication;
- initial payment fails;
- renewal succeeds;
- renewal fails and may be retried;
- customer updates their payment method;
- subscription is canceled or reaches its end date.

Use relevant invoice and subscription events. Access policy is yours: some businesses provide a grace period; others limit access quickly. Communicate the policy before billing.

## Direct subscription API alternative

A direct API flow can create a Subscription with a recurring Price and a Customer. It may create an invoice and an invoice PaymentIntent that the customer must confirm. Payment behavior settings affect what happens when the first invoice cannot be paid immediately or requires action.

Use Stripe's current guide to decide the payment behavior and client confirmation flow. Do not create a subscription in a route and immediately return “active” without inspecting the invoice/payment outcome. Custom integrations must handle SCA, mandates, failures, and asynchronous events correctly.

## Webhook-driven access

Subscription access should be updated by a verified server-side event handler or a trusted retrieval/reconciliation process. Common relevant event families include subscription updates and invoice payment results; the exact list depends on your access model.

Your handler should:

1. verify signature and deduplicate event ID;
2. find the local subscription by Stripe ID and account/environment;
3. fetch current resource state if an event snapshot is insufficient;
4. update local subscription and entitlement records transactionally;
5. queue customer communication or access jobs idempotently;
6. reconcile missing or out-of-order transitions.

## Common mistakes

- **Creating subscriptions with a browser Price ID:** Map a local plan to an active trusted Price on the server.
- **Granting access on a Checkout success redirect:** Verify subscription and initial invoice state.
- **Assuming `active` means every invoice is paid:** Inspect the relevant invoice/payment context.
- **Ignoring trial conversion:** Explain future billing and handle the end-of-trial event.
- **Confusing Session ID with Subscription ID:** Store the correct object relationships.
- **No renewal failure policy:** Decide grace, messaging, retry, and access behavior.
- **Assuming saved method guarantees future collection:** Later payments can fail or require authentication.
- **No idempotency for signup retry:** Repeated requests can create duplicate subscriptions.

## Exercises

Try the questions, then check your answers.

1. What is the purpose of a recurring Price in subscription creation?
2. Why should the server map a local plan code to a Stripe Price ID?
3. Does a successful browser redirect prove the initial invoice was paid?
4. What records should the app map to its local user after subscription creation?
5. Name four lifecycle cases the subscription access policy should handle.
6. Why might a direct subscription API flow need client-side confirmation?
7. What should happen if two subscription signup requests arrive for the same user and plan?
8. Why should future trial billing terms be clear at signup?

### Exercise answers

1. It defines the recurring billing terms such as amount, currency, and interval for the subscription item.
2. Client input is untrusted; the server ensures the plan is active, eligible, and mapped to the correct recurring terms.
3. No. The redirect is a UI result. Verify the subscription, invoice, and payment state on the server.
4. Local signup/order, Stripe Customer, Checkout Session, Subscription, plan code, environment/account context, and relevant invoice/payment identifiers.
5. Initial success/failure/action required, trial, renewal success/failure, past due, cancellation, and scheduled end are examples.
6. The initial invoice may require authentication or other customer action before payment completes.
7. Use a stable signup operation, idempotency, and a database constraint/lock to avoid duplicate subscriptions.
8. The customer needs to understand when and how the trial becomes paid and how to cancel or manage billing.

## Worked challenge: implement monthly plan signup

**Scenario:** A user selects `pro_monthly`. The browser currently posts the Price ID and then grants access on the `/success` route.

**Solution:**

1. Authenticate the user and accept a stable local plan code rather than an arbitrary Stripe Price ID.
2. Load the active plan from trusted storage and verify its recurring Price, currency, and availability.
3. Create a local signup operation with an idempotency identity so duplicate requests do not create multiple subscriptions.
4. Retrieve or create the user's Stripe Customer using a server-side mapping.
5. Create a Checkout Session in subscription mode with the selected server-owned Price and configured trusted return URLs.
6. Save the Session ID; return only its hosted URL.
7. On return, show “checking subscription” and call the authenticated server endpoint.
8. Use signed events to map the resulting Subscription and initial invoice/payment state to the user. Grant access only according to the documented local policy.
9. Handle trial, initial authentication, failure, renewal failure, cancellation, and duplicate event cases in tests.

The Price and access decision remain server-owned, and the browser redirect no longer decides billing status.

## Key takeaways

- A subscription uses recurring Prices and creates billing activity over time.
- Choose Checkout or direct API based on the complete integration requirements.
- Initial invoice/payment state must be checked separately from Session creation.
- Store local user, plan, Customer, Session, and Subscription mappings.
- Use verified events and an explicit access policy for renewals, failures, trials, and cancellation.

## Official references

- [Build subscriptions](https://docs.stripe.com/billing/subscriptions/build-subscriptions)
- [Subscription Checkout](https://docs.stripe.com/payments/checkout/subscriptions)
- [Create a Subscription](https://docs.stripe.com/api/subscriptions/create)
- [Subscription webhooks](https://docs.stripe.com/billing/subscriptions/webhooks)
- [Stripe Billing overview](https://docs.stripe.com/billing)
