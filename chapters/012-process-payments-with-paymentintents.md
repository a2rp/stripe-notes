# 12. Process payments with PaymentIntents

A PaymentIntent is Stripe's object for tracking a payment attempt from creation through its result. It is useful because a payment is not always a single request followed by an immediate yes or no. A customer might need to authenticate, choose a payment method, return from a redirect, or wait for a delayed payment result.

This chapter introduces the PaymentIntent lifecycle and shows the responsibilities of the server and browser. It focuses on a direct integration; later chapters compare Checkout and custom Elements experiences.

## Learning goals

By the end, you should be able to:

- explain why a PaymentIntent tracks a lifecycle instead of just a charge call;
- create a PaymentIntent on the server using a trusted order amount;
- understand common PaymentIntent states at a high level;
- pass only the appropriate client secret to the intended client;
- avoid treating browser completion as final fulfillment authority;
- plan for errors, retries, and asynchronous outcomes.

## Why use a PaymentIntent?

A traditional mental model says: “send a card, get success or failure.” Real payment flows can involve more steps. A PaymentIntent records the payment attempt and its state while Stripe and the customer complete those steps. The object helps your server, client, and webhook handler coordinate around one payment lifecycle.

The status may indicate that a PaymentIntent is waiting for a payment method, ready for confirmation, waiting for customer action, processing, succeeded, or canceled. Exact transitions depend on the integration and payment method. Read the current API documentation and do not assume every method follows the same sequence.

## Architecture: server creates, client confirms, server verifies

A common custom integration follows this shape:

```text
Browser submits product choice
        |
        v
Server authenticates user, loads trusted price, creates local order
        |
        v
Server creates PaymentIntent and saves its Stripe ID
        |
        v
Server returns the PaymentIntent client secret to the intended browser
        |
        v
Stripe.js collects/confirms payment details and handles customer action
        |
        v
Server verifies final status and processes relevant events
        |
        v
Application fulfills the correct local order exactly once
```

The secret API key never goes to the browser. The PaymentIntent client secret is a different value used by a customer-facing flow to complete that specific payment. Treat it carefully: expose it only to the intended customer session, avoid logging it, and do not confuse it with a server API secret.

## Create from trusted server-side order data

The client should submit a product identifier or cart selection, not a trusted final price. The server calculates the amount and currency from its catalog and creates the local order before asking Stripe to process it.

```js
app.post("/api/orders/:orderId/payment-intent", requireUser, async (req, res) => {
  const order = await db.orders.findOwnedPendingOrder(
    req.params.orderId,
    req.user.id
  );

  if (!order) return res.status(404).json({ error: "Order not found" });

  const intent = await stripe.paymentIntents.create({
    amount: order.amountMinor,
    currency: order.currency,
    customer: order.stripeCustomerId || undefined,
    metadata: { internal_order_id: order.id },
    automatic_payment_methods: { enabled: true },
  });

  await db.orders.attachStripePaymentIntent(order.id, intent.id);

  res.json({ clientSecret: intent.client_secret });
});
```

This is a learning sketch, not complete production code. Add idempotency, concurrency handling, input validation, error mapping, authorization, and recovery for the case where Stripe creates the PaymentIntent but the database save fails. Use the current SDK and API documentation for exact parameters and supported payment methods.

Do not accept `amount` or `currency` directly from the browser. Do not return the PaymentIntent object wholesale if your client needs only the client secret and a small amount of display state.

## Confirm on the client

The client uses Stripe.js or another supported client SDK to collect payment details and confirm the PaymentIntent. The exact method depends on your chosen UI and payment methods. Stripe's UI can handle sensitive payment data and customer actions without your server receiving raw card credentials.

Conceptually:

```js
const { clientSecret } = await response.json();

const result = await stripe.confirmPayment({
  elements,
  clientSecret,
  confirmParams: { return_url: `${location.origin}/payment/return` },
});

if (result.error) {
  showSafePaymentMessage(result.error.message);
}
```

This simplified example assumes an Elements integration. Follow the current Stripe.js guide for your exact payment flow, including redirect behavior and confirmation parameters. Client errors should be translated into a safe, helpful message; they should not be used as the only record of payment outcome.

## Understand the lifecycle at a high level

Some common states include:

- **`requires_payment_method`:** The payment needs a method or a previous attempt did not complete.
- **`requires_confirmation`:** The PaymentIntent needs a confirmation step, depending on the integration.
- **`requires_action`:** The customer must complete an additional action such as authentication.
- **`processing`:** The payment method or provider is still processing.
- **`succeeded`:** The payment completed successfully according to Stripe's state.
- **`canceled`:** The PaymentIntent was canceled and should not be treated as a successful payment.

These are useful concepts, not a substitute for the current status documentation. Your application should use an explicit mapping from Stripe state to local state, and it should allow asynchronous transitions where supported.

Example local state mapping:

| Stripe state observation | Example local order state |
|---|---|
| PaymentIntent created, no final result | `awaiting_payment` |
| Customer action or provider processing | `payment_pending` |
| Verified successful payment | `paid` |
| Failed attempt with order still retryable | `payment_failed` or `awaiting_payment` |
| Canceled payment | `payment_canceled` |

Choose local names that make sense for your product. Do not set `paid` just because the browser displayed a success message.

## Client secret safety

The PaymentIntent client secret is designed for the client flow associated with that PaymentIntent. It is not the same as your secret API key, but it is still sensitive to the payment attempt. Return it only after verifying the current user may act on the order. Do not place it in logs, analytics, public URLs, or long-lived storage. Avoid sending it to unrelated users or exposing it in support screenshots.

If your route accepts an order ID, verify that the order belongs to the authenticated user before returning its client secret. Guessable order IDs must never act as authorization.

## Errors, retries, and repeated requests

A network timeout can occur after Stripe processes a request but before your server receives the response. A user can also double-click the pay button or refresh the page. These situations can create duplicate PaymentIntents or confusion if the application creates a new object for every request.

Use a stable server-side operation and an appropriate idempotency approach for create requests. Persist the relationship between the local order and PaymentIntent. Before creating another object, check the existing state and follow a deliberate retry policy. Chapter 21 covers idempotency in depth.

Handle errors in layers:

- server configuration and authentication errors should be logged safely and fixed by operators;
- validation errors should be returned in a useful, non-sensitive form;
- payment failures should let the customer choose another supported method or retry when appropriate;
- timeouts should trigger safe reconciliation, not blind duplicate creation;
- asynchronous results should be processed through verified server-side events.

## Fulfillment and webhooks

For an application, a client-side confirmation result is not the only source of truth. The browser can close, lose connectivity, or be manipulated. Your server should retrieve or otherwise verify the relevant Stripe state and process the appropriate webhook events with signature verification and idempotency.

When Stripe reports a successful payment, your handler should locate the local order using a trusted mapping, check that the order is in a state that can be paid, and ensure fulfillment happens once. The webhook chapters explain signature verification, retries, event ordering, and duplicate delivery.

## Common mistakes

- **Creating a new PaymentIntent on every page refresh:** Use a stable order/payment operation and safe retry strategy.
- **Trusting a client amount:** Derive amount and currency on the server.
- **Exposing the secret API key:** Only the appropriate client secret belongs in the customer flow.
- **Treating `processing` as `succeeded`:** Wait for the appropriate final result.
- **Fulfilling from a success page alone:** Use trusted server-side payment state and events.
- **Returning a client secret before ownership checks:** Authenticate and authorize the order first.
- **Assuming one state sequence for every method:** Payment methods can require different actions and timing.
- **Ignoring the database failure after Stripe succeeds:** Build persistence recovery and reconciliation.

## Exercises

Try each question before reading the answers.

1. Why does a PaymentIntent have a lifecycle rather than just a boolean `paid` field?
2. Which system should decide the amount and currency used to create the PaymentIntent?
3. What is the difference between a secret API key and a PaymentIntent client secret?
4. The PaymentIntent is `processing`. Should your order be shipped immediately? Explain.
5. A customer reaches `/payment/success`. What evidence should the server use before marking the order paid?
6. What can happen if Stripe creates an intent but your database write fails?
7. Why should a server check order ownership before returning a client secret?
8. A browser returns an error after a timeout. Should the server always create a brand-new PaymentIntent?
9. Name three types of failures a robust integration should handle.

### Exercise answers

1. Payments can require methods, confirmation, customer action, processing, retries, or cancellation. A state machine represents those transitions more accurately than a single boolean.
2. The trusted server, using its catalog/order data and validated business rules.
3. The secret API key authenticates server API requests and must stay private. The client secret enables a customer flow for one specific PaymentIntent and should be disclosed only to the authorized customer session.
4. Not by default. `processing` is not a final success state; wait for the supported final result and event flow.
5. Retrieve or verify the relevant Stripe payment state and process the appropriate verified event, then associate it with the authorized local order.
6. Stripe may have a PaymentIntent that the app has not mapped to its order. The app needs idempotent retry or reconciliation so it can recover the association safely.
7. Otherwise one user might obtain another user's payment-flow credential by guessing or altering an order ID.
8. No. A timeout can occur after Stripe processed the request. Check existing state and retry using an appropriate idempotency design.
9. Configuration/authentication, validation, customer/payment failure, network timeout, duplicate requests, webhook retry, and asynchronous outcomes are examples.

## Worked challenge: implement a safe payment-start route

**Scenario:** A store's browser sends `orderId` and `amount` to `/pay`. The server creates a PaymentIntent every time the endpoint is called and returns the full object. The order is sometimes marked paid from the browser's redirect page.

**Solution outline:**

1. Require an authenticated user and load the order by both `orderId` and owner ID.
2. Reject orders that are already paid, canceled, or otherwise not eligible for payment.
3. Ignore the submitted amount. Load amount and currency from the server's trusted order/catalog calculation.
4. Check whether the order already has an active PaymentIntent and retrieve its state. Reuse or replace it only according to documented rules and an explicit policy.
5. Use an idempotency key derived from a stable server-side order/payment attempt ID to protect against duplicate creation.
6. Create the PaymentIntent on the server, save its ID and environment, and recover safely if the database write fails.
7. Return only the client secret and any minimal UI fields needed by the authorized browser.
8. After confirmation, show an informative pending or result page. Fulfill only after server-side verification and an idempotent event handler updates the local order.
9. Test duplicate clicks, refreshes, network timeouts, customer action, declines, processing states, and webhook retries.

This changes the route from “create something and trust the redirect” into an order-bound, recoverable payment flow.

## Key takeaways

- PaymentIntents track a payment attempt across confirmation, customer action, processing, and final outcomes.
- Create them from trusted server-side order data.
- Keep the secret key private; disclose a client secret only to the authorized payment flow.
- Handle retries and partial failures without creating accidental duplicate work.
- Use verified server-side state and events for fulfillment decisions.

## Official references

- [PaymentIntents overview](https://docs.stripe.com/payments/payment-intents)
- [Create a PaymentIntent](https://docs.stripe.com/api/payment_intents/create)
- [PaymentIntent status](https://docs.stripe.com/api/payment_intents/object#payment_intent_object-status)
- [Stripe.js payment confirmation](https://docs.stripe.com/js)
- [Handle payment events](https://docs.stripe.com/webhooks)
