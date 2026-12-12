# 40. Enable self-service with the Customer Portal

The Stripe Customer Portal gives customers a hosted place to manage supported billing tasks. Depending on your configuration, customers can update payment methods or billing details, view invoices, change a subscription, or cancel. A portal can reduce support work, but it should be configured to match your product's policies and connected to your application's account access rules.

This chapter explains how to create a portal session safely, decide which actions to expose, and keep your local subscription state synchronized.

## Learning goals

After this chapter, you should be able to:

- describe the Customer Portal's role in a billing integration;
- configure allowed customer actions intentionally;
- create a portal session only for the authenticated customer's Stripe Customer;
- understand that the portal URL is temporary and should be treated carefully;
- use webhooks to update local subscriptions after customer changes;
- test cancellation, plan update, and payment method flows.

## What the Customer Portal can do

The portal can provide a Stripe-hosted interface for selected billing tasks. Depending on configuration, it can support:

- viewing invoice history;
- updating payment methods;
- updating allowed customer details;
- canceling subscriptions immediately or at a billing period end;
- changing to approved products/prices;
- applying eligible promotion codes;
- collecting cancellation feedback.

Features depend on configuration, account, integration, and current Stripe support. Enable only actions that fit your product. A customer should not be able to select a plan your application cannot provision.

## Configure policy before enabling features

For each action, decide what behavior customers may expect:

- Which billing details can they update?
- Can they change Price or quantity? Which choices are allowed?
- Does a plan change take effect now or at a future date?
- How are prorations handled?
- Does cancellation end access immediately or at period end?
- Can they update payment method for an invoice that's past due?
- Where do they return after leaving the portal?

Set the portal configuration to match those policies. The portal's options do not automatically update your application entitlements unless your backend processes the resulting events.

## Create a portal session on the server

Your server should authenticate the user, retrieve the Stripe Customer ID from its local mapping, and create a session. Never accept an arbitrary Stripe Customer ID from the browser.

```js
app.post("/api/billing/portal", requireUser, async (req, res) => {
  const customerId = await db.users.getStripeCustomerId(req.user.id);
  if (!customerId) return res.status(404).json({ error: "Billing profile not found" });

  const session = await stripe.billingPortal.sessions.create({
    customer: customerId,
    return_url: `${APP_BASE_URL}/account/billing`,
  });

  res.json({ url: session.url });
});
```

This is an illustrative server-side pattern. Add the appropriate configuration ID if your account uses multiple portal configurations, validate the return URL from trusted settings, and follow the current SDK/API docs. Return only the session URL required for navigation.

## Treat the portal URL carefully

A portal session URL grants access to a customer billing experience. Create it only after authorization, return it only to the intended signed-in customer, and avoid logging or storing it. Do not place it in a public page, shared ticket, or analytics event.

The portal is a hosted user flow, not an authorization substitute for your application. Your own routes must continue to verify user ownership for private data and entitlements.

## Synchronize changes through events

Customers can make changes in the portal outside your application. Use verified Stripe webhook events to update local subscription, invoice, and payment method state. Do not rely on the browser returning to `return_url` as the only signal that the customer changed a plan or canceled.

The event handler should:

1. verify the signature and deduplicate the event;
2. map the Customer/Subscription to a local user;
3. retrieve current state if the event snapshot is insufficient;
4. apply an allowed local transition;
5. update entitlements according to the effective date;
6. send any necessary product-specific communication idempotently.

## Cancellation behavior

Configure whether cancellation is immediate or at the billing period end, and make the resulting access policy clear. If a customer cancels at period end, they may keep access until the agreed date. Immediate cancellation can have different proration behavior. Use current Stripe settings and your policy; do not infer refund behavior from cancellation.

If you collect a cancellation reason, treat it as feedback, protect it appropriately, and use it to improve the product rather than as a barrier that traps the customer.

## Plan changes

If the portal allows customers to change plans, restrict the product/Price list to options the application supports. Configure proration and timing intentionally. Preview or clearly communicate the billing effect where appropriate. Update local entitlements only after Stripe confirms the effective subscription change and any required payment succeeds.

If product access depends on features beyond the plan name, map each allowed Stripe Price to a local plan/entitlement policy.

## Common mistakes

- **Using a browser Customer ID:** Load the Stripe mapping from the authenticated user's server-side record.
- **Enabling every portal feature by default:** Restrict actions to supported product policies.
- **Treating portal return as proof of change:** Use verified events and current state.
- **Logging the portal URL:** Treat it as a customer access link.
- **Offering unsupported prices:** Align portal choices with your app's entitlement mappings.
- **Confusing cancellation with refund:** Keep the workflows separate.
- **Revoking access immediately for scheduled cancellation:** Respect the effective date.
- **No webhook coverage:** Portal changes can happen outside your site.

## Exercises

Try the questions, then check the answers.

1. Name four actions the Customer Portal may support, depending on configuration.
2. What must the server verify before creating a portal session?
3. Why should a portal URL not be logged or shared in a support ticket?
4. If a customer cancels at period end, when might access end?
5. Why should portal plan choices be limited to mapped Prices?
6. Is returning to your app's `return_url` sufficient evidence of a subscription change?
7. What should the webhook handler do when it receives a portal-driven update?
8. Does the Customer Portal replace your app's authorization checks?

### Exercise answers

1. Invoice history, payment-method update, customer detail update, plan change, promotion code, and cancellation are examples.
2. Authenticate the user and load the Stripe Customer ID from their trusted local mapping; also use approved configuration and return URL.
3. It grants access to a customer billing flow and could expose account information or actions.
4. At the configured period-end/effective date according to the subscription and product access policy, not necessarily at the time of the click.
5. The app needs to know which entitlements/features and billing terms correspond to each Stripe Price.
6. No. The customer may not return, and the return is not a trusted payment/subscription update signal.
7. Verify signature, deduplicate, map to local records, retrieve current state if needed, update subscription/entitlements idempotently.
8. No. Your own routes must still authenticate users and authorize their resources.

## Worked challenge: launch self-service cancellation

**Scenario:** A SaaS app wants customers to update payment methods and cancel at period end. The team plans to create portal sessions using a Customer ID from the request body and revoke access when the customer returns.

**Solution:**

1. Enable only payment-method update and period-end cancellation in the portal configuration; leave plan changes disabled until mappings and proration policy are ready.
2. Authenticate the user and load their mapped Stripe Customer ID from the database. Ignore any Customer ID submitted by the browser.
3. Create a portal session on the server with a return URL built from trusted application configuration.
4. Return the session URL to that signed-in user and do not log or persist the URL.
5. When the user returns, show current billing status from the backend. Do not revoke access based on the return event.
6. Process subscription update/deletion events with signature verification and idempotency. Update local `cancel_at_period_end` and effective period end.
7. Preserve access until the configured effective date, then revoke according to product policy.
8. Test cancellation, repeated portal launch, browser close, duplicate events, payment method update, and cross-user access attempts.

The portal handles the billing UI while your backend still enforces identity, stores current subscription state, and applies access changes at the correct time.

## Key takeaways

- The Customer Portal provides self-service billing actions configured by your business.
- Create sessions on the server for the authenticated user's mapped Customer.
- Treat portal URLs as access links and keep them out of logs and public channels.
- Sync customer changes through verified events and current resource state.
- Align cancellation dates, plan options, and entitlements with your product policy.

## Official references

- [Stripe Customer Portal](https://docs.stripe.com/customer-management)
- [Customer Portal integration](https://docs.stripe.com/customer-management/integrate-customer-portal)
- [Create a portal session](https://docs.stripe.com/api/customer_portal/sessions/create)
- [Portal configuration](https://docs.stripe.com/api/customer_portal/configurations)
- [Subscription webhooks](https://docs.stripe.com/billing/subscriptions/webhooks)
