# 43. Understand Stripe Connect for platforms and marketplaces

Stripe Connect helps a platform build payments and financial workflows involving multiple businesses or people. Examples include a marketplace that collects from shoppers and pays sellers, or a software platform that helps its business customers accept payments. Connect models the platform and the participating accounts, supports onboarding and verification, and provides payment and money-movement patterns.

Connect is not simply a button that splits a charge. The integration design affects onboarding, customer experience, balances, refunds, disputes, fees, payouts, tax responsibilities, and risk. Start from the business model and the responsibilities each party accepts. Stripe's Connect APIs and recommendations evolve; use the current Connect platform guide before implementing. Stripe's current guidance introduces Accounts v2 for new platform designs, while legacy account-type docs apply only to existing Standard, Express, or Custom integrations.

## Learning goals

By the end, you should be able to:

- distinguish a platform, connected account, end customer, charge, transfer, and payout;
- identify whether your business is a SaaS platform or marketplace;
- describe the three familiar charge patterns and when they fit;
- understand why onboarding and capability requirements are part of the payment architecture;
- identify important risk, refund, dispute, balance, and reconciliation questions;
- plan a safe high-level Connect integration without mixing up charges and payouts.

## 1. The basic participants

Consider a marketplace for home-cleaning appointments:

- **Platform:** The marketplace website or app. It finds customers, manages bookings, and coordinates transactions.
- **Connected account:** A cleaner or cleaning company that provides the service and receives money through the platform's Connect integration.
- **Customer:** The household paying for the appointment.
- **Payment:** The customer's payment for a booking.
- **Transfer:** Movement of a portion of the platform's Stripe balance to a connected account, depending on the charge model.
- **Payout:** Movement from a Stripe account balance to an external bank account or other payout destination.

A transfer and payout are different steps. A transfer moves funds between Stripe balances; a payout sends available funds out to a bank or other external account. Timing, availability, and regional support matter.

## 2. SaaS platform or marketplace?

A **SaaS platform** provides software to businesses that may accept payments from their own customers. A **marketplace** brings buyers and sellers together and commonly collects a customer's payment for goods or services supplied by connected accounts.

The label alone does not select the integration. Ask who is selling to the customer, whose statement descriptor is appropriate, which account creates the charge, who handles refunds and disputes, who bears negative balances, and whether one payment involves one seller or several. Use the Stripe platform profile and interactive guide to evaluate your model.

## 3. Connected accounts represent participants

For each business or individual that participates, the platform needs a Stripe account representation linked to its own internal seller or business record. That connection is not the same thing as a normal end-customer record. You should store the resulting Stripe account ID in your database and check account requirements and capabilities before offering actions that depend on them.

Stripe's current onboarding guidance recommends Stripe-hosted or embedded onboarding for many platforms because those flows adapt to changing verification requirements. Building an entirely custom API onboarding flow gives more control but means the platform must collect and maintain required information, localization, validation, and compliance updates. For new platform designs, read the Accounts v2 docs. Older Standard, Express, and Custom terminology remains relevant when maintaining a legacy integration, but should not be treated as the default design recipe for a new platform.

## 4. The three common charge patterns

Connect charge type controls where the charge is created and how funds flow. Stripe documents three common patterns:

| Pattern | Where the charge is created | Typical fit | Key design point |
| --- | --- | --- | --- |
| Direct charge | On the connected account | SaaS or a seller directly serving its customer | Payment and much transaction activity belong to the connected account; platform can collect an application fee where supported. |
| Destination charge | On the platform, with funds sent to one connected account | A marketplace transaction involving one seller/provider | Platform charge and transfer occur together; platform balance is generally responsible for refunds and disputes for this flow. |
| Separate charges and transfers | Charge on platform, transfer later and separately | One payment split across multiple accounts, or recipient not known at charge time | Greater flexibility and operational complexity; platform must manage balance exposure and transfers carefully. |

These are conceptual summaries, not a substitute for Stripe's exact regional, account-configuration, payment-method, and current API rules. A platform might use more than one charge type for distinct products, but doing so adds testing and reconciliation work.

### Simple funds-flow examples

Suppose a customer pays `$100` and the marketplace fee is `$12`:

- In a **direct-charge** model, the charge is created on the connected account. The connected account receives the charge in its Stripe balance, and the platform's application fee is recorded according to the integration.
- In a **destination-charge** model, the platform creates the charge and directs the remaining amount to one connected account. The platform fee is retained according to the chosen fee configuration.
- In a **separate charge and transfer** model, the platform charges the customer, then creates one or more transfers later. A split might send `$70` to a service provider and `$18` to a delivery partner, leaving `$12` as the platform's share before fees and other adjustments.

The arithmetic is only an illustration. Stripe processing fees, tax, refunds, reserves, timing, and regional rules can affect real balances. Never promise a seller a payout amount based only on gross checkout value.

## 5. Choose a pattern from requirements

Use a decision process rather than choosing the flow that has the shortest sample code:

1. Is the connected business directly selling to its own customer, or does the customer transact with the platform?
2. Is one connected account involved in the payment, or can a cart involve several recipients?
3. Is the recipient known when the payment is created?
4. Should the payment live on the connected account or the platform account?
5. Which party should handle customer support, refunds, disputes, and negative balances under the intended operating model?
6. Can the required funds flow operate in the countries, currencies, and payment methods you need?
7. How will transfers, application fees, refunds, and payouts be reconciled?

Then check the current Stripe docs and platform profile, and validate the decision with legal, finance, and risk stakeholders. Funds flow can affect contractual and regulatory responsibilities; an API choice by itself does not settle those questions.

## 6. Onboarding, identity, and capabilities

Connected accounts may need to provide legal entity information, identity details, bank or payout information, and other verification data. Requirements vary by country, business type, capabilities, and regulation. Onboarding should explain why data is requested and communicate incomplete requirements clearly.

Before allowing an account to receive payments or payouts, check its current requirements and capabilities. “Account record created” does not necessarily mean “ready to accept payments.” Requirements can change, so build a workflow for accounts that need more information or lose a capability. Follow Stripe's current hosted or embedded onboarding recommendations where they fit.

Never store sensitive identity documents or bank details yourself when a Stripe-hosted or embedded flow can collect them. Limit access to account data, secure webhook processing, and avoid treating a browser redirect from onboarding as proof that the connected account is fully enabled.

## 7. Refunds, disputes, balances, and payouts

For every flow, design the money lifecycle beyond the initial charge:

- **Refund:** Decide who initiates the refund, what amount is returned, and whether related transfers or application fees are reversed or adjusted.
- **Dispute:** Know which Stripe account receives the dispute, who submits evidence, and which balance may be debited.
- **Negative balance:** Define who funds a shortfall if refunds or disputes exceed available balance.
- **Transfer:** Ensure the destination and amount follow the booking or order ledger. Use stable references and avoid duplicate transfers.
- **Payout:** Communicate that a transfer into an account balance is not necessarily a completed bank payout. Payout timing and eligibility depend on account status, funds availability, and settings.
- **Reconciliation:** Match platform orders, charges, fees, transfers, refunds, disputes, balances, and payouts.

Keep your application ledger. Stripe records are essential, but your platform also needs to explain each seller's share and the status of each order. Do not infer a seller's final earnings from a single payment status.

## 8. Example platform data model

A basic marketplace may store:

```text
Seller
  id: seller_123
  stripe_account_id: acct_...
  onboarding_status: requirements_due | ready | restricted

Order
  id: order_456
  customer_id: user_789
  seller_id: seller_123
  amount: 10000       # example minor currency units
  currency: usd
  payment_intent_id: pi_...
  transfer_id: tr_... # if this flow creates a transfer
  status: pending | paid | refunded | disputed
```

This is illustrative; production schemas need currency-aware money handling, immutable financial records, event history, and explicit status transitions. Keep Stripe IDs as references, and use your own database constraints to prevent the same order from generating duplicate transfers.

## 9. Webhooks and source of truth

Connect can generate events related to both platform activity and connected accounts. Configure event destinations for the right account context and event types. Verify webhook signatures, durably store events, deduplicate by event ID, and process them asynchronously. When handling an event, identify the correct Stripe account context before retrieving or updating objects.

Do not depend on the customer or seller remaining on a redirect page. The backend should use verified Stripe events and current resource data to update order, seller readiness, refund, dispute, transfer, and payout status. Make business actions idempotent so webhook retries do not create duplicate email, fulfillment, or money movement.

## Common mistakes

- **Calling every Stripe account a Customer:** A connected seller account and an end-customer record serve different roles.
- **Confusing transfer and payout:** A transfer is between Stripe balances; a payout is an external funds movement.
- **Selecting a charge type by habit:** Choose based on who sells, who charges, number/timing of recipients, and risk allocation.
- **Treating legacy account types as the new default:** Check current Accounts v2 and controller-property guidance for new work.
- **Assuming account creation means capability is active:** Inspect current requirements and capabilities.
- **Ignoring refunds and disputes:** Design their fund flow before launch.
- **Transferring from a browser callback:** Create transfers from a trusted, idempotent server workflow tied to an order ledger.
- **Assuming the seller always receives gross amount minus a platform fee:** Stripe fees, taxes, refunds, disputes, currency conversion, and other adjustments can change net proceeds.
- **Ignoring event account context:** A connected-account event and a platform event may refer to different account scopes.

## Exercises

Answer these, then check the key.

1. What is the difference between a connected account and a Stripe Customer record?
2. In a direct charge, on which account is the payment created?
3. Which common charge pattern is designed to split one platform charge among multiple connected accounts?
4. Explain the difference between a transfer and a payout.
5. A seller account has been created, but required verification information is missing. Should your app assume the seller is ready to receive payouts?
6. Name four questions that help select a charge pattern.
7. In a destination-charge design, why must the platform plan for refunds and disputes?
8. Why should a platform keep its own order and seller ledger if Stripe already records payments?
9. A webhook is delivered twice. What prevents your system from creating duplicate transfer or fulfillment actions?
10. Why should a new Connect platform check Accounts v2 documentation instead of copying an older Standard/Express/Custom tutorial?

### Exercise answers

1. A connected account represents a seller/business/person participating in a platform. A Customer represents someone paying a business or storing payment details; it is a different role and resource.
2. On the connected account.
3. Separate charges and transfers.
4. A transfer moves money between Stripe balances; a payout sends funds from a Stripe balance to an external bank or payout destination.
5. No. Check the account's current requirements and relevant capabilities; account creation alone is not readiness.
6. Who is selling; which account creates the charge; how many recipients; whether recipients are known at charge time; which party handles refunds/disputes; regional support; reconciliation requirements.
7. In this flow the charge is on the platform, and Stripe's documented balance responsibility means the platform needs to account for refund/dispute debits and support workflows.
8. The platform needs its business-specific record of orders, seller shares, fulfillment, fees, and state transitions to reconcile Stripe activity and explain balances.
9. Signature verification, durable event storage, deduplication, idempotent business operations, and transfer uniqueness constraints.
10. Stripe's current docs recommend Accounts v2 for new designs; legacy account-type material is for maintaining existing integrations and recommendations can change.

## Worked challenge: choose a marketplace payment flow

**Scenario:** A booking marketplace takes payment for one appointment from a customer. The service provider is known before checkout. The platform handles customer support and wants to collect a fee. The team is comparing destination charges and separate charges and transfers.

**Solution outline:**

1. Document that each appointment has one provider known at checkout and the customer transacts through the marketplace.
2. Evaluate destination charges as a likely fit because Stripe describes them for platform transactions involving a single connected account. Confirm current eligibility, region, payment method, and risk requirements.
3. Use separate charges and transfers only if the product actually needs delayed assignment, one-to-many splitting, or other decoupled funds movement; it adds balance and reconciliation complexity.
4. Onboard the provider through an appropriate Stripe-hosted or embedded Connect flow, link the connected account ID to the provider, and check current requirements/capabilities before accepting bookings.
5. Define the order ledger: gross price, currency, platform fee, seller share, Stripe fee treatment, tax, transfer, and later refund/dispute adjustments.
6. Create the payment and any transfer or application fee only from a trusted backend order workflow. Add idempotency and stable internal order IDs.
7. Process verified Connect events in the correct account context. Update payment, refund, dispute, and provider readiness state without trusting browser redirects.
8. Reconcile successful payments and transfers with seller balances and payout states. Tell providers when funds are pending, available, or paid out.
9. Test incomplete onboarding, payment failure, duplicate webhook, full and partial refund, dispute, negative balance, and payout delay before launch.

The charge pattern is a result of business and risk requirements. Stripe's current Connect guide and professional advice should confirm the final design.

## Key takeaways

- Connect is for platforms that model multiple parties and route payments or financial products between them.
- Direct charges, destination charges, and separate charges/transfers differ in charge location, fund movement, and operational responsibility.
- Connected account onboarding, verification, and capabilities are part of payment readiness.
- Transfers and payouts are separate stages; plan for refunds, disputes, negative balances, and reconciliation.
- Use current Accounts v2 and platform guidance for new integrations, and treat legacy account-type docs as legacy-specific.

## Official references

- [Stripe Connect overview](https://docs.stripe.com/connect)
- [Interactive guide to designing a Connect platform](https://docs.stripe.com/connect/interactive-platform-guide)
- [Build a marketplace with Connect](https://docs.stripe.com/connect/marketplace)
- [Understand Connect charge types](https://docs.stripe.com/connect/charges)
- [Use the Accounts v2 API](https://docs.stripe.com/connect/accounts-v2)
- [Choose a Connect onboarding configuration](https://docs.stripe.com/connect/onboarding)
- [Enable connected account capabilities](https://docs.stripe.com/connect/account-capabilities)
- [Connect balances and payouts](https://docs.stripe.com/connect/account-balances)
