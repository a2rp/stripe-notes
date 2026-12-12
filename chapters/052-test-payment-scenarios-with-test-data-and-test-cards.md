# 52. Test payment scenarios with test data and test cards

Payment code must handle more than a successful card. Customers can see declines, authentication challenges, asynchronous payment results, refunds, disputes, invalid input, and webhook retries. Stripe sandboxes and test values let you exercise these flows without moving real money.

This chapter shows how to plan a useful test matrix and choose the right Stripe test data. Test cards and behavior can change, so check Stripe's official testing guide before adding a card or method to a script.

## Learning goals

After this chapter, you should be able to:

- distinguish test data from live payment details;
- use PaymentMethod test IDs in automated API tests;
- test success, declines, 3D Secure, refunds, and disputes;
- validate webhooks and business behavior after each payment outcome;
- keep scenarios isolated and repeatable;
- avoid treating sandbox testing as load testing or production certification.

## 1. Use a sandbox and test keys

Stripe sandboxes are isolated environments where test transactions do not move real funds. Select the intended sandbox in the Dashboard and use its test API keys for all test API calls. Keep test keys and live keys separate, and never commit either to source control.

Do not test using real card details in live mode. Stripe prohibits testing in live mode with real payment method details. Use Stripe's documented test cards and PaymentMethods instead.

When an interactive form needs a card number, the familiar Visa test number is `4242 4242 4242 4242`, with any valid future expiry date and any 3-digit CVC (4 digits for Amex). This is for Stripe's test environment only. In automated code, prefer a Stripe test PaymentMethod such as `pm_card_visa` rather than hard-coding a card number into API calls or server-side code.

## 2. Build a scenario matrix

A scenario matrix ties input to expected behavior. For a card integration, begin with:

| Scenario | Example test input | Expected behavior to verify |
| --- | --- | --- |
| Successful card payment | `pm_card_visa` | Payment succeeds, order becomes paid once, receipt/fulfillment occurs once. |
| Generic decline | `4000000000000002` interactively or documented decline PaymentMethod | Payment fails; order remains unpaid; clear retry guidance appears. |
| Insufficient funds | `4000000000009995` interactively | Decline is handled distinctly and no fulfillment occurs. |
| Authentication required | Documented 3DS-required test card or PaymentMethod | Customer completes challenge; return state is handled correctly. |
| Authentication failure | Documented 3DS-declined test value | Order remains unpaid and the user can choose an appropriate next step. |
| Duplicate webhook | Replay the same event | Order and downstream actions remain idempotent. |
| Refund | Create a full or partial refund in the sandbox | Local order/refund state updates from Stripe's event and current status. |
| Dispute | Use Stripe's documented dispute test value | Dispute workflow, notification, deadlines, and ledger update work. |

The card number column is useful for interactive test forms. For test code, use the corresponding Stripe PaymentMethod or the recommended test helper for that scenario. Consult the current official table before automating special test values.

## 3. Interactive tests versus automated tests

### Interactive testing

Use the test card number in a Checkout, Payment Element, or custom test form while using test keys. This helps verify layout, validation messages, browser redirects, and the user journey.

### Automated tests

Use test PaymentMethods and Stripe test helpers when calling the API from integration tests. This avoids putting raw card numbers into server-side code and makes tests more focused. A test should set up the needed Customer/Price/PaymentIntent, call the relevant endpoint, and assert both the Stripe response and your application's state.

Do not write a unit test that only asserts a mocked API method was called if the main risk is a real payment state transition. Use integration or sandbox tests for key end-to-end scenarios, then keep unit tests for local calculations and state mapping.

## 4. Test authentication and customer action

3D Secure (3DS) tests let you verify that the payment flow can request and complete authentication. Stripe's test guide includes values for required authentication that succeeds, required authentication that declines, and an authentication processing error. It also includes a card where 3DS is supported but the card is not enrolled.

For each relevant flow, verify:

- the client handles `requires_action` or equivalent state;
- the customer sees the authentication interface;
- returning from authentication resumes the correct PaymentIntent;
- success updates the order only after confirmation;
- authentication failure does not trigger fulfillment;
- reloading or closing the page does not create a duplicate charge.

Use the test value documented for your specific flow. Some mobile challenge values are designed for mobile SDK UIs and are not useful in browser-based forms or direct API calls.

## 5. Test declines with appropriate customer messages

Stripe test values can simulate generic declines, insufficient funds, lost/stolen cards, expired cards, and processing errors. The UI should not expose internal implementation details, but it should give customers a useful next step, such as retrying with another payment method where appropriate.

Your backend should retain the decline or error context needed for support and analytics, subject to data minimization. Do not treat every error as a card decline. Stripe distinguishes issuer declines, blocked payments, and invalid API requests; they require different debugging and customer handling.

Test that a decline leaves your local order unpaid, stops fulfillment, and doesn't accidentally mark a subscription active. Then test a new payment attempt according to your idempotency and order policy.

## 6. Test refunds, disputes, and asynchronous outcomes

Some test values make a charge succeed and then create a simulated dispute or early fraud warning. This helps validate webhook delivery, evidence collection, deadlines, customer notifications, and balance adjustments. Stripe also documents special values for refunds and disputes; their behavior may be asynchronous.

After requesting a refund, do not assume it is final just because the first API response says it was created. Retrieve the latest Refund state or process the relevant webhook. Test partial refund math and ensure your ledger records the refunded amount without overwriting the original charge.

For a simulated dispute, verify your system:

1. records the dispute against the correct payment and customer/order;
2. notifies the correct operations team;
3. preserves transaction and fulfillment evidence;
4. updates the order/payment state without duplicating adjustments;
5. supports evidence submission through the intended workflow;
6. reconciles dispute fees and final outcome.

## 7. Test Payment Links, Checkout, and webhooks together

Testing a PaymentIntent API directly does not prove that your Checkout or Payment Link configuration works. Test the complete product path: create a session/link, redirect or load the hosted page, complete test payment, receive the webhook, fulfill idempotently, and display the final status.

Trigger or replay webhook events with Stripe CLI or the Dashboard. Verify the signature, duplicate handling, and asynchronous order updates. Test a browser return without a webhook, a webhook without a browser return, and a webhook that arrives before the customer returns.

## 8. Isolate test scenarios

Stripe notes that card-level state from one test can affect later tests. A test that creates a dispute or other state can affect another scenario using the same card. Use a different test card or PaymentMethod for independent end-to-end scenarios when state matters.

Also isolate test data by:

- using separate sandbox Customers, products, and PaymentIntents;
- cleaning up local fixtures between runs;
- storing test keys in environment variables;
- choosing deterministic idempotency keys per test case;
- recording the sandbox and test scenario in logs;
- ensuring test webhook secrets are not confused with live endpoint secrets.

## 9. Avoid common testing mistakes

- **Using a real card in live mode:** Use test values with test keys in a sandbox.
- **Putting card numbers in production code tests:** Use documented PaymentMethod test IDs when writing API tests.
- **Testing only success:** Add declines, authentication, refunds, disputes, webhook retries, and timeouts.
- **Using one card for stateful scenarios:** Isolate tests with different test methods/cards where required.
- **Assuming test mode removes security needs:** Still protect test secrets and follow safe key handling.
- **Treating test mode as load test:** Stripe warns that testing environments can hit rate limits; use approved load-testing approaches.
- **Fulfilling on browser redirect:** Use verified webhooks and current payment state.
- **Expecting every special card to behave in every interface:** Some values are specific to Terminal, mobile, or web flows.
- **Assuming a simulated dispute/refund is synchronous:** Check status and process events.

## Exercises

1. Which key type should be used when submitting Stripe test cards?
2. What is a suitable test PaymentMethod for a basic successful Visa API scenario?
3. Why does Stripe recommend PaymentMethod test values rather than raw card numbers in server-side test code?
4. A test payment requires 3DS. Name three behaviors to verify in the application.
5. A declined card attempt is followed by a successful retry. What should happen to the order and fulfillment?
6. Why should a refund test retrieve the latest Refund status or listen for events?
7. How can one test scenario affect a later test using the same card?
8. Name four webhook cases to include in an end-to-end payment test plan.
9. Can sandbox payment tests replace a load test? Why not?
10. Should an order become paid because a browser returned to `/success`? Explain.

### Exercise answers

1. Test API keys from the selected sandbox.
2. `pm_card_visa`.
3. It reduces the chance that raw card handling leaks into server-side code and creates PCI problems when the integration goes live.
4. The client handles the action-required state, authentication UI is shown, the right PaymentIntent resumes, success updates the order once, and failed authentication does not fulfill.
5. The order transitions to paid once after the successful attempt; fulfillment runs once, and the declined attempt remains in history without triggering fulfillment.
6. Refund outcomes can be asynchronous, and later processing may change the status or fail.
7. Card-level state from a prior test may persist; a prior dispute or other scenario can change the later test's behavior.
8. Signature verification, duplicate delivery, event before/after browser return, delayed event, failed endpoint and retry, out-of-order events, and unknown event type.
9. No. Stripe warns that sandbox tests can hit rate limits; load testing requires the documented load-test approach.
10. No. Redirects are not proof of payment. Confirm status through the backend and verified Stripe event/API state.

## Worked challenge: test a checkout release

**Scenario:** A new Checkout release supports success, 3DS, and declines. The team wants a release checklist that proves orders are fulfilled correctly.

**Solution outline:**

1. Create an isolated Stripe sandbox and load only test keys through environment variables.
2. Run a successful payment using a test PaymentMethod such as `pm_card_visa`. Confirm Checkout, webhook signature, PaymentIntent state, order transition, email, and fulfillment each happen once.
3. Run a 3DS-required success case. Verify the customer completes authentication, the same order is paid, and the return URL is not treated as the final signal.
4. Run a 3DS-declined case and a generic/insufficient-funds decline. Confirm no paid order or fulfillment is created and customer messaging is appropriate.
5. Replay the success webhook and deliver it twice. Confirm idempotency prevents duplicate invoices, emails, and fulfillment.
6. Close the browser after payment, then confirm the webhook still completes the order. In another test, return to success before the webhook arrives and show a pending state until backend confirmation.
7. Test full and partial refunds, simulated dispute, and failed refund where relevant. Reconcile ledger and webhooks.
8. Repeat with the exact API version and event types used by production. Keep test methods isolated for stateful scenarios.
9. Review secret handling and verify no real card details, test keys, or live credentials are in source control or logs.
10. Save the scenario results and regressions as release evidence. Use a separate approved plan for load testing.

## Key takeaways

- Use Stripe sandboxes and test keys; never test with real card details in live mode.
- Use PaymentMethod test IDs for automated API calls and card numbers for interactive form testing where documented.
- Build a matrix covering success, declines, 3DS, asynchronous methods, refunds, disputes, and webhook behavior.
- Keep stateful scenarios isolated and use current official test values for the exact payment flow.
- A passing test card is not proof of production readiness; test business state, security, operations, and reporting too.

## Official references

- [Stripe testing guide](https://docs.stripe.com/testing)
- [Test a specific decline](https://docs.stripe.com/testing#declined-payments)
- [Test 3D Secure](https://docs.stripe.com/testing#regulatory-cards)
- [Test disputes](https://docs.stripe.com/testing#disputes)
- [Test your Billing integration](https://docs.stripe.com/billing/testing)
- [Stripe declines overview](https://docs.stripe.com/declines)
- [Stripe CLI webhook testing](https://docs.stripe.com/cli/trigger)
