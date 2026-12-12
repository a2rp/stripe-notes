# 46. Manage application fees, transfers, and payouts

Connect platforms often earn a fee, allocate money to connected accounts, and help accounts send available funds to their bank. These are related but distinct operations. An **application fee** is money a platform collects under its Connect configuration. A **transfer** moves money between Stripe balances. A **payout** moves funds from a Stripe balance to an external bank account or supported payout destination.

The right workflow depends on the charge type, connected account configuration, country, currency, and which party is responsible for losses. This chapter focuses on designing the fee and funds lifecycle so payment success does not get confused with seller earnings or a completed bank deposit.

## Learning goals

After this chapter, you should be able to:

- distinguish application fees, Stripe processing fees, transfers, and payouts;
- define a fee model that can be explained and reconciled;
- understand when platform pricing tools may calculate application fees;
- account for pending and available balances;
- track payout status and failures through events;
- design safe transfer retries, reversals, and reporting.

## 1. Four different money concepts

| Term | Meaning | Example |
| --- | --- | --- |
| Customer payment | The gross payment from the end customer | Customer pays `$100` for an order. |
| Stripe processing fee | Stripe's fee for processing the payment | A fee is deducted according to the account's pricing. |
| Application fee | A fee the platform collects from a connected-account transaction, when supported by the selected Connect flow | Platform retains a `$10` commission. |
| Transfer | Movement of funds from one Stripe balance to a connected account's Stripe balance | Platform sends `$90` to a seller balance. |
| Payout | Movement from a Stripe balance to an external bank account or payout instrument | Seller's available balance is deposited to a bank. |

Do not treat these values as interchangeable. A customer can have paid while the seller's funds are still pending. A transfer can succeed while the bank payout remains pending. A payout can fail even though the payment and transfer succeeded.

## 2. Define the platform's fee policy

Before implementing a fee, write a policy that answers:

- Is the fee a percentage, fixed amount, tiered commission, or combination?
- Is it calculated on item subtotal, shipping, tax, or some other amount?
- How do discounts, partial captures, refunds, and reversals affect it?
- Which party pays Stripe's processing fee under this account configuration?
- Is the fee charged on each payment, payout, or subscription invoice?
- What currency is the fee denominated in?
- How will the connected account see and understand the fee?

Example: If the platform commission is 10% of item subtotal, a `$120` item subtotal implies a `$12` application fee before other adjustments. If there is `$15` shipping and `$9` tax, specify whether those amounts are excluded from the fee base. Do not leave that policy to an accidental formula in code.

Stripe application fees are specific to Connect configurations and eligible transaction flows. Stripe's platform pricing tool can set pricing logic for eligible payments without code when the platform is responsible for paying Stripe fees. Eligibility depends on your charge type, controller configuration, country, payment method, explicit fee/transfer parameters, and other conditions. Check the current docs before relying on pricing rules.

## 3. Application fee and transfer are not always the same action

The charge model determines how the seller portion and platform fee are created:

- With a **direct charge**, the connected account creates the charge, and an application fee can be collected by the platform where supported.
- With a **destination charge**, the platform creates the charge and routes funds to one connected account; the retained amount may represent the platform's commission according to the configured flow.
- With **separate charges and transfers**, the platform creates a charge and then creates separate transfers. The platform's ledger must calculate and record the allocations.

The same commercial fee may be represented differently in Stripe across these charge types. Do not create an additional transfer or fee on top of a flow that already allocates the funds as intended. Keep the order-level economics in your own ledger and map them to the Stripe objects that the chosen flow creates.

## 4. Balance states: pending and available

Each Stripe account has its own balance. Funds may be **pending** while they are not yet available to pay out, or **available** and eligible for payout. Connect charge type determines which balance receives funds. Processing fees, refunds, disputes, reserves, and transfers change those balances.

Example flow for a platform-created marketplace charge:

```text
Customer payment succeeds
        ↓
Platform balance receives pending funds (net of relevant Stripe fees)
        ↓
Funds become available according to settlement timing
        ↓
Platform transfer moves seller share to connected balance
        ↓
Connected account payout sends available funds to its bank
```

Actual timing and allocation vary by country and charge type. Do not promise immediate bank deposits. A transfer can fail when the platform does not have enough available funds; Stripe does not necessarily retry that failure automatically after the platform balance later grows. Your application needs an explicit retry or recovery process.

## 5. Create a transfer safely

For separate charges and transfers, create a transfer only after your business conditions are met. These could include successful payment, fulfillment, a service completion milestone, or a risk review. Whether delaying a transfer is appropriate depends on the product and legal rules; avoid holding money without a clear purpose and permitted process.

A safe backend workflow typically:

1. loads the order and its seller allocations from the database;
2. confirms the payment and required fulfillment state;
3. calculates the amount using a versioned fee policy;
4. checks account eligibility and available funds where needed;
5. creates the transfer from the server using a stable idempotency key;
6. saves the Stripe Transfer ID before marking the allocation complete;
7. retries transient failures safely and alerts on permanent failures;
8. reconciles the transfer to the order and seller statement.

Use a database uniqueness constraint such as `(order_id, seller_id, allocation_version)` so two workers cannot create duplicate seller transfers. If the API times out, query or retry with the same idempotency key rather than issuing a fresh key and risking a second transfer.

## 6. Reverse or adjust funds after a refund

If a platform-created charge has already transferred money to a connected account, refunding the customer may require reversing all or part of the transfer to recover that amount. A reversal can be limited by available balance. Your platform should decide how to handle insufficient funds, such as recording an amount owed, reducing future seller proceeds where allowed, or escalating to operations.

Partial refunds need careful allocation. Suppose an order has two items from one seller and the customer receives a refund for only one item. Calculate the correct refund and seller allocation from the original line-level ledger. Do not reverse the entire seller transfer automatically unless the refund policy says to do so.

Record original transfer, reversal, refund, and adjustment as separate financial events. This preserves an audit trail and lets reporting show gross activity and later corrections.

## 7. Payout schedules and statuses

Connected-account payout management depends on account configuration and dashboard access. Depending on the setup, the connected account holder may manage external bank details, the platform may manage payout schedules, or the platform may initiate manual payouts. Cross-region payout availability and settlement currencies are restricted; verify current eligibility and fees.

Common payout statuses include:

- **pending:** created but not yet submitted to the bank;
- **in_transit:** sent to the bank and on its way;
- **paid:** reached the external account;
- **failed:** could not complete, often requiring corrected payout details;
- **canceled:** stopped before funds were submitted.

Stripe's current Connect payout guidance describes webhook events such as `payout.created`, `payout.updated`, `payout.paid`, and `payout.failed`. Listen to the events relevant to your account context. For Accounts v2, payout activity still uses the documented v1 payout events. Use the Payout object and current account state to update your application.

When a payout fails, tell the connected account what action is needed without exposing sensitive banking data. Stripe notes that a failed external account can be disabled until its details are updated. Do not mark a seller's earnings as paid merely because a payout was created.

## 8. Application fees on payouts and platform pricing tools

Some platforms charge a fee for payout services or use application fees for different transaction purposes. Stripe's platform pricing tool supports eligible pricing schemes for payments and, in eligible configurations, instant payouts. Eligibility and fee behavior depend on account liability, transaction type, currency, connected-account country, and integration settings. A pricing scheme can be overridden by an explicit fee in certain API flows.

Before enabling a pricing rule:

1. confirm who pays Stripe's processing fee;
2. check the funds flow and eligible connected account configuration;
3. verify whether your API explicitly sets an application fee or transfer amount;
4. test captured amount differences and instant payout currencies, if applicable;
5. reconcile the resulting fee object and payout fields in Stripe reports.

Do not rely on a Dashboard rule to apply if your API request or account setup makes the payment ineligible. Include a test for the exact live flow you intend to use.

## 9. Reconciliation and seller statements

Build a seller ledger that can answer: what did the customer pay, which items were sold, what fee was charged, what was refunded, what transferred, and what was paid out? These are separate values and may appear at different times.

For each order or payout, retain relevant IDs and amounts:

```text
order_id, connected_account_id, currency
payment_intent_id, charge_id, application_fee_id
transfer_id, transfer_reversal_id
refund_id, dispute_id, payout_id
gross_amount, platform_fee, stripe_fee, tax, seller_share
event timestamps, status history, reconciliation state
```

Use Stripe balance transactions and reports to reconcile Stripe activity with your platform ledger and accounting records. Avoid summing unlike currencies together. Separate gross merchandise value, platform revenue, Stripe processing cost, seller payable, tax collected, and cash paid out.

## Common mistakes

- **Calling every deduction an application fee:** Stripe processing fees, application fees, taxes, refunds, and reserves are different ledger entries.
- **Assuming payment success means seller payout:** Funds may be pending, not transferred, or not yet paid to a bank.
- **Creating duplicate transfers after a timeout:** Use a stable idempotency key and unique local allocation.
- **Expecting Stripe to retry every failed transfer automatically:** Detect and recover from transfer failures explicitly.
- **Using a fee base that was never documented:** Specify discounts, tax, shipping, partial captures, and refunds.
- **Ignoring payout failures:** Listen for events and provide an account-update path.
- **Holding funds without a defined reason:** Keep a clear business purpose and review applicable compliance and legal requirements.
- **Reconciling by gross payment alone:** Match fees, transfers, reversals, refunds, disputes, and payouts.

## Exercises

1. In one sentence each, distinguish an application fee, a transfer, and a payout.
2. An order has a `$200` taxable subtotal, a 10% platform fee on subtotal, `$16` tax, and `$8` shipping. What is the platform fee if tax and shipping are excluded?
3. A transfer call times out. Why is retrying with a brand-new idempotency key risky?
4. A Stripe payout is `pending`. Has the money necessarily left Stripe for the bank?
5. Name four events or records you should link to a seller payout ledger.
6. Why can a transfer reversal fail after a customer refund?
7. What should a platform do if a transfer failed for insufficient available balance?
8. Name two conditions that may affect platform pricing tool eligibility.
9. Why should seller payout status be separate from order payment status?
10. What does a `payout.failed` event mean operationally for your app?

### Exercise answers

1. Application fee: a platform fee collected under a Connect flow; transfer: movement between Stripe account balances; payout: external movement from a Stripe balance to a bank or other destination.
2. `$200 × 10% = $20` platform fee.
3. The first request might have succeeded even if the response was lost; a fresh key can create a duplicate transfer.
4. No. `pending` means it is waiting to be submitted to the bank; funds have not yet left Stripe according to the payout lifecycle description.
5. Payment/Charge ID, application fee ID, Transfer ID, Refund ID, Transfer Reversal ID, Dispute ID, Payout ID, account ID, amount, currency, and event history are examples.
6. The connected balance might not contain enough available funds to return the transferred money.
7. Record the failure, avoid duplicate creation, wait for or obtain available balance as allowed, retry explicitly with a controlled idempotent workflow, and alert operations if it remains blocked.
8. Whether the platform pays Stripe fees, charge type/account configuration, country, explicit fee or transfer parameters, payment method, captured amount, and currency are examples.
9. A payment can succeed before a transfer or payout completes. Separate states keep customer order fulfillment distinct from seller funds delivery.
10. Mark the payout failed, inspect the failure details, notify the connected account to update external payout information where needed, and keep the seller's funds status accurate.

## Worked challenge: reconcile a provider payment

**Scenario:** A marketplace charges a customer `$180` for a one-provider appointment. The platform fee is `$18`. The provider share is transferred after service completion. The provider later requests a bank payout, which fails because the bank details are no longer valid.

**Solution outline:**

1. At checkout, store the order, customer payment IDs, connected account ID, currency, fee policy version, expected platform fee, and provider share.
2. When the appointment is complete, verify the order state and create the provider transfer server-side with an idempotency key derived from the order and allocation version.
3. Save the Transfer ID and mark the amount as transferred into the provider's Stripe balance, not as paid to the provider's bank.
4. Process the provider payout lifecycle. On `payout.created`, record pending; on `payout.paid`, mark paid; on `payout.failed`, mark failed and store the failure reference.
5. Notify the provider that they need to update their payout account through the supported Stripe flow. Never display full bank details in the notification.
6. Do not create another seller transfer just because the payout failed: the funds are already in the Stripe connected balance. Update payout details and allow a new payout when eligible.
7. Reconcile the customer charge, Stripe processing fee, platform application fee, provider transfer, and failed/next payout separately.
8. Test duplicate webhooks, duplicate service-completion messages, transfer timeout, insufficient balance, and payout failure/recovery.

This keeps payment, seller earnings, and bank delivery as separate parts of one auditable financial lifecycle.

## Key takeaways

- Application fees, processing fees, transfers, and payouts represent different financial events.
- A Stripe account balance can be pending or available, and each connected account has its own balance.
- Create transfers from an idempotent server workflow tied to an order and recover failed transfers explicitly.
- Track payouts through their lifecycle; a payout is not complete until it reaches a successful terminal state.
- Reconcile by order, seller, currency, fee, transfer, refund, dispute, and payout.

## Official references

- [Platform pricing tool](https://docs.stripe.com/connect/platform-pricing-tools)
- [Understand Connect account balances](https://docs.stripe.com/connect/account-balances)
- [Manage connected account payouts](https://docs.stripe.com/connect/manage-connected-account-payouts)
- [Connect charge types and fund flows](https://docs.stripe.com/connect/charges)
- [Application fees](https://docs.stripe.com/connect/marketplace#application-fees)
- [Create transfers](https://docs.stripe.com/api/transfers/create)
- [Create transfer reversals](https://docs.stripe.com/api/transfer_reversals/create)
