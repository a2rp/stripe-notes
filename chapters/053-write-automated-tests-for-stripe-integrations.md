# Chapter 053: Write Automated Tests for Stripe Integrations

Automated tests help you change payment code without guessing whether checkout, refunds, subscriptions, or webhooks still work. A strong Stripe test suite checks both your own business rules and the way your application talks to Stripe. It does this with several kinds of tests, each at a different cost and level of realism.

This chapter builds a practical testing strategy from the beginner level. The examples use Python-like code for readability, but the ideas apply to any language and Stripe SDK. Treat SDK calls as version-specific: check the documentation for the library version installed in your project.

## Learning goals

By the end, you can:

- distinguish unit, integration, webhook, and browser-level tests;
- keep ordinary tests fast by replacing external services with a fake gateway;
- make a smaller set of real requests in a Stripe sandbox;
- test success, decline, authentication, duplicate-event, and recovery paths;
- use Stripe CLI to deliver local webhook events;
- keep test keys and data out of source control;
- design test data so tests remain repeatable and safe in CI.

## 1. What should a payment test prove?

Suppose an online store lets a customer buy a 12 USD notebook. The complete journey may contain many components:

1. The browser submits a product identifier and quantity.
2. Your server looks up the trusted price in its own catalog.
3. Your server creates or reuses a Stripe object using a test secret key.
4. The customer completes any required authentication.
5. Stripe sends an event to your webhook endpoint.
6. Your application records the payment and fulfills the order once.

No single test needs to verify every layer. A unit test can prove that quantity two produces 2,400 cents and that an unknown product is rejected. A sandbox integration test can prove that your code can create a real test-mode PaymentIntent using the installed SDK. A webhook test can prove that a signed event changes the order state correctly. A browser test can prove that the checkout page shows a useful result.

Tests are most useful when they state behavior rather than implementation details. “A failed payment leaves the order unpaid” is a durable requirement. “The code called helper function X exactly once” may be fragile unless that call count is itself important.

## 2. Build a small test pyramid

Use many fast tests and fewer tests that depend on a network or browser:

| Layer | What it checks | Typical speed | Example |
| --- | --- | --- | --- |
| Unit | One function or business rule | Very fast | Calculate total from trusted catalog prices |
| Application/service | Several local components together | Fast | Order service handles a gateway success or decline |
| Stripe sandbox integration | Your SDK request and Stripe test environment | Slower | Create a test customer and PaymentIntent |
| Webhook integration | Signature verification and event processing | Slower | Deliver `payment_intent.succeeded` to a local server |
| End-to-end | Customer journey through a running app | Slowest | Complete checkout in a browser and see confirmation |

The pyramid is a guide, not a rule that forbids end-to-end tests. It reminds you to keep most business-rule checks fast and isolated. If every test talks to a remote API, a brief network outage can make a simple code change look broken, and the suite becomes slow and costly to maintain.

## 3. Put Stripe behind a small gateway

Application logic becomes easier to test when it does not directly depend on every Stripe SDK method. Define a narrow interface that represents only the capability your application needs. In a Python project, it might look like this:

```python
class PaymentGateway:
    def create_payment(self, *, amount, currency, payment_method, idempotency_key):
        """Return a normalized result from the payment provider."""
        raise NotImplementedError


class OrderService:
    def __init__(self, gateway, orders):
        self.gateway = gateway
        self.orders = orders

    def pay(self, order_id, payment_method):
        order = self.orders.get(order_id)
        if order is None:
            raise ValueError("Unknown order")
        if order.status == "paid":
            return order

        result = self.gateway.create_payment(
            amount=order.total_minor_units,
            currency=order.currency,
            payment_method=payment_method,
            idempotency_key=f"order:{order.id}:payment:v1",
        )
        if result.status == "succeeded":
            self.orders.mark_paid(order.id, result.provider_id)
        return self.orders.get(order.id)
```

The production implementation of `PaymentGateway` calls the Stripe SDK and maps the response into the small result shape used by your app. A fake implementation can return a success or a decline immediately. This keeps order rules testable without making a network request.

Do not add a large abstraction merely to hide Stripe. Keep the boundary small, explicit, and aligned with business needs. Your application may still store Stripe identifiers, and the production gateway should preserve useful error information without exposing secrets or card data.

## 4. Write readable unit tests with a fake

Here is a simplified example using Python's `unittest`. The fake models only the behavior required by these tests:

```python
import unittest


class FakeGateway:
    def __init__(self, result):
        self.result = result
        self.calls = []

    def create_payment(self, **values):
        self.calls.append(values)
        return self.result


class FakeOrders:
    def __init__(self, order):
        self.order = order

    def get(self, order_id):
        return self.order if self.order.id == order_id else None

    def mark_paid(self, order_id, provider_id):
        self.order.status = "paid"
        self.order.provider_id = provider_id


class PaymentTests(unittest.TestCase):
    def test_success_marks_the_order_paid(self):
        order = Order(id="ord_123", total_minor_units=1200,
                      currency="usd", status="pending")
        gateway = FakeGateway(PaymentResult("succeeded", "pi_test_1"))
        service = OrderService(gateway, FakeOrders(order))

        paid_order = service.pay("ord_123", "pm_card_visa")

        self.assertEqual(paid_order.status, "paid")
        self.assertEqual(paid_order.provider_id, "pi_test_1")
        self.assertEqual(gateway.calls[0]["amount"], 1200)
        self.assertEqual(gateway.calls[0]["currency"], "usd")

    def test_unknown_order_does_not_call_the_gateway(self):
        order = Order(id="ord_123", total_minor_units=1200,
                      currency="usd", status="pending")
        gateway = FakeGateway(PaymentResult("succeeded", "pi_test_1"))
        service = OrderService(gateway, FakeOrders(order))

        with self.assertRaises(ValueError):
            service.pay("ord_missing", "pm_card_visa")

        self.assertEqual(gateway.calls, [])
```

`Order`, `PaymentResult`, and imports are omitted here because their exact shapes depend on your application. The important part is the test arrangement: prepare an order and a predictable fake, call the public service method, then assert the externally visible result. Add tests for invalid quantity, unsupported currency, already-paid order, a decline result, and a temporary provider error.

### Test the business boundary, not fake Stripe

A fake should be deliberately small. It proves what your service does when the provider returns a particular result; it does not prove that Stripe itself returns that result or that your SDK request is valid. Do not build an elaborate fake that tries to reproduce the entire Stripe API. Use Stripe's test environment for that separate question.

When testing idempotency, check that a retry of the same logical operation uses the same idempotency key. A different order or a genuinely new payment attempt needs a different key according to your application rules. Do not generate a fresh random key for every network retry: that can turn one operation into multiple provider requests.

## 5. Add a small Stripe sandbox integration suite

Integration tests should use test-mode credentials and test objects. Stripe documents using `PaymentMethod` fixtures such as `pm_card_visa` in code rather than placing raw card numbers in server-side API requests. Real card details must never be used for testing. Keep the suite intentionally small: one representative successful request and a few specific behaviors that unit tests cannot validate.

An integration-test outline might be:

```python
def test_stripe_gateway_creates_a_test_payment(stripe_gateway):
    result = stripe_gateway.create_payment(
        amount=500,
        currency="usd",
        payment_method="pm_card_visa",
        idempotency_key="integration-test:payment:case-001",
    )

    assert result.provider_id.startswith("pi_")
    assert result.status == "succeeded"
```

Use a test secret key supplied through the test runner's environment or secret store. Fail clearly if an integration test is requested but the test key is absent; never silently fall back to a live key. A good configuration check can also reject a key that does not look like a test key. Treat prefixes as a useful guard, not a substitute for checking the correct sandbox/account and reviewing the environment configuration.

Create resources with names or metadata that identify the test run, and clean up only resources that the test created when the API supports safe cleanup. Avoid relying on a globally shared object that another test can modify. If tests run in parallel, give each test a unique customer or metadata namespace. Do not use test environments for high-volume load testing; Stripe documents rate limits and separate load-testing guidance.

## 6. Test the important outcomes

Build a scenario list from actual product behavior. At minimum, consider:

- successful payment: order is paid only after the trusted success signal;
- declined payment: order remains unpaid and the customer can retry;
- authentication required: the interface asks the customer to complete the next action;
- canceled checkout: no paid order or fulfillment is created;
- duplicate submit: one logical order does not create duplicate fulfillment;
- duplicate webhook delivery: processing remains safe and idempotent;
- malformed or unexpected event: request is rejected or safely ignored and logged;
- refund: payment and order records show the refunded amount and status correctly;
- delayed payment method: fulfillment waits for the appropriate final event;
- provider timeout: the application does not assume that a timed-out request definitely failed.

The last case deserves attention. A timeout can mean the server did not receive the response, even though Stripe may have processed the request. Use an idempotency key and reconcile provider state before starting a conflicting operation. Your retry policy should be deliberate, bounded, and observable.

## 7. Test webhook code at two levels

Webhook tests should check both signature verification and business processing. Keep the raw request body intact when verifying a signature; frameworks that parse and reserialize the body first can change its bytes and cause verification to fail.

At the unit level, pass a known event-shaped object to your event handler and verify that the correct internal transition occurs. Also test duplicate-event protection. A common pattern stores the Stripe event ID in a database with a uniqueness constraint and records processing as one transaction with the local business change. If the same event is delivered again, your handler recognizes it and does not repeat fulfillment.

At the HTTP integration level, run your local webhook endpoint and forward events with the Stripe CLI:

```bash
stripe listen --forward-to localhost:4242/webhook
```

The CLI prints a signing secret for that local listener. Put it in a local environment variable used by the app; do not commit it. In another terminal, trigger a documented test event, for example:

```bash
stripe trigger payment_intent.succeeded
```

The CLI trigger command creates the necessary test objects through API requests and can result in additional related events. Therefore, inspect the event stream and make your handler tolerate relevant event ordering and duplicates. Triggering a single event is useful, but it is not equivalent to replaying every possible production lifecycle. Add focused tests for the application's own state transitions.

Example assertions for a webhook integration test:

1. The endpoint accepts a valid signed event.
2. It rejects a request with an invalid signature.
3. It stores the event ID and updates the matching order once.
4. A repeated delivery with that event ID does not fulfill the order twice.
5. An event for an unknown local order is handled safely and is visible in logs or an alert path.

Do not trust a browser redirect as proof of payment. The server should use verified provider data and its webhook/reconciliation design before granting durable value.

## 8. Keep tests deterministic and isolated

Flaky tests often share state or depend on time. Avoid fixed IDs that may already exist in a sandbox. Use unique identifiers for test-created resources, freeze or inject the application clock for local expiry logic, and ensure each test cleans up its own database rows. For subscription time progression, use Stripe Billing's test-clock capabilities when appropriate instead of waiting real days; see the official Billing testing guide.

Keep scenario names explicit: `test_declined_payment_does_not_fulfill_order` is more helpful than `test_payment_2`. When a test fails, report the order or scenario identifier, not secret values or full payment credentials. Store only the minimum provider response fields needed to diagnose a failure.

## 9. Run safe tests in CI

A practical CI pipeline can run in this order:

1. formatting, lint, and static checks;
2. unit and service tests using fakes;
3. application and database integration tests with isolated local services;
4. optional Stripe sandbox tests using a restricted test key from CI secrets;
5. webhook tests using signed fixtures or a local listener where the environment permits;
6. a small, separately controlled end-to-end smoke test.

Never put API keys in the repository, pull-request logs, screenshots, or test failure output. Use repository or organization secrets, limit access to the jobs that need them, and use test keys for sandbox tests. Forked pull-request jobs often do not receive secrets; design the workflow so untrusted code cannot obtain privileged credentials. Do not switch to live mode just to make a test pass. If live-mode smoke checks are part of your operations, keep them separate, explicitly approved, minimal, and designed to avoid charging real customers.

## 10. Example test plan for a store checkout

| Scenario | Best first layer | Expected assertion |
| --- | --- | --- |
| Product price comes from server catalog | Unit | Client-sent price is ignored |
| Correct currency and amount are sent | Unit/service | Gateway arguments use minor units and configured currency |
| Stripe request succeeds in sandbox | Integration | A test PaymentIntent is created and mapped correctly |
| Card declines | Unit plus selected sandbox case | Order remains unpaid; retry message is available |
| Webhook signature invalid | HTTP integration | Endpoint returns an error and makes no state change |
| Event is delivered twice | Service/database integration | Fulfillment happens once |
| Customer refreshes success page | Browser test | Page renders the existing order without creating another payment |
| Provider request times out | Unit/service | Order remains pending or unknown; retry uses the same logical idempotency key |

This matrix keeps each test focused. You can add tests for the payment methods your product actually offers rather than attempting to exhaustively test every payment method in Stripe.

## Exercises with answers

### Exercise 1: Select the right layer

You want to prove that shipping is free when an order total is at least 5,000 minor units. Which test layer should cover this first, and why?

**Answer:** A unit test. This is a local business rule and does not require a Stripe API request. Test totals just below, exactly at, and above the threshold.

### Exercise 2: A browser says “success”

Your success page is shown after a redirect, but the webhook has not arrived yet. Should your application mark the order paid immediately?

**Answer:** No. The redirect is a user-interface signal, not proof that your server has verified payment. Show a pending confirmation state and use verified provider state and the integration's webhook or reconciliation design before fulfillment.

### Exercise 3: Duplicate delivery

The same webhook event arrives twice. What should you persist so you can identify it, and what application property should the test assert?

**Answer:** Persist the event ID with a uniqueness constraint or equivalent deduplication mechanism. Assert that the business action, such as fulfillment, happens once even though delivery occurs twice.

### Exercise 4: Test credentials

An integration test has no test secret key in CI. What should it do?

**Answer:** Fail with a clear configuration message or be explicitly skipped by a documented test-selection rule. It must not fall back to a live credential or print credentials to logs.

### Exercise 5: Timeout after create

Your request times out and the client does not know whether Stripe created the payment. Why is retrying with a brand-new idempotency key risky?

**Answer:** The first request may have succeeded even though the response was lost. A new key can create a second logical request. Retry the same operation with its stable idempotency key and reconcile state according to the integration design.

## Challenge: Write a minimal safe checkout test suite

For a store that sells one-time products, write a plan for five automated tests. Include at least one unit test, one provider-boundary test, one webhook test, and one retry or duplicate-delivery test. For each, state the setup and the assertion. Include how the sandbox key is supplied.

### Worked solution

1. **Price integrity (unit):** Submit a product ID with a forged low price. Load the expected price from the server catalog and assert the gateway receives the catalog amount, not the submitted amount.
2. **Decline behavior (service):** Configure a fake gateway to return a declined result. Assert the order stays pending/unpaid, fulfillment is not called, and the response contains a safe retry action.
3. **Stripe request contract (sandbox integration):** In a dedicated test account/sandbox, use a test secret key from CI secrets and `pm_card_visa`. Assert the SDK call succeeds and the gateway maps the returned PaymentIntent ID and status. Never use a live key.
4. **Webhook verification (HTTP integration):** Send one correctly signed test event and one request with an invalid signature. Assert only the valid event reaches the handler and changes state.
5. **Duplicate event (database integration):** Deliver the same event ID twice. Assert event processing is recorded once and the order is fulfilled once. Use a unique test order and clean up only data created by this test.

This suite gives fast feedback on local rules and a few realistic checks against Stripe. It does not pretend to model every network failure or payment method. Add cases as product requirements and observed failures justify them.

## Key takeaways

- Use unit tests for business rules, fakes for predictable provider outcomes, and a smaller sandbox suite for real SDK/API behavior.
- Stripe test mode and sandboxes simulate payment outcomes without moving real funds; never test with real card details.
- Use PaymentMethod fixtures in code, stable idempotency keys for retries, and unique test data for isolation.
- Verify webhook signatures from the raw request body and make event processing idempotent.
- Stripe CLI can forward and trigger test events locally; triggers create API objects and may produce related events.
- Keep credentials in environment variables or secret stores, and never let tests fall back to live mode.

## Official references

- [Stripe Testing](https://docs.stripe.com/testing)
- [Stripe CLI: trigger example webhook events](https://docs.stripe.com/cli/trigger)
- [Stripe webhooks](https://docs.stripe.com/webhooks)
- [Test your Billing integration](https://docs.stripe.com/billing/testing)
- [Best practices for managing secret API keys](https://docs.stripe.com/keys-best-practices)
