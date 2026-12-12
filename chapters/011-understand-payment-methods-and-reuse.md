# 11. Understand payment methods and reuse

A payment method is the way a customer pays: for example, a card, bank debit, wallet, or another locally available method. Stripe represents many payment methods with PaymentMethod objects, but the exact customer experience and payment lifecycle differ by type. Choosing a method is therefore both a product decision and an integration decision.

This chapter explains payment method concepts, the difference between using a method now and saving it for later, and the safeguards needed before reusing payment details.

## Learning goals

By the end, you should be able to:

- name common payment method families and understand that availability varies;
- distinguish a PaymentMethod from a PaymentIntent and a SetupIntent;
- explain the difference between a one-time payment and future reuse;
- plan for customer action, redirects, and asynchronous results;
- avoid storing raw credentials or reusing a method without appropriate consent and setup.

## Payment method families

Payment methods can include:

- cards;
- bank debits and bank redirects;
- digital wallets;
- buy-now-pay-later or installment methods;
- vouchers or cash-based methods in supported markets;
- other regional or product-specific methods.

Not every method is available to every business, customer, currency, country, or integration. Some require a redirect to another site or app. Some confirm quickly, while others can remain processing while a bank or provider completes work. Check current Stripe documentation and your Dashboard settings before promising a method in your user interface.

Avoid presenting every possible method as if it behaved like a card. The required customer information, return flow, settlement timing, cancellation behavior, refunds, and dispute process can vary.

## PaymentMethod, PaymentIntent, and SetupIntent

These object types answer different questions:

- A **PaymentMethod** describes a payment credential or payment method details that can be used in a supported flow.
- A **PaymentIntent** tracks an attempt to collect a payment and its state.
- A **SetupIntent** tracks the process of setting up a payment method for future use without charging for a new purchase in that setup flow.

The customer may need to authenticate, approve a mandate, or complete a redirect while a PaymentIntent or SetupIntent is being confirmed. Your app should follow the supported client and server flow rather than attempting to set internal status fields manually.

## One-time payment vs future use

Taking a payment now does not automatically mean you may or should charge that payment method later. Future use needs an appropriate setup flow and customer permission. The customer should understand what they are agreeing to, such as when a future payment might happen and how billing works.

For a one-time purchase, use the payment flow designed for the purchase and do not save a method unless your feature explicitly supports it and the customer chooses it. For a subscription or future off-session charge, follow Stripe's documented setup and consent flow for the method and region.

Payment methods may require mandates or additional customer terms, especially for debit or recurring use. The required wording and process depend on payment type and applicable rules. Use the current Stripe integration guide and obtain appropriate business/legal review for the terms shown to customers.

## What “save a payment method” should mean

Saving a payment method is not just setting a database boolean. It can involve:

1. explaining the intended future use to the customer;
2. collecting customer consent and any required mandate;
3. using a SetupIntent or a payment flow configured for future use;
4. completing any required authentication or redirect;
5. waiting for the setup result;
6. associating the saved method with the intended customer in the supported way;
7. providing a way to manage or remove saved methods where required by your product and rules.

Use Stripe's current guidance to choose the correct setup behavior. Do not manually mark a method as reusable just because the first payment succeeded.

## Customer action and redirects

Some methods may require the customer to leave your site temporarily, authenticate with a bank, or return through a redirect. Your application needs a return URL and a plan for what happens if the customer never returns to the browser. The server should still use payment state and events to determine whether a payment completed.

Example state-aware user experience:

```text
Customer chooses bank redirect
    -> app starts payment confirmation
    -> customer authorizes with bank
    -> bank redirects customer back
    -> app shows “checking payment” while server verifies state
    -> app updates order only after trusted payment result
```

Do not fulfill solely because the browser reached a success URL. The user may return before an asynchronous result is final, or a redirect may be interrupted.

## Choosing methods for a product

When deciding which methods to offer, consider:

- customer location and currency;
- the business's Stripe account country and method eligibility;
- whether the method works for one-time, recurring, or future use in your flow;
- authentication and redirect requirements;
- expected processing state and settlement behavior;
- refunds, disputes, and reconciliation procedures;
- customer support ability and checkout complexity.

Enable methods intentionally. Dynamic method settings can help choose compatible methods, but you still need to understand which methods are displayed and how your application handles their outcomes.

## Handle payment data safely

Use Stripe.js, Elements, Checkout, mobile SDKs, or another Stripe-supported collection flow appropriate to your integration. Do not place raw card numbers or security codes in your server request or database unless you have a very specific, reviewed integration that requires a different model. This course assumes you use Stripe-supported secure collection so your application does not handle raw card data directly.

Store Stripe object IDs and minimal display details only when needed for your application. A last four digits display or payment method brand may be useful in a saved-method UI, but retrieve or store only the fields allowed and appropriate for your integration. Protect customer data and follow retention rules.

## Example: prepare for future use

The high-level shape of a future-use setup is:

```text
1. Customer chooses “save this method for future purchases.”
2. Server creates the appropriate setup operation for the authenticated Stripe Customer.
3. Client confirms with Stripe's supported UI and handles required customer action.
4. Server waits for the setup result and records the resulting PaymentMethod association.
5. Later off-session use follows the method's rules and handles authentication or failure if required.
```

The actual API parameters differ by integration and payment method. Do not copy generic pseudocode into production. Follow the matching SetupIntent or future-use guide and test the full customer experience.

## Common mistakes

- **Assuming every method behaves like a card:** Redirects and delayed states need explicit handling.
- **Saving after a one-time charge without consent:** Future use must be disclosed and set up correctly.
- **Charging off-session without setup:** The method may not be prepared for future use and additional authentication could be required.
- **Treating a redirect return as payment success:** Verify server-side state.
- **Storing raw card data:** Use supported Stripe collection components and avoid unnecessary handling.
- **Offering a method before checking eligibility:** Availability depends on context and current Stripe settings.
- **Ignoring mandates:** Some payment types and future-use scenarios need customer authorization language and records.
- **Using a payment method ID from a browser as proof of ownership:** The server must associate it with the authenticated customer through a trusted flow.

## Exercises

Answer each question, then review the key.

1. What does a PaymentMethod describe, and what does a PaymentIntent track?
2. What is a SetupIntent generally used for?
3. Does a successful one-time payment automatically mean the method can be reused later?
4. Name three reasons a bank redirect method needs a different user experience from a simple card entry.
5. What should your application do if a customer closes the browser during a redirect flow?
6. Give four factors to consider before enabling a payment method.
7. Why should your server not trust a payment method ID sent from the browser as proof that it belongs to the logged-in user?
8. What should happen before storing a method for future use?

### Exercise answers

1. A PaymentMethod represents a payment credential or method details; a PaymentIntent tracks a payment attempt and its current state.
2. It tracks setup of a method for future use without collecting a new purchase payment in that setup operation.
3. No. Future use needs an appropriate setup and customer permission, and method-specific rules may apply.
4. It can leave the site, require bank authentication, return through a redirect, be interrupted, or have a delayed result.
5. Keep the local order in an appropriate pending state and reconcile using trusted server-side payment state/events. Do not assume failure or success solely from browser behavior.
6. Customer location, currency, business eligibility, one-time vs recurring support, redirect/authentication, processing timing, refunds/disputes, and support readiness.
7. A client can submit another person's ID. The server must verify the authenticated customer context and use a supported association flow.
8. Explain the intended future use, obtain required consent/mandate, complete the correct setup or future-use flow, and verify the result.

## Worked challenge: add a “save for later” option

**Scenario:** A store wants customers to optionally save a payment method for future orders. The team currently stores card numbers in a `users` table.

**Solution:**

1. Stop collecting or storing raw card numbers and security codes. Follow the organization's data-security incident process for existing stored data and consult qualified security/compliance staff about required remediation.
2. Choose a Stripe-supported client collection flow that keeps raw payment credentials out of the application's server and database.
3. Present a clear optional checkbox and plain-language explanation of what “save” means and the expected future use. Do not preselect it unless the applicable product and rules explicitly permit that design.
4. On the server, authenticate the user and use the locally mapped Stripe Customer. Start the documented SetupIntent or future-use flow for the selected method.
5. Complete customer action, redirects, authentication, and any required mandate acceptance. Handle abandonment without marking the method saved.
6. After the trusted setup result, store the Stripe PaymentMethod ID and only minimal display data needed by the product.
7. For later charges, follow the method's off-session rules and handle authentication or failure gracefully. Provide a way for the user to manage saved methods.
8. Add tests for setup success, setup failure, canceled redirect, duplicate requests, and removal of a saved method.

The design records consent and a supported Stripe association instead of making your application a storage system for raw payment credentials.

## Key takeaways

- Payment methods differ in their user experience, timing, and future-use rules.
- A PaymentIntent handles a payment attempt; a SetupIntent handles a setup flow for later use.
- A successful charge alone does not grant permission or technical readiness for future charges.
- Support redirects and delayed outcomes with server-side state handling.
- Use Stripe-supported secure collection and keep raw payment credentials out of your application.

## Official references

- [Payment methods overview](https://docs.stripe.com/payments/payment-methods)
- [PaymentMethod API](https://docs.stripe.com/api/payment_methods)
- [Save and reuse payment methods](https://docs.stripe.com/payments/save-and-reuse)
- [SetupIntents](https://docs.stripe.com/payments/setup-intents)
- [Supported payment methods](https://docs.stripe.com/payments/payment-methods/overview)
