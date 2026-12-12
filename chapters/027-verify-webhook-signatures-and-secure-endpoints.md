# 27. Verify webhook signatures and secure endpoints

A webhook endpoint is a public HTTP route. Anyone who can reach it can send a request unless your application verifies that the event was signed with the secret for your Stripe endpoint. Signature verification is the first security check before your code trusts or acts on the event body.

This chapter shows the verification concept and a Node/Express pattern. Middleware order matters: Stripe's signature verification needs the original request bytes, not a JSON object that has already been parsed and re-serialized.

## Learning goals

After this chapter, you should be able to:

- explain why webhook signatures must be checked;
- understand why the raw request body is required;
- configure a dedicated endpoint signing secret;
- reject invalid signatures before business processing;
- protect endpoint logs and responses;
- test valid, invalid, and wrong-secret scenarios.

## What the signature proves

Stripe includes a signature header with webhook requests. Your server uses Stripe's SDK and the signing secret for that specific endpoint to verify that the request body matches the signed message. If verification fails, do not process the event.

The signing secret is different from your Stripe API secret key and from a publishable key. Each webhook endpoint has a signing secret. Keep it in protected server-side configuration, separate between test and live environments, and rotate it according to Stripe's current procedure if exposed.

Signature verification authenticates the webhook payload for the endpoint. It does not prove that the event matches a particular local order or that the requested business action is authorized. Your handler still must validate the Stripe object mapping, account/environment context, and allowed state transition.

## Why raw bytes matter

Signature verification is based on the original request body. A JSON parser converts the request into an object. Re-serializing that object can change whitespace, key ordering, or representation, producing bytes different from what Stripe signed.

Therefore, use the raw body for the webhook route and normal JSON parsing for other application routes. Follow your framework's and Stripe SDK's current instructions for middleware order.

## Express example

With Express, mount a route-specific raw parser before the general JSON parser can consume that request:

```js
import express from "express";
import Stripe from "stripe";

const app = express();
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);
const endpointSecret = process.env.STRIPE_WEBHOOK_SECRET;

app.post(
  "/webhooks/stripe",
  express.raw({ type: "application/json" }),
  async (req, res) => {
    const signature = req.headers["stripe-signature"];
    let event;

    try {
      event = stripe.webhooks.constructEvent(
        req.body,
        signature,
        endpointSecret
      );
    } catch (error) {
      logger.warn("Rejected webhook signature", {
        message: "signature_verification_failed",
      });
      return res.status(400).send("Invalid webhook signature");
    }

    // Only verified events reach the processing layer.
    try {
      await enqueueVerifiedStripeEvent(event); // Durable queue/database write
      return res.sendStatus(200);
    } catch (error) {
      logger.error("Could not durably accept Stripe event", {
        eventId: event.id,
      });
      return res.sendStatus(500);
    }
  }
);

app.use(express.json());
```

This example queues the verified event. In a real application, make sure the queue write is durable before returning success. If the queue operation fails, return a retryable error instead of acknowledging an event that was not saved.

The exact SDK constructor and middleware API can vary by package version. Check the current Stripe SDK documentation. If the `express.json()` middleware is registered before the webhook route, the raw request bytes may already be consumed and verification can fail.

## Framework-neutral verification steps

Regardless of framework:

1. read the original request bytes;
2. read the Stripe signature header;
3. load the signing secret for the matching endpoint and environment;
4. call the official SDK verification helper;
5. reject invalid signatures without parsing/processing the event;
6. pass only verified event objects to business logic;
7. record and process the event idempotently.

Avoid writing a custom signature algorithm unless you have a compelling, reviewed reason. The official SDK helper handles Stripe's expected signature format and validation behavior.

## Endpoint exposure and request handling

Your webhook endpoint must be reachable from Stripe, so traditional browser login is not the way to secure it. Signature verification is the key authentication step. Also:

- use HTTPS in production;
- keep endpoint secrets out of source control, browser code, logs, and error reports;
- restrict request size and rate according to your infrastructure;
- return a clear 4xx response for invalid signatures;
- return a retryable server error if verified events cannot be durably accepted;
- avoid logging complete bodies, secrets, or unnecessary personal data;
- isolate test and live endpoints and secrets.

Do not rely on IP allowlists alone as the authenticity check. Network locations can change, and signature verification is the intended event validation mechanism.

## Handling malformed or missing headers

If the signature header is missing, the secret is unavailable, the body is not raw, or verification fails, do not process the request. Record a sanitized error category and enough operational context to investigate configuration. Do not log the signing secret or return a stack trace to the caller.

If the endpoint secret is missing in production, fail closed and alert operators. Do not silently skip verification because “the event looks like Stripe JSON.”

## Test mode and local development

For local development, use Stripe's current CLI or Dashboard tooling to forward test events and obtain the local endpoint's signing secret. The forwarded event secret is specific to that local listener and differs from a deployed endpoint secret. Store it in local ignored configuration and never commit it.

Test at least:

- a valid signed event;
- invalid signature;
- missing signature header;
- wrong endpoint secret;
- altered body after signing;
- JSON middleware accidentally consuming the body;
- queue/database failure after valid verification;
- duplicate event delivery.

Use only test events while learning. When configuring live endpoint secrets, follow the account's controlled deployment and credential-management procedure.

## Common mistakes

- **Parsing JSON before verification:** The raw bytes can be lost.
- **Skipping verification in production:** An attacker could forge payment events.
- **Using the API secret key as the signing secret:** They are different credentials.
- **Using a test endpoint secret for live events:** Verification will fail and environments are mixed.
- **Acknowledging before durable acceptance:** A crash can lose an event after Stripe stops retrying.
- **Trusting a verified event without mapping checks:** Signature does not prove local order ownership or state validity.
- **Logging the full body or secret:** Logs can become a credential and personal-data leak.
- **Using only network IP checks:** Verify the signature with the official helper.

## Exercises

Try these questions, then check the key.

1. What does webhook signature verification establish?
2. Why does Stripe's verification need the original request body?
3. Is the webhook signing secret the same as the API secret key?
4. What should the endpoint do when verification fails?
5. Why does a valid signature not automatically authorize an order fulfillment?
6. Where should the raw body parser be mounted relative to a general JSON parser?
7. What should happen if a verified event cannot be saved durably?
8. Name four webhook verification tests.

### Exercise answers

1. It verifies that the payload matches a Stripe-signed message for the configured endpoint secret.
2. The signature covers the original bytes; parsing and re-serializing JSON can change them.
3. No. It is a separate secret associated with a webhook endpoint.
4. Reject the request and do not process the event; log a safe error category without leaking secrets.
5. The event must still be mapped to the correct local resource, environment/account, and permitted state transition. Business rules remain your responsibility.
6. Use the route-specific raw parser before a general JSON middleware consumes the webhook request.
7. Return a retryable error so Stripe can retry according to its delivery behavior. Acknowledge only after durable acceptance.
8. Valid signature, invalid/missing signature, wrong secret, altered body, parser-order failure, queue/database failure, duplicate delivery.

## Worked challenge: repair a webhook endpoint that trusts JSON

**Scenario:** An Express app runs `app.use(express.json())` globally, then reads `req.body.type === "payment_intent.succeeded"` and updates an order. It has no signature check.

**Solution:**

1. Remove business processing based on unverified JSON.
2. Register a Stripe webhook route with the framework's raw-body support before the JSON parser handles that route.
3. Load the dedicated webhook signing secret from protected environment configuration for the endpoint's environment.
4. Call the official Stripe SDK verification helper with the raw body, signature header, and endpoint secret. On failure, return a client error and do nothing else.
5. After verification, persist the event or durable job before acknowledging it. If persistence fails, return a retryable server error.
6. In the processing layer, deduplicate event IDs, map the PaymentIntent ID to a local order, check environment/account context, and validate the order transition.
7. Enqueue fulfillment with its own unique key so duplicate events cannot trigger duplicate shipments.
8. Add tests for forged JSON, correct signature, wrong secret, raw middleware ordering, duplicate delivery, and database outage.

Now a client cannot make an order paid merely by POSTing a JSON object with a convincing event type.

## Key takeaways

- Verify every webhook with its endpoint-specific signing secret before processing.
- Verification requires the original request bytes and correct framework middleware ordering.
- Use Stripe's official SDK helper and fail closed when configuration is missing or invalid.
- Persist verified events durably before acknowledging them.
- Signature validity is necessary but local mapping, idempotency, and business checks still apply.

## Official references

- [Verify webhook signatures](https://docs.stripe.com/webhooks/signature)
- [Webhook endpoint best practices](https://docs.stripe.com/webhooks)
- [Stripe Node SDK](https://github.com/stripe/stripe-node)
- [Stripe CLI webhook forwarding](https://docs.stripe.com/stripe-cli#forward-events-to-a-local-endpoint)
- [Webhook endpoint API](https://docs.stripe.com/api/webhook_endpoints)
