# 16. Confirm payments and handle client-side states

Payment confirmation is the step where your application asks Stripe to complete a payment with the chosen method. It can finish immediately, require customer action, redirect to another site or app, remain processing, or fail. A reliable user experience makes those states clear without pretending the browser is the final authority for order fulfillment.

This chapter focuses on modeling the client-side flow and connecting it to server-side state. Use the confirmation method documented for your particular Stripe UI and payment method; do not mix snippets from incompatible integration types.

## Learning goals

By the end, you should be able to:

- identify the main states in a payment confirmation experience;
- provide clear feedback during customer action and redirects;
- distinguish a client-side result from a server-confirmed order state;
- design safe retry and abandonment behavior;
- test failure, processing, and return paths as well as success.

## The customer can experience more than success or failure

A simple boolean is not enough to describe the payment journey. The browser may be loading the payment component, validating input, confirming a method, waiting for authentication, navigating away, or showing a result from the server. Your order may independently be unpaid, pending, paid, canceled, or refunded.

Keep UI states and order states distinct:

```text
UI state: submitting
Order state: awaiting_payment

UI state: redirecting_to_bank
Order state: payment_pending

UI state: checking_with_server
Order state: payment_pending

UI state: confirmation_from_server
Order state: paid
```

The UI describes what the customer should see now. The order state is the durable business record managed by your backend.

## A simple client state machine

One possible UI state model:

```text
idle
  -> submitting
      -> validation_error -> idle
      -> customer_action_required -> redirecting / authenticating
      -> processing -> checking_status
      -> immediate_result -> checking_status
      -> recoverable_error -> idle

checking_status
  -> paid
  -> pending
  -> failed_with_retry
```

The exact state names are yours. The important point is to represent transitions deliberately rather than setting a generic `success = true` after a promise resolves.

## Confirmation result and server truth

Stripe.js confirmation results help your page respond to the interaction. They are valuable for immediate UI messages and customer-action handling. But the browser can be closed, modified, disconnected, or returned to a URL manually. For an order decision, your backend should verify payment state using the appropriate Stripe API or verified webhook event and then update the local record.

The return page should call an authenticated endpoint such as:

```text
GET /api/orders/ORD-2048/payment-status
```

The server should verify the current user owns the order and return only a safe status. It should not accept a client-provided claim such as `paid=true` as evidence.

## User-facing messages

Use messages that are specific but do not leak internal information:

| Situation | Example message |
|---|---|
| Submitting | “Confirming your payment…” |
| Customer action | “Complete the verification step to continue.” |
| Redirect return | “You’re back. We’re checking your payment status.” |
| Still processing | “Your payment is processing. We’ll update this order when the result is available.” |
| Recoverable failure | “The payment did not complete. Check your details or try another method.” |
| Confirmed success | “Payment confirmed. Your order is being prepared.” |

Avoid telling the customer to retry repeatedly if the result is unknown. A retry could create a second payment attempt. Give a status-check option or support path for uncertain outcomes.

## Disable duplicate actions and preserve recoverability

When the customer submits, temporarily disable the payment button and expose a busy state. This protects against accidental double-clicks, but it is not a replacement for backend idempotency. Network retries, browser refreshes, and duplicate tabs can still create repeated requests.

If the request fails before confirmation, tell the customer what they can safely do next. If the outcome is uncertain due to a timeout, check the existing order and PaymentIntent before creating a replacement. Keep the order ID and payment attempt visible to the backend, not only in browser state.

## Redirects and return handling

Some payment methods require a redirect for customer authentication or bank approval. The browser may not return even when the provider eventually reports a result. Design your order flow so the webhook can update the order independently of the return page.

When the customer returns:

1. show a checking state rather than assuming success;
2. retrieve the local order through an authenticated endpoint;
3. poll with a sensible limit or offer refresh/support if the state remains pending;
4. let the backend report the latest verified status;
5. avoid exposing another customer's order by checking ownership.

Do not put sensitive payment data or a secret API key in the return URL. Use only the identifiers and parameters the documented integration requires, and treat them as references, not authorization.

## Failed attempts vs failed orders

A payment attempt can fail while the order remains valid and retryable. Your system should distinguish an individual failed attempt from a permanently canceled or expired order. A new payment attempt may be allowed if the order is still valid, inventory is available, and the customer chooses to retry.

Store attempt history when useful:

```text
order_id: ORD-2048
attempt: 1
payment_intent_id: pi_example_1
observed_outcome: requires_payment_method
```

Your data model can preserve the payment attempts without letting one failure erase the order or accidentally mark it fulfilled.

## Accessibility for dynamic states

Dynamic payment status should be announced to assistive technology. Use appropriate live regions or status elements, keep focus predictable, and do not move focus unexpectedly when errors appear. Ensure the busy state is perceivable and the customer can understand how to continue after a redirect or validation failure.

Test with keyboard navigation and a screen reader. Check long translated messages and zoomed layouts. A status visible only by changing a button color is not enough.

## Common mistakes

- **One `success` state for every confirmation response:** Model action, processing, and final server-confirmed states.
- **Marking paid in a browser callback:** Use trusted backend verification.
- **Creating another payment on every retry:** Check existing attempts and use idempotency.
- **Treating a failed attempt as a canceled order:** Separate payment attempt state from order lifecycle.
- **Assuming redirect return always happens:** Let verified server events update the order without the browser.
- **Polling forever:** Use bounded checks and a useful pending/support experience.
- **Disabling the button without feedback:** Announce what is happening and restore it appropriately.
- **Exposing raw error objects:** Show safe messages and log sanitized diagnostic details.

## Exercises

Try these questions before reviewing the answers.

1. Why should UI state and order state be stored or modeled separately?
2. The confirmation call returns without a client error. Should the app immediately ship the item?
3. What should the success/return page do before displaying a final paid state?
4. How can a backend webhook update an order if the customer never returns from a redirect?
5. Why is disabling the pay button not enough to prevent duplicate payment creation?
6. Give one example of a failed payment attempt where the order might remain retryable.
7. How can a screen reader user learn that a payment is still processing?
8. What should the app do when a network timeout makes the payment result uncertain?

### Exercise answers

1. The UI represents temporary interaction feedback; the order is a durable business record that only the backend should update from trusted payment evidence.
2. No. Verify the PaymentIntent or relevant event on the server and apply fulfillment rules only when the payment state is confirmed.
3. Query the backend through an authenticated route, verify ownership, and show a pending/checking message until the server confirms the state.
4. Stripe sends the event to your server independently of the browser. A verified, idempotent webhook can locate the order and update it.
5. Duplicate tabs, retries, refreshes, or direct API calls bypass the button. The backend needs idempotency and order-state checks.
6. A customer mistypes information or a method is declined; the customer may be allowed to retry with another method while the order remains valid.
7. Announce the changing status through a semantic status or live-region element and provide clear text, not only a visual indicator.
8. Check the existing PaymentIntent/order state, reconcile with Stripe, and use the same safe operation/idempotency strategy rather than blindly creating another payment.

## Worked challenge: make the return page trustworthy

**Scenario:** A site redirects to `/thanks?order=ORD-2048` and the page immediately marks the order paid. Customers sometimes return before their bank transfer completes. Anyone can edit the query string.

**Solution:**

1. Treat the URL order value as an untrusted lookup hint. Require a signed-in user or another secure order-access mechanism and verify ownership on the server.
2. On page load, show “Checking payment” and request the order status from an authenticated backend route.
3. The backend loads the local order, checks its stored Stripe object mapping, and retrieves current status or relies on the latest verified webhook update according to the architecture.
4. Return a minimal state such as `pending`, `paid`, or `action_required`; do not return secret keys or another customer's details.
5. If pending, provide a bounded refresh/check action and explain that the result can take time. Do not create a new payment merely because the page is still pending.
6. Verify webhook signatures and make event processing idempotent so the event can update the order even if the browser closes.
7. Fulfill once only after the backend's payment policy confirms success; store fulfillment status to prevent duplicates.
8. Test manual query edits, another user's order ID, delayed result, missed redirect, duplicate event, and repeat page load.

Now the return page improves the customer experience without becoming the authority for payment state.

## Key takeaways

- Payment confirmation has multiple states; model them explicitly.
- Client-side results drive immediate UI, while server-side verification drives order state.
- Redirects can be interrupted; webhooks must work without a returning browser.
- Make retry behavior safe and distinguish attempt failures from order cancellation.
- Communicate status accessibly and avoid telling a customer to repeat an uncertain payment.

## Official references

- [Payment status and lifecycle](https://docs.stripe.com/payments/paymentintents/lifecycle)
- [Confirm a payment with Stripe.js](https://docs.stripe.com/js/payment_intents/confirm_payment)
- [Handle payment events](https://docs.stripe.com/webhooks)
- [Payment Element integration](https://docs.stripe.com/payments/payment-element)
- [Stripe testing](https://docs.stripe.com/testing)
