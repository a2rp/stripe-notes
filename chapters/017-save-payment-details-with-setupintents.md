# 17. Save payment details with SetupIntents

A SetupIntent tracks a flow for preparing a payment method for future use. It is different from a PaymentIntent: the setup flow is not itself a charge for a new order. The customer may need to authenticate, complete a redirect, or accept a payment mandate before the method is ready for the intended future use.

Use a SetupIntent only when your product has a clear reason to save a payment method and you have designed the consent, security, and later-payment behavior around it.

## Learning goals

After this chapter, you should be able to:

- explain when to use a SetupIntent;
- distinguish setup from collecting a payment now;
- connect a setup flow to the intended Stripe Customer;
- handle customer confirmation and asynchronous results;
- retain evidence of consent and avoid promising guaranteed future success;
- test setup failure, cancellation, and future-use scenarios.

## Setup vs payment

Use a PaymentIntent to track a payment attempt for a purchase. Use a SetupIntent when the goal is to set up a payment method for future use without charging the customer in that setup flow. For a payment that happens now and should also prepare a method for future use, use the appropriate PaymentIntent configuration for that integration rather than creating an unrelated setup flow by guesswork.

Examples:

- A signed-in customer chooses “save this method for my next purchase.”
- A subscription flow needs to prepare a method for future recurring invoices.
- A service collects a method before a trial ends, with clear disclosure of the later billing terms.

The method must support the desired use, and the flow can vary by country, payment method, and applicable requirements. Read Stripe's current setup and future-use guidance before building a customer-facing promise.

## Consent and clear customer expectations

Before setup, tell the customer what they are agreeing to. Depending on the use, the customer should understand:

- whether a payment will happen now or later;
- what action or event can trigger a later payment;
- how the amount is calculated or where it will be shown;
- the expected timing or billing schedule;
- how to cancel, remove the method, or manage the subscription;
- whether a mandate or other authorization is required.

Do not hide future billing terms in vague text such as “save for convenience.” Record the consent or mandate outcome required by your product and region. Legal obligations vary; obtain appropriate review for real billing terms.

## Associate setup with a customer

A SetupIntent can be associated with a Stripe Customer. If the setup succeeds, Stripe can attach the resulting payment method according to the supported flow. Your server should use the Stripe Customer ID mapped to the authenticated local user. Do not accept a Customer ID from the browser as authoritative.

Your database should keep a local mapping such as:

```text
user_id: user_83
stripe_customer_id: cus_example
setup_intent_id: seti_example
payment_method_id: pm_example
consent_record_id: consent_2026_17
environment: test
```

The exact consent record depends on your business and applicable obligations. Store only necessary information and protect it under your privacy and retention policies.

## High-level setup flow

```text
1. Customer chooses to save a payment method and sees clear future-use terms.
2. Authenticated server loads the user's Stripe Customer.
3. Server creates a SetupIntent with settings appropriate to the intended future use.
4. Server saves its ID and returns its client secret to the authorized browser.
5. Stripe.js collects details and confirms the setup, handling required actions.
6. Server receives and verifies the result, then records the method association.
7. Later payment logic uses the method only as permitted and handles authentication/failure.
```

The exact API fields vary with the payment method and integration. Follow the relevant Stripe guide instead of copying generic parameters from a different flow.

## Example server outline

```js
async function beginSavedMethodSetup(user) {
  const stripeCustomerId = await getMappedStripeCustomerId(user.id);
  const consent = await db.consents.requireCurrentSavedMethodConsent(user.id);

  const setupIntent = await stripe.setupIntents.create({
    customer: stripeCustomerId,
    metadata: {
      internal_user_id: user.id,
      consent_record_id: consent.id,
    },
  });

  await db.paymentSetups.create({
    userId: user.id,
    stripeSetupIntentId: setupIntent.id,
    consentId: consent.id,
    status: "pending",
  });

  return { clientSecret: setupIntent.client_secret };
}
```

This code is illustrative. Choose the correct future-use settings, idempotency key, consent handling, and method-specific behavior from current Stripe documentation. Protect the client secret, validate access, and handle the external-request/local-database partial-failure case.

## Confirm the SetupIntent on the client

Use the Stripe.js method documented for your integration and supported payment methods. The customer may need to authenticate or complete a redirect. Display a pending state and do not tell them the method is saved until your server has confirmed the setup result.

A SetupIntent client secret should be sent only to the customer session authorized to complete that setup. Do not log or store it in long-lived browser storage. Never send the server's secret API key.

## What setup success does and does not guarantee

When a SetupIntent reaches its successful state, the setup flow completed according to Stripe's result and the method may be associated with the intended Customer. That does not guarantee every future payment will succeed. A future charge may be declined, require customer authentication, fail because the method is no longer valid, or be affected by payment-method rules.

Your later charging flow should handle errors, notify the customer appropriately, and use verified events to update billing state. Do not mark a subscription paid merely because a method was saved.

## Handle asynchronous completion

Do not depend only on the browser returning from confirmation. The customer might close the tab, the network might fail, or a method might complete asynchronously. A server webhook can process the appropriate SetupIntent event. Verify the webhook signature, map the event to the local setup operation, and update the method association idempotently.

If the customer refreshes or retries, inspect the existing setup operation before creating another. Use idempotency and local status tracking to avoid confusing duplicate SetupIntents.

## Manage and remove saved methods

If your product lets customers save a method, plan how they can see, update, or remove it. A removal action should update Stripe and your local mapping consistently. Do not simply hide the method in your UI while leaving it available to future billing without a clear product reason and customer notice.

When a method is detached or a Customer is deleted, update your application's state and handle active subscriptions or pending invoices according to your product rules. Always check current Stripe behavior for the method and object.

## Common mistakes

- **Using SetupIntent to take the current purchase payment:** Setup is not a charge for the new order.
- **Saving without a clear explanation or consent:** Future-use terms need to be understandable and appropriately recorded.
- **Creating setup for the wrong Customer:** Use the authenticated user's server-side mapping.
- **Treating setup success as guaranteed future payment:** Later payments can still fail or require action.
- **Marking saved from a browser callback alone:** Verify on the server or process a verified event.
- **Ignoring mandate and method-specific rules:** Follow the current guide for each payment type.
- **Creating a new SetupIntent on every retry:** Persist and reuse/reconcile the intended setup operation safely.
- **No remove/manage experience:** Design the full lifecycle of saved data, not just enrollment.

## Exercises

Try these questions, then check the answers.

1. What is the main purpose of a SetupIntent?
2. When might a PaymentIntent with future-use configuration be more appropriate than a SetupIntent?
3. Name four pieces of information a customer may need before agreeing to future payment use.
4. Why should the browser not choose the Stripe Customer ID for a setup?
5. Does SetupIntent success guarantee that a later charge will succeed?
6. What should the application do if the customer closes the browser during setup?
7. Why should a saved-method feature include a remove or manage path?
8. How does a SetupIntent differ from saving a raw card number in your own database?

### Exercise answers

1. It tracks preparing a payment method for future use without charging for a new purchase in that setup flow.
2. When the customer is paying now and the same flow also needs to prepare the method for future use. Use the documented configuration for that payment integration.
3. Whether charged now or later, trigger/timing, amount or calculation, recurring schedule, cancellation/removal, and any required mandate are examples.
4. The browser can be manipulated. The server must authenticate the user and use its own trusted local mapping.
5. No. The future payment can be declined, require additional authentication, or fail for other method-specific reasons.
6. Keep setup pending until the server receives or retrieves a trusted result; process verified events independently of browser return.
7. Customers need control over stored methods, and the application must keep Stripe and local state consistent with product and policy requirements.
8. Stripe's supported flow handles payment data and setup state; storing raw card credentials creates unnecessary security and compliance risk.

## Worked challenge: save a method for a future invoice

**Scenario:** A SaaS product offers a free trial and wants to collect a payment method at signup for billing when the trial ends. The team plans to create a SetupIntent but has no billing disclosure and shows “Your subscription is paid” after setup.

**Solution:**

1. Define the trial end date, renewal amount/currency, billing cadence, cancellation process, and customer notice before implementing the flow.
2. Present the future billing terms clearly and obtain the necessary consent or mandate for the method and region.
3. Authenticate the user and retrieve the user's mapped Stripe Customer on the server.
4. Create a SetupIntent with the documented configuration for future off-session use and save its ID and local signup/consent association.
5. Return the client secret only to the authorized user session and confirm with Stripe.js, handling authentication or redirects.
6. Mark the method setup complete only after server verification or a signed event. Keep the subscription/trial status distinct from payment status.
7. At trial end, create the invoice or payment according to the billing flow. Handle failed or authentication-required payment, notify the customer, and update access based on the product's rules.
8. Provide cancellation and payment method management. Test setup abandonment, failed setup, later decline, authentication requirement, and event retry.

The correct customer message is “Your payment method is ready for the trial's stated billing terms,” not “your subscription is paid.”

## Key takeaways

- SetupIntents prepare methods for future use; they do not collect the current purchase payment.
- Explain and record the intended future use and any required mandate.
- Associate setup with the authenticated user's Stripe Customer from the server.
- Setup success does not guarantee a later charge will succeed.
- Verify setup server-side, handle asynchronous results, and support method management.

## Official references

- [SetupIntents](https://docs.stripe.com/payments/setup-intents)
- [SetupIntent API](https://docs.stripe.com/api/setup_intents)
- [Save and reuse payment methods](https://docs.stripe.com/payments/save-and-reuse)
- [Set up future payments](https://docs.stripe.com/payments/save-and-reuse?platform=web)
- [Stripe webhook events](https://docs.stripe.com/webhooks)
