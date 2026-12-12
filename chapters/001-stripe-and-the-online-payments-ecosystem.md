# 001 - Stripe and the Online Payments Ecosystem

## Learning goals

By the end of this chapter, you should be able to:

- Describe what Stripe does in an online payment.
- Identify the customer, your application, Stripe, and the financial institutions in the flow.
- Explain why an order in your database is different from a Stripe payment object.
- Choose a sensible first integration style for a simple learning project.
- Name the security boundaries that every later example will respect.

## 1. What is Stripe?

Stripe provides payment and financial infrastructure that an application can use through a Dashboard, hosted payment pages, browser libraries, APIs, and software development kits (SDKs). A business can use these tools to accept payments, save customer-related payment details when appropriate, manage recurring billing, send refunds, and build platform or marketplace flows.

Stripe is one part of a larger system. A typical online purchase can involve:

1. **Customer** - the person choosing an item and attempting to pay.
2. **Your application** - the website or app that owns the shopping cart, order, inventory, account, and delivery or download process.
3. **Your server** - trusted application code that creates payment requests, stores internal records, and responds to verified events.
4. **Stripe** - the payment service that coordinates a payment attempt and exposes its state to your integration.
5. **Payment method provider or network** - for example, a card network and the issuer that decides whether a card payment is authorized.
6. **Your payout account** - the bank account to which Stripe may pay out your available balance according to your account settings and schedule.

The exact participants depend on the payment method and region. A card payment and a bank debit do not follow identical steps. This course starts with common concepts and will call out where a method changes the flow.

## 2. The application and Stripe have different responsibilities

Think of Stripe as handling payment operations and your application as handling the product experience and business rules.

| Your application is responsible for | Stripe helps with |
|---|---|
| What the customer ordered | Creating and tracking a payment attempt |
| Product availability and inventory | Collecting or confirming payment details through supported integrations |
| The internal order number and fulfillment state | Payment method processing and payment status |
| Access to a download, booking, or service | Payment events and payment-related records |
| Your customer support workflow | Refund, dispute, and payment tools |

Stripe does not automatically know whether your application shipped the item, reserved the seat, or granted access to a course. Your application must connect the payment outcome to the right order and decide what to do next.

### Important distinction: order versus payment

An **order** is your business record: “customer 42 ordered two blue mugs for 1,800 minor currency units.” A **payment** is a financial attempt to collect money for that order. They are related, but they are not the same object.

One order may have more than one payment attempt. A first attempt can fail, and the customer may retry with another method. A payment can also require customer action, such as authentication, before it succeeds. A refund can happen after a payment succeeds, while the original order record still exists.

Do not model your database as a copy of a single Stripe object. Store your own order state and the relevant Stripe identifiers, then define how verified payment events update that state.

## 3. A simplified online payment journey

Here is the shape of a common one-time purchase. Later chapters implement each part.

```text
Customer       Browser / App      Your server        Stripe       Bank / issuer
    |                |                 |                 |               |
    | choose item    |                 |                 |               |
    |--------------->|                 |                 |               |
    |                | request checkout|                 |               |
    |                |---------------->|                 |               |
    |                |                 | create payment  |               |
    |                |                 |---------------->|               |
    |                |                 | client-safe info|               |
    |                |<----------------|                 |               |
    | enter/confirm payment details using a supported Stripe UI           |
    |--------------------------------------------------------------------->|
    |                |                 |                 | authorization |
    |                |                 |                 |-------------->|
    |                |                 |                 | result        |
    |                |                 |                 |<--------------|
    |                |                 | verified event  |               |
    |                |                 |<----------------|               |
    | see result     |                 | update order and fulfill safely |
    |<---------------|                 |                 |               |
```

The drawing is simplified: hosted checkout can redirect the browser, some payment methods take longer, and asynchronous methods may report a pending state before a final result. A browser can close, lose connectivity, or revisit an old page. That is why a production application must not rely only on the browser reaching a “success” page.

## 4. A payment is a stateful process, not one button click

It is tempting to think, “The customer clicked Pay, so the order is paid.” In reality, clicking Pay starts a process. The request can be rejected, the payment method can require additional action, the payment can remain processing, or it can succeed. Some methods settle later than the initial checkout interaction.

For example, a simplified order state model might be:

```text
draft -> awaiting_payment -> paid -> fulfilled
                    |          |
                    |          +-> partially_refunded
                    +-> payment_failed
```

This is only an example. A real business may need `canceled`, `processing`, `refund_pending`, `disputed`, or other states. Define states around the business process instead of copying Stripe status strings blindly.

### Example: a paid course purchase

Suppose a learner buys a course for 25.00 in a currency that uses two decimal places.

1. Your server confirms the course is purchasable and creates an internal order such as `order_7f31`.
2. Your server asks Stripe to create or prepare the payment using the amount and currency derived from trusted server-side product data.
3. The browser uses a Stripe-supported payment interface to let the customer complete or authenticate the payment.
4. Your server receives and verifies an event or retrieves the current payment state.
5. Your server checks that the payment belongs to `order_7f31`, is for the expected amount and currency, and has a final paid state suitable for fulfillment.
6. Your application grants course access and records that it did so.

The browser may show “Thank you” while the server is still receiving the event. Your interface can show a waiting or confirmation state. The business-critical decision to grant access must use trusted server-side information.

## 5. Common Stripe integration styles

Stripe offers several ways to collect a payment. There is no single best option for every business.

| Integration style | Good fit for | Trade-off to understand |
|---|---|---|
| **Checkout** | A custom website that wants a Stripe-hosted checkout flow with a relatively small amount of UI work | You redirect the customer to a hosted page and configure its behavior through your server integration |
| **Payment Element** | A website that needs a more integrated checkout UI with supported payment methods | You build more of the surrounding form and page behavior and must follow the browser and server integration steps carefully |
| **Payment Links** | A quick hosted payment page that can be shared without building a full checkout | Less control over a custom in-app order journey |
| **Billing** | Recurring products, invoices, subscription lifecycle, and related billing operations | Subscription state and invoices introduce additional lifecycle rules beyond a one-time payment |
| **Connect** | A platform that needs to work with other businesses or sellers | The platform must deliberately handle account onboarding, payment flow, responsibilities, and risk |
| **Terminal** | In-person payments through supported readers and devices | Requires a physical-payment integration and compatible hardware/workflow |

Start with the smallest integration that meets the product requirement. Do not select a complicated marketplace or custom payment form just because it seems more “professional.” The right choice depends on checkout design, available payment methods, business model, supported countries, and operational responsibility. Verify the current options in the official documentation before deciding.

## 6. Safety rules for this course

These rules are not optional coding style. They protect customers and your business.

### Keep secret credentials on the server

Stripe API keys have different permissions and uses. A secret key must stay in server-side configuration, such as an environment variable or a secrets manager. Never put it in browser JavaScript, a mobile app bundle, a public repository, a screenshot, or a client-visible API response.

Example server configuration:

```env
STRIPE_SECRET_KEY=sk_test_replace_with_your_test_secret
```

This is a placeholder, not a real credential. Keep `.env` out of Git. The browser may need a publishable key for certain integrations; that key is designed for client-side use, but it is not a replacement for protecting the secret key.

### Do not collect raw card details on your own server in beginner examples

Use Stripe's supported hosted or browser-side payment components so sensitive payment details are handled through the intended integration. Do not ask learners to print, log, or save a card number or security code. Avoid sending payment details to your backend in ordinary form fields.

### Do not trust customer-controlled amounts

If a browser sends `amount: 1`, a careless server might charge one minor unit even though the product costs more. The server should receive a product or order reference, look up its price from trusted application data, validate the order, and then create the payment with the correct amount and currency.

### Do not fulfill only because a redirect happened

A success page is useful for customer communication. It is not sufficient proof for granting an item or service. Confirm the payment through trusted server-side state and use an authenticated event flow where required.

### Use test mode while learning

Build and test with the Stripe test environment and the official test values. Never make a real charge for an exercise. Do not mix test and live credentials or assume that an action in one environment changes the other.

## 7. A small architecture example

Imagine a store with one product, “Notebook,” priced at 8.00. The browser sends the server a request containing an internal product ID:

```json
{
  "productId": "notebook-basic",
  "quantity": 2
}
```

The browser should not be allowed to decide that the price is 0.01. The server looks up the catalog record, checks that the quantity is allowed, calculates the total using integer minor units, creates an internal order, and starts the relevant Stripe flow.

```js
// Conceptual pseudocode: validation and database functions are explained later.
const product = await catalog.findById(request.body.productId);
const quantity = Number(request.body.quantity);

if (!product || !Number.isInteger(quantity) || quantity < 1 || quantity > 10) {
  return response.status(400).json({ error: "Invalid order" });
}

const amount = product.unitAmount * quantity; // integer minor units
const order = await orders.create({
  productId: product.id,
  quantity,
  amount,
  currency: product.currency,
  status: "awaiting_payment"
});

// Later lessons add the Stripe SDK call and safe event handling.
```

This code is intentionally incomplete: it does not yet create a Stripe object, handle concurrency, or process a webhook. It demonstrates the boundary: prices and order rules are checked by the server. We will build those details gradually rather than hide them inside a large unexplained code sample.

## 8. Common beginner misconceptions

- **“Stripe is my order database.”** Stripe has payment-related objects; your application still needs its own order and fulfillment model.
- **“The card was accepted, so the customer can never get a refund or dispute.”** A payment can later be refunded or disputed. Payment success is not the end of operating a business.
- **“The browser says success, so I can ship.”** Browser state can be interrupted or manipulated. Confirm payment server-side.
- **“Test mode is just a smaller live payment.”** Test and live are separate environments with distinct credentials and data. Use test-only data for learning.
- **“A payment method means only a card.”** Stripe supports multiple payment methods, and their availability and timing vary.
- **“I should store the full card number in my database to make next time easier.”** Do not build that yourself. Use supported saved-payment-method flows and follow Stripe's security guidance.
- **“A successful API request means the whole business operation finished.”** Creating a payment object, collecting money, updating an order, and delivering a product are distinct steps that need reliable coordination.

## Exercises

Try these before reading the answers.

1. List four different participants in an online payment besides the browser.
2. In one sentence each, describe what your application owns and what Stripe helps manage.
3. A checkout page redirects to `/thanks`. Name two reasons this alone should not grant a digital purchase.
4. Your browser submits a product ID and a total amount. Which value should the server trust, and where should the final price come from?
5. Which integration style would you investigate first for (a) a small site that wants hosted checkout, (b) a custom embedded checkout, and (c) a seller marketplace?
6. A payment requires extra authentication. Should the order be marked fulfilled immediately after the initial payment request is created? Explain.

## Exercise answers

1. Possible participants include your server, Stripe, a card issuer or bank, a payment network, a wallet provider, and your payout bank. The exact list depends on the method.
2. Your application owns catalog, order, inventory, fulfillment, and product access. Stripe provides payment and related financial operations through its supported products and APIs.
3. The customer may reach the page without the payment completing, and the browser may show stale or manipulated information. The server needs to confirm the correct payment and match it to the expected order before fulfillment.
4. The server should trust an internal product or price reference only after validating it against server-side catalog data. A customer-controlled total must not decide what is charged.
5. (a) Stripe Checkout, (b) the Payment Element, and (c) Stripe Connect are reasonable starting points to compare. The final choice must be checked against the current product requirements and Stripe documentation.
6. No. The payment may require customer action or remain incomplete. Keep the order in a pending state until trusted payment state confirms the conditions required for fulfillment.

## Challenge: design a safe purchase flow

You are building a site that sells a downloadable beginner programming guide. A customer can pay with an available online payment method and should receive download access after payment.

Write a short sequence of steps that covers the internal order, server-side price lookup, payment, browser result, final confirmation, and access grant. Include one failure path and name one piece of data that must never be logged.

### Worked solution

1. The browser sends the server the guide's product ID, not a trusted amount.
2. The server finds the current guide price in its own catalog, validates that the guide is available, creates an order with `awaiting_payment` status, and stores the order ID.
3. The server creates the appropriate Stripe payment flow using the trusted amount and currency, and associates the internal order reference safely with the Stripe payment record.
4. The browser displays Stripe's supported payment UI and then shows a neutral “confirming payment” page. The page does not grant access merely because it loaded.
5. The server handles and verifies the relevant Stripe event or checks the current payment state. It confirms the amount, currency, and order association, then marks the order paid and grants the download once.
6. If the payment fails or needs more action, the order remains unpaid or pending. The customer can retry or complete the required action. The server does not grant the download until the payment is confirmed.
7. Never log a secret API key, full card number, card security code, or other sensitive payment data. Log internal order identifiers and safe diagnostic details instead.

Many implementation details are intentionally deferred to later chapters: choosing a payment API, making retries safe, verifying webhook signatures, handling delayed payment methods, and preventing duplicate fulfillment.

## Key takeaways

- Stripe processes payment operations; your application still owns orders and fulfillment.
- A payment moves through states and may need additional customer action.
- Keep amounts and business rules under server control.
- Use supported Stripe payment components and protect secret credentials.
- Treat browser redirects as interface events, not final evidence of payment.
- Work only in test mode while learning, and verify current product behavior in official documentation.

## Further reading

- [Stripe Payments](https://docs.stripe.com/payments) - official overview of online payment integrations.
- [Stripe Checkout](https://docs.stripe.com/checkout) - hosted checkout options and integration guidance.
- [Stripe Connect](https://docs.stripe.com/connect) - platform and marketplace payment concepts.
- [Stripe Billing](https://docs.stripe.com/billing) - subscriptions and recurring billing.
- [Stripe Security Guide](https://docs.stripe.com/security/guide) - security responsibilities and integration guidance.
