# 19. Design a safe backend payment integration

The backend is the trusted coordination point between your application and Stripe. It authenticates the user, validates the requested action, calculates the amount, makes Stripe API requests, saves identifiers, handles events, and applies fulfillment rules. A well-designed backend turns a collection of API calls into a recoverable payment workflow.

This chapter assembles the core server-side responsibilities into one design checklist. It does not replace framework-specific security guidance or Stripe's current API documentation.

## Learning goals

After this chapter, you should be able to:

- sketch the responsibilities of a payment backend;
- validate ownership and business rules before contacting Stripe;
- calculate prices from trusted server-side data;
- persist local and Stripe identifiers with clear state transitions;
- handle failures, retries, and events safely;
- return only the information the browser needs.

## A reliable request path

For a checkout request, use a sequence that makes authorization and persistence explicit:

```text
HTTP request
  -> authenticate caller
  -> validate shape and allowed values
  -> load user's cart/order from trusted storage
  -> calculate amount, currency, tax/shipping rules
  -> create or retrieve a stable payment operation
  -> call Stripe using server-side credentials
  -> persist Stripe ID and local state
  -> return minimal client-safe response
```

This order prevents a browser from choosing an arbitrary amount, customer, or order. It also makes it easier to explain why a request was rejected before a Stripe resource was created.

## Authenticate and authorize separately

Authentication answers “who is making this request?” Authorization answers “may this user perform this action on this order?” A valid login does not grant access to every order ID.

Example query:

```js
const order = await db.orders.findOne({
  id: req.params.orderId,
  userId: req.user.id,
  status: "awaiting_payment",
});

if (!order) return res.status(404).json({ error: "Order not found" });
```

The exact response policy can vary, but avoid disclosing another user's resource. Use framework-recommended protections for sessions, CSRF, CORS, and request validation. A payment endpoint should not be open to arbitrary cross-site requests simply because it calls Stripe.

## Validate requests and calculate totals on the server

Accept only data the client is meant to choose, such as product IDs, quantities, or a selected plan code. Validate types, ranges, availability, and ownership. Load prices and currency from trusted server-side records. If taxes, shipping, discounts, or credits apply, calculate them using the appropriate reviewed system and record how the total was derived.

Never trust a browser-provided `amount`, `currency`, `customerId`, `priceId`, `paid` flag, or user ownership claim. A browser can be modified or replaced by a direct HTTP client.

## Keep the Stripe client in a service boundary

Wrap Stripe calls in a small server-side service that centralizes initialization, environment configuration, error handling, and request logging. This avoids scattering SDK construction and secret handling through route handlers.

```js
// paymentService.js; server-only module
export async function createPaymentForOrder(order, operationId) {
  return stripe.paymentIntents.create(
    {
      amount: order.amountMinor,
      currency: order.currency,
      metadata: { internal_order_id: order.id },
    },
    { idempotencyKey: operationId }
  );
}
```

The idempotency option shown is illustrative; choose a stable key strategy and supported SDK syntax for your operation. Never accept an idempotency key as an unchecked client-selected value. More details appear in Chapter 21.

## Persist before and after external calls

Stripe and your database are separate systems. There is no single transaction that automatically commits a Stripe object and your local order together. Consider both failure directions:

- local order created, Stripe request fails;
- Stripe request succeeds, local database update fails;
- request times out and the outcome is unknown;
- webhook arrives before or after the route saves the Stripe ID.

Use durable local states such as `payment_requested`, `payment_pending`, and `paid`, with explicit transitions. Save an operation record before the external call when useful. Make the operation recoverable by stable IDs and idempotency. Reconcile records if a partial failure occurs.

Do not hold a database transaction open across a slow network call unless your data layer and design justify it; long transactions can create locks and still cannot make the remote Stripe request atomic. Use an outbox or job pattern for asynchronous work when appropriate.

## Return a minimal response

The browser usually needs only a small response, such as a Checkout URL or a PaymentIntent client secret plus a local order ID. Return no secret API keys, full customer records, raw payment details, internal error stacks, or unnecessary Stripe object fields.

Use HTTP status codes and customer-safe messages thoughtfully. Keep sanitized diagnostic information in protected server logs and include Stripe request IDs when available. Do not expose a detailed error that helps attackers probe account or configuration state.

## Error handling by category

Handle errors differently depending on what failed:

- **Input or business validation:** tell the customer what can be corrected.
- **Authentication/authorization:** reject without contacting Stripe.
- **Stripe parameter or credential error:** log safe details and alert operators when appropriate.
- **Payment decline:** provide a recoverable path if allowed.
- **Network timeout:** reconcile state before repeating an operation.
- **Database outage after Stripe success:** preserve request/object identifiers and recover the mapping.
- **Webhook failure:** return a retryable error when the event was not durably processed, then ensure idempotency.

Do not use one broad `catch` that turns every error into “card declined.” That hides operational failures and misleads customers.

## Security checklist for server routes

- Authenticate and authorize every order or customer access.
- Use server-side prices and validate quantities and eligibility.
- Keep secret API and webhook signing keys in protected configuration.
- Use HTTPS in production and appropriate CSRF/CORS protections for your app.
- Apply request size, rate, and abuse controls appropriate to the route.
- Avoid logging secrets, client secrets, raw payment information, or unnecessary PII.
- Use idempotency and durable operation records for retryable creates.
- Verify webhook signatures and process events idempotently.
- Avoid open redirects and user-controlled callback URLs.
- Test both expected failures and uncertain outcomes.

## Observability and support

For each payment operation, create a traceable but minimal set of identifiers:

```text
internal_order_id=ORD-2048
operation_id=pay-ORD-2048-v1
stripe_request_id=req_example
stripe_object_id=pi_example
environment=test
```

Use access-controlled logs and respect retention rules. These identifiers help support follow the flow from an order to Stripe and back without collecting payment credentials. A dashboard search by internal order ID in metadata can help, but your database remains the canonical mapping.

## Common mistakes

- **Trusting browser totals:** Recalculate from trusted data on the server.
- **Checking only that a user is logged in:** Authorize access to the specific order too.
- **Returning too much Stripe data:** Minimize client responses and protect secrets.
- **Assuming remote calls are atomic with database writes:** Design for partial failure.
- **Retrying after every timeout:** The remote operation may already have succeeded.
- **Mapping all errors to declines:** Distinguish customer and infrastructure problems.
- **Logging complete payloads:** Use sanitized fields and correlation IDs.
- **Using a success URL as fulfillment logic:** Apply state changes through trusted backend verification.

## Exercises

Answer the questions, then review the solutions.

1. What are authentication and authorization, and why are both needed for a payment route?
2. Which system should calculate the final order amount?
3. Name two failure cases that can occur between Stripe and your database.
4. Why should a timeout not automatically cause a new PaymentIntent to be created?
5. Give an example of a minimal response the browser might need.
6. What is the difference between a customer payment failure and a Stripe credential/configuration error?
7. Why should a database transaction not be assumed to include a Stripe API request?
8. Name four safe identifiers or context values that help an engineer trace a payment.

### Exercise answers

1. Authentication identifies the caller; authorization checks whether they may act on the specific resource. Both stop unauthorized users from accessing or charging someone else's order.
2. The trusted server, based on the application's catalog/order data and validated business rules.
3. Stripe succeeds but the database save fails; the local order is created but Stripe fails; a timeout makes the result unknown; a webhook races with a local update.
4. Stripe may have processed the original request even though the response was lost. Check existing state and use idempotency/reconciliation.
5. A Checkout Session URL or a client secret for the authorized order and a local order identifier, with no secret key or full record.
6. A payment failure may be customer/method-specific and potentially recoverable; a credential/configuration error is an operational issue that should not be described as a card decline.
7. The database transaction controls local database writes, not the remote Stripe service. The two systems can fail independently.
8. Internal order ID, operation ID, Stripe request ID, Stripe object ID, environment, and timestamp are examples.

## Worked challenge: review a checkout endpoint

**Scenario:** The endpoint accepts `{ userId, amount, currency, successUrl }`, creates a PaymentIntent, returns the full object, and marks the order paid in the same route.

**Solution:**

1. Derive the user identity from the authenticated session instead of accepting `userId`.
2. Load and authorize the order using both its local ID and authenticated owner.
3. Ignore client `amount` and `currency`; load the trusted order totals and active catalog records.
4. Use a configured server-side return URL or approved origin instead of an arbitrary client `successUrl`.
5. Use a stable operation ID and idempotency strategy, and store the local payment attempt before/after the Stripe call according to a recoverable workflow.
6. Save the Stripe object ID and return only the required client-safe value.
7. Do not mark the order paid in the route simply because a PaymentIntent was created. Update the order after verifying the appropriate final Stripe state/event.
8. Separate error responses for invalid input, payment outcomes, configuration failures, and uncertain network states.
9. Log sanitized identifiers and add tests for unauthorized access, price tampering, duplicate request, timeout, database failure, and webhook retry.

The corrected endpoint treats Stripe as a remote system, the browser as untrusted input, and the database as the source of application order ownership.

## Key takeaways

- The backend is responsible for authorization, pricing, Stripe calls, persistence, and fulfillment decisions.
- Stripe calls and database writes fail independently; design recovery and reconciliation.
- Return minimal client-safe data and log sanitized correlation details.
- Distinguish validation, payment, network, and configuration failures.
- Secure routes and use idempotency and verified events throughout the lifecycle.

## Official references

- [Stripe API security](https://docs.stripe.com/security/guide)
- [API key best practices](https://docs.stripe.com/keys)
- [Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Webhook signature verification](https://docs.stripe.com/webhooks/signature)
- [Stripe request IDs](https://docs.stripe.com/api/request_ids)
