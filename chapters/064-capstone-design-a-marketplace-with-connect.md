# Chapter 064: Capstone — Design a Marketplace with Connect

This capstone designs a marketplace that lists services from independent providers. A customer chooses one provider, pays the platform-branded checkout, and the platform pays the provider after the service is completed. The platform also earns a commission.

This is a Connect architecture exercise, not a universal recommendation. Stripe's current marketplace guide describes a specific model where the platform is the merchant of record, Stripe handles onboarding, the platform pays processing fees and manages refunds/disputes, and the platform controls payouts. Your legal and business model may differ. Confirm responsibilities and charge type with the current Stripe Connect guidance and qualified business/legal owners before implementing.

## Learning goals

By the end, you can:

- model sellers as connected accounts and track onboarding/capabilities;
- choose between direct charges, destination charges, and separate charges/transfers;
- understand who owns charges, fees, refunds, disputes, and balances;
- design a seller payout workflow with safe state transitions;
- route account-scoped webhook events to the correct seller/order;
- test seller onboarding, payment, refund, transfer, and failure cases.

## Project requirements

Build a marketplace with:

- sellers who onboard and provide a service;
- customers who book one seller at a time;
- a platform fee retained from each completed booking;
- a payout to the seller after service completion;
- order tracking, refund handling, dispute escalation, and support tools.

Assume the platform intentionally uses a platform-branded marketplace model that matches Stripe's current marketplace guide. If your actual business differs, redo the responsibility and funds-flow analysis before choosing an API flow.

## 1. Map the parties and responsibilities

Before writing code, identify:

| Party | Responsibilities to define |
| --- | --- |
| Customer | Chooses service, pays, receives service, contacts support |
| Seller/connected account | Provides service, completes onboarding, receives payout |
| Platform | Runs marketplace, owns application experience and defined customer/seller operations |
| Stripe | Provides payment and Connect infrastructure under the applicable agreements |

Write down who handles customer support, refunds, disputes, seller verification, negative balances, tax reporting, and payout timing. Do not assume Stripe's product configuration answers every legal responsibility. Stripe's marketplace model can assign significant responsibility to the platform, including dispute/refund management and negative connected-account balances.

## 2. Represent sellers as connected accounts

Connect uses Stripe Account objects to represent connected accounts. Current Stripe guidance recommends Accounts v2 for many new integrations; v2 uses configurations to add roles such as merchant, customer, or recipient. Some legacy or specific features still require Accounts v1. Check the current limitations and migration notes before choosing.

A seller onboarding flow should:

1. Create or identify a local seller record.
2. Create a connected Stripe account with the configuration needed for the seller's role.
3. Request only relevant capabilities for the intended payment/payout flow.
4. Send the seller through Stripe-hosted onboarding or an approved embedded onboarding experience.
5. Track requirements and capability status from verified Stripe events or API state.
6. Prevent bookings/payouts that require a capability until it is active.
7. Store the Stripe account ID against the local seller ID.

Do not collect identity documents in your own app unless the specific business process and legal/security design require it. Stripe onboarding can collect verification information. The seller-facing product should clearly show whether onboarding is incomplete and what action is required.

Example local mapping:

| Local field | Example |
| --- | --- |
| seller_id | seller_204 |
| stripe_account_id | acct_... |
| onboarding_state | requirements_due |
| charges_enabled | false |
| payouts_enabled | false |
| supported_currency | usd |

The names and values above are illustrative; map them to the current Account API response and your own state model.

## 3. Choose the charge type from the money flow

Connect charge type affects where a charge is created, where funds appear, which statement descriptor the customer sees, who pays fees, and whose balance is debited for refunds or disputes.

| Charge type | Simplified model | Common fit |
| --- | --- | --- |
| Direct charge | Charge is created on connected account | Seller transacts directly with their customer; often SaaS enabling a business to accept payments |
| Destination charge | Platform creates charge and transfers part to one connected account | Platform-branded marketplace transaction involving one seller |
| Separate charges and transfers | Platform charge is decoupled from one or more later transfers | A single customer payment is split across multiple sellers or recipient is selected later |

For this capstone, assume one booking maps to one seller and the customer sees the platform as the marketplace. Destination charges are a candidate, subject to your account configuration, current Stripe recommendations, and responsibility review. If a cart spans multiple sellers, separate charges and transfers may be more appropriate because one transaction can involve multiple connected accounts.

Do not choose based only on which API call looks simplest. Compare:

- statement descriptor and customer experience;
- account that owns the charge;
- who pays Stripe fees;
- who is debited for a refund or dispute;
- when transfers occur;
- cross-region restrictions;
- how refunds reverse transfers;
- what balance risk the platform must absorb.

## 4. Example funds flow

Suppose a customer pays USD 100.00 for a service. The platform keeps a USD 10.00 application fee, and USD 90.00 is allocated to the seller before Stripe fees, according to the configured flow.

This arithmetic is only an illustration. Actual funds movement depends on the selected charge type, fee configuration, currency, Stripe pricing, refunds, and account balance behavior.

| Stage | Platform view |
| --- | --- |
| Customer payment | USD 100.00 charged |
| Platform fee | USD 10.00 retained as configured |
| Seller allocation | USD 90.00 transferred/allocated as configured |
| Stripe processing fee | Applied according to the account's pricing and charge model |

Do not tell sellers that they will receive an exact net amount until your fee model and Stripe costs have been calculated. Show the payout amount and timing clearly, including possible refunds, disputes, reserves, and adjustments.

## 5. Create an order before the charge

The marketplace should create a local booking/order with an immutable snapshot:

| Field | Example |
| --- | --- |
| booking_id | book_501 |
| customer_id | user_17 |
| seller_id | seller_204 |
| connected_account_id | acct_... |
| service_id | consult_45 |
| amount_minor_units | 10000 |
| currency | usd |
| platform_fee_minor_units | 1000 |
| status | awaiting_payment |
| payment_id | empty until created |

The server validates the service price, seller eligibility, booking time, currency, and availability. The client cannot decide the amount or seller account ID used in the Stripe request. The local record is the source for your business workflow; Stripe object IDs connect that workflow to payment events.

Use idempotency for payment creation and prevent a double-click from creating two charges or bookings. Reservation and cancellation rules must be explicit if the booking has limited capacity.

## 6. Model booking and payout states separately

Payment, service completion, and payout are distinct state machines:

| Booking/payment state | Payout state | Meaning |
| --- | --- | --- |
| awaiting_payment | not_eligible | Checkout not confirmed |
| paid | held | Customer paid; service not yet completed |
| service_completed | eligible | Seller fulfilled service; payout can be reviewed |
| refunded | blocked/reversed | Refund policy applied |
| disputed | review_required | Customer disputed payment; follow dispute workflow |
| canceled | canceled | Booking canceled; release reservation and apply policy |
| payout_pending | pending | Transfer/payout initiated but not final |
| payout_paid | paid | Provider reports payout completion |

Avoid paying the seller immediately if your marketplace contract says payout occurs after service completion. The API's successful customer charge does not prove the seller completed the service. Conversely, a transfer being created does not necessarily mean the seller's bank received the funds.

## 7. Handle webhooks and account scope

Connect platforms may need separate event destinations for platform-owned resources and connected-account resources. Decide which account scope each event belongs to. Store the connected account ID, event ID, object ID, and local booking/seller IDs for correlation.

A safe processing outline:

1. Verify the event signature.
2. Determine whether it is a platform event or connected-account event.
3. Map Stripe account/object IDs to a local seller and booking.
4. Persist the event ID and durably queue work.
5. Return a successful response promptly.
6. Apply idempotent transitions for payment, refund, dispute, transfer, and account capability.
7. Alert if the event cannot be mapped or requirements block the intended action.

Never assume event order. Make the handler safe for duplicate delivery. A seller onboarding update can arrive after a booking attempt; re-check capability and account state before creating a charge or transfer.

## 8. Refunds, disputes, and negative balances

Refund behavior depends on the charge type. For destination charges and separate charges/transfers, the platform may be debited for the refund and may need to reverse a transfer to recover funds from the connected account. For direct charges, the connected account balance is affected. Confirm exact behavior in the current documentation for your charge model.

Before issuing a refund:

- locate the original payment and booking;
- verify whether a refund already exists;
- check whether a dispute is open, especially for payment methods where both can lead to a duplicate customer credit;
- confirm policy and approval;
- update seller/platform ledgers and customer communication;
- handle transfer reversal where the selected model requires it.

A dispute can reverse the payment and debit a dispute fee. Assign a trained owner, track the evidence deadline, gather only relevant evidence, and keep seller communications clear. The platform should have a reserve/negative-balance strategy; Stripe's marketplace guide notes that the platform is responsible for covering negative connected-account balances in its described model.

## 9. Build a seller-facing dashboard safely

Sellers need to see onboarding status, bookings, earnings, refunds, disputes that require action, and payout state. Use Stripe-hosted or embedded Connect components where appropriate, or build a custom view from authorized API data. Do not expose a platform secret key or unrestricted API responses in seller browsers.

Authorize every request by both the signed-in user and the local seller/account relationship. Changing a seller ID in a URL must not reveal another seller's bookings or payment details. Keep customer personal information limited to what the seller needs to provide the service.

## 10. Test the marketplace in a sandbox

Use a sandbox and test connected accounts. Test:

| Scenario | Expected result |
| --- | --- |
| Seller onboarding incomplete | Seller cannot receive an action requiring missing capability |
| Seller becomes eligible | Verified state enables the intended booking flow |
| One-seller booking succeeds | Correct charge/account/fee and local mapping |
| Customer cancels | Booking and reservation update safely |
| Duplicate payment request | No duplicate charge or booking |
| Service completion | Payout becomes eligible only after local completion rule |
| Refund before transfer | Correct refund behavior for the chosen charge type |
| Refund after transfer | Transfer reversal or balance workflow is correct |
| Dispute | Alert, deadline, evidence, and seller/platform communication work |
| Connected-account webhook | Event maps to the correct seller and object |
| Multi-seller cart | Chosen charge type supports the split or the cart is constrained |
| Negative seller balance | Operations can identify owner and follow recovery policy |

Test webhooks with Stripe CLI and real sandbox resource lifecycles. Synthetic event triggers can validate individual handlers but do not verify the complete onboarding, charge, transfer, refund, or payout flow.

## 11. Monitor the marketplace

Useful operational signals include:

- onboarding requirements due and capability activation time;
- booking payment success and failure by seller/region;
- events received, unmapped, retried, and processed;
- transfers and payouts pending beyond expected time;
- refunds, disputes, and dispute deadlines;
- seller balances and negative-balance exposure;
- customer support cases per booking;
- reconciliation differences between local ledger and Stripe objects.

Use internal IDs and Stripe object IDs, not raw personal details, in routine logs. Alert on events that require a human action, such as overdue verification or dispute evidence.

## Exercises with answers

### Exercise 1: One seller or many

A customer buys one service from one provider. Which Connect charge type is a common candidate for a platform-branded marketplace, subject to the model and account setup?

**Answer:** A destination charge is a common candidate because the platform creates the charge and transfers funds to one connected account. Confirm responsibilities, regional support, and current Stripe recommendations before implementation.

### Exercise 2: One cart, three sellers

A customer checks out one cart with items from three different sellers. Why might separate charges and transfers be worth evaluating?

**Answer:** The platform charge can be decoupled from transfers to multiple connected accounts, which fits flows where one payment must be split among multiple parties or transfers occur later.

### Exercise 3: Seller not onboarded

The local seller record exists, but Stripe says required onboarding information is missing. Should checkout assume the seller can receive payment?

**Answer:** No. Check current account requirements/capabilities and block or safely defer a flow that depends on the seller's eligibility. Show the seller the approved onboarding action.

### Exercise 4: Refund after seller transfer

Why should the platform not assume that refunding a destination charge automatically recovers the money from the seller?

**Answer:** Refund and transfer behavior depends on charge type. The platform may need to reverse a transfer or handle the resulting balance impact. Follow the current Connect refund guide for the exact model.

### Exercise 5: Seller asks for payout date

What should support check before promising a payout date?

**Answer:** Check transfer/payout state, connected-account eligibility, bank/payout configuration, available balance, expected timing, and any holds or reversals. A transfer-created event is not always proof that funds reached the seller's bank.

## Challenge: Design the booking funds flow

A customer pays USD 100 for one seller's service. The platform charges a 10% commission and transfers the seller's share after service completion. Design the local records, charge/payout states, webhook handling, and refund/dispute policy.

### Worked solution

1. Confirm the actual marketplace model and responsibilities with business/legal owners. If it matches the platform-branded marketplace model in Stripe's current guide, evaluate destination charges for one seller per booking.
2. Create a booking with customer, seller, connected-account ID, service, USD 10000 amount, USD 1000 platform fee, status awaiting_payment, and no payout yet.
3. Verify seller capability and booking availability on the server. Create the charge with a stable idempotency key and store the Stripe object IDs.
4. On verified payment success, transition booking to paid and payout state to held. Do not transfer before the service-completion rule.
5. On verified service completion, mark payout eligible. Apply the configured transfer/application fee using the current Connect flow; record transfer ID and status.
6. On refund, inspect payment and transfer state. Issue the refund under policy and reverse/adjust transfer as the charge model requires. Avoid duplicate refund if a dispute is already active.
7. On dispute, alert the platform owner, preserve relevant evidence, track the deadline, and update seller/customer case states.
8. Webhook handling verifies signatures, distinguishes platform and connected-account events, deduplicates event IDs, queues durable work, and updates local state idempotently.
9. Reconcile booking, charge, fee, transfer, refund, and payout records. Monitor unmatched events and negative-balance exposure.

## Completion checklist

- [ ] Business, legal, and funds-flow responsibilities are written down.
- [ ] Connected-account onboarding and capability state are modeled.
- [ ] Charge type matches one-seller or multi-seller transaction shape.
- [ ] Local booking, payment, service, and payout states are separate.
- [ ] Amount, fee, seller, and currency are calculated on the server.
- [ ] Webhooks cover platform and connected-account scopes as required.
- [ ] Refund, dispute, transfer reversal, and negative-balance handling are defined.
- [ ] Seller and customer access is authorized by local identity and account mapping.
- [ ] Sandbox covers onboarding, payment, payout, refund, dispute, and event retries.
- [ ] Monitoring and financial reconciliation have an owner.

## Key takeaways

- Connect is an account and money-flow architecture, not merely a split-payment parameter.
- Accounts v2 is recommended for many current integrations, but confirm feature limitations and compatibility requirements.
- Charge type determines where charges and funds live, statement experience, fees, refunds, and dispute debits.
- Seller onboarding, capabilities, payouts, refunds, and disputes need explicit state machines and owners.
- Do not initiate seller payouts before your service-completion and risk policy permits it.
- Connect responsibilities and negative-balance exposure must be reviewed before launch.

## Official references

- [Build a marketplace with Connect](https://docs.stripe.com/connect/marketplace)
- [Understand Connect charge types](https://docs.stripe.com/connect/charges)
- [Connect and the Accounts v2 API](https://docs.stripe.com/connect/accounts-v2)
- [Destination charges](https://docs.stripe.com/connect/destination-charges)
- [Separate charges and transfers](https://docs.stripe.com/connect/separate-charges-and-transfers)
- [Connect webhooks](https://docs.stripe.com/connect/webhooks)
