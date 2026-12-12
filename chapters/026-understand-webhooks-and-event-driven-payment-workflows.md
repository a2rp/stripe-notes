# 26. Understand webhooks and event-driven payment workflows

A webhook is an HTTP notification sent from Stripe to an endpoint on your server when an event occurs. It lets your application react to changes without keeping a browser page open or repeatedly asking Stripe whether something happened. Webhooks are essential for payment methods and billing flows where the final result can arrive asynchronously.

This chapter explains events, endpoint responsibilities, delivery reality, and how to design a workflow before writing the handler code.

## Learning goals

After this chapter, you should be able to:

- explain what a Stripe event and webhook endpoint are;
- distinguish API responses from asynchronous event notifications;
- identify the events your application actually needs;
- design a webhook flow that records, verifies, and processes events safely;
- account for retries, duplicate delivery, and event order;
- keep webhook secrets private and test endpoint behavior.

## What is an event?

An event is a record that describes something that happened to a Stripe resource. Event names generally combine a resource and action, such as `payment_intent.succeeded` or `customer.subscription.updated`. An event contains a snapshot of data associated with that change, including an event ID, type, creation time, and resource data.

Events are created by Stripe. Your webhook endpoint is where Stripe sends selected events so your application can automate work. Seeing an event in the Dashboard does not prove that your server received or processed it.

## Why use webhooks?

Some payment flows complete after the customer's browser has left. A customer may authorize a bank redirect, close the tab, and the final result may arrive later. Subscriptions renew in the background without the customer visiting your site. A webhook lets your server react to these changes.

Common uses include:

- update a local order when a payment reaches a final state;
- grant or suspend access when a subscription changes;
- record a refund or dispute for support;
- send an invoice or order notification;
- reconcile a balance or payout event.

Use only the events needed for your business process. Listening to every possible event increases noise and makes handlers harder to review.

## API response and webhook are different signals

An API response answers the request your application just made. A webhook reports an event to your endpoint, possibly later and independently of the original browser request. Both can be useful, but they solve different timing problems.

For example, after creating a PaymentIntent, the API may return its ID and current state. A later `payment_intent.succeeded` event can notify your server that the payment completed. Your application should use the local mapping between the order and PaymentIntent to apply its own state transition.

Do not assume a webhook arrives before or after a particular browser redirect. The server must handle events independently and the UI can query the local order status.

## Define a small event contract

Before adding an endpoint, write down:

1. Which business decision depends on the event?
2. Which Stripe event type is relevant according to the current integration guide?
3. What local record identifies the order, customer, invoice, or subscription?
4. What state transition is allowed?
5. What side effect should run, and how will it be deduplicated?
6. What should happen if required local data is missing?

Example:

```text
Event: payment result for a PaymentIntent
Lookup: payment_attempt.stripe_payment_intent_id
Guard: order is eligible to become paid
Update: record paid state and payment timestamp
Side effect: enqueue fulfillment once
Fallback: retain event for retry/reconciliation if mapping is missing
```

The correct event can differ by integration. Checkout, PaymentIntents, subscriptions, Connect, and delayed methods have different event needs. Follow the relevant Stripe product guide.

## Webhook endpoint responsibilities

A production handler generally needs to:

1. receive the exact request body required for signature verification;
2. verify the signature using the endpoint's signing secret;
3. reject invalid requests;
4. identify the event type and object;
5. persist the event or deduplication key reliably;
6. apply a safe local state transition;
7. queue slow or external side effects rather than blocking the HTTP response;
8. return a successful response once the event is durably accepted;
9. return an error when it could not safely record/process the event so Stripe can retry according to its delivery behavior.

Signature verification is covered in Chapter 27. Do not trust a JSON body just because it claims to be from Stripe.

## Keep the handler fast and resilient

Webhook requests have delivery timeouts. Avoid performing lengthy email sending, shipping API calls, or complex reports directly inside the request path. A common design verifies and records the event, updates the necessary local state, enqueues work, then returns promptly.

The endpoint must not return success before the event is durably recorded if a crash afterward would lose the event. Use a database transaction or durable queue strategy appropriate to your system. If a downstream operation fails, retry that operation independently and idempotently.

## Duplicate delivery and event order

Stripe can retry event delivery. Your endpoint should expect the same event to arrive more than once. Store processed event IDs under a uniqueness constraint or use another robust deduplication method. Apply order updates and fulfillment idempotently.

Events can also arrive in an order your application did not expect. Do not blindly overwrite current state with an older event snapshot. Retrieve current resource state when necessary, compare timestamps/version context, or define monotonic transitions that ignore stale updates.

The correct approach depends on the resource. For payment fulfillment, avoid a transition that can mark an already fulfilled order unpaid because an older event arrived later.

## Separate environments and endpoint secrets

Test and live webhooks use separate endpoints or configuration, and each endpoint has its own signing secret. Keep the webhook secret in server-side protected configuration. Do not reuse an API secret key for webhook verification; they are different credentials.

Label logs with environment and account context. A test event should not update a live order. If an integration serves multiple Stripe accounts, retain the account context needed to find the correct local mapping.

## Events and browser experience

The browser may return before the webhook is processed. Avoid blocking a success page forever or pretending that a pending order is paid. Provide an authenticated status endpoint that reads the local order state and can show pending, paid, failed, or action-required status.

If the customer closes the page, the webhook still needs to complete the server-side workflow. Send email or fulfill based on the durable order state, not on whether the browser was open.

## Common mistakes

- **Treating an event as authenticated JSON:** Verify the signature.
- **Listening to every event:** Subscribe only to events needed by your workflow.
- **Returning success before durable work is recorded:** A crash can lose the event.
- **Doing slow fulfillment inline:** Queue work and make it retryable.
- **Assuming exactly-once delivery:** Plan for duplicates.
- **Assuming event order:** Handle stale and out-of-order updates deliberately.
- **Reusing API keys as webhook secrets:** Keep credential purposes separate.
- **Updating live records from test events:** Separate environments and mappings.

## Exercises

Try the questions before checking the answers.

1. What is a Stripe webhook?
2. How is a webhook different from the response to an API request your server just made?
3. Name three business processes a webhook might trigger.
4. Why should a webhook handler verify a signature?
5. Why must event processing be idempotent?
6. What can happen if your endpoint returns success before saving the event durably?
7. How should a server handle events that arrive out of order?
8. Why should test and live webhook secrets be separate?

### Exercise answers

1. An HTTP notification Stripe sends to your server when a subscribed event occurs.
2. The API response answers a synchronous request; the event is delivered independently and may arrive later, even without an open browser.
3. Update order state, grant subscription access, record refunds/disputes, send notifications, or reconcile payouts.
4. A body can be forged. Signature verification confirms the event came from the configured Stripe endpoint using its secret.
5. Stripe may retry delivery and your own queue can retry jobs; duplicate processing must not create duplicate fulfillment or state changes.
6. Stripe believes the event was accepted and may stop retrying while your server crash loses it, leaving the local system out of sync.
7. Use resource-aware transition rules, current-state retrieval when needed, and protection against stale updates; do not blindly overwrite state.
8. They protect different environments and prevent a test event from being confused with a live event. Each endpoint's signature must be verified with its own secret.

## Worked challenge: design a payment webhook workflow

**Scenario:** A store marks orders paid only when the browser visits `/success`. Some customers close their browser after paying, and orders remain pending.

**Solution:**

1. Identify the Stripe object your integration uses and select the appropriate payment event types from the current Stripe docs.
2. Create a public HTTPS webhook endpoint on the server and configure a test endpoint first.
3. Verify each request signature with the endpoint-specific signing secret and reject invalid signatures.
4. Store the event ID and payload needed for processing in a durable event table or queue. Do not store unnecessary personal or payment data.
5. Find the local payment attempt using the Stripe object ID and environment/account context.
6. Apply an allowed payment/order transition in a database transaction and record the event as processed.
7. Enqueue one fulfillment job with a unique key for the order. Make the job and downstream provider call idempotent.
8. Return a successful response only after the event is durably accepted. Retry internal work safely when downstream services are unavailable.
9. Change the success page to query the local order status and show a pending message if the webhook has not arrived yet.
10. Test duplicate delivery, invalid signature, event delay, missing order mapping, database outage, and customer browser close.

The webhook allows the server to complete payment processing even when no customer browser returns.

## Key takeaways

- Webhooks notify your server about asynchronous Stripe events.
- Choose only events needed for business decisions and verify every signature.
- Persist events durably, process duplicates idempotently, and account for event order.
- Queue slow work and protect fulfillment from retries.
- Keep test/live endpoints and secrets separate; make the browser read backend status.

## Official references

- [Stripe webhooks](https://docs.stripe.com/webhooks)
- [Webhook event types](https://docs.stripe.com/api/events/types)
- [Webhook signature verification](https://docs.stripe.com/webhooks/signature)
- [Handle Checkout fulfillment](https://docs.stripe.com/checkout/fulfillment)
- [Webhook endpoint API](https://docs.stripe.com/api/webhook_endpoints)
