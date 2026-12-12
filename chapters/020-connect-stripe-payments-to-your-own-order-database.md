# 20. Connect Stripe payments to your own order database

Stripe stores payment resources and their Stripe-side state. Your application stores orders, customers, inventory, fulfillment, and access rules. A payment integration becomes reliable when you connect the two systems with durable identifiers and a clear local state model.

This chapter designs the order-to-payment mapping, covers partial failures, and shows how to avoid making Stripe's Dashboard the only place where your business can understand an order.

## Learning goals

After this lesson, you should be able to:

- design a local order and payment-attempt record;
- link it to Stripe objects without confusing identifier ownership;
- preserve price and currency at purchase time;
- model local payment states and transitions;
- reason about failures between your database and Stripe;
- build a basic reconciliation plan.

## Why the application needs its own order

A Stripe payment object answers questions about payment processing. It does not know all of your product rules. Your application order should record:

- who placed the order;
- what items, quantities, and terms were selected;
- the amount and currency the customer agreed to;
- inventory, shipping, tax, and discounts relevant to your business;
- which Stripe objects were created for the attempt;
- the state of fulfillment, cancellation, refund, or support handling.

If the Stripe record is the only record you keep, you may not be able to identify which product variant was ordered or whether a warehouse already shipped it.

## Example relational model

A simple design separates orders from payment attempts:

```text
orders
  id                    ORD-2048
  user_id               user_83
  status                awaiting_payment
  amount_minor          2500
  currency              usd
  created_at            ...

order_lines
  order_id              ORD-2048
  product_id            bottle-01
  name_at_purchase      Everyday Water Bottle
  quantity              1
  unit_amount_minor     2500

payment_attempts
  id                    payop-2048-1
  order_id              ORD-2048
  stripe_payment_intent_id pi_example
  environment           test
  status                requires_action
  last_stripe_request_id req_example
```

The exact schema depends on your database and business. Keep stable local IDs as primary keys and Stripe IDs as external references. Add uniqueness constraints and indexes that reflect how you retrieve payment attempts.

## Snapshot purchase terms

Catalog prices can change after an order is created. Store a purchase-time snapshot of relevant line items, amount, currency, discounts, and other terms needed to explain that order. Link to the catalog item for current data, but do not rely only on the current catalog to reconstruct last month's purchase.

Use integer minor units or a currency-aware money library. Keep amount and currency together and apply Stripe's current currency rules. Do not use floating-point values for money calculations.

## Local order state vs Stripe state

The Stripe payment object and your order have related but different statuses. A PaymentIntent can be processing while your order remains `payment_pending`. A Stripe refund can exist while the product still has a separate fulfillment or return state.

Example local order states:

```text
draft -> awaiting_payment -> payment_pending -> paid -> fulfilled
                    |                  |       |
                    v                  v       v
                canceled          payment_failed -> retryable
```

Do not force a one-to-one name match between Stripe and application states. Create a deliberate mapping and define which transitions are allowed. For example, a delayed method may move from pending to paid later; a canceled payment should not move a fulfilled order backward without a separate return/refund process.

## Save the link on the server

When creating a Stripe object, save its ID against the local order and payment attempt. Use metadata with the internal order ID only as an additional correlation aid, not the only mapping.

```js
const attempt = await db.paymentAttempts.create({
  orderId: order.id,
  operationId: createStableOperationId(order.id),
  environment: "test",
  status: "creating",
});

const intent = await stripe.paymentIntents.create(
  {
    amount: order.amountMinor,
    currency: order.currency,
    metadata: { internal_order_id: order.id },
  },
  { idempotencyKey: attempt.operationId }
);

await db.paymentAttempts.attachStripeObject(attempt.id, intent.id);
```

The sample omits concurrency and transaction details. The important design idea is that a stable local operation record exists and can be retried or reconciled if the process stops midway.

## External systems cannot share one database transaction

Your database transaction cannot atomically commit a remote Stripe API operation. Consider this timeline:

```text
Database: create order       succeeds
Stripe: create PaymentIntent succeeds
Database: save intent ID     fails
```

Now Stripe has an object that the local order does not know about. A request timeout can create a similar uncertainty. Design for recovery by combining stable operation IDs, idempotent requests, stored request context, safe retrieval, webhook processing, and periodic reconciliation.

For high-volume or asynchronous workflows, an outbox or job queue can make state transitions more durable. A transaction can write a local operation and an outbox message; a worker makes the Stripe request and records the result. This still requires idempotency because workers can retry.

## Idempotent event updates

When a webhook updates an order, use a database transaction to record the event ID (or another deduplication key) and apply the state transition once. Verify that the Stripe object belongs to the expected account/environment and maps to a local order. Event payloads may be repeated or arrive out of sequence, so read current state and make updates idempotent.

Example conceptual handler:

```text
verify webhook signature
begin local transaction
  if event_id already processed: stop safely
  find payment_attempt by Stripe object ID + account/environment context
  validate allowed order transition
  update payment attempt and order
  record event_id as processed
commit
enqueue fulfillment if the transition newly became paid
```

The fulfillment worker should also be idempotent. A webhook deduplication table does not prevent a duplicate shipment if a downstream job is retried without its own protection.

## Refunds, disputes, and fulfillment are separate concerns

Payment state can later change through refunds or disputes. Keep separate fields or records for payment, refund, dispute, and fulfillment when your product needs them. For example, a paid and shipped order can later be partially refunded; changing the original order to simply `unpaid` would lose important history.

Use append-only or audit-friendly records for money-changing operations and preserve references to their Stripe objects. Do not erase the original transaction association when a refund is issued.

## Reconciliation

Reconciliation compares local records with Stripe records to find mismatches, missing identifiers, stale states, or unprocessed events. It can be manual for a small test app or automated for production.

Useful checks include:

- local payment attempts with no Stripe ID after an unusually long time;
- Stripe payment objects that cannot be mapped to a local order;
- local orders marked paid without a corresponding successful Stripe state;
- successful Stripe payments whose local orders remain pending;
- duplicate fulfillment records for one payment;
- refunds or disputes that have not updated the support workflow.

Reconciliation should surface exceptions for investigation, not silently rewrite financial records without a documented rule.

## Common mistakes

- **Using Stripe as the only order database:** It does not own your inventory or fulfillment process.
- **Using a Stripe ID as the local primary key:** Keep your own stable domain identifiers.
- **Not saving a purchase-time price snapshot:** Current catalog values can change.
- **A single `paid` boolean for every workflow:** Pending, refunded, disputed, and fulfillment states need nuance.
- **Assuming DB and Stripe requests are atomic:** They are separate systems.
- **Using metadata as the only mapping:** Maintain a durable local foreign reference.
- **Deduplicating only webhooks:** Protect downstream fulfillment jobs as well.
- **Automatically overwriting mismatches:** Reconciliation should identify and carefully resolve exceptions.

## Exercises

Answer these, then check the key.

1. What is the difference between a local order ID and a Stripe PaymentIntent ID?
2. Why should an order store amount/currency and line-item terms at purchase time?
3. Describe one failure that can happen after Stripe creates a payment object but before your app stores its ID.
4. Why should local order states not simply copy Stripe statuses?
5. What is an outbox pattern intended to improve?
6. Name two distinct places where duplicate work could happen after a webhook is delivered twice.
7. Give three mismatch checks for a reconciliation process.
8. Why should a refund not erase the original payment record?

### Exercise answers

1. The local ID is generated by your application and identifies its business order; the Stripe ID identifies a Stripe-side payment object.
2. Catalog values may change. A snapshot helps support, reporting, refunds, and audit what the customer actually agreed to.
3. Stripe succeeds but the database write fails, or the server times out before recording the response. A stable operation and reconciliation process must recover the mapping.
4. They describe different systems and concerns. Your order can be pending while Stripe processes, or fulfilled/refunded based on application-specific rules.
5. It helps durably record local work to be sent to an external system and allows a worker to retry. It still requires idempotency because external calls can repeat.
6. Updating the order and sending a shipment/email/entitlement can each duplicate unless each operation is idempotent.
7. Paid locally without Stripe success; Stripe success with local pending; local attempts without IDs; unmatched Stripe payments; duplicate fulfillment.
8. The payment and refund are separate financial events. Preserving both maintains history and supports accurate reconciliation.

## Worked challenge: recover a missing Stripe mapping

**Scenario:** An order is stuck in `payment_pending`. The customer shows a bank statement, but the payment attempt row has no PaymentIntent ID because a server timed out.

**Solution:**

1. Do not create a new payment immediately. The original request may have succeeded.
2. Find the local operation ID, order ID, creation time, environment, and sanitized Stripe request ID if available.
3. Use the idempotency record and Stripe logs/API retrieval capabilities to determine whether the original operation created an object.
4. If a PaymentIntent is found, verify its account/environment, amount, currency, customer context, and state. Link it to the correct local payment attempt in an audited repair.
5. If no object can be found, confirm the original operation's outcome before creating a retry using the same stable operation key where appropriate.
6. Let verified webhook events update the order idempotently. If the payment succeeded, fulfill according to the normal policy exactly once.
7. Record what was reconciled and add a test for the timeout-after-success scenario.

The recovery begins with investigation, not a second charge. The stable order and operation identifiers let the team find the correct transaction without relying only on the customer's email or amount.

## Key takeaways

- Your database owns the business order; Stripe owns its payment objects.
- Store IDs, account/environment context, and a purchase-time snapshot.
- Model state transitions and payment attempts explicitly.
- Plan for partial failure between local persistence and remote API calls.
- Reconcile mismatches carefully and make webhook plus fulfillment processing idempotent.

## Official references

- [PaymentIntent API](https://docs.stripe.com/api/payment_intents)
- [Metadata](https://docs.stripe.com/metadata)
- [Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Handle Checkout fulfillment](https://docs.stripe.com/checkout/fulfillment)
- [Stripe API events](https://docs.stripe.com/api/events)
