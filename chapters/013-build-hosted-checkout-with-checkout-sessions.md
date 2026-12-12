# 13. Build hosted checkout with Checkout Sessions

Stripe Checkout provides a prebuilt payment page that you can host on Stripe or embed according to the supported integration. A Checkout Session represents the customer's checkout attempt and contains configuration such as mode, line items, URLs, and payment options. Using a hosted page can reduce the amount of payment UI your team needs to build and maintain.

This chapter focuses on the hosted redirect flow for a one-time payment. Subscription and setup modes exist too, but require different business behavior and are covered elsewhere.

## Learning goals

After this lesson, you should be able to:

- explain what a Checkout Session represents;
- create a Session on the server using trusted product and Price data;
- redirect the customer to the URL returned by Stripe;
- configure success and cancel destinations safely;
- use webhooks and server-side verification for order fulfillment;
- explain how Checkout differs from building a custom payment form.

## What Checkout Sessions do

A Checkout Session defines a customer-facing transaction flow. It can include one or more line items, payment mode, customer information settings, redirect destinations, and other options. Stripe hosts the payment page and handles supported payment details according to your configuration.

Think of the Session as a checkout attempt, not as your application order and not as proof of payment. Your database should still own the order and link it to the Session ID and, when useful, related Stripe payment objects.

## Hosted Checkout flow

```text
1. Customer selects products in your app.
2. Browser sends product/quantity choices to your server.
3. Server validates the user, cart, inventory, and trusted prices.
4. Server creates a local order and a Stripe Checkout Session.
5. Server saves the Session ID and returns the hosted URL.
6. Browser redirects the customer to Stripe Checkout.
7. Customer completes, abandons, or otherwise leaves the flow.
8. Stripe sends events; your server verifies and processes them.
9. Your app updates and fulfills the associated local order safely.
```

The browser's return URL is useful for user experience. The server-side event and payment state are what your application should use to make a reliable fulfillment decision.

## Create a Session on the server

The server should select Price IDs from a trusted catalog. Do not allow a browser to submit an arbitrary amount or an unvalidated Price ID.

```js
app.post("/api/checkout", requireUser, async (req, res) => {
  const cart = await validateAndLoadCart(req.user.id, req.body.items);
  const order = await db.orders.createPending({
    userId: req.user.id,
    items: cart.items,
    amount: cart.total,
    currency: cart.currency,
  });

  const session = await stripe.checkout.sessions.create({
    mode: "payment",
    line_items: cart.items.map((item) => ({
      price: item.stripePriceId,
      quantity: item.quantity,
    })),
    success_url: `${APP_BASE_URL}/checkout/success?session_id={CHECKOUT_SESSION_ID}`,
    cancel_url: `${APP_BASE_URL}/checkout/cancelled`,
    client_reference_id: order.id,
    metadata: { internal_order_id: order.id },
  });

  await db.orders.attachCheckoutSession(order.id, session.id);
  res.json({ url: session.url });
});
```

This is a teaching sketch. Add input validation, inventory reservation rules, idempotency, concurrency handling, error recovery, and account ownership checks. Configure the base URL from trusted environment settings; do not allow a user to supply an arbitrary redirect host. Confirm the exact Checkout parameters and current SDK syntax in Stripe's docs.

For a local demonstration, `APP_BASE_URL` might point to your local development site. In staging and production, configure the correct approved domain and HTTPS URLs.

## Redirect the customer

The response from the server contains the Session URL. The browser can navigate to that URL:

```js
const response = await fetch("/api/checkout", { method: "POST" });
const { url } = await response.json();

if (!url) throw new Error("Checkout URL was not returned");
window.location.assign(url);
```

Keep authorization and order validation on the server. Do not accept a URL from the browser and redirect to it without checking its origin. In a hosted Checkout flow, use the URL Stripe returns for the Session you just created.

## Success and cancel URLs

The success URL tells Checkout where to send the customer after the interaction. Stripe supports a Session ID template variable that can be included in the URL for retrieving the Session on your server. The cancel URL provides a path back to your app when the customer leaves the checkout flow.

Neither URL is proof that the order should be fulfilled:

- A customer can visit a success page without your application having processed the event.
- A delayed payment method might complete later.
- A browser can be closed before the redirect.
- A cancel redirect does not necessarily mean the local order should be deleted; your product may allow a retry.

On the success page, show a “checking your order” message and retrieve status through an authenticated server endpoint. Do not accept a Session ID from the browser as authorization to view another user's purchase. Check that the Session belongs to the local order and current user.

## Fulfillment and asynchronous methods

Stripe Checkout can use payment methods with different completion timing. A Session completing its browser flow is not always the same as funds being finally available or an asynchronous payment succeeding. Follow the event guidance for your chosen payment methods.

Your webhook handler should verify the Stripe signature, identify the Session and related payment state, find the local order using the saved mapping or server-set reference, and update it idempotently. If the event is delivered more than once, fulfillment should still occur once. Later webhook chapters build this handler in detail.

For delayed methods, listen to the relevant asynchronous success or failure events. Do not ship goods, grant paid service, or issue entitlements based only on a redirect or a generic “Session completed” display.

## Choose Checkout vs custom UI

Hosted Checkout is a good starting point when you want a fast, supported payment page and do not need every detail of the checkout UI to be custom. A custom Elements flow may offer more control over layout and interaction, but your team owns more UI states, accessibility, and testing.

Compare based on:

- how much visual and interaction control the product needs;
- which payment methods are supported in the desired flow;
- how much checkout UI the team wants to maintain;
- accessibility, localization, and customer support requirements;
- whether embedded or redirect-based behavior fits the product.

Do not choose only by code size. Review the current integration docs and test the complete customer experience.

## Customer, tax, and shipping decisions

Checkout can collect or use customer information depending on configuration. Decide which information your application needs and which information Checkout should collect. Avoid collecting the same field in multiple places without a clear source of truth.

If you sell physical goods, consider shipping address collection and inventory rules. If tax calculation is part of the product, review the Stripe Tax configuration and legal requirements for your business. These features have account, region, product, and tax-specific settings; configure and test them deliberately rather than assuming a generic example fits.

## Common mistakes

- **Creating a Session from client-submitted amounts:** The server must select trusted Prices and validate quantities.
- **Trusting `success_url` visits:** Redirects do not replace verified payment events and state.
- **Treating cancel as an order deletion command:** The customer may want to retry; use an explicit order lifecycle.
- **Accepting arbitrary return hosts:** Build URLs from trusted configuration to prevent open redirects.
- **Losing the Session ID:** Save the Session-to-order mapping before relying on it for support.
- **Assuming all methods finish immediately:** Some payment methods settle asynchronously.
- **Fulfillment from browser code:** Fulfillment belongs on a trusted backend and must be idempotent.
- **No retry or inventory strategy:** Handle double-clicks, expired sessions, and abandoned carts intentionally.

## Exercises

Answer before checking the key.

1. What does a Checkout Session represent, and why is it not your application order?
2. Which part of the system should choose the Price IDs and calculate the cart total?
3. What is the purpose of the success URL's Session ID template variable?
4. Why is arriving at the success URL insufficient proof to ship an item?
5. Name three safeguards for success and cancel URL configuration.
6. What should happen when a customer leaves Checkout using the cancel path?
7. Why must a Session ID from the browser be checked against the authenticated user?
8. How should an application support delayed payment methods?
9. Give two reasons to choose hosted Checkout and two reasons a team might choose a custom Elements flow.

### Exercise answers

1. It represents a configured Stripe checkout attempt. Your order contains application-owned items, ownership, inventory, and fulfillment rules and must exist in your database.
2. The trusted server should load catalog data, validate quantity/eligibility, calculate the total, and create the Session.
3. It allows the return page/server to identify which Session the customer completed and retrieve it through a safe server-side flow.
4. A browser can be interrupted or manipulated, and some payment methods finish asynchronously. The server must verify the correct payment state and event.
5. Construct URLs from a trusted configured base URL, allow only approved hosts, use HTTPS outside local development, and authorize Session lookups.
6. Keep the order in a retryable or abandoned state according to your product; do not assume it should be deleted or paid.
7. Otherwise a user might guess another Session ID and view another customer's order details.
8. Process the appropriate success/failure events and keep the order pending until the final server-side result is known.
9. Hosted Checkout can reduce custom UI work and provide a Stripe-hosted flow. Custom Elements may provide more layout and interaction control, but increases UI implementation and testing responsibility.

## Worked challenge: build a safe hosted checkout for an order

**Scenario:** The browser currently sends an amount and success URL to an endpoint. The endpoint creates a Session and marks the order paid when the customer returns.

**Solution:**

1. Require an authenticated user and load the order/cart from the database.
2. Recalculate totals on the server using active Price IDs, validated quantities, discounts, tax, shipping, and inventory rules that apply to your product.
3. Create or retrieve the local order in an unpaid state and assign a stable payment operation ID for safe retries.
4. Create the Checkout Session in the intended mode with server-selected line items. Set success and cancel URLs from trusted environment configuration.
5. Save the Session ID against the local order and return only the Stripe-hosted Session URL.
6. After return, use an authenticated route to show status. Verify the Session matches the local order and user; do not mark it paid from the URL visit.
7. Verify webhook signatures and process relevant events idempotently. For delayed methods, wait for the final supported success or failure event.
8. Fulfill only after confirmed payment state, and record the fulfillment result so event retries cannot ship twice.
9. Test success, decline, abandonment, expired Session, duplicate create requests, asynchronous result, and webhook retry.

The important change is that Stripe Checkout handles the payment page while the application still controls pricing, authorization, order state, and fulfillment.

## Key takeaways

- Checkout Sessions configure a hosted customer payment flow; your database still owns the order.
- Create Sessions on the server from trusted prices and validated cart data.
- Use the returned Session URL and save the Session ID mapping.
- Success/cancel redirects are for customer experience, not final payment authority.
- Verify events and handle asynchronous outcomes before fulfillment.

## Official references

- [Stripe Checkout overview](https://docs.stripe.com/checkout)
- [Create a Checkout Session](https://docs.stripe.com/api/checkout/sessions/create)
- [Customize your success page](https://docs.stripe.com/checkout/fulfillment)
- [Handle Checkout events](https://docs.stripe.com/checkout/fulfillment#webhooks)
- [Checkout integration options](https://docs.stripe.com/checkout/quickstart)
