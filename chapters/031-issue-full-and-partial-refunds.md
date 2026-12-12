# 31. Issue full and partial refunds

A refund returns some or all of a payment to the customer through the original payment flow, subject to the payment method and Stripe's current behavior. A refund is a separate financial operation from deleting an order or changing a product's access. Your application should record who requested it, how much was refunded, what reason or policy applies, and how the refund progresses.

This chapter explains full and partial refunds, safe authorization, idempotency, customer communication, and bookkeeping. Refund availability and timing vary by payment method, bank, country, and transaction state; check current Stripe guidance and your business policy.

## Learning goals

After this lesson, you should be able to:

- distinguish a refund from canceling an order or deleting a payment;
- decide whether to refund fully or partially under an approved policy;
- validate refund amount against the original payment and prior refunds;
- create a refund through the Dashboard or API with appropriate controls;
- track refund state and communicate uncertainty honestly;
- update fulfillment, access, and accounting as separate related records.

## Full and partial refunds

A full refund returns the remaining refundable amount for a payment. A partial refund returns a specified amount and leaves some of the original payment unrefunded. A payment can have multiple refund operations depending on Stripe's rules and the amount remaining.

Example in a two-decimal currency:

```text
Original payment: 50.00 USD
First refund:     10.00 USD
Remaining amount that might be refundable: 40.00 USD
```

This is an arithmetic illustration, not a guarantee that the payment method or transaction permits another refund. Use currency-aware integer amounts and confirm the current refundable balance from Stripe and your own records.

## A refund is not an order deletion

The original payment remains part of the transaction history. A refund creates another financial record. Your order may become `partially_refunded`, `refunded`, `return_pending`, or another state based on your business rules. If an item was shipped, the refund does not automatically retrieve it. If a subscription is involved, refunding an invoice does not necessarily cancel the subscription.

Model separate related states:

```text
payment: succeeded
refund: pending -> succeeded
order: fulfilled -> partially_refunded
return: requested -> received
subscription: active (handled by its own lifecycle)
```

Define how a refund affects access, inventory, shipping, and support before automating it.

## Authorize and validate refund requests

Only an authorized operator or approved service should be able to issue a refund. For an API route, authenticate and authorize the caller; load the local order and Stripe payment mapping; verify the payment belongs to that order; confirm the order is eligible; and calculate the refundable amount on the server.

Do not trust a browser-submitted `amount` or Stripe payment ID. A customer refund request can be represented in your application, but a human or policy engine should approve the financial action as appropriate.

Before creating a refund, check:

1. Is the original payment in a state that can be refunded?
2. What amount remains refundable after previous refunds?
3. Does the requested amount comply with your policy and currency rules?
4. Is there already a refund operation in progress for this request?
5. What should happen to order access, inventory, shipping, or subscription state?
6. How will the customer be informed and the result tracked?

## API example shape

A server may create a refund for a PaymentIntent using the Stripe SDK. The exact parameters and supported fields should be checked in the current Refund API documentation.

```js
const order = await db.orders.findRefundable(orderId);
authorizeRefundOperator(req.user, order);

const remaining = await calculateRemainingRefundableAmount(order);
const amountMinor = validateRefundAmount(req.body.amountMinor, remaining);

const refund = await stripe.refunds.create(
  {
    payment_intent: order.stripePaymentIntentId,
    amount: amountMinor,
    metadata: { internal_order_id: order.id },
  },
  { idempotencyKey: refundOperation.stableKey }
);

await db.refundOperations.attachStripeRefund(refundOperation.id, refund.id);
```

This is an instructional sketch. It omits authentication setup, policy rules, idempotency-key persistence, database transaction design, and method-specific fields. Never create the refund from client code.

## Idempotency and duplicate refund prevention

A timeout can occur after Stripe accepted a refund request. Retrying with a new operation identity may create an additional refund if enough amount remains. Create a local refund-operation record with a stable ID and use a stable idempotency approach for the same logical request.

Before a retry, inspect the existing operation and current refund records. A second partial refund might be intentional, but it must be an explicit new operation, not an accidental duplicate caused by a lost response.

## Refund state and events

Creating a refund does not always mean the customer has already received funds. Refund state and timing can depend on the method and transaction. Track the Stripe refund ID and current state. Use relevant webhook events and/or retrieve current state to update your local refund record.

Customer communication should be accurate. You can say that the refund was submitted or is processing when that is the known state. Avoid guaranteeing the exact date funds will appear unless the current method-specific guidance supports that statement.

If a refund fails or is canceled, preserve the attempt and error context and decide what support action is appropriate. Do not overwrite the original payment as if it never occurred.

## Fees, accounting, and customer records

A refund can affect your Stripe balance, payout reconciliation, platform fees, taxes, or downstream accounting. The exact financial treatment depends on your account and transaction. Keep the refund ID, original payment reference, amount, currency, timestamp, and internal reason/category needed by your accounting process.

Do not assume all processing fees are returned or that every refund has the same balance effect. Consult current Stripe pricing and product-specific docs and your accountant for accounting treatment.

## Common mistakes

- **Deleting the order to “refund” it:** A refund is a separate Stripe operation and financial record.
- **Trusting a client amount:** Calculate and authorize the refund on the server.
- **Ignoring prior refunds:** Check the remaining refundable amount.
- **Retrying with a new key after timeout:** The first refund may already exist.
- **Promising exact refund arrival time:** Timing varies by payment method and bank.
- **Canceling subscription unintentionally or not at all:** Refund and subscription lifecycle are separate decisions.
- **Forgetting fulfillment/access consequences:** A refund does not automatically return shipped goods or revoke access.
- **Failing to reconcile:** Record refund IDs and balance impacts for finance/support.

## Exercises

Try these questions, then compare your answers.

1. What is the difference between a full refund and a partial refund?
2. Does refunding an order automatically cancel a subscription or retrieve a shipped product?
3. What should the server check before issuing a partial refund?
4. Why should the browser not submit the authoritative refund amount?
5. A refund request times out. Why should you inspect the existing operation before retrying?
6. What is a safe customer message when a refund has been submitted but not completed?
7. Name four pieces of refund information useful for accounting and support.
8. Why should the original payment remain in transaction history after refund?

### Exercise answers

1. A full refund returns the remaining refundable amount; a partial refund returns a specified portion and leaves some of the original amount unrefunded.
2. No. Subscription cancellation, product return, access changes, and shipment recovery are separate business operations.
3. Payment eligibility, amount remaining after prior refunds, policy approval, currency rules, duplicate operations, and downstream consequences.
4. Browser input can be changed. The server must authorize the requester and calculate the amount against trusted payment records.
5. Stripe may have accepted the original request; a new request could create a duplicate refund.
6. “Your refund request was submitted and is being processed. The time it appears depends on your payment method and financial institution.” Adapt the wording to the actual state and current guidance.
7. Stripe refund ID, original payment ID, amount, currency, timestamp, internal order ID, reason/category, and status.
8. The payment happened and the refund is a separate financial event; preserving both gives a correct audit and reconciliation history.

## Worked challenge: issue a partial refund safely

**Scenario:** An order totals 80.00 in a two-decimal currency. A previous refund of 15.00 succeeded. A support agent requests a further 20.00 refund because one item was returned. The endpoint accepts a Stripe PaymentIntent ID and amount from the browser.

**Solution:**

1. Authenticate the support agent and check their refund permission.
2. Load the local order and return record by trusted IDs. Verify the Stripe PaymentIntent mapping belongs to this order.
3. Retrieve or reconcile successful and pending refunds. The arithmetic remaining amount is 65.00 before considering any other payment-method or transaction restrictions.
4. Verify the new 20.00 request matches the approved return policy and is within the remaining refundable amount.
5. Create a local refund operation with an audit record and stable idempotency key. Do not trust the browser's payment ID or policy decision.
6. Submit the refund on the server and save the returned Refund ID. If the response times out, reconcile the original operation before retrying.
7. Update the order to reflect the partial refund and returned item separately. Do not automatically cancel unrelated subscription or access state.
8. Notify the customer with the known processing state and avoid guaranteeing a bank posting date.
9. Reconcile the Stripe balance and internal accounting entry; test duplicate request and refund-failure paths.

The process validates the original payment and prior refunds before issuing another financial action, then records the refund without erasing the purchase history.

## Key takeaways

- Refunds are separate financial operations; preserve the original payment record.
- Authorize the operator and calculate refundable amounts on the server.
- Track every refund ID, amount, currency, and status and use idempotency for retries.
- Handle order, subscription, shipment, and access consequences separately.
- Communicate processing state honestly and reconcile financial records.

## Official references

- [Refunds](https://docs.stripe.com/refunds)
- [Create a refund](https://docs.stripe.com/api/refunds/create)
- [Refund object](https://docs.stripe.com/api/refunds/object)
- [Stripe webhook event types](https://docs.stripe.com/api/events/types)
- [Stripe balance transactions](https://docs.stripe.com/api/balance_transactions)
