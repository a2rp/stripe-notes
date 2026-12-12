# Chapter 058: Monitor Payments, Events, and Integration Health

A payment integration can look healthy while orders quietly remain pending, webhook deliveries fail, or an API key starts receiving permission errors. Monitoring helps you notice these problems before customers report them. The goal is not to collect every possible metric. It is to make important payment states visible, detect when something breaks, and give the on-call person a safe way to investigate.

This chapter uses a small online store as an example. Adapt the events and thresholds to your payment methods and business rules. Stripe event names and Dashboard features evolve, so use the current Stripe event catalog and Workbench documentation when configuring a live system.

## Learning goals

By the end, you can:

- identify the health signals a payment system should expose;
- monitor API requests, webhook delivery, and local order state together;
- choose useful events and alerts without subscribing to everything;
- correlate an internal order with Stripe requests and events safely;
- investigate an order that appears stuck or paid incorrectly;
- plan reconciliation when webhooks or application processing fail.

## 1. Monitor the whole payment lifecycle

Payment health is not one number. A checkout may be created successfully, require customer authentication, complete asynchronously, and then wait for fulfillment. Measure the journey from the application's point of view:

1. checkout started;
2. payment object created;
3. customer confirms or takes an action;
4. payment succeeds, fails, or remains pending;
5. verified event reaches the application;
6. order state is updated once;
7. fulfillment or entitlement is granted;
8. finance can reconcile the transaction.

If you only monitor API response codes, you can miss a webhook handler that is down. If you only monitor webhook delivery, you can miss an order-processing bug after receipt. If you only count completed orders, you may not notice a rise in declines or authentication failures. Track meaningful stages and connect them with safe identifiers.

## 2. Choose a small set of service-health signals

Start with four categories.

### Customer and payment outcomes

- checkout attempts and completion rate;
- payment success, decline, and authentication-required rates;
- delayed payments still pending beyond the expected time;
- refund and dispute activity;
- customer-visible error rate.

### Stripe API health

- request volume and latency by operation;
- authentication and permission failures;
- invalid-request errors;
- rate-limit responses and retry outcomes;
- network timeouts or server errors.

### Event pipeline health

- webhook delivery attempts and failures;
- endpoint response codes and latency;
- events received, verified, queued, and processed;
- queue depth and age of oldest event;
- duplicate events detected;
- events that cannot be matched to an internal order.

### Business consistency

- orders pending longer than expected;
- paid orders without fulfillment;
- fulfillment records without a verified payment;
- local totals that do not reconcile with Stripe reports or balance activity;
- payout and refund exceptions awaiting review.

For each signal, define what “normal” means using your own baseline. A sudden failure-rate change may be significant even if the absolute number is small. Avoid copying arbitrary thresholds from another business.

## 3. Choose event destinations deliberately

Stripe can send event notifications to registered webhook destinations. In current Stripe guidance, you choose the payload format, event types, endpoint, and scope in Workbench. Most new integrations are directed toward thin events; some integrations use snapshot events when they need the object state as it appeared at event time or previous attributes. Review the current documentation and the SDK support for your chosen format.

Subscribe only to event types that your application handles. For example, a one-time payment workflow may need events for completed checkout or successful/failed payment, while a subscription system also needs relevant invoice and subscription lifecycle events. An event you do not process creates noise without increasing reliability.

Design an event inventory:

| Event group | Why you listen | Handler action |
| --- | --- | --- |
| Payment success/failure | Update payment and order state | Validate object/order relationship; transition once |
| Checkout completion | Record completion of hosted checkout | Retrieve or validate the session and map to order |
| Subscription/invoice | Track recurring billing state | Update access and notify customer according to policy |
| Refund/dispute | Update support and finance views | Record state and create an owned follow-up task |

The exact event types depend on the integration and should be checked in Stripe's current event catalog. Do not assume every related event arrives in a fixed order. A created event may be delivered after an updated event, and the same delivery can be retried.

## 4. Make webhook processing observable

A reliable webhook endpoint should perform a few steps that can be measured independently:

1. Receive the HTTP request and preserve the raw body.
2. Verify the signature using the endpoint's signing secret.
3. Record the event ID and type safely.
4. Durably queue or process the event.
5. Return a successful 2xx response promptly after safe acceptance.
6. Apply the business transition idempotently.
7. Record completion or a retryable failure.

If you acknowledge before saving or queuing the event, a crash may lose the work. If you perform a long external operation before returning, Stripe may time out and retry. Use a durable queue or transactional outbox where appropriate, then let a worker handle slower tasks.

Useful webhook metrics include:

- accepted, signature-rejected, and unsupported event counts;
- time from event receipt to processing completion;
- queue depth and oldest unprocessed event age;
- retry attempts and dead-letter count;
- duplicate event count;
- endpoint success, client-error, and server-error rates.

Never log signing secrets, API keys, full webhook payloads containing unnecessary personal data, or authorization headers. Log the event ID, event type, internal order ID if known, processing status, and a correlation/request ID.

## 5. Correlate an internal order with Stripe

Your support team needs a safe way to answer “what happened to order 82?” Create a correlation chain:

| Local system | Provider or job reference |
| --- | --- |
| Internal order ID | Stripe Checkout Session or PaymentIntent ID |
| Stripe object | Stripe request ID or event ID |
| Payment state | Fulfillment job ID |

Store relationships in the database rather than relying only on a customer email. Use an internal order identifier in Stripe metadata when appropriate, but keep metadata minimal and non-sensitive. Do not use metadata as your only source of truth or place secrets, full addresses, or private notes there.

When an API request fails, preserve the Stripe request ID and safe error category so an engineer can inspect Workbench request logs. Do not expose internal diagnostic details to the customer. A customer-facing message might say “We couldn’t confirm your payment yet; check your order status or contact support,” while the restricted server log records request and order correlation IDs.

## 6. Build alerts that lead to an action

An alert should answer: what is wrong, what is affected, how urgent is it, and who should respond? Examples:

- “Webhook endpoint has repeated delivery failures; inspect endpoint health and retry backlog.”
- “Orders are pending beyond the expected processing window; compare local states with Stripe events.”
- “Live API authentication errors increased; check secret deployment and key status.”
- “Queue age exceeds the team’s service objective; inspect worker health and dead-letter events.”

Every alert should have a runbook link or a clear next step. Page someone for customer-impacting failures, not every harmless retry. Use warning notifications for trends that need attention during business hours. Review alerts after incidents and remove ones that nobody acts on.

## 7. Reconcile instead of trusting one signal

Webhooks are essential for asynchronous updates, but a robust system should also have a reconciliation process. Reconciliation compares your local records with Stripe's current objects or financial reports and identifies discrepancies.

Examples:

- A payment succeeded in Stripe but the order remains pending locally.
- A local order is marked paid, but the linked provider object is not successful.
- A refund exists in Stripe but the local support view still shows the original amount.
- A payout or balance transaction is not associated with a recorded order.

Reconciliation should report differences and route them for safe correction. Do not blindly overwrite business state based on a nightly script. First determine whether the local system is stale, the event handler failed, the object is for a different account/environment, or the payment was changed by an authorized human. Keep an audit record of repairs.

A simple conceptual reconciliation query finds orders that are pending beyond the expected checkout window, marked paid while provider state is not successful, or successful in Stripe while local state is not paid. The exact API pagination, filtering, and data model depend on your SDK and Stripe resources. Follow the current API reference and rate limits when building a reconciliation job.

## 8. Investigate an order safely

When a customer reports a missing order:

1. Verify the customer through your normal support process.
2. Locate the internal order by its ID or approved account context.
3. Confirm the application environment and Stripe account.
4. Find the linked Stripe object and request/event IDs.
5. Inspect payment status, relevant event deliveries, and local processing records.
6. Check whether authentication, delayed payment, or a decline is still in progress.
7. Confirm whether fulfillment already happened before retrying.
8. Correct state through an audited procedure; do not manually mark paid based only on a screenshot.
9. Communicate an accurate, nontechnical status and next step to the customer.

Do not ask customers to send full card numbers or security codes. Do not paste personal payment data into broad support channels. Use restricted tools and minimum necessary details.

## 9. Common monitoring mistakes

### Counting API success as payment success

An API call can successfully create a PaymentIntent whose payment is still pending, requires action, or later fails. Monitor the payment lifecycle, not just successful HTTP responses.

### Alerting on every retry

Stripe and your own queue may retry transient failures. Alert on sustained failure, exhausted retries, or business impact rather than every individual retry.

### Subscribing to every event

Too many irrelevant events increase noise and make it harder to see a missing important event. Keep an explicit event inventory and review changes.

### Treating logs as a permanent database

Logs are for observability, not a substitute for order records. Keep canonical state in controlled application storage, redact personal details, and enforce retention.

### No recovery owner

An alert without an assigned responder and runbook is only a message. Define who owns failed webhooks, stale orders, reconciliation differences, and key errors.

## 10. A starter monitoring dashboard

For a small store, a first dashboard might contain:

| Panel | Useful breakdown |
| --- | --- |
| Checkout funnel | Started, confirmed, succeeded, abandoned |
| Payment outcomes | Success, decline, requires action, pending by method |
| API requests | Operation, status class, latency, request ID |
| Webhook pipeline | Delivered, accepted, processed, failed, retried |
| Queue health | Depth, oldest message age, dead letters |
| Order consistency | Stale pending, paid-not-fulfilled, unlinked events |
| Money operations | Refunds, disputes, balance/payout exceptions |

Protect this dashboard because it can expose business and customer information. Use aggregated data by default, restrict detailed drill-down access, and make environment labels unmistakable.

## Exercises with answers

### Exercise 1: API call succeeded

Your server received a successful response when creating a PaymentIntent. Can you immediately assume the order is paid?

**Answer:** No. The object may still require customer action, be processing, or later fail. Track its status and use the appropriate verified event or server-side state before fulfillment.

### Exercise 2: Event endpoint errors

Your endpoint returns a server error while updating an external accounting system, even though it has already received the event. What design change would help?

**Answer:** Verify and durably record or enqueue the event, return a successful response promptly, and perform slow accounting work asynchronously with retries and idempotency. Monitor queue age and failures.

### Exercise 3: Alert fatigue

An alert fires for every transient webhook retry, and the team ignores it. How should you improve it?

**Answer:** Alert on sustained failure, exhausted delivery/processing retries, endpoint error rate, or events exceeding a processing-age threshold. Add an owner and runbook, and send lower-urgency transient signals to a dashboard or digest.

### Exercise 4: Paid locally, failed in Stripe

What should a reconciliation job do when it finds a local paid order whose provider state is not successful?

**Answer:** Flag it for investigation and prevent unsafe fulfillment or further side effects according to the state machine. Verify account/environment and event history. Do not silently rewrite records without an audited correction path.

### Exercise 5: Minimal correlation log

Name four useful, relatively safe fields for a webhook processing log.

**Answer:** Event ID, event type, internal order ID if known, processing outcome/status, and a request/correlation ID are useful. Avoid secrets and unnecessary personal data or entire raw payloads.

## Challenge: Design monitoring for a subscription app

Your app accepts monthly subscriptions. Propose five metrics or alerts, one reconciliation check, and the first steps when a renewal event is not reflected in a customer's access.

### Worked solution

Possible metrics and alerts:

1. Invoice payment success and failure rates.
2. Subscription renewals with pending or action-required status beyond the expected time.
3. Webhook endpoint delivery failure rate and processing latency.
4. Queue depth and oldest unprocessed billing event.
5. Customers whose local entitlement state is inconsistent with current subscription/invoice state.

Reconciliation: periodically compare locally stored active entitlement/subscription references with the relevant Stripe subscription and invoice state; emit a review record for mismatches rather than overwriting blindly.

Investigation: verify the customer/account and environment, locate the subscription and invoice IDs, inspect event destination delivery and local event-processing records, check the queue/dead-letter state, then verify current provider status. If the event was missed, use the approved replay or reconciliation procedure. Update access only after verified state and record an audit note. Notify the customer with a clear explanation and avoid requesting payment-card details.

## Key takeaways

- Monitor customer outcomes, API requests, webhook delivery, queue health, and local/provider consistency together.
- Use explicit event inventories, current event documentation, and the payload format supported by your integration.
- Persist or queue accepted events before acknowledging them; process slow work asynchronously and idempotently.
- Correlate orders with Stripe object, event, and request IDs without leaking secrets or unnecessary personal information.
- Alerts need thresholds, an owner, and a runbook; retry noise alone should not page the team.
- Reconcile discrepancies carefully and audit corrections rather than blindly overwriting state.
- Give support a safe, repeatable investigation path for customer payment questions.

## Official references

- [Stripe webhooks](https://docs.stripe.com/webhooks)
- [Stripe events and event formats](https://docs.stripe.com/events/how-events-work)
- [Stripe Workbench](https://docs.stripe.com/workbench)
- [Stripe API request logs](https://docs.stripe.com/development/dashboard/request-logs)
- [Stripe testing](https://docs.stripe.com/testing)
- [Stripe API rate limits](https://docs.stripe.com/rate-limits)
