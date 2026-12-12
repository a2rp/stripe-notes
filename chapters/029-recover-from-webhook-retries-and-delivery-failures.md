# 29. Recover from webhook retries and delivery failures

Webhook delivery can fail because your server is down, a deployment is in progress, a response is lost, or your database cannot accept a write. Stripe can retry failed deliveries according to its current delivery behavior. Your application should make failures visible and recover safely rather than assuming every event arrived once.

This chapter covers endpoint responses, delivery monitoring, internal retries, replay, and reconciliation.

## Learning goals

After this lesson, you should be able to:

- understand why Stripe retries webhook deliveries;
- choose when your endpoint should acknowledge or reject an event;
- inspect delivery failures and retry them safely;
- separate Stripe delivery retry from your own business-job retry;
- prevent replay from duplicating an order side effect;
- build an operational recovery checklist.

## Why delivery fails

Common causes include:

- DNS, TLS, or routing errors;
- endpoint unavailable during a deploy or outage;
- slow response or handler timeout;
- invalid signature configuration;
- middleware losing the raw request body;
- database or queue outage;
- a bug or exception while applying business logic;
- returning an unsuccessful HTTP status after the event was already processed.

The Stripe Dashboard or developer tooling can show delivery attempts and response information. Use current Stripe docs for retry timing and retention; those details can change. Your endpoint should produce clear logs with event ID, environment, and a sanitized failure category.

## Choose the response based on durable acceptance

After a valid signature, the endpoint should return a success response only when the event is safely accepted. A common pattern is:

1. Verify the signature.
2. Durably insert the event or enqueue it to a durable queue.
3. Return success promptly.
4. Process business logic asynchronously with its own retries and idempotency.

If verification fails, reject the request. If the event is valid but your database/queue cannot durably store it, return a retryable server error. Do not return success and then hope a process-local background task finishes.

If a valid event has already been durably processed, returning success for a duplicate is appropriate because repeating the event should not repeat the side effect.

## Stripe delivery retry vs internal processing retry

There are two separate retry loops:

- **Stripe delivery retry:** Stripe sends the webhook again because your endpoint did not acknowledge it successfully.
- **Internal job retry:** Your endpoint accepted the event, but your own worker failed while sending an email, updating CRM, or creating a shipment.

Keep them separate. If the endpoint accepted the event and a downstream email service is temporarily down, acknowledge the event after durable queueing and retry the email job internally. If you failed to persist the event, do not acknowledge it; allow delivery retry.

## Use an event inbox and job queue

A durable event inbox records verified events. A worker can then claim work and mark it complete or failed. The event ID should be unique, and each business side effect should have its own operation identity.

```text
event_inbox
  event_id (unique)
  received_at
  status: pending | processing | complete | needs_review
  attempt_count
  last_error_category

business_jobs
  job_id
  unique_action_key
  order_id
  status
  attempt_count
```

Store enough data to investigate and replay but follow data minimization and retention rules. Do not keep unlimited complete event payloads without a reason.

## Observe delivery health

Monitor:

- endpoint availability and response latency;
- failed signature verifications;
- non-success webhook responses;
- oldest pending event age;
- retry count and dead-letter items;
- business job failures;
- local orders whose payment state disagrees with Stripe.

Alert on patterns that matter to your business, such as a growing backlog or repeated failure for a critical payment event. A single transient failure may recover automatically; a persistent configuration problem needs an operator.

## Replay and manual resend safely

Stripe's tooling may allow a delivery to be retried or resent. Your own operations tools may also replay stored events. Replays are useful after fixing a bug, but they must not repeat fulfillment.

Before replay:

1. identify the environment and endpoint;
2. inspect the event ID and local event state;
3. fix the underlying endpoint or handler problem;
4. confirm deduplication and side-effect keys are active;
5. replay a small test event first where practical;
6. monitor the resulting order and job state.

Do not edit a stored event to make it appear successful. If state repair is required, use an audited reconciliation action that explains what was corrected.

## Reconciliation as a backup

Webhooks are central to timely updates, but reconciliation catches missed events or broken mappings. A scheduled process can compare selected Stripe resources with local records and list discrepancies for repair.

Examples:

- a Stripe payment succeeded but a local order remains pending;
- an event inbox item is stuck beyond the expected processing window;
- an order has no payment attempt ID after a timeout;
- a local refund status does not match its Stripe refund record;
- a webhook event has no local order mapping.

Reconciliation should be limited, auditable, and safe. Do not blindly rewrite every local status based on an incomplete query.

## Common mistakes

- **Acknowledging before durable storage:** The event can be lost if the process crashes.
- **Returning errors for already-processed duplicate events:** This can create unnecessary repeated delivery.
- **Using Stripe retry for all downstream failures:** Queue accepted events and retry internal work separately.
- **No event backlog monitoring:** Failures can remain invisible until a customer complains.
- **Replaying before fixing the bug:** The same failure repeats.
- **Manual replay without idempotency:** Can duplicate fulfillment or notifications.
- **Assuming Stripe will retry forever:** Consult current delivery guarantees and maintain reconciliation.
- **Editing financial state without an audit trail:** Use controlled repair actions.

## Exercises

Try these questions, then check the answers.

1. When should a webhook endpoint return success for a valid event?
2. What should it do when a valid event cannot be durably saved?
3. Explain the difference between Stripe's webhook retry and an internal job retry.
4. Why should a duplicate event usually be acknowledged after deduplication?
5. Name four delivery or processing health signals to monitor.
6. What should happen before manually replaying an event?
7. Why is reconciliation useful even when webhooks are configured?
8. Should a handler return success and start a non-durable background promise? Explain.

### Exercise answers

1. After it has durably recorded/queued the event or confirmed that the same event was already processed.
2. Return a retryable server error so Stripe can retry according to its current behavior.
3. Stripe retries delivery when your endpoint does not acknowledge; an internal worker retries business work after your endpoint has accepted the event.
4. The event has already been accepted, and returning success stops unnecessary repeats; idempotency prevents the side effect from running again.
5. Endpoint availability/latency, signature failures, response codes, pending-event age, job failures, retry counts, and order mismatches.
6. Fix the root cause, confirm environment and event state, ensure deduplication works, and monitor a safe replay.
7. Events can be missed, mappings can fail, and internal processing can stop. Reconciliation surfaces mismatches for controlled repair.
8. No. If the process crashes after responding, the event may be lost. Use durable storage or a queue before acknowledging.

## Worked challenge: recover from a queue outage

**Scenario:** The webhook verifies correctly, but the queue is down. The endpoint catches the error, logs it, and returns HTTP 200. Orders remain pending.

**Solution:**

1. Change the handler so it returns a retryable server error when it cannot durably accept the event.
2. Ensure the signature is still verified before attempting to queue any business work.
3. Add a durable event inbox or database-backed outbox if the queue is an unreliable single point of acceptance.
4. Configure Stripe delivery monitoring and alert on repeated failures or growing pending orders.
5. After the queue recovers, let Stripe retry or use the supported manual resend procedure. The event ID deduplication should make both safe.
6. Make the worker retry the queued job independently and idempotently. Do not ask Stripe to resend solely because the shipping provider is temporarily down after acceptance.
7. Reconcile orders whose events may have been affected and repair them with an audit trail.
8. Test queue outage before, during, and after durable acceptance, along with duplicate delivery and replay.

Returning success before durable acceptance caused the loss. The endpoint's acknowledgment must mean the system can recover the event.

## Key takeaways

- A success response means the event is durably accepted, not merely received in memory.
- Separate Stripe delivery retries from internal background-job retries.
- Monitor event backlog and business outcomes, not only endpoint uptime.
- Replay only after fixing the cause and confirming idempotency.
- Use reconciliation to find missed updates and repair them with an audit trail.

## Official references

- [Webhook retries and delivery](https://docs.stripe.com/webhooks#automatic-retries)
- [Webhook endpoint management](https://docs.stripe.com/webhooks)
- [Resend webhook events](https://docs.stripe.com/webhooks#manual-retries)
- [Stripe event object](https://docs.stripe.com/api/events/object)
- [Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
