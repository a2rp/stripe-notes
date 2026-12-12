# 28. Process events idempotently and handle event order

Webhook delivery is a network workflow, not a one-time function call. Stripe can retry delivery, your own queue can retry a job, and separate events about the same resource can arrive in an unexpected order. A production handler must make repeated and delayed work safe.

This chapter builds an event-processing pattern that prevents duplicate updates and avoids allowing stale events to move an order backward.

## Learning goals

After this lesson, you should be able to:

- deduplicate webhook deliveries using durable identifiers;
- make local state transitions safe when repeated;
- handle related events that arrive out of order;
- separate event acceptance from slow business side effects;
- preserve an audit trail and recover failed processing;
- test duplicate, delayed, and concurrent event handling.

## At-least-once delivery mindset

Assume a webhook event can be delivered more than once. A timeout, server crash, or response lost between your endpoint and Stripe can cause a retry. Your application should not rely on exactly-once delivery.

The safe design makes processing idempotent: applying the same event again leaves the business result as if it had been applied once. This normally requires a durable event ID record and idempotent downstream operations.

## Deduplicate by event ID

After verifying a signature, persist the event ID in a table with a unique constraint. In a single transaction, insert the event and apply the local state transition. If the insert conflicts because the event was already processed, return success without repeating the effect.

Conceptual schema:

```text
stripe_events
  event_id              evt_example (unique)
  type                  payment_intent.succeeded
  stripe_object_id      pi_example
  received_at           ...
  processed_at          ...
  processing_state      completed
```

Keep only the event data needed for processing and audit. Avoid retaining full payloads indefinitely if they contain unnecessary personal information. Your retention policy should define whether you store a payload, a reduced event record, or a pointer/reference.

## Make state transitions idempotent

Instead of “when this event arrives, send a shipment,” define a transition:

```text
if order is awaiting_payment and verified payment is successful:
    set order to paid
    create one fulfillment job
else if order is already paid or fulfilled:
    do not repeat fulfillment
else:
    record an exception for investigation
```

The order update and event-deduplication record should be committed together where possible. A crash should not leave the event marked processed while the order update was rolled back, or vice versa.

Use conditional updates or database locks when multiple events or workers might update the same order concurrently. Validate allowed transitions explicitly rather than letting any event overwrite a status column.

## Related event order can be surprising

Two events about the same customer, subscription, or payment can reach your endpoint in an order different from the order in which your application expected them. Events may also be delayed by delivery retries. A stale event snapshot should not blindly replace newer local information.

Strategies include:

- define monotonic state transitions that cannot move a paid order back to unpaid;
- compare resource state or relevant timestamps when appropriate;
- retrieve the current Stripe object when the event snapshot is insufficient;
- use event-specific handlers that update only the fields they own;
- reconcile unusual sequences instead of inventing a state.

Do not compare only event creation timestamps and assume that always solves ordering. Resource semantics matter. For example, subscription status, invoice payment, and entitlement access are related but not identical.

## Separate event receipt from side effects

The webhook request should verify and durably accept the event promptly. Slow side effects such as email, shipping, CRM calls, or access provisioning should run through a durable queue or job system.

One pattern is a transactional outbox:

```text
database transaction:
  insert verified event (unique event_id)
  apply order state change
  insert fulfillment job (unique order_id + action)
commit

worker:
  load pending job
  call downstream service with its idempotency/reference if supported
  record result and retry safely when needed
```

The outbox makes local work durable, but the external shipment or email service can still have its own timeout. Pass a stable operation reference to downstream systems when possible and keep your own delivery state.

## Idempotency keys at each layer

Different operations need different deduplication keys:

- Stripe API create request: a stable idempotency key for that logical request;
- webhook receipt: Stripe event ID;
- local fulfillment job: order ID plus action or a local job ID;
- external provider call: a stable shipment/email/access-operation reference if supported.

Do not reuse a single global key for unrelated work. Make each key represent one logical operation and persist it so a retry uses the same value.

## Recovery and dead-letter handling

Even a durable queue can fail repeatedly. Track retry count and last error safely. After a bounded retry policy, route an event or job to an operator review/dead-letter queue rather than losing it or retrying forever.

An operator recovery tool should show:

- environment and Stripe account context;
- event/object/order IDs;
- current local state and the attempted transition;
- sanitized error reason and retry history;
- a safe replay or reconciliation action with audit logging.

Replay must be idempotent. A manual “run again” button should not bypass duplicate protection.

## Example: idempotent fulfillment job

Conceptual pseudocode:

```js
await db.transaction(async (tx) => {
  const inserted = await tx.stripeEvents.insertIfNew(event.id, event.type);
  if (!inserted) return;

  const attempt = await tx.paymentAttempts.findByStripeId(event.data.object.id);
  if (!attempt) {
    await tx.stripeEvents.markNeedsReview(event.id);
    return;
  }

  const changed = await tx.orders.markPaidIfEligible(attempt.orderId);
  if (changed) {
    await tx.fulfillmentJobs.insertIfNew({
      uniqueKey: `${attempt.orderId}:ship`,
      orderId: attempt.orderId,
    });
  }
});
```

The database methods are illustrative. If no payment mapping exists, preserve enough information for reconciliation instead of silently discarding the event. Define how the webhook response should behave based on whether the event was durably accepted.

## Common mistakes

- **No event ID uniqueness rule:** The same delivery can update the order twice.
- **Marking processed before the transaction succeeds:** A crash can lose the update permanently.
- **Sending emails directly in the handler:** Timeouts can trigger duplicate sends and delivery failures.
- **Blindly overwriting order status:** Older events can move state backward.
- **Deduplicating only the event:** A downstream job can still be retried and repeat its side effect.
- **Assuming event creation time gives full ordering:** Resource-specific state and transitions matter.
- **Ignoring missing mappings:** Unmatched events need a recovery path.
- **Infinite automatic retries:** Use bounded retries and operator review.

## Exercises

Try each question, then check the answers.

1. Why should a webhook handler assume duplicate delivery is possible?
2. Which identifier is commonly used to deduplicate one Stripe event delivery?
3. Why should event insertion and local order update be in one transaction when possible?
4. What can go wrong if an old event blindly overwrites the current order status?
5. Why is event deduplication not enough to prevent a duplicate shipment?
6. What is a transactional outbox used for?
7. What should happen to an event that cannot be mapped to a local order?
8. Why should a manual replay tool preserve idempotency?

### Exercise answers

1. Network failures and lost responses can cause Stripe to retry, and your own systems can retry jobs. Exactly-once delivery should not be assumed.
2. The event's unique Stripe event ID, stored under a database uniqueness constraint.
3. It prevents partial local state where the event is marked done but the order update is missing, or the state update occurs without a durable event record.
4. It can move a paid or fulfilled order backward, cause duplicate charges or access loss, or contradict newer resource state.
5. The fulfillment worker or downstream provider may retry independently. Protect the job and external side effect with their own stable key/state.
6. It records local state changes and outbound work in a durable transaction so a worker can process the external side effect later.
7. Persist it as an exception or needs-review item and reconcile; do not silently drop it.
8. Operators may click replay multiple times. The system should not repeat fulfillment or corrupt state.

## Worked challenge: handle a duplicate and out-of-order pair

**Scenario:** A payment success event is delivered twice. Later, an older `processing` update is received. The current order is already fulfilled, and the fulfillment worker has also retried after a timeout.

**Solution:**

1. Verify each webhook signature before processing.
2. Insert each event ID into a table with a unique constraint. The second delivery of the success event becomes a no-op after detection.
3. Use an allowed transition rule: `fulfilled` cannot transition back to `processing`. Record the older event for diagnostics if needed, but do not overwrite the order.
4. The fulfillment job uses a stable unique key for the order and action. A second enqueue returns the existing job rather than creating another shipment.
5. The worker sends the same stable reference to the downstream shipping service if supported, then reconciles its timeout before retrying.
6. Record job state and sanitized errors. If the downstream result remains unknown, route to reconciliation rather than requesting a second shipment blindly.
7. Add tests that deliver events out of order, replay the same event, run two workers concurrently, and simulate a timeout after the shipping provider accepts the request.

The event, order transition, job, and provider request each have a deduplication boundary. This layered design keeps a retry from becoming a second shipment.

## Key takeaways

- Assume duplicate and out-of-order events; process them idempotently.
- Use a unique event ID and an atomic local state transition.
- Protect downstream jobs and provider calls independently.
- Do not let stale snapshots overwrite newer application state.
- Keep unmatched events recoverable and retries bounded.

## Official references

- [Webhook delivery behavior](https://docs.stripe.com/webhooks#automatic-retries)
- [Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Handle Checkout fulfillment](https://docs.stripe.com/checkout/fulfillment)
- [Stripe event object](https://docs.stripe.com/api/events/object)
- [Stripe API events](https://docs.stripe.com/api/events)
