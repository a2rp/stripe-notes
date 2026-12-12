# 23. Support 3D Secure and Strong Customer Authentication

Some online card payments require the customer to prove their identity during checkout. 3D Secure (3DS) is a card authentication flow that can present a bank challenge, such as approving a prompt in a banking app. Strong Customer Authentication (SCA) is a regulatory concept that applies to certain transactions and contexts. The exact obligations and outcomes depend on the transaction, country, payment method, and applicable rules.

Your integration should let Stripe's supported payment flow handle authentication when required and provide a clear path for the customer to complete it.

## Learning goals

After this lesson, you should be able to:

- explain what a 3DS challenge looks like from the customer's perspective;
- understand how authentication fits into the PaymentIntent lifecycle;
- support challenge, frictionless, and failure paths without hard-coding assumptions;
- avoid bypassing authentication or promising a particular outcome;
- test customer action and return behavior in your integration.

## Authentication in plain language

When a customer pays by card, the issuer or payment flow may request additional verification. The customer might see a bank-branded page, an app notification, or another authentication interaction. In some cases, the authentication can happen without a visible challenge; in other cases, the customer must take an action.

Your application should not try to collect the bank password or imitate the issuer's screen. Use Stripe.js, Checkout, or another supported Stripe flow so the authentication experience is handled through the appropriate integration.

## How it fits into a payment flow

For a PaymentIntent-based integration, the server creates the payment object and the client confirms it with Stripe.js. If further customer action is required, Stripe.js can guide that step. The PaymentIntent state then changes as the flow progresses.

```text
Server creates PaymentIntent
   -> customer submits payment details
   -> Stripe determines whether more authentication is needed
      -> no visible challenge / continue processing
      -> customer completes 3DS challenge
      -> authentication fails or is abandoned
   -> server verifies final payment status
```

The exact state transitions depend on payment method and integration. A challenge being displayed is not itself proof of payment success. A customer may cancel or fail the challenge, and an issuer can still decline after authentication.

## Use the supported confirmation flow

With Stripe.js or hosted Checkout, follow the current integration guide for confirmation and return URLs. The server should:

1. create the PaymentIntent using trusted order details;
2. return the appropriate client secret only to the authorized customer;
3. keep the order pending while the customer completes any action;
4. verify the final result through the server-side object state and relevant events;
5. fulfill only when the application's payment policy confirms success.

Do not set a PaymentIntent to succeeded yourself, skip a challenge because it is inconvenient, or create a second PaymentIntent just because the customer is on an authentication screen.

## Challenge, frictionless, and not required

Not every card payment shows an interactive challenge. Authentication behavior can vary based on transaction details, issuer decisions, supported exemptions, and payment context. Avoid promising users that every payment will always show a challenge or that none will. Do not try to force a specific regulatory outcome through unsupported logic.

Your application should be prepared for the customer to take action, to complete without visible action, or for the payment to fail. Use Stripe's current behavior and settings for the account and region involved.

## Customer experience during a challenge

When authentication is required:

- explain that the customer needs to complete a verification step;
- keep the page state clear while the challenge is in progress;
- allow Stripe.js to manage the supported authentication flow;
- handle customers who close the prompt, switch apps, or return late;
- avoid creating a duplicate attempt while the first one is awaiting action;
- after return, ask the backend for the latest order status.

If the customer fails or cancels, provide a safe next step, such as returning to checkout or choosing another payment method. Do not show raw issuer data or imply the customer did something wrong.

## Server-side fulfillment remains necessary

The browser may report that an authentication interaction completed, but your server should still check the PaymentIntent and process relevant events. An authenticated payment can later be declined or remain processing depending on the flow. The customer could close the browser before your app sees the result.

Use a signed webhook endpoint with idempotent event handling. Associate the event with the local order using the stored Stripe ID. The event processing chapter explains signature verification and retries.

## Testing authentication behavior

Use Stripe test mode and the current test payment details or scenarios for authentication flows. Test more than one path:

- a payment that completes without a visible challenge;
- a payment that requires customer authentication;
- a customer who cancels or fails the challenge;
- an interrupted return or browser close;
- a payment that is declined despite the attempted authentication;
- duplicate submit or network retry while action is required;
- webhook delivery before or after the browser returns.

Use current official test scenarios because supported test behavior can change. Do not attempt test flows with real bank credentials.

## Common mistakes

- **Building your own bank authentication screen:** Use the supported provider flow.
- **Treating the challenge as payment success:** Verify final server-side state.
- **Assuming every transaction has the same SCA requirement:** Behavior varies by context and rules.
- **Trying to bypass or force authentication:** Follow Stripe's and applicable requirements.
- **Creating another PaymentIntent during a challenge:** Check the existing attempt first.
- **Ignoring a customer who never returns:** Process events independently of the browser.
- **Displaying confusing errors:** Give neutral, clear instructions and a safe retry path.
- **Using live details to test:** Use test mode and current test scenarios.

## Exercises

Try these questions, then check the answers.

1. What is 3D Secure used for in a card payment?
2. Does every 3DS flow show a visible challenge to the customer?
3. If a challenge completes, can the application immediately assume the order is paid?
4. Why should the app avoid creating another PaymentIntent while a challenge is pending?
5. What should the return page do after the customer comes back from their bank?
6. Name three authentication scenarios to test.
7. Should your application collect the customer's bank password to complete 3DS?
8. Who should decide whether to fulfill an order after authentication?

### Exercise answers

1. It provides an additional cardholder authentication step when required by the payment flow or issuer.
2. No. Some flows can authenticate without a visible challenge, and behavior depends on the transaction and issuer.
3. No. Verify the current payment state on the server and process the relevant event before applying the fulfillment rule.
4. The existing attempt may still succeed after customer action. A duplicate could create an unnecessary second charge or confusing payment state.
5. Show a checking state, call an authenticated server endpoint, verify order ownership, and display the latest backend state.
6. Challenge required and completed, challenge canceled/failed, no visible challenge, decline after authentication, browser interruption, and webhook retry.
7. No. Use Stripe's supported authentication flow; never collect bank credentials in your application.
8. The trusted backend using verified Stripe state and the application's business rules.

## Worked challenge: fix a broken authentication flow

**Scenario:** A custom checkout displays “Payment failed” whenever Stripe.js returns a result requiring customer action. The customer is then invited to pay again, creating a second PaymentIntent.

**Solution:**

1. Update the client state model to distinguish `requires_action` from a definitive failure.
2. Use the documented Stripe.js confirmation method that can initiate the authentication flow.
3. Keep the existing PaymentIntent and order mapping while the customer authenticates; do not create a second attempt just because action is required.
4. Provide a clear message such as “Complete your bank's verification to continue.” Let Stripe.js handle the challenge UI.
5. On return, query an authenticated backend status endpoint. If the payment is still processing, show a pending message rather than asking for another charge.
6. Process signed Stripe events independently of the browser return and update the order idempotently.
7. If the challenge definitively fails or the payment is declined, show a safe retry option and create a new attempt only after checking the prior state.
8. Test success, cancellation, failure, slow return, duplicate click, and repeated webhook delivery in test mode.

The fix changes “action required” from a false failure into a supported customer step while retaining server authority over the final payment result.

## Key takeaways

- 3DS can require customer authentication and may include a visible challenge.
- Authentication is one step in the payment lifecycle, not proof of a completed payment.
- Use Stripe-supported flows and handle pending, failed, canceled, and successful outcomes.
- Prevent duplicate payment attempts while the customer is authenticating.
- Verify final status on the server and test all authentication paths in test mode.

## Official references

- [3D Secure authentication](https://docs.stripe.com/payments/3d-secure/authentication-flow)
- [Strong Customer Authentication](https://docs.stripe.com/strong-customer-authentication)
- [PaymentIntent lifecycle](https://docs.stripe.com/payments/paymentintents/lifecycle)
- [Stripe.js confirmation](https://docs.stripe.com/js/payment_intents/confirm_payment)
- [Stripe testing](https://docs.stripe.com/testing)
