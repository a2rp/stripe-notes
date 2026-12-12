# 45. Choose direct, destination, and separate charge flows

Stripe Connect offers different ways to create a payment involving a platform and one or more connected accounts. The choice determines where the charge lives, when money moves, which balance Stripe debits for fees/refunds/disputes, and what the customer sees. These choices affect product policy and financial operations, so choose them before writing the checkout integration.

This chapter compares direct charges, destination charges, and separate charges and transfers. It focuses on the reasoning behind each flow rather than a specific SDK call. API details vary by payment UI, account configuration, API version, country, and payment method; use the linked Stripe docs for the flow you select.

## Learning goals

After reading, you should be able to:

- explain where each charge type is created;
- match common business models to a suitable flow;
- reason about platform fees and connected-account funds;
- identify who is exposed to refunds and disputes;
- understand when transfers happen and why separate transfers need reconciliation;
- test the complete lifecycle, not just the successful charge.

## 1. Begin with the business relationship

Before comparing API fields, answer these questions in plain language:

- Who is selling the good or service to the end customer: the platform or the connected business?
- Does one order involve one connected account or several?
- Is the recipient known before the payment, or assigned afterward?
- Should the payment appear in the platform or connected account's Stripe records?
- Which party handles customer service, refund decisions, and dispute evidence?
- Who bears the balance impact if a refund or dispute occurs?
- How will the platform calculate a fee and show it to the seller?
- Are the desired payment methods and countries supported by this funds flow?

These are not merely technical preferences. They determine customer experience, seller accounting, risk operations, and contractual responsibilities.

## 2. Direct charges

A **direct charge** is created on the connected account. It is a common fit when a connected business sells directly to its own customer and the platform provides software or tools. Stripe notes that direct charges can also be appropriate when each transaction involves one connected account and customer.

Typical traits:

- The payment appears in the connected account's balance and payment records.
- The connected account is usually more visible as the merchant to the customer.
- The platform can collect an application fee when supported by the account and flow.
- Refunds and disputes generally affect the connected account's balance for direct charges.
- The platform may be able to choose how Stripe processing fees are billed, depending on configuration.
- Capabilities and payment method configuration on the connected account matter.

**Example:** A bookkeeping SaaS lets each accounting firm send payment links to its own clients. The firm is the seller and has the direct relationship with its customer, while the platform charges a software fee separately or collects an application fee where appropriate.

Consider direct charges when connected accounts are intended to transact with their customers and the platform's role is primarily software. Verify statement descriptors, support responsibilities, fee payer settings, and the exact connected account configuration.

## 3. Destination charges

A **destination charge** is created on the platform. The flow sends funds to one connected account as part of creating the charge. This is commonly suited to a marketplace transaction in which the customer pays the platform for a service from one known seller or provider.

Typical traits:

- The charge is on the platform's Stripe account.
- The platform can route an amount to one connected account and retain a platform fee.
- The platform's payment method configuration is generally used, subject to options such as `on_behalf_of`.
- The platform balance is generally debited for Stripe fees, refunds, and disputes for this charge model.
- The destination account should be known when the charge is created.
- Cross-region flows are supported only in specific circumstances; check current regional rules.

**Example:** A home-services marketplace takes `$150` from a customer for a booking with one cleaner. The marketplace creates a platform charge and directs `$132` to the cleaner, retaining `$18` as its fee under the agreed model. Processing fees, tax, refunds, and other adjustments must be accounted for separately.

Destination charges are often easier to reason about than decoupled transfers when there is one recipient known at checkout. They also place more balance and support responsibility on the platform. Make sure the platform can cover refunds or disputes even when the seller's funds have already been transferred.

## 4. Separate charges and transfers

With **separate charges and transfers**, the platform creates a charge and creates one or more transfers separately. This decouples the customer charge from the connected-account allocation.

Typical reasons to use this pattern include:

- a single shopping cart includes items from multiple sellers;
- the recipient is not known at the time of payment;
- allocation happens after fulfillment or another later business event;
- the platform must split funds among multiple connected accounts;
- the transfer timing differs from the customer's payment timing.

This pattern has more moving parts. The charge is created on the platform; the platform balance generally pays Stripe fees and is exposed to refunds and disputes. The platform must control transfer amounts, available funds, transfer timing, and reversals. Transfers can sometimes be made before associated payment funds become available, which creates balance exposure. Monitor the platform balance and follow current rules for associating transfers with charges.

**Example:** A food delivery order is `$80`: `$55` belongs to the restaurant, `$10` to a courier, and `$15` is the platform's share before processing fees and tax. The platform can charge the customer once and transfer appropriate amounts to two connected accounts. It must preserve the split calculation and handle a refund or partial cancellation consistently.

Use this model only if the product needs decoupled or multi-recipient movement. It requires an auditable allocation ledger, duplicate prevention, handling for partial fulfillment, and clear refund/dispute procedures.

## 5. Side-by-side comparison

| Concern | Direct charge | Destination charge | Separate charges and transfers |
| --- | --- | --- | --- |
| Where charge is created | Connected account | Platform | Platform |
| Typical recipient pattern | One connected account | One connected account | One or many accounts; recipient may be determined later |
| When connected funds move | Charge funds accrue to connected balance | Transfer occurs with the charge flow | Platform creates transfer(s) separately |
| Common use | SaaS tools for a seller's own payments | Marketplace with one known service provider | Multi-seller cart or delayed allocation |
| Balance impact of refund/dispute | Generally connected account | Generally platform | Generally platform |
| Operational complexity | Moderate | Moderate | Highest |
| Main concern | Connected account capability and seller visibility | Platform balance responsibility | Transfer timing, allocation, and reconciliation |

“Generally” matters: detailed fee, liability, and balance behavior can depend on Connect configuration and Stripe's current rules. Confirm each row against your specific account and charge type before launch.

## 6. Platform fees and amount allocation

Be precise about your fee definition. A platform might charge a percentage, fixed fee, subscription fee, or combination. Define whether the fee is calculated from gross item value, excluding tax, after discounts, or after refunds. Decide whether Stripe processing fees are charged to the platform or connected account where that setting is available.

Example allocation for an order:

```text
Customer item subtotal:       $100.00
Platform fee (12%):            $12.00
Provider share before costs:   $88.00
Tax and processing fees:       determined separately by configuration
```

Do not silently use this simplified arithmetic as a seller payout promise. Tax may be collected and allocated separately; payment fees, refunds, disputes, currency conversion, reserves, and payout timing affect net funds. The seller agreement and dashboard should explain the actual calculation.

Store amounts as integer minor currency units where appropriate and always store the currency. Make fee computations deterministic and record the inputs used for each order. If an order changes, record an adjustment or reversal instead of overwriting the original split history.

## 7. Statement descriptor and business of record

The account that creates a charge and any `on_behalf_of` configuration can affect settlement region, fee behavior, statement descriptor, and how the payment is presented. A customer should recognize the charge and know whom to contact. A statement descriptor is not a substitute for clear checkout branding or support information.

If a connected account should be treated as the business of record in a particular Connect flow, review Stripe's current `on_behalf_of` behavior and applicable responsibilities. Do not add the parameter simply to change the descriptor without checking its other effects.

## 8. Refunds and disputes

Create refund paths before launch. Determine whether a customer support agent can refund the full payment, a line item, or only an unfulfilled portion. For indirect charge types, you may need to reverse one or more connected-account transfers to recover funds. A transfer reversal can fail or be limited if the connected account does not have enough available balance.

For disputes, identify the Stripe account receiving the event, who collects evidence, who meets the deadline, and which balance bears the debit. A platform should not promise that the connected account will fund every dispute unless its agreement and the Stripe flow support that arrangement. Implement an event-driven ledger update and communicate with the seller without exposing sensitive customer information unnecessarily.

## 9. Reconciliation and idempotency

For each order, store a mapping between:

- your order and connected account IDs;
- Stripe PaymentIntent/Charge and any application fee;
- each Transfer and Transfer Reversal;
- Refunds and Disputes;
- amounts, currencies, timestamps, and current states.

Create money movements from a trusted backend workflow. Use idempotency keys for API retries and database uniqueness rules for order-to-transfer operations. A webhook may arrive before or after another related event; persist events and process them in a way that tolerates duplicates and order variation.

Reconcile totals at the order level and Stripe balance level. A charge succeeded does not necessarily mean a connected account has received a bank payout. Keep statuses for payment, transfer, and payout distinct.

## 10. A practical decision guide

Use this high-level guide, then verify with Stripe's current platform profile:

1. **Seller charges its own customer through your SaaS?** Evaluate direct charges.
2. **Customer pays your marketplace for one known seller's service?** Evaluate destination charges.
3. **One customer payment must be split among multiple sellers, or recipient is selected later?** Evaluate separate charges and transfers.
4. **The answer is unclear?** Map legal seller, statement descriptor, refund/dispute owner, account balance, transfer timing, currencies, and tax before choosing.
5. **More than one model?** Keep separate, explicit product flows and test each. Avoid routing every transaction through one type just for code reuse.

## Common mistakes

- **Choosing based only on a sample snippet:** Model customer and seller relationships, balances, risk, and support first.
- **Using destination charges for multiple recipients:** A destination charge sends funds to one connected account; multi-party splits usually need separate transfers.
- **Using separate transfers without a ledger:** You need durable records of every allocation and reversal.
- **Forgetting platform balance exposure:** Platform-created charges can leave the platform responsible for fees, refunds, and disputes.
- **Treating a transfer as a payout:** Transfer and external payout are separate statuses.
- **Assuming a transfer reversal always succeeds:** Available balance and flow rules matter.
- **Calculating fee from the wrong base:** Define treatment of tax, discounts, shipping, and refunds in writing.
- **Ignoring account/region constraints:** Payment method, country, account configuration, and currency affect eligibility.
- **Reusing the same code path without recording charge type:** Store the selected flow so support and reconciliation can interpret events correctly.

## Exercises

Try the questions before reading the answers.

1. A software platform lets each seller charge their own clients, and each payment belongs to one seller. Which charge type is a strong candidate?
2. A marketplace charges a customer for one appointment with one known provider. Which charge type is commonly suited to this?
3. A cart includes items from three sellers and should be paid in one checkout. Which pattern can support splitting funds among multiple accounts?
4. In which account is a direct charge created?
5. Who generally bears Stripe fee, refund, and dispute balance effects for destination charges?
6. Why can separate charges and transfers create more operational risk than a destination charge?
7. A platform charges `$250`, keeps a 10% fee, and sends the rest to one provider. Ignoring tax, processing fees, and adjustments, what amount is the provider share?
8. What is the difference between a transfer and a payout?
9. A platform wants to use `on_behalf_of` only to change the statement descriptor. Why is that incomplete reasoning?
10. Name four records to link to an order for reliable Connect reconciliation.

### Exercise answers

1. Direct charges, because the connected seller is transacting with its own customer.
2. Destination charges, because the customer transacts through the platform and one connected account is known.
3. Separate charges and transfers.
4. On the connected account.
5. Generally the platform balance for destination charges. Verify exact configuration and current Stripe documentation.
6. The charge and transfers are decoupled; the platform controls recipient amounts and timing, monitors balance availability, prevents duplicates, and handles reversal/reconciliation across multiple transfers.
7. Platform fee is `$25`; provider share is `$225` before the excluded costs and adjustments.
8. Transfer moves funds between Stripe balances; payout sends funds from a Stripe balance to an external bank/payout destination.
9. `on_behalf_of` can also affect settlement, fee behavior, statement details, and other transaction context. Review the documented behavior and business model.
10. Order ID, connected account ID, PaymentIntent/Charge ID, application fee, Transfer IDs, refunds, disputes, reversals, amounts, and currencies are examples.

## Worked challenge: split a multi-seller shopping cart

**Scenario:** A marketplace takes one `$240` checkout containing products from Seller A (`$100`), Seller B (`$80`), and Seller C (`$60`). The platform's published fee is 10% of each seller's item subtotal. It must handle partial refunds and prevent a retry from creating duplicate transfers.

**Solution outline:**

1. The cart has multiple sellers, so evaluate separate charges and transfers rather than a destination charge that routes to one account.
2. Calculate seller-level platform fees deterministically: A `$10`, B `$8`, C `$6`; planned seller allocations are `$90`, `$72`, and `$54` before Stripe fees, tax, shipping, and adjustments.
3. Persist the exact order lines, seller IDs, currency, fee calculation version, and expected allocation before initiating transfers.
4. Create the customer payment on the platform through the chosen payment flow and wait for the required payment/fulfillment condition before transfers, according to the business policy.
5. Create one transfer per seller using stable internal order/seller identities and idempotent server calls. Enforce a unique transfer-allocation key in the database.
6. If one line is refunded, calculate the appropriate seller allocation and platform-fee adjustment from that line's original values. Create a refund and reversal/adjustment as required by the chosen flow.
7. Process verified charge, refund, transfer, reversal, and dispute events idempotently. Do not assume they arrive in a fixed order.
8. Monitor the platform's available balance and reconcile charge amount, transfers, retained fee, Stripe fees, refunds, and tax.
9. Test failure between the charge and the three transfers, retry after timeout, partial seller refund, dispute after transfer, insufficient balance for reversal, and duplicate webhook delivery.

This design keeps the shopping-cart payment convenient while preserving an auditable per-seller allocation. The platform must still validate regional support, contracts, fee treatment, and risk responsibilities with Stripe and its advisors.

## Key takeaways

- Direct charges live on a connected account; destination and separate charges are created on the platform.
- Destination charges fit one known connected recipient; separate charges and transfers support decoupled or multi-recipient allocation.
- Charge type affects account balances, processing fees, statement context, refunds, and disputes.
- Keep fee formulas and every transfer/reversal in a durable order ledger.
- Verify country, currency, capability, and current account-specific constraints with Stripe before launch.

## Official references

- [Compare Connect charge types](https://docs.stripe.com/connect/charges)
- [Create direct charges](https://docs.stripe.com/connect/direct-charges)
- [Create destination charges](https://docs.stripe.com/connect/destination-charges)
- [Create separate charges and transfers](https://docs.stripe.com/connect/separate-charges-and-transfers)
- [Connect account balances](https://docs.stripe.com/connect/account-balances)
- [Manage connected account payouts](https://docs.stripe.com/connect/manage-connected-account-payouts)
- [Connect risk management best practices](https://docs.stripe.com/connect/risk-management/best-practices)
