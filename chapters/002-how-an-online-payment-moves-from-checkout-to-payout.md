# 002 - How an Online Payment Moves from Checkout to Payout

## Learning goals

After this lesson, you should be able to explain the major stages between a customer's payment attempt and funds reaching a business's bank account. You will learn why **payment success**, **funds availability**, and **bank payout** are separate milestones, and where your application should listen for reliable updates.

## 1. The short version

A customer clicking a button does not instantly move money from their account into yours. A payment goes through a series of steps. For a simplified card payment, the flow is:

```text
Create checkout/order
        |
Customer submits a payment method
        |
Stripe requests authorization from the payment network/issuer
        |
Payment may require extra customer action (for example, authentication)
        |
Payment succeeds, remains processing, or fails
        |
Payment activity is reflected in Stripe's balance records
        |
Funds become available according to the payment and account context
        |
Stripe sends a payout to an external bank account
        |
The bank processes and posts the deposit
```

This is a learning diagram, not a promise that every payment method follows exactly these steps. Cards, bank debits, wallets, and other methods can have different confirmation and settlement behavior. Availability, payout timing, supported features, and requirements can vary by country, payment method, account, and risk review. Check the current Stripe documentation and your Dashboard for the integration you are building.

## 2. Checkout and payment creation

Your application first establishes what the customer intends to buy. The server should validate the selected product and price, create an internal order, and start a Stripe payment flow. The order can begin in an internal state such as `awaiting_payment`.

At this point, the application has an order, and Stripe may have a payment object. That alone does not mean the payment has completed. For example, the customer might close the page before confirming, the payment might require authentication, or the issuer might decline it.

With a PaymentIntent integration, a PaymentIntent represents a payment attempt and tracks its status through the flow. Checkout integrations use a Checkout Session to represent the hosted checkout experience and can create or coordinate underlying payment objects. The exact objects depend on the integration; later chapters compare them in detail.

## 3. Authorization and capture

For many card transactions, the issuer first authorizes an amount. Authorization means the issuer approved the request at that time and may reserve the amount against the customer's available credit or funds. An authorization is not the same as a completed payout to the business.

In the usual automatic-capture flow, successful confirmation leads Stripe to capture the authorized amount as part of completing the payment. Some business flows use separate authorization and capture: they authorize first and capture later, for example after confirming inventory. This is a specialized choice. Authorizations can expire, the permitted capture behavior depends on the payment method and account, and failing to capture or cancel appropriately can create confusing customer experiences. Do not turn on manual capture just to add a delay without understanding the lifecycle.

In Stripe PaymentIntent terms, an intent can be waiting for a payment method, waiting for confirmation, waiting for customer action, processing, succeeded, or waiting for capture, among other states. The precise state sequence depends on the method and integration. Read the current object status instead of assuming that every payment passes through every state.

### Example status interpretation

| Example status | Beginner-friendly meaning | Possible application response |
|---|---|---|
| `requires_payment_method` | A usable method is missing or the previous attempt did not complete | Ask the customer to select or enter another supported method |
| `requires_action` | The customer needs to do something, such as complete authentication | Let the supported Stripe UI guide the customer through the next step |
| `processing` | The payment is not yet in a final state | Show a pending message; wait for the appropriate later result |
| `requires_capture` | An authorization is waiting for capture in a separate-capture flow | Capture or cancel according to the business decision and current rules |
| `succeeded` | The payment attempt succeeded | Your server can evaluate whether the associated order is ready for fulfillment |
| `canceled` | The payment attempt was canceled | Do not treat it as paid; decide whether the order can be retried |

These labels describe common PaymentIntent states, not a complete state-machine specification. Use the official API reference for exact meanings and transitions.

## 4. Customer action and asynchronous results

Some payments finish quickly. Others need additional authentication, confirmation in another interface, or time for a bank or payment method provider to report the result. The browser may be closed or disconnected while this happens.

For that reason, treat the browser as a user interface, not the final source of payment truth. A browser page can tell the customer “payment is being confirmed,” but your server should update business state from verified Stripe information. Webhooks are one important way to receive asynchronous events. Later chapters explain how to verify the signature, make event processing repeatable, and safely grant a product once.

Example: a customer uses a delayed payment method. They complete checkout, but the payment remains pending. Your application should not send the download or ship the item just because the customer returned to your site. When Stripe later reports success, the server can validate the order-payment relationship and fulfill it. If Stripe reports failure, the server can notify the customer and leave the order unpaid.

## 5. From payment activity to Stripe balance

Stripe keeps balance records for the account. A payment can affect the balance as pending first and available later. A **BalanceTransaction** is a ledger-style record of a movement affecting a Stripe balance. It can include an amount, fee, net effect, currency, source, and availability information.

Important distinctions:

- The **gross amount** is the payment amount before fees or other adjustments.
- A **fee** is a charge associated with processing or another applicable service. The actual fees depend on the account, method, location, contract, and other factors.
- The **net effect** is the amount that the balance transaction adds to or removes from the Stripe balance after the recorded fee and adjustments.
- **Pending** means the funds are not yet part of the available amount for the relevant payout or operation.
- **Available** means the funds can be used or paid out subject to the account's balance, payout settings, currency, and applicable restrictions.

### A made-up arithmetic example

Assume, only for arithmetic practice, a customer payment is **$40.00** and a hypothetical fee is **$1.50**. Ignoring taxes, refunds, reserves, currency conversion, and every other adjustment:

```text
Gross payment:             $40.00
Hypothetical fee:          -$1.50
Illustrative net balance:   $38.50
```

The example does **not** state a Stripe price or promise the actual amount a business will receive. Never hard-code an assumed fee percentage into your ledger. Reconcile against the actual balance and reporting records for your account.

The balance can also be affected later by refunds, disputes, dispute fees, corrections, reserves, transfers, or currency conversion. This is why a payment total and a bank deposit do not necessarily match line-for-line on the same day.

## 6. Payout: moving available funds to a bank

A **payout** is a movement of funds from the relevant Stripe balance to an external account, such as a linked bank account. Payout settings may be automatic or, in supported cases, managed manually. A payout can have a status and may fail or be delayed. The receiving bank may take additional time to post the funds.

Do not confuse these terms:

| Term | What it describes |
|---|---|
| Payment confirmation | The customer payment attempt reached a particular payment state |
| Settlement or balance availability | When funds are reflected as available in a balance, according to the payment and account context |
| Payout creation | A transfer from the Stripe balance toward an external account |
| Bank posting | The receiving financial institution records the deposit in the recipient account |

It is inaccurate to promise every customer payment will arrive in the business's bank account immediately. Availability and payout timing depend on several factors, and the Dashboard shows account-specific information. For reliable accounting, relate payment records to balance transactions and payouts instead of treating a checkout success page as proof of a bank deposit.

## 7. Refunds and disputes happen after success

A succeeded payment can later be refunded fully or partially. A cardholder can also dispute a payment through their issuer. These are later financial events; they do not erase the original order or payment record.

Your application should have a policy for states such as:

```text
paid -> partially_refunded -> refunded
paid -> disputed -> dispute_won_or_lost
```

This is an illustrative business model, not a set of Stripe status strings. Keep an audit trail so a support agent can answer: which order was involved, which payment was used, what amount was refunded, and what action happened next? Do not quietly rewrite a historical payment as if it never existed.

## 8. Match the payment to the correct order

When your server handles a payment update, it should confirm that the payment is the one your application expected. A safe fulfillment check commonly includes:

1. Is this event from the expected Stripe account and environment?
2. Is the event authentic and not already processed? The webhook chapters cover signature verification and duplicate delivery.
3. Does the payment refer to a known internal order?
4. Does its current state meet the conditions for fulfillment?
5. Does the amount and currency match the server-side order total?
6. Has this order already been fulfilled, refunded, canceled, or otherwise changed?

The answer should come from trusted server-side records and the relevant Stripe object state. A metadata field can help correlate records, but metadata is not a substitute for authorization checks or a database constraint.

## 9. Simple event-handling pseudocode

This sample shows the decision shape. It is not a complete webhook endpoint: it leaves out signature verification, database transactions, event de-duplication, and framework-specific response handling, which later chapters implement.

```js
async function handlePaymentSucceeded(payment) {
  const order = await orders.findByPaymentReference(payment.id);

  if (!order) {
    // Record a safe operational alert; do not fulfill an unknown order.
    return;
  }

  if (payment.currency !== order.currency || payment.amount !== order.amount) {
    // Quarantine for investigation; never silently mark the order paid.
    await orders.flagForReview(order.id, "payment_mismatch");
    return;
  }

  await database.transaction(async (tx) => {
    const current = await tx.orders.lockById(order.id);
    if (current.status === "fulfilled") return;

    await tx.orders.markPaid(current.id);
    await tx.downloads.grantOnce(current.customerId, current.productId);
  });
}
```

The example emphasizes two important ideas: confirm the order relationship and protect against duplicate fulfillment. A production implementation needs a proper webhook verification and retry strategy. We will build those later.

## 10. Common mistakes

- **Equating authorization with bank payout.** Authorization is an early payment step; a payout is later movement of available balance to an external account.
- **Assuming a successful checkout means funds have arrived at the bank.** The payment, balance, payout, and bank-posting stages are distinct.
- **Fulfillment based on a redirect only.** Redirects can be missed, repeated, or opened directly. Update critical order state from verified server-side payment information.
- **Assuming all methods settle instantly.** Some methods can remain pending. Design for delayed results.
- **Treating a refund as deletion.** Keep the original payment history and record the refund as a separate financial action.
- **Using one fixed fee calculation.** Actual fees and adjustments are account-specific; reconcile with actual Stripe records.
- **Ignoring a payout failure.** Monitor payout state and provide an operational process for investigating failures.

## Exercises

Try to answer before checking the solutions.

1. Put these in a sensible order: bank posts deposit, customer submits payment, available balance is paid out, payment is authorized or otherwise processed, funds become available in the Stripe balance.
2. Explain why `PaymentIntent.succeeded` and “the bank has received the payout” are not interchangeable statements.
3. In a manual-capture card flow, what does authorization do, and what additional step is still needed before the captured amount can proceed through settlement?
4. A payment is `processing`. What should the customer-facing page say, and what should your fulfillment code avoid doing?
5. For the made-up $40.00 payment with a hypothetical $1.50 fee, calculate the illustrative net effect before any other adjustment.
6. Name three checks your server should make before granting a digital purchase from a payment event.
7. After a successful payment, an application issues a $10 partial refund. Should it delete the original payment row? Why?

## Exercise answers

1. A simplified order is: customer submits payment; Stripe processes or obtains authorization; the funds later become available in the Stripe balance; Stripe creates a payout; the receiving bank posts the deposit. Exact intermediate behavior varies by payment method and account.
2. `PaymentIntent.succeeded` describes the payment attempt's state. The payout is a separate balance-to-bank transfer, and the bank can post that transfer later. Payment success is not evidence that a bank deposit has arrived.
3. Authorization asks the issuer to approve and hold the requested amount under the supported flow. The business must later capture the authorized amount within the applicable rules and timeframe; otherwise it may be released or canceled.
4. Say the payment is being confirmed or is still processing. Do not deliver the product until trusted server-side state reaches the payment condition required by your business.
5. `$40.00 - $1.50 = $38.50`, as an arithmetic illustration only. It is not an actual Stripe fee quote.
6. Examples: verify the webhook; confirm the event belongs to the correct environment/account; map it to a known order; confirm the status; compare amount and currency; ensure fulfillment has not already happened.
7. No. Preserve the original payment record for history and accounting, and record the partial refund as a separate action linked to that payment and order.

## Challenge: draw and reconcile a payment lifecycle

A customer orders a $32.00 pair of headphones. The card payment succeeds, the balance record initially shows funds as pending, and later a payout is sent to the store's linked bank. The customer then returns one item and receives a partial refund. Design a short record-keeping plan that lets the store answer:

- Was the order paid?
- Which payment and balance movement belong to the order?
- What was sent in the payout?
- What amount was later refunded?
- Did a browser redirect or a verified server event control fulfillment?

### Worked solution

1. Create the store's own order record with an internal order ID, the trusted product/quantity, expected amount, currency, and `awaiting_payment` state.
2. Store the Stripe payment identifier on the order after the server creates the payment flow. Do not store raw card details.
3. On a verified server-side payment update, match the payment identifier to the internal order and compare the amount and currency. Mark it paid once and record the fulfillment decision. The browser's return page can display a message but is not the authority for fulfillment.
4. Keep a reference from the payment and related Stripe balance transaction to the order. The balance transaction helps explain gross amount, fee, net effect, currency, and pending/available status.
5. Track the payout as a separate record and reconcile which balance movements contributed to it. Do not assume one payout equals one order; payouts can aggregate balance activity.
6. When the customer returns an item, create a refund record linked to the original payment and order, including the refund amount and reason. Keep both the original payment and refund visible in the history.
7. Reconcile the order, payment, balance transaction, payout, and refund as separate related records. This provides an audit path without making unsupported assumptions about actual Stripe fees or payout timing.

## Key takeaways

- Checkout, payment processing, balance availability, payout, and bank posting are separate stages.
- Payment methods can have different timing and state transitions.
- Authorization is not capture, and capture is not payout.
- Keep an internal order ledger and link it to Stripe identifiers and balance activity.
- Use verified server-side information for fulfillment; keep refunds and disputes as later events in the history.
- Use the Dashboard and current official documentation for account-specific payout timing, requirements, and supported flows.

## Further reading

- [How payments work](https://docs.stripe.com/payments/how-payments-work) - Stripe's overview of payment flows.
- [PaymentIntent API reference](https://docs.stripe.com/api/payment_intents) - current object and status details.
- [Balance Transactions API reference](https://docs.stripe.com/api/balance_transactions) - records of Stripe balance activity.
- [Payouts](https://docs.stripe.com/payouts) - payout options and operational details.
- [Place a hold on a payment method](https://docs.stripe.com/payments/place-a-hold-on-a-payment-method) - authorization and capture considerations.
