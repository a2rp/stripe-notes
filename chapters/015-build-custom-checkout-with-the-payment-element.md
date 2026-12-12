# 15. Build custom checkout with the Payment Element

The Payment Element is a Stripe UI component that can display payment method fields in your application while Stripe.js handles sensitive payment details and supported customer interactions. It gives a team more control over the surrounding checkout experience than a fully hosted page, while avoiding the need to build every payment input from scratch.

This chapter describes a high-level Payment Element integration. APIs, method availability, configuration options, and best practices can change, so use Stripe's current guide for the exact implementation.

## Learning goals

After this chapter, you should be able to:

- explain the Payment Element's role in a custom checkout;
- understand how a server-created PaymentIntent connects to the Element;
- organize the page around loading, validation, confirmation, and result states;
- avoid sending secret credentials or trusting browser-provided prices;
- plan for redirects and additional authentication;
- test accessibility and payment-method behavior.

## Why use the Payment Element?

A custom checkout is useful when your product needs a closer fit with the site's layout, design system, or checkout steps. The Payment Element can present compatible payment methods in a Stripe-supported component. Your application still controls the surrounding form and must coordinate the order and payment flow correctly.

Choose the Payment Element when the desired custom experience justifies owning the integration UI and its states. Choose hosted Checkout when a Stripe-hosted page better fits the product and you prefer less custom UI. Evaluate current product support and method availability before choosing.

## Main pieces of the integration

A Payment Element flow commonly involves:

1. **Server order endpoint:** authenticates the user, validates the cart, calculates trusted amount/currency, and creates a PaymentIntent.
2. **Client secret:** returned only to the authorized browser session for that order.
3. **Stripe.js Elements instance:** initialized with the publishable key and relevant client secret or configuration.
4. **Payment Element:** mounted in the checkout page to collect supported details.
5. **Confirmation action:** calls the documented Stripe.js method and handles errors or redirects.
6. **Server confirmation and events:** verify final state and update the local order before fulfillment.

No single piece replaces the others. A mounted Element does not create your order, a client secret does not authorize access to arbitrary users' orders, and a redirect does not guarantee that your backend processed payment.

## Server endpoint responsibilities

The server should load trusted order data and create the PaymentIntent. It should not accept the final amount or currency from the browser. Save the Stripe ID and local association so retries and support can find the correct payment.

Conceptual server-side pseudocode:

```js
const order = await db.orders.findOwnedPendingOrder(orderId, user.id);
if (!order) throw new NotFoundError();

const intent = await stripe.paymentIntents.create({
  amount: order.amountMinor,
  currency: order.currency,
  metadata: { internal_order_id: order.id },
  automatic_payment_methods: { enabled: true },
});

await db.orders.attachPaymentIntent(order.id, intent.id);
return { clientSecret: intent.client_secret };
```

This sketch omits idempotency, concurrent calls, database failure recovery, authentication middleware, and exact configuration choices. Implement those before production and follow the current Stripe guide for your payment methods and version.

## Client-side structure

The page should load Stripe.js, obtain the order-specific client secret from the server, initialize Elements, and mount the Payment Element. A simplified structure might look like:

```js
const stripe = Stripe(PUBLISHABLE_KEY);
const { clientSecret } = await fetchOrderPaymentSetup(orderId);

const elements = stripe.elements({ clientSecret });
const paymentElement = elements.create("payment");
paymentElement.mount("#payment-element");
```

The browser receives only the publishable key and the client secret for the authorized order. Use Stripe's recommended loading and initialization patterns; do not invent unsupported parameters or store the client secret in a persistent browser cache.

The submit handler uses the appropriate confirmation method for the integration. It should:

- prevent repeated submission;
- validate the form through the Element's supported behavior;
- show a clear processing state;
- display safe errors and allow a supported retry;
- handle a redirect or additional customer action;
- query the server for the eventual local order result.

## Dynamic payment methods and the customer experience

The Payment Element can present compatible methods based on your settings and transaction context. The available methods may depend on account country, customer location, currency, integration options, and other eligibility rules. Review what the customer will actually see in test mode and confirm that your return flow can handle the methods you enable.

Don't assume every displayed choice completes at the same speed or returns through the same path. A redirect-based method may leave your page, while a delayed method can remain pending. Your order status and customer messaging must account for those differences.

## Confirmation and server verification

The browser asks Stripe.js to confirm the payment. This allows Stripe to handle the supported customer interaction. A successful client result can help update the page, but your server still needs to verify the PaymentIntent and handle relevant events.

For fulfillment, use a server-side flow that:

1. verifies the event signature for webhook requests;
2. identifies the Stripe payment object;
3. maps it to a local order using a trusted stored ID or server-set reference;
4. checks that the order is eligible for the state transition;
5. records the payment outcome idempotently;
6. triggers fulfillment once.

The return page can show “Payment received” only after the application can confirm the state from its backend. Before that, display “Checking payment” or an equivalent honest status.

## Styling and accessibility

The Payment Element offers appearance configuration while preserving Stripe-managed input behavior. Use the supported appearance API to align colors, borders, fonts, spacing, and focus states with your design. Avoid overriding component internals with brittle selectors.

Test the full checkout with:

- keyboard-only navigation;
- screen reader labels and validation announcements;
- browser zoom and small screens;
- visible focus indicators and adequate contrast;
- long error messages and loading states;
- localization and translated instructions;
- a slow network and a customer-action redirect.

The surrounding application remains your responsibility. Give the Element a clear label, explain the order total and billing terms, and keep the submit action understandable.

## Server-rendered totals and order summary

Show a trustworthy order summary that matches the server-calculated payment amount. Do not calculate the displayed total from one source and the PaymentIntent amount from a different unvalidated source. If a price, tax, shipping, or discount changes between page load and payment creation, refresh or explain the change before confirmation.

For recurring or future-use flows, disclose the renewal interval and relevant terms near the payment action. A payment form should not hide important commercial information behind a small print-only page.

## Common mistakes

- **Creating the PaymentIntent in browser code:** Secret operations belong on the server.
- **Trusting the amount sent by the browser:** The server calculates the final total.
- **Mounting the Element before the client secret is ready:** Handle loading and initialization errors explicitly.
- **Returning a client secret for an unowned order:** Verify user authorization first.
- **Treating a resolved browser promise as fulfilled order:** Verify on the backend and process events.
- **Assuming all enabled methods are immediate:** Plan for redirects and delayed states.
- **Styling by targeting internal markup:** Use supported appearance options and preserve accessibility.
- **Ignoring local order persistence:** A Stripe object without a local mapping is hard to support and reconcile.

## Exercises

Try these before checking the answer key.

1. What does the Payment Element collect or display, and what remains the server's responsibility?
2. Why does the server need to calculate amount and currency before returning the client secret?
3. What information should the browser receive from an order-specific setup endpoint?
4. Name three customer-facing states the form should support besides the initial state.
5. Why must the return page ask the backend for order status?
6. Give four accessibility or usability checks for a Payment Element checkout.
7. What can cause the methods shown in the Element to vary between two transactions?
8. When would hosted Checkout be a simpler choice than the Payment Element?

### Exercise answers

1. The Element presents supported payment-method UI and collects details through Stripe.js. The server authenticates, authorizes the order, calculates trusted pricing, creates the PaymentIntent, persists mappings, verifies outcomes, and fulfills.
2. The browser is modifiable. The server must control the amount and ensure the client secret is for the correct order and user.
3. The client secret for the authorized order and any minimal client-safe configuration, such as the matching publishable key if not already configured.
4. Loading, validation error, confirmation in progress, customer action/redirect, pending result, safe failure, and verified success.
5. Browser redirects can be interrupted or manipulated, and asynchronous methods can finish later. The backend owns the trusted local order state.
6. Keyboard navigation, screen reader announcements, labels, visible focus, contrast, responsive layout, zoom, and clear errors are examples.
7. Account and method eligibility, customer location, currency, integration settings, and payment-method availability can differ.
8. When a hosted page meets the product need and the team wants to reduce custom UI implementation, accessibility work, and state handling.

## Worked challenge: design a custom checkout page

**Scenario:** The product team wants a branded checkout, and the current prototype places a card form, amount, and secret API key directly in React.

**Solution:**

1. Remove the secret key from the frontend, rotate it if exposed, and configure it only in the server's secret store.
2. Have the browser send a cart or plan identifier to an authenticated server route. The route loads prices and eligibility from trusted records.
3. Create a local pending order, then create a PaymentIntent with server-calculated amount and currency. Persist the PaymentIntent ID using an idempotent operation.
4. Return only the order-specific client secret. Do not return the secret API key or full internal payment object.
5. Initialize Stripe.js with the publishable key, mount the Payment Element, and show the verified total from the server response.
6. On submit, disable duplicate actions, confirm with Stripe.js, and handle errors, action-required states, redirects, and slow processing.
7. Have the success/return route query an authenticated backend status endpoint. Process signed Stripe events idempotently and trigger fulfillment once.
8. Test visual styling, mobile layout, keyboard navigation, screen reader announcements, localization, and relevant payment-method scenarios.

This preserves a branded page while keeping pricing, authorization, and final order state under server control.

## Key takeaways

- The Payment Element provides Stripe-managed payment UI inside a custom page.
- The server still owns trusted pricing, order authorization, payment creation, and fulfillment.
- Client secrets are specific to a payment flow and must be returned only to the authorized customer.
- Support payment-method differences, redirects, errors, and delayed results.
- Accessibility and testing include the surrounding page, not only the Stripe component.

## Official references

- [Payment Element](https://docs.stripe.com/payments/payment-element)
- [Accept a payment with Elements](https://docs.stripe.com/payments/accept-a-payment)
- [PaymentIntents API](https://docs.stripe.com/api/payment_intents)
- [Stripe.js reference](https://docs.stripe.com/js)
- [Stripe webhook security](https://docs.stripe.com/webhooks/signature)
