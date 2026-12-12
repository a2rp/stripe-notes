# 14. Use Stripe.js safely in the browser

Stripe.js is Stripe's browser-side JavaScript library for supported payment experiences. It works with a publishable key and Stripe UI components such as Elements so the browser can securely collect payment details and handle customer interactions. Your server still creates payment objects, protects secret credentials, and decides which order can be paid.

This chapter covers browser responsibilities, safe initialization, form behavior, accessibility, and common client-side security mistakes. The exact methods differ by integration; use the current Stripe.js documentation for the UI you select.

## Learning goals

After this lesson, you should be able to:

- describe the role of Stripe.js in a payment flow;
- initialize the browser library with the correct publishable key;
- keep secret API keys on the server;
- handle loading, validation, customer action, and error states;
- protect the PaymentIntent client secret and avoid trusting browser state;
- make a checkout form usable and accessible.

## Browser vs server responsibilities

The browser is responsible for rendering the customer interface, collecting payment details through supported Stripe components, confirming the flow, and presenting a useful status. It is not trusted to set the final price, authorize another user's order, fulfill an order, or declare a payment successful.

The server should authenticate the user, calculate the price from trusted data, create or retrieve the payment object, return the minimal client information needed, and verify the final result through trusted Stripe state and events.

```text
Browser: show UI + collect/confirm through Stripe.js
Server: authorize + calculate + create/retrieve + persist + verify + fulfill
```

## Initialize with a publishable key

The publishable key is intended for Stripe.js. It is not the secret API key. Use the publishable key that matches the environment configured on your server. Never send the secret key to the browser, even in test mode.

Example using a server-provided publishable key:

```js
const { publishableKey } = await fetch("/api/payment-config").then((r) => r.json());
const stripe = Stripe(publishableKey);
```

The endpoint should return only client-safe configuration. You can also use your frontend build configuration if you ensure it contains only publishable values. Remember that all browser code and browser-visible configuration can be inspected by users.

Load Stripe.js using Stripe's recommended method. Avoid copying the library into your own bundle or changing how it is delivered unless Stripe's current integration guide supports that approach.

## A customer payment form flow

A typical Elements-based flow has these steps:

1. Load Stripe.js and create a Stripe instance with the publishable key.
2. Ask your server to create or retrieve an order-bound PaymentIntent.
3. Receive the client secret only after the server verifies ownership.
4. Mount the appropriate Stripe Element and collect payment details.
5. Disable repeated submission while the confirmation request is in progress.
6. Call the documented confirmation method and handle errors or redirects.
7. Show a neutral “processing” or “checking payment” state while the server verifies the result.
8. Let the server update the order and fulfillment state using trusted events.

The specific Element, method parameters, and return behavior depend on whether you use the Payment Element, a card-specific element, or another supported integration.

## Client secrets: use only for the intended flow

A PaymentIntent client secret enables a browser to complete the associated customer payment flow. It is not the same as the secret API key, but it must still be handled carefully. The server should return it only to the authenticated user allowed to pay that order. Avoid placing it in analytics events, application logs, permanent browser storage, screenshots, or unrelated URLs.

If the browser asks your server for a client secret, the server must load the order using both its ID and the current user's identity. A guessable order ID is not authorization. Do not allow the client to request a client secret for arbitrary Stripe IDs.

## Form state and user feedback

Payment UI has more states than “button clicked” and “success.” Plan for:

- loading the Stripe library;
- loading the payment form;
- invalid or incomplete user input;
- confirmation in progress;
- customer authentication or redirect required;
- a payment still processing;
- a declined or otherwise failed attempt;
- a completed payment verified by your server;
- an interrupted or expired attempt.

Disable duplicate submissions while a request is pending. Re-enable the action if the customer can safely retry. Avoid showing raw internal error messages. Provide an accessible message that explains the next step, such as choosing another method or contacting support.

Do not communicate a guaranteed final payment success merely because the browser confirmation method returned without a local validation error. Your page can say “Payment submitted” or “Checking payment” while awaiting server confirmation.

## Example: UI-only confirmation sketch

This code demonstrates the shape of a browser interaction. It assumes the page already initialized Stripe.js and mounted a compatible Element. Follow the current Stripe.js reference for production-ready options and redirect handling.

```js
async function submitPayment(event) {
  event.preventDefault();
  setBusy(true);
  clearMessage();

  try {
    const response = await fetch("/api/orders/current/payment-intent", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({}),
    });

    if (!response.ok) throw new Error("Could not start payment");
    const { clientSecret } = await response.json();

    const result = await stripe.confirmPayment({
      elements,
      clientSecret,
      confirmParams: { return_url: `${location.origin}/payment/return` },
      redirect: "if_required",
    });

    if (result.error) {
      showMessage(toCustomerSafeMessage(result.error));
      return;
    }

    showMessage("Payment submitted. Checking your order status...");
  } catch (error) {
    showMessage("We could not confirm the payment yet. Check your order before trying again.");
  } finally {
    setBusy(false);
  }
}
```

The endpoint and confirmation parameters are illustrative. In a real application, handle network timeouts and prevent duplicate server operations using an idempotency strategy. Do not create a new PaymentIntent for every click without checking the existing order state.

## Accessibility and usability

Payment errors can prevent users from completing an order, so make the form usable with keyboards, screen readers, zoom, and mobile devices. Follow Stripe's component guidance and test:

- visible labels and instructions;
- keyboard navigation and focus indicators;
- announcements for validation and processing messages;
- clear distinction between inline field errors and general payment status;
- readable contrast and responsive layout;
- preservation of safe form state when a recoverable error occurs.

Do not use color as the only error indicator. Avoid disabling the entire page without providing a status explanation. Test on the browsers and devices your customers use.

## Browser security practices

- Use HTTPS in production pages that handle payment flows.
- Keep secret keys in server-side configuration only.
- Use a Content Security Policy appropriate for Stripe's current integration requirements.
- Avoid third-party scripts that can read or alter payment pages unless reviewed.
- Do not store raw card data, security codes, or client secrets in local storage.
- Validate every server request independently; frontend validation improves usability but is not a security boundary.
- Do not log complete payment payloads or sensitive browser state.
- Keep dependencies current and review script integrity and loading guidance from official docs.

Browser controls cannot guarantee that a user follows the expected UI. The server must enforce ownership, amount, and payment-state rules.

## Common mistakes

- **Putting a secret key in the frontend:** Browser bundles are public.
- **Using a publishable key as proof of a secure order:** It does not authorize a user or establish price.
- **Returning client secrets without checking order ownership:** A user could access another order's payment flow.
- **Trusting frontend validation:** Requests can be changed outside your UI.
- **Displaying success before server verification:** The browser can be interrupted or manipulated.
- **Ignoring loading and duplicate-submit states:** This can create repeated requests or confusing UI.
- **Hiding error details from logs entirely:** Keep a sanitized operator log while giving customers a safe message.
- **Skipping accessibility checks:** Payment barriers can prevent completion for customers using assistive technology.

## Exercises

Try answering these questions, then check the solutions.

1. Which key does Stripe.js use in the browser?
2. Why must the server authorize an order before returning its client secret?
3. What should the UI display after confirmation when the final result is still being verified?
4. Name four states the payment form should handle besides success.
5. Why is browser-side amount validation not enough?
6. Name three browser security practices for a payment page.
7. Why should a checkout form prevent duplicate submission while a request is in progress?
8. Give two accessibility checks that matter for payment forms.

### Exercise answers

1. The publishable key for the matching test or live environment.
2. A user could alter an order ID or request another user's client secret. The server must authenticate the user and verify ownership.
3. A neutral status such as “Payment submitted; checking your order” and then retrieve the authenticated order state from the server.
4. Loading, validation errors, confirmation in progress, customer action/redirect, processing, failure, interruption, or expiration.
5. A user can modify requests or bypass the UI. The server must load trusted catalog/order values and enforce the final amount.
6. HTTPS, keep secrets server-side, use a suitable Content Security Policy, minimize third-party scripts, avoid storing sensitive data, and keep dependencies current.
7. Repeated clicks can cause duplicate server operations or PaymentIntents if the backend does not protect against them.
8. Keyboard navigation/focus, screen-reader announcements, visible labels, contrast, responsive zoom, and clear error messaging.

## Worked challenge: fix an insecure payment form

**Scenario:** The frontend bundle contains a secret test key, trusts the `amount` returned from a browser form, writes the PaymentIntent client secret to local storage, and displays “Paid!” as soon as the confirmation promise resolves.

**Solution:**

1. Remove the secret key from frontend configuration and rotate it if it has been exposed. Configure the secret only on the server.
2. Initialize Stripe.js with the publishable key for the current environment.
3. Change the server endpoint to authenticate the user, load the order, calculate amount/currency from trusted data, and create or retrieve the order's PaymentIntent.
4. Return only the client secret after checking that the current user owns the order. Do not persist the client secret to local storage or logs.
5. Confirm through Stripe.js using the supported UI flow. Handle loading, errors, customer action, redirect, and processing states.
6. Replace immediate “Paid!” text with a pending state. Query an authenticated server endpoint for order status and let verified events update fulfillment.
7. Add duplicate-submit protection and backend idempotency. Add accessibility and browser-security checks.
8. Test that no secret key appears in built assets, logs, browser storage, or network responses.

The corrected design uses Stripe.js for customer-side payment interaction while leaving pricing, authorization, and fulfillment authority on the server.

## Key takeaways

- Stripe.js is a browser library for supported payment UI and confirmation flows.
- Use only the publishable key in the browser; protect the server secret key.
- Authorize the order before returning its client secret.
- Design for loading, errors, authentication, redirects, and delayed status.
- The backend enforces price and ownership and verifies payment before fulfillment.

## Official references

- [Stripe.js reference](https://docs.stripe.com/js)
- [Accept a payment with Elements](https://docs.stripe.com/payments/accept-a-payment)
- [Payment Element](https://docs.stripe.com/payments/payment-element)
- [Stripe API key safety](https://docs.stripe.com/keys)
- [Stripe security guide](https://docs.stripe.com/security/guide)
