# Chapter 067: Glossary, Final Review, and Practice Challenges

This final chapter ties the course together. It is a quick-reference glossary, a set of end-to-end flow reviews, and a final practice set with worked answers. Use it to find a term while building, then return to the earlier chapter for the full explanation.

The Stripe Dashboard and documentation change over time. Product availability, API fields, payment-method behavior, and country rules can differ. Treat examples as learning patterns, check the current documentation for the account and API version you use, and test changes before release.

## How to use the glossary

Try to explain a term in your own words before reading its definition. For each term, ask: what does it represent, who creates or changes it, and how does my application learn about its state? That last question helps avoid treating a browser redirect as final proof that money was collected.

## Glossary

### Accounts, credentials, and API concepts

- **Account:** A Stripe business account with its own configuration, users, balances, and capabilities. A platform can also work with connected accounts through Connect.
- **API:** The interface an application uses to ask Stripe to perform an operation or return information. Requests and responses follow documented formats.
- **API key:** A credential used by a server to authenticate API requests. Secret keys belong only in trusted server environments; publishable keys are designed for use in client-side integrations.
- **API version:** A versioned contract that determines API request and response behavior. Pin and review versions deliberately; test upgrades against your integration rather than assuming every field stays identical.
- **Authentication:** Proving who is making a request. Your server authenticates to Stripe with a key; a customer may authenticate with their bank during a payment step.
- **Authorization:** Permission to perform an operation. A key may authenticate successfully but still lack permission for a particular operation or account.
- **Idempotency key:** A unique value sent with a supported write request so a safe retry can be recognized as the same logical operation. Use a stable key for retries of one action, and a new key for a genuinely new action.
- **Metadata:** Optional key-value information attached to supported Stripe objects, such as an internal order ID. Do not put card data, passwords, or unnecessary personal information in metadata.
- **Request ID:** A Stripe-generated identifier associated with an API request. It is useful when investigating a failed or unexpected request with logs or support.
- **Restricted key:** A key configured with a limited set of permissions for a particular integration. Give each integration only the access it needs and rotate keys through a planned process.
- **Sandbox / test mode:** An isolated environment for trying integrations with test data and test credentials. Test objects and test payments are separate from live objects and money movement.
- **Secret key:** A server-side credential that must be protected. Store it in a secret manager or protected environment configuration; never put it in a public repository, browser bundle, or screenshot.
- **Webhook signing secret:** A secret used by a server to verify that a webhook payload was signed for its endpoint. It is distinct from an API key and must also be kept private.

### Payments and checkout

- **Authorization:** In a card flow, the issuer approves an amount for a payment. An authorized payment may still need capture; authorization is not always the same as completed settlement.
- **Capture:** Collecting a previously authorized amount. Whether and how a payment can be captured depends on the payment method and how the flow was created.
- **Charge:** A payment-related record associated with an attempt to collect money. For most modern integrations, use PaymentIntents as the central object for payment lifecycle rather than building new logic around legacy Charges behavior.
- **Checkout Session:** A Stripe object that represents a hosted Checkout flow. Your server creates the Session with the intended items and settings; the customer completes checkout; your application uses a verified event or a server-side retrieval to update its order.
- **Customer:** A Stripe object used to associate payment methods, invoices, and other customer-related information where the integration needs persistence. Keep your own customer record and map it to Stripe with a stable internal identifier.
- **Dispute:** A payment challenge raised through a payment network, often by a cardholder. It has deadlines and evidence requirements. Record the dispute, investigate promptly, and follow the current Dashboard and documentation workflow.
- **PaymentIntent:** An object that tracks the lifecycle of an intended payment, including required customer actions, processing, success, or failure. Your server should use its state, in a trusted flow, to decide whether an order can be marked paid.
- **Payment method:** A way to pay, such as a card or a supported local method. Each method can have different confirmation, redirect, settlement, and refund behavior.
- **PaymentMethod object:** A Stripe representation of payment details attached or used in a payment flow. Do not treat a PaymentMethod ID as proof that a payment succeeded.
- **Refund:** Returning some or all of a payment according to the payment method and applicable rules. A refund is a separate business event; update your own order and accounting records based on its actual state.
- **SetupIntent:** An object for securely collecting and setting up a payment method for future use without making an immediate payment. Future-use rules and customer consent matter; follow Stripe's current guidance.
- **3D Secure / 3DS:** An additional authentication step that may be requested by an issuer or required by applicable rules. The customer can be redirected or asked to complete a challenge.

### Products and recurring billing

- **Billing:** Stripe's set of tools for recurring or usage-based revenue workflows, including subscriptions and invoices.
- **Invoice:** A record of an amount due for a customer, often associated with a subscription or other billing operation. An invoice can be draft, open, paid, void, or in another state defined by Stripe's current API.
- **Price:** A reusable definition of how much a product costs and how it is charged, such as a one-time amount or recurring interval. In a catalog-based design, checkout generally refers to Price IDs rather than trusting a browser to invent amounts.
- **Product:** A catalog item describing what a business sells. Products and Prices are separate concepts: one product can have multiple prices.
- **Subscription:** A recurring billing agreement represented by a Stripe object. It may change state after payment attempts, cancellation, trial dates, or other lifecycle events.
- **Trial:** A period during which a subscription may not yet collect its regular recurring amount. Be explicit about trial end behavior, customer communication, and the resulting invoice or payment events.
- **Usage-based billing:** A pricing pattern where recorded usage contributes to a later bill. Define what counts as usage, how it is recorded, how corrections work, and how the customer can understand the resulting amount.

### Platforms and money movement

- **Connect:** Stripe's product for platforms and marketplaces that work with other businesses represented by connected accounts. Account onboarding, capabilities, fees, responsibility, and funds flow all need deliberate design.
- **Connected account:** An account related to a platform through Connect. The platform's integration may create or manage it, but the relationship does not eliminate the need to understand who handles onboarding, support, disputes, and compliance tasks.
- **Platform:** The application or business that coordinates a Connect experience. A platform can have responsibilities that depend on its account configuration and chosen funds flow.
- **Payout:** Movement of an available Stripe balance to an external bank account or other supported destination. A successful customer payment and a payout are separate steps.
- **Transfer:** A movement of funds between Stripe accounts in a supported Connect flow. A transfer is not the same thing as a customer charge or external bank payout.
- **Application fee:** A platform fee associated with eligible Connect flows. Its availability and accounting depend on the integration and account configuration.
- **Balance:** A representation of funds by status and currency in a Stripe account. Pending, available, and reserved amounts have different meanings; do not assume a payment immediately becomes available for payout.

### Events, reliability, and money representation

- **Event:** A Stripe record that describes something that happened, such as a payment succeeding or an invoice changing. Events can be delivered asynchronously and can be retried.
- **Webhook endpoint:** An HTTPS URL in your application that receives event notifications. Verify each event signature with the endpoint's signing secret before trusting its payload.
- **Duplicate delivery:** A webhook event may be delivered more than once. Store processed event IDs or use another durable deduplication strategy so repeated delivery does not fulfill an order twice.
- **Out-of-order delivery:** Related webhook events may arrive in a different order than your code expects. Make handlers safe, inspect the current object when necessary, and model allowed state transitions.
- **Minor unit:** The integer unit used to express many currency amounts in API requests. Many currencies use 100 minor units per major unit, but not all do; check the currency-specific rules.
- **Payment status:** A state reported by a Stripe object. Its exact meaning depends on the object and status value. Your application should map Stripe states to its own explicit order states.
- **Reconciliation:** Comparing your own orders and accounting records with Stripe's payments, refunds, disputes, and balance activity. Reconciliation catches missed events and inconsistent local state.

## Review: four complete flows

### One-time online purchase

1. The customer chooses a product in your application.
2. The server looks up the trusted product and price, verifies availability, and creates the payment flow. It does not trust a client-supplied amount.
3. The customer completes payment in the chosen Checkout or PaymentIntent flow. Additional authentication or a redirect may be required.
4. Stripe sends an event to your webhook endpoint. The server verifies the signature, handles duplicate delivery safely, and retrieves current Stripe state when appropriate.
5. The application marks the order paid only after its trusted server-side rule is satisfied. It records the Stripe IDs and fulfills the order idempotently.
6. Refunds, disputes, and failed or asynchronous methods have their own transitions. Do not collapse all of them into a single “paid” flag.

### Subscription signup and renewal

1. The server maps a chosen plan to a catalog Product and Price that it controls.
2. It creates the customer and subscription or a subscription Checkout flow according to the chosen design.
3. The customer authorizes the initial payment method and completes any required action.
4. Webhooks update the application's subscription and invoice state. A browser success page alone does not confirm future renewals.
5. Renewal failures trigger a defined recovery process: notify the customer, allow the payment method to be updated, and reflect access policy explicitly.
6. Cancellation, trial ending, plan changes, prorations, and invoice corrections should be tested as separate cases.

### Marketplace with Connect

1. Decide which businesses can join, what information they need to provide, and how onboarding status is tracked.
2. Choose a supported funds flow only after defining who is responsible for customer support, refunds, disputes, fees, and negative balances.
3. Create the customer-facing payment and any related transfers using server-side rules.
4. Listen for account and payment lifecycle events. A seller being onboarded does not mean every capability is active.
5. Reconcile charges, fees, transfers, refunds, and payouts. Show sellers accurate status without exposing another seller's data.

### Webhook processing

1. Receive the raw request body at the configured endpoint.
2. Verify the signature using the endpoint's signing secret and an appropriate timestamp tolerance.
3. Reject invalid signatures; do not process the payload as trusted.
4. Persist the event or enqueue durable work before returning success, so a temporary worker failure does not silently lose the event.
5. Deduplicate event IDs and make business side effects idempotent.
6. Return a successful response after safe acceptance. Retry or replay handling should be observable and safe.

## Final practice challenges with answers

### Challenge 1: A browser says payment succeeded

Your front end returns to a success URL and wants to ship an order immediately. What should the backend do?

**Answer:** Treat the redirect as a user-experience signal, not proof. The backend should verify the order belongs to the signed-in customer, retrieve the relevant Stripe object or rely on the verified webhook-driven state, ensure the state satisfies the fulfillment rule, and make fulfillment idempotent. It should record the PaymentIntent or Checkout Session ID for support and reconciliation.

### Challenge 2: A webhook arrives twice

The same successful-payment event is delivered twice. Your current handler sends two download emails and creates two shipments. How do you fix it?

**Answer:** Persist the Stripe event ID (or a suitable durable business idempotency key) with a uniqueness constraint. Process the event in a transaction or durable job workflow. Make the order transition and fulfillment action idempotent too; if the order is already fulfilled, the second delivery must not repeat external side effects. Keep logs so a failed attempt can be investigated or retried.

### Challenge 3: A subscription renewal fails

The customer had access yesterday, but today's renewal invoice cannot be paid. What should you check before removing access?

**Answer:** Check the invoice and subscription lifecycle states delivered by verified events or retrieved from Stripe, your own grace-period and access policy, whether the customer can update a payment method, and whether another retry is scheduled. Communicate clearly and make the policy consistent. Do not infer the final subscription state from a single browser session or an old cached status.

### Challenge 4: A marketplace seller asks where their money is

The customer paid successfully, but the seller sees no bank deposit. Explain the likely distinction and what to inspect.

**Answer:** The customer payment, the platform or connected-account balance, and an external payout are separate stages. Check the selected Connect funds flow, charge and transfer records, fees, currency, balance availability, payout schedule, payout status, and any account requirements or holds. Use the relevant Stripe objects and Dashboard records rather than promising that a successful charge means an immediate bank deposit.

### Challenge 5: Your secret key appears in a public commit

What are the first actions?

**Answer:** Treat it as compromised. Revoke or rotate the exposed key in Stripe, update the secret in the server's secret store and deployment environments, redeploy safely, and inspect logs for unexpected use. Remove the secret from the current source and prevent future commits with secret scanning and review. A history rewrite may remove copies from repository history, but it does not make the leaked credential safe; rotation comes first.

### Challenge 6: Calculate amounts

Assume the documented minor-unit rule for the currency being used is 100 units per major unit. What integer amount represents 25.50? What if a currency uses zero decimal minor units and the price is 500 major units?

**Answer:** For the first currency, 25.50 × 100 = 2550 minor units. For the zero-decimal example, the integer is 500, not 50,000. Always check the currency rule and represent money with decimal-safe arithmetic; do not calculate currency using imprecise binary floating-point values.

### Challenge 7: Retry after a network timeout

Your server sent a create-payment request but timed out before receiving the response. Should it immediately create a second payment with a new idempotency key?

**Answer:** No. The first request may have succeeded even though the response was lost. Retry the same logical operation with the same idempotency key, then inspect the returned object and application state. Use a new key only when the customer initiates a genuinely new payment attempt.

### Challenge 8: Upgrade an API version

The Dashboard offers a newer API version. What is a safe upgrade plan?

**Answer:** Read the version-specific change notes, inventory the endpoints and event payloads your application consumes, pin the intended version in a controlled environment, run automated tests and representative test-mode flows, inspect webhook fixtures and stored assumptions, deploy gradually, and monitor errors and payment outcomes. Keep a rollback plan that accounts for both API requests and event parsing. Do not change versions by assumption or update production without checking compatibility.

### Challenge 9: Choose between Product and Price

You sell one “Pro” subscription monthly and annually. How should you represent the catalog?

**Answer:** The Product describes the Pro offering. Create separate Prices for the monthly and annual billing intervals, with their own amounts and recurring intervals. The server should map the customer's plan choice to an allowed Price ID; it should not accept a client-supplied amount as authoritative.

### Challenge 10: A customer asks for a refund

What records and actions belong in a responsible refund flow?

**Answer:** Authenticate and authorize the staff or customer action, find the correct payment and order, verify the refundable amount and business policy, create a refund through the trusted server or Dashboard, and track the refund's actual state. Update local order, inventory, entitlement, and accounting records according to policy. Keep the Stripe refund ID and communicate that timing can depend on the payment method and financial institution.

## Readiness checklist

Before calling an integration ready for real customers, confirm that you can answer “yes” to these questions:

- Are secret keys kept on trusted servers and out of source control?
- Does the server determine prices, ownership, and allowed actions?
- Can the application distinguish order state from PaymentIntent, invoice, subscription, refund, and payout state?
- Are webhook signatures verified, duplicate events handled, and important work persisted durably?
- Can retries happen without duplicate charges, shipments, emails, or entitlements?
- Have you tested success, decline, customer authentication, delayed methods, cancellations, refunds, disputes, and recovery paths that apply to your integration?
- Are customer data, logs, permissions, retention, and support procedures appropriately designed?
- Have you reviewed the current product documentation, account requirements, regional availability, and the API version you deploy?

If any answer is “no,” treat that as a concrete follow-up task. Start in test mode, write down the expected state transitions, and verify both the successful path and the failure path.

## Reference links

- [Payment Intents](https://docs.stripe.com/payments/payment-intents)
- [Checkout](https://docs.stripe.com/payments/checkout)
- [Subscriptions](https://docs.stripe.com/billing/subscriptions)
- [Webhooks](https://docs.stripe.com/webhooks)
- [Webhook signature verification](https://docs.stripe.com/webhooks/signature)
- [Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Currencies](https://docs.stripe.com/currencies)
- [API keys](https://docs.stripe.com/keys)
- [Stripe Connect](https://docs.stripe.com/connect)
- [Stripe API versioning](https://docs.stripe.com/upgrades)

## Chapter summary

Stripe integrations are reliable when the application models business state explicitly, uses server-side authority for important decisions, verifies asynchronous events, and makes retries safe. The key ideas in this course apply together: secure credentials, trusted prices, clear payment and billing state, durable webhooks, tested recovery, and careful reconciliation. Keep the official documentation close as products and APIs evolve.
