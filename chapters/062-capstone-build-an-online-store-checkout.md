# Chapter 062: Capstone — Build an Online Store Checkout

In this capstone, you will design a small online store checkout using Stripe Checkout. The goal is not to build a full production shop in one lesson. Instead, you will connect the most important ideas from earlier chapters: trusted server-side prices, a local order record, a Checkout Session, verified webhook handling, idempotent fulfillment, safe configuration, tests, and monitoring.

Stripe Checkout currently supports a hosted full-page flow, an embedded form, and a more customized Elements experience, all using Checkout Sessions. This capstone chooses a hosted page because it keeps the first implementation focused and requires less payment UI maintenance. Use Stripe's current Checkout quickstart for code that matches your language and SDK version.

## Project requirements

Build a store that sells a notebook and a mug. Customers can choose products and quantities and pay once. The application must:

- accept product IDs and quantities from the browser, but never trust client prices;
- validate product availability and quantity on the server;
- create an internal order before redirecting the customer;
- create a one-time Checkout Session with the correct line items;
- redirect the customer to Stripe-hosted Checkout;
- show a success or cancellation page without treating the redirect as proof of payment;
- verify webhook signatures and fulfill each order at most once;
- keep test/live keys and webhook secrets out of source control;
- test success, decline, duplicate submission, webhook retry, and an incomplete checkout.

## Architecture

~~~text
Browser cart
  -> POST /checkout with product IDs and quantities
  -> application validates catalog, stock, user, and currency
  -> database creates pending order
  -> Stripe API creates Checkout Session
  -> browser redirects to hosted Checkout
  -> Stripe sends signed webhook event
  -> application records event and queues fulfillment
  -> order becomes paid and fulfillment runs once
~~~

The browser receives only the Checkout URL or another client-safe value. The secret key remains on the server. The server owns product prices, totals, order status, and fulfillment decisions.

## 1. Create a trusted product catalog

The browser should send product identifiers and quantities, not amounts. The server resolves identifiers through its own catalog:

| Product ID | Name | Unit price | Currency | Active |
| --- | --- | ---: | --- | --- |
| notebook | Notebook | 1200 | USD | yes |
| mug | Mug | 1800 | USD | yes |

The integer amounts above are in minor units: 1200 means USD 12.00. Keep prices in a database or version-controlled server configuration, and update Stripe Price IDs safely if using predefined prices.

Example request from a browser:

~~~json
{
  "items": [
    { "productId": "notebook", "quantity": 2 },
    { "productId": "mug", "quantity": 1 }
  ]
}
~~~

There is deliberately no price field. If a malicious client adds a price of one cent, the server ignores it and uses its own catalog.

Validate:

- product exists and is active;
- quantity is an integer in an allowed range;
- requested quantity is available;
- the user is allowed to use the cart/order;
- currency and amount are supported;
- the total is below any business or API limit.

For a cart with two notebooks and one mug, the server calculates 2 × 1200 + 1 × 1800 = 4200 minor units, or USD 42.00.

## 2. Create a local pending order

Create an order row before calling Stripe. A minimal order might contain:

| Field | Example |
| --- | --- |
| order_id | ord_82 |
| customer_id | usr_17 |
| amount_minor_units | 4200 |
| currency | usd |
| status | pending |
| checkout_session_id | empty until created |
| created_at | server timestamp |

Store the line items and the price snapshot used for the order. This preserves what the customer agreed to even if the catalog price changes later. Do not store raw card details.

If session creation fails, keep the order in a recoverable state such as checkout_creation_failed or mark it canceled according to your model. Do not mark it paid. Log the request/order correlation data without secrets.

## 3. Create a Checkout Session on the server

The exact SDK call varies by language and version, but the server-side flow is conceptually:

~~~javascript
const order = await orders.createPending({
  customerId: currentUser.id,
  items: validatedItems,
  amount: calculatedTotal,
  currency: "usd"
});

const session = await stripe.checkout.sessions.create({
  mode: "payment",
  line_items: validatedItems.map((item) => ({
    price_data: {
      currency: item.currency,
      product_data: { name: item.name },
      unit_amount: item.unitAmount
    },
    quantity: item.quantity
  })),
  success_url: APP_URL + "/checkout/success?session_id={CHECKOUT_SESSION_ID}",
  cancel_url: APP_URL + "/checkout/cancelled",
  client_reference_id: order.id,
  metadata: { order_id: order.id }
}, {
  idempotencyKey: "order:" + order.id + ":checkout:v1"
});

await orders.attachCheckoutSession(order.id, session.id);
return { url: session.url };
~~~

This is an illustrative Node-style example, not a drop-in server. Use your installed SDK version and validate the server framework's request/authentication behavior. In a real implementation, ensure item name, unit amount, currency, and quantity come from the trusted server catalog. For production, predefined Stripe Price IDs can simplify catalog management; price_data is useful for examples or genuinely dynamic price calculations.

Use one idempotency key for retries of the same order's session-creation operation. Do not use one static key for every customer. Do not create a new order on every network retry if the client is retrying the same cart submission; use an application-level request key or active-cart/order rule as well.

## 4. Redirect to hosted Checkout

The browser receives the returned Checkout URL and navigates to it. Do not include a secret key in the browser request. Stripe Checkout presents the configured order and payment options.

The success URL can include a Checkout Session ID placeholder. Use it to load a confirmation view for the signed-in customer, but verify that the Session belongs to the correct order/customer before showing details. Avoid exposing arbitrary Session IDs as authorization.

The cancellation page should say the checkout was canceled or not completed and let the customer safely return to the cart. It must not create another order or claim that the customer was charged. If a customer refreshes the success page, fetch or display the existing order; do not create a second payment.

## 5. Fulfill from verified payment state

The redirect is for customer experience. A webhook is the reliable server-to-server signal for asynchronous payment updates. Configure an HTTPS endpoint, preserve the raw body, verify the Stripe signature with that endpoint's signing secret, and handle only expected event types.

For Checkout, checkout.session.completed means the customer completed the Checkout flow, but some payment methods can still be asynchronous. Check the Session's payment status and use the appropriate final success/failure events for delayed methods. Stripe's fulfillment guide explains how to handle Checkout Sessions and payment completion. Do not ship goods or grant durable access until payment is actually successful under the chosen flow.

Example handler outline:

~~~text
receive raw request bytes and Stripe-Signature
verify signature with this endpoint's webhook secret
if invalid: return an error and make no order change
if event ID already processed: return success without repeating work
persist event or enqueue it durably
return 2xx promptly

worker:
  load the event/session
  find the order from stored Session ID or validated order reference
  verify amount, currency, account, and paid status
  atomically transition pending -> paid
  create one fulfillment job using a unique order key
~~~

The database should enforce uniqueness for the event ID and fulfillment per order, or use equivalent transactional/idempotent controls. A webhook can be delivered more than once. If you send a confirmation email or call a shipping service, those actions need their own retry-safe design too.

## 6. Protect inventory and avoid overselling

Checking stock before creating Checkout is not enough if multiple customers can buy the last item at the same time. Choose an inventory policy:

- reserve stock for a short period when creating an order and release it after expiry/cancellation;
- decrement stock only after payment, while accepting that simultaneous sales may oversell;
- use a queue or database transaction to serialize limited inventory.

The right design depends on your store. Make the policy explicit. Expiring a Checkout Session or canceling an order should release a reservation once, not repeatedly. A delayed payment method can succeed after a long interval, so the inventory policy must account for its payment lifecycle.

## 7. Configure environment variables

Keep a local example file with placeholders only:

~~~dotenv
STRIPE_SECRET_KEY=sk_test_replace_me
STRIPE_WEBHOOK_SECRET=whsec_replace_me
APP_URL=http://localhost:4242
~~~

Add the real local environment file to .gitignore. Production should use a protected secret manager and a separate live endpoint secret. The application should fail safely if a key is absent or belongs to the wrong environment. Never automatically fall back from a test key to a live key.

## 8. Test plan

Use Stripe's sandbox and test PaymentMethods. Test at least:

| Scenario | Expected outcome |
| --- | --- |
| One notebook | Correct server-calculated amount and currency |
| Two products | Sum and line items match the order snapshot |
| Client changes amount | Server ignores forged price |
| Unknown product or invalid quantity | Request rejected before Stripe call |
| Successful payment | Verified event marks order paid and fulfills once |
| Declined payment | Order is not fulfilled and retry instructions are safe |
| Customer cancels Checkout | Order remains unpaid/canceled according to policy |
| Duplicate form submit | One logical order/session or safely handled duplicate |
| Duplicate webhook | No second fulfillment or email |
| Webhook invalid signature | No state change |
| Delayed method still processing | Order stays pending until final status |
| Session creation timeout | Retry uses the same logical idempotency key |

Unit tests should cover catalog validation, amount calculations, and state transitions with a fake Stripe gateway. A smaller integration suite should create real test-mode Checkout Sessions. Use Stripe CLI to forward and trigger local webhook events. Avoid testing with real card details or using sandbox as a load-test environment.

## 9. Common bugs and how to diagnose them

### The amount is wrong

Compare the server catalog, order price snapshot, Checkout Session line items, currency minor unit, discounts, shipping, and tax. Do not use the amount sent by the browser as the authoritative value.

### The customer paid but order is pending

Check the Session/PaymentIntent status, live or sandbox mode, webhook endpoint delivery, signature errors, queue state, and event-to-order mapping. Do not ask for another payment while the existing state is being reconciled.

### Two fulfillment emails were sent

Check whether webhook processing is idempotent and whether email jobs have a unique order key. Deduplicating only the webhook event may not prevent two different related events from triggering the same business action.

### The success page says paid but Stripe shows pending

The UI may be trusting the redirect. Change it to show “processing” until the server verifies payment. Keep fulfillment behind the trusted event/state path.

### Checkout Session cannot be found

Confirm account, environment, and Session ID. Test and live data are separate. Check that the order stored the Session ID returned by the server and that logs are not losing the association.

## Exercises with answers

### Exercise 1: Forged cart amount

The browser sends productId=notebook, quantity=1, amount=1. What should the server do?

**Answer:** Resolve the product from the trusted catalog, validate quantity and availability, calculate the correct price, and ignore the client-supplied amount. The server creates the order/session with its own amount.

### Exercise 2: Success redirect

Can the success page mark the order paid based only on the Checkout Session ID in the URL?

**Answer:** No. The app must authenticate/authorize access, verify the Session belongs to that order/customer, and use verified provider payment state. Fulfillment should follow the webhook/server-side state flow.

### Exercise 3: Duplicate webhook

What should happen if Stripe delivers the same event twice?

**Answer:** The endpoint safely acknowledges the duplicate, and business processing does not repeat. Store event IDs uniquely and make fulfillment/email/shipping actions independently idempotent.

### Exercise 4: Delayed payment method

The customer reaches the success URL but the payment method is still processing. What should the page say?

**Answer:** Show a pending confirmation message, do not claim payment is complete, and let the server update the order when the verified final event/state arrives.

### Exercise 5: Inventory race

Two customers try to buy the last mug at the same time. Why can a simple stock check before Checkout fail?

**Answer:** Both requests can read stock=1 before either writes a reservation or decrement. Use a database transaction, reservation, or other concurrency-safe inventory policy.

## Challenge: Complete the store checkout design

Produce a short implementation plan with endpoints, database records, Stripe objects, webhook events, idempotency rules, and five tests. Include what happens when Session creation times out and when fulfillment fails after payment.

### Worked solution

**Endpoints:** POST /checkout accepts product IDs and quantities from an authenticated user; GET /orders/{id} returns only that user's order state; GET /checkout/success renders current order state; POST /webhooks/stripe verifies signed raw-body events.

**Database:** Store order ID, customer ID, trusted line-item snapshot, integer total, currency, status, Checkout Session ID, created time, and fulfillment status. Store processed webhook event IDs with a uniqueness constraint.

**Stripe object:** Create a one-time Checkout Session from trusted line items, include a minimal internal order reference, and store its ID. Configure the required payment completion events and any asynchronous success/failure event needed by supported methods.

**Idempotency:** Use a stable key tied to the order for Checkout Session creation retries. Make order creation safe for repeated client submissions. Use unique fulfillment job IDs and idempotent email/shipping requests. Never change the key for a retry of the same operation.

**Tests:** forged price is ignored; invalid product is rejected; successful test payment fulfills once; duplicate event causes no duplicate action; canceled or pending payment remains unfulfilled. Add an invalid-signature and timeout/retry test.

**Timeout:** Keep the order in a recoverable state and retry the same session-creation operation with the same key or reconcile if the result is uncertain. Do not create a fresh independent payment blindly.

**Fulfillment failure:** Keep payment state paid, record fulfillment as pending/failed, retry the fulfillment job safely, alert operations if retries are exhausted, and do not charge the customer again. Support can see payment and fulfillment as separate states.

## Completion checklist

- [ ] Product prices and stock rules are server-controlled.
- [ ] Local order is created before session creation.
- [ ] Session uses correct one-time mode, currency, amount, and line items.
- [ ] Success/cancel pages do not create or falsely confirm payments.
- [ ] Webhook signature is verified from the raw request body.
- [ ] Payment success is checked before fulfillment.
- [ ] Event handling, inventory, emails, and fulfillment are safe to retry.
- [ ] Test and live credentials are separated and stored securely.
- [ ] Decline, authentication, cancellation, delayed result, duplicate event, and timeout paths are tested.
- [ ] Monitoring and a reconciliation path exist for stuck orders.

## Key takeaways

- The browser submits product choices; the server calculates price, currency, and availability.
- Create an internal order and save its relationship to the Checkout Session.
- A hosted Checkout success redirect is not proof of payment; use verified Stripe state and webhooks.
- Delayed payment methods require pending states and final success/failure handling.
- Make Session creation, webhook handling, inventory, and fulfillment safe to retry.
- Keep fulfillment failures separate from payment state so you can recover without charging twice.

## Official references

- [Stripe Checkout](https://docs.stripe.com/payments/checkout)
- [Checkout quickstart](https://docs.stripe.com/checkout/quickstart)
- [Fulfill payments received with Checkout](https://docs.stripe.com/checkout/fulfillment)
- [Checkout Sessions API](https://docs.stripe.com/api/checkout/sessions)
- [Stripe webhooks](https://docs.stripe.com/webhooks)
- [Stripe testing](https://docs.stripe.com/testing)
