# Chapter 065: Troubleshoot Common Stripe Integration Problems

Payment bugs are stressful because customers and money may be involved. A disciplined investigation is safer than changing code until the error disappears. Start with the exact operation, environment, provider object, request ID, and application state. Then isolate whether the problem is configuration, request data, customer action, webhook delivery, local processing, or reconciliation.

Use current Stripe error and webhook documentation because exact SDK exceptions and Dashboard screens can change. Never share API keys, webhook secrets, full card details, or raw customer payloads in logs or support messages.

## Learning goals

You will learn to:

- follow a repeatable troubleshooting sequence;
- distinguish authentication, permission, validation, rate-limit, and server errors;
- diagnose a webhook signature or delivery problem;
- retry safely with idempotency and application-level state;
- investigate “paid but pending” and duplicate-payment reports;
- gather useful sanitized diagnostics for escalation.

## 1. Use a repeatable investigation sequence

For any payment incident:

1. **Identify the operation.** Was it Checkout Session creation, PaymentIntent confirmation, refund, subscription update, transfer, or webhook processing?
2. **Identify the environment.** Is the application in local development, a sandbox, staging, or live mode?
3. **Find the local record.** Record the internal order/customer/subscription ID and current status.
4. **Find the Stripe object.** Use the stored PaymentIntent, Session, Invoice, Refund, Subscription, Transfer, or Account ID.
5. **Find the request/event.** Use the Stripe request ID, event ID, timestamp, endpoint, and response status.
6. **Compare states.** What does your database say? What does Stripe say? What did the customer see?
7. **Check side effects.** Did fulfillment, a refund, or a transfer already happen?
8. **Choose a safe action.** Retry, ask for customer action, replay an event, reconcile, or escalate.
9. **Record the outcome.** Save only sanitized identifiers and diagnosis, not credentials or full payment data.

Do not repeat a payment operation merely because the browser showed an error. The first request might have succeeded even though the response was lost. Check provider state and use the same idempotency key for a retry of the same logical operation.

## 2. Understand common API error categories

The exact exception class depends on the SDK and language, but these categories are useful:

| Category | Common meaning | First checks |
| --- | --- | --- |
| Authentication error | Missing, invalid, expired, or wrong-environment key | Secret store, key status, account, test/live pairing |
| Permission error | Key is valid but lacks an operation's permission | Restricted-key permissions and request logs |
| Invalid request | Bad parameter, unsupported value, object mismatch, or invalid state | Request payload, currency/amount, API version, object IDs |
| Rate limit | Too many requests in a time window | Request volume, retries, backoff, caching, concurrency |
| Network timeout | Client does not know if the operation completed | Retrieve state and retry idempotently |
| Stripe/server error | Temporary failure or provider-side issue | Request ID, Workbench logs, safe retry policy |
| Card/payment failure | Issuer or payment method did not complete payment | PaymentIntent/invoice status, decline guidance, customer action |

Do not display raw exception text to the customer. Translate it into a safe message and retain a redacted diagnostic in restricted logs.

### Authentication error

Check that the server is loading a secret key, not a publishable key; that it belongs to the expected sandbox/live mode and account; and that the deployment secret was updated. Never print the full key to check it. If the key may have leaked, rotate it and review request logs rather than merely editing an environment variable.

### Permission error

A restricted key can authenticate successfully but lack access to a resource or operation. Review the exact endpoint and method, key permissions, and recent request logs. Grant only the missing permission required by that service. Do not solve a permission error by giving every service full access.

### Invalid request

Check required parameters, object IDs, currency formatting, amount minor units, status transitions, and whether the object belongs to the active account/environment. For example, a test-mode PaymentIntent cannot be retrieved with a live-mode key. Confirm that the server—not the browser—constructs trusted prices and IDs.

### Rate limit

Avoid immediate tight-loop retries. Use bounded exponential backoff with jitter for retryable operations, respect retry headers when available, reduce duplicate polling, and use webhooks for state changes instead of repeatedly retrieving the same object. Keep idempotency keys stable for retried create/update operations.

## 3. Diagnose webhook signature failures

A signature verification failure usually means one of these values is wrong:

- raw request body bytes;
- Stripe-Signature header;
- endpoint signing secret.

The raw body must be the exact UTF-8 body Stripe sent. Middleware that parses JSON and serializes it again can change whitespace, encoding, or key order. In frameworks where middleware runs in order, register the webhook route before JSON parsing or configure the framework to preserve the raw body.

The local Stripe CLI listener secret and the Dashboard/Workbench endpoint secret are different. Use the secret printed by the active CLI listener for local forwarding, and the secret belonging to the registered endpoint in that environment for production. Both may begin with whsec, so do not choose based only on prefix.

Troubleshooting steps:

1. Confirm the endpoint path is the one receiving the request.
2. Confirm the header name and value extraction.
3. Confirm the exact raw body is passed to Stripe's SDK verifier.
4. Confirm the signing secret matches this endpoint and environment.
5. Check for whitespace/newline around the secret in the secret store.
6. Verify the server clock is reasonably synchronized.
7. Reproduce locally with Stripe CLI and compare framework raw-body handling.

Never bypass signature verification to “get webhooks working.” That would let arbitrary callers forge payment events.

## 4. Diagnose webhook delivery and processing failures

Separate delivery from business processing:

- **Delivery problem:** Stripe cannot connect, receives a redirect, receives 4xx/5xx, or times out.
- **Verification problem:** endpoint receives request but signature check fails.
- **Queue problem:** endpoint accepts event, but worker does not process it.
- **Business mapping problem:** handler cannot map Stripe object/account to local order.
- **State problem:** event is processed but wrong transition or side effect occurs.

Inspect the endpoint's event-delivery view in Workbench and note the HTTP code. A 3xx redirect is still a failed webhook delivery; set the endpoint to the final URL. A 4xx can indicate the route is missing, access is blocked, or the request is rejected. A 5xx usually requires checking application logs. A timeout often means the handler performs too much work before responding.

The endpoint should verify the signature, durably persist or enqueue the event, and return 2xx promptly. Slow shipping, analytics, accounting, and email work should happen asynchronously. Track event IDs and make processing idempotent.

If an endpoint was unavailable, Stripe retries undelivered events automatically for a limited period. Stripe's current endpoint-management guide describes retries for up to three days and event listing for events from the last 30 days. For an outage, use the documented recovery approach, process the relevant backlog safely, and deduplicate against automatic retries that may arrive while manual recovery runs.

## 5. Retry safely with idempotency

Idempotency protects a single API operation from duplicate effects when a request is retried. Generate a unique, high-entropy key for one logical operation, store the relationship in your local database, and reuse that same key when retrying the operation.

Example naming concept:

~~~text
order:ord_82:create-checkout:v1
~~~

Do not use a customer's email address or another personal identifier in an idempotency key. Do not reuse one static key for unrelated orders. If the request parameters change, create a new logical operation with a new key rather than reusing the old key with different parameters.

Stripe API v1 idempotency keys are retained for at least 24 hours; after pruning, reuse can be treated as a new request. Therefore, the key does not replace your own long-term order uniqueness and reconciliation rules. Persist the Stripe object ID and local operation status.

## 6. Investigate “customer paid, order pending”

This common report is often a webhook or event-processing issue. Do not immediately create a second payment.

Check:

1. Is the correct live or sandbox account selected?
2. Does the PaymentIntent, Checkout Session, or Invoice show successful/paid state?
3. Does the object map to the expected internal order and amount?
4. Was the relevant event generated and delivered?
5. Did signature verification pass?
6. Is the event waiting in a queue or dead-letter record?
7. Did the handler reject an out-of-order or unknown event type?
8. Has fulfillment happened even if the order status is stale?

If provider state is successful and mapping is correct, process or replay through the idempotent recovery path. Then verify the local order and fulfillment state. Keep an audit record. If the provider state is pending, requires action, or failed, show the correct customer state and do not call it paid.

## 7. Investigate duplicate-payment reports

A customer can see a pending authorization and a completed payment, submit twice, or have two separate payment objects. Compare provider object IDs, statuses, amounts, timestamps, and refunds. Determine whether both transactions succeeded or one is only a pending authorization.

If a genuine duplicate payment exists:

- confirm the two objects are for the same order and currency;
- check whether a refund or dispute already exists;
- follow the refund approval process;
- ensure the local order is fulfilled once;
- add a guard against duplicate checkout submissions or unstable idempotency keys.

Do not ask for full card details. The customer should not have to prove a transaction with a CVC or banking password.

## 8. Common scenario playbook

| Symptom | Likely area | Safe next step |
| --- | --- | --- |
| Checkout creation returns authentication error | Wrong/missing key or environment | Check secret configuration and account/mode without exposing key |
| Request says permission denied | Restricted key scope | Inspect endpoint/method and grant the narrow required permission |
| Customer sees declined card | Issuer/payment method | Check PaymentIntent error; ask customer to correct details, use another method, or contact issuer as appropriate |
| Session created but no redirect | Client/server response handling | Verify server returned the Session URL to the correct browser request |
| Webhook signature fails locally | Wrong CLI secret or body mutation | Use current listener secret and raw body |
| Webhook receives 302 | Redirecting endpoint | Register the final HTTPS destination |
| Webhook returns 500 | Handler or dependency failure | Inspect sanitized logs; persist/queue then acknowledge |
| Webhook event duplicated | Retry behavior | Deduplicate by event ID and make side effects idempotent |
| Subscription access did not update | Billing event or entitlement sync | Inspect invoice/subscription status, event delivery, queue, and local mapping |
| Refund not visible | Refund status/bank delay | Check Refund object status and failure reason; explain issuer timing carefully |

## 9. Capture a useful diagnostic bundle

When escalating to engineering or Stripe Support, include:

- UTC timestamp and affected environment;
- internal order/account ID;
- Stripe object ID and request ID or event ID;
- operation and endpoint name;
- HTTP status and sanitized error type/code;
- webhook delivery status and last attempt;
- steps already attempted and their results.

Exclude secret keys, webhook secrets, authorization headers, full raw payloads, card numbers, CVCs, and unnecessary personal information. For account-specific issues, use an authenticated support channel and follow your organization's data-sharing policy.

## Exercises with answers

### Exercise 1: Timeout after create

Your request to create a Checkout Session times out. Should the app immediately send a new request with a new idempotency key?

**Answer:** No. The first request might have created the Session. Check local/provider state and retry the same logical operation with the same idempotency key. Reconcile if the result remains uncertain.

### Exercise 2: Webhook signature mismatch

Your local handler's secret begins with whsec, but verification fails. Name two likely causes.

**Answer:** The secret could belong to the Dashboard endpoint rather than the local Stripe CLI listener, or middleware may have modified the raw request body. Also verify header extraction and whitespace/environment.

### Exercise 3: Delivery shows 302

What should you change?

**Answer:** Configure Stripe to send directly to the final HTTPS URL. Redirect responses are not successful webhook deliveries.

### Exercise 4: Wrong amount

The API reports an invalid amount or currency. What should you inspect?

**Answer:** Verify the server's catalog calculation, currency minor-unit rule, lowercase ISO currency code, minimum amount, integer conversion, and whether the client-supplied amount was incorrectly trusted.

### Exercise 5: Missed webhook after outage

You manually process an event backlog while Stripe retries those same events. How do you avoid duplicate fulfillment?

**Answer:** Verify signatures for delivered requests, record event IDs with a uniqueness constraint, mark processing state durably, and make fulfillment idempotent. The manual recovery script and automatic retry path should share the same deduplication logic.

## Challenge: Run a production-safe incident drill

Simulate an outage where Stripe reports a successful payment, the webhook endpoint returns 500, and your order remains pending. Write the recovery plan and customer response.

### Worked solution

1. Open an incident and identify the time window, endpoint, environment, and affected orders.
2. Confirm Stripe object states and correlate them with local order IDs; do not issue replacement charges.
3. Fix the endpoint/worker failure and confirm the destination now accepts signed events.
4. List undelivered events for the outage window using Stripe's documented tooling/API and the narrow event types this integration handles.
5. Process through the same idempotent event handler used for automatic retries. Persist event IDs and avoid duplicate fulfillment.
6. Reconcile each affected order and confirm payment, local status, and fulfillment status independently.
7. Alert if any event cannot map cleanly; do not manually mark paid without verification.
8. Monitor delivery and queue age until backlog clears; record the cause and prevention action.
9. Tell customers: “We confirmed your payment and are restoring the order update. Please do not pay again. We'll send confirmation when fulfillment is ready.”

## Key takeaways

- Start with exact operation, environment, local state, Stripe object, and request/event ID.
- Authentication, permission, validation, rate-limit, timeout, and payment failures need different fixes.
- Webhook signature verification requires the exact raw request body and the secret for that endpoint/environment.
- Persist events before returning success; handle retries and duplicates idempotently.
- Use the same idempotency key for retries of one logical operation, but keep longer-term uniqueness in your database.
- Never create another payment until you understand the state of the first one.
- Escalate with sanitized IDs and timestamps, never keys or raw card data.

## Official references

- [Stripe error handling](https://docs.stripe.com/error-handling)
- [Manage webhook endpoints and delivery failures](https://docs.stripe.com/events/manage-webhook-endpoints)
- [Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Stripe API keys](https://docs.stripe.com/keys)
- [Stripe declines](https://docs.stripe.com/declines/card)
- [Stripe refunds](https://docs.stripe.com/refunds)
- [Stripe Workbench](https://docs.stripe.com/workbench)
