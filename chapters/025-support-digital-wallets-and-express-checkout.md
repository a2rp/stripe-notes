# 25. Support digital wallets and express checkout

Digital wallets such as Apple Pay and Google Pay can let customers authorize a payment using a device or wallet account they already use. Express checkout components can place supported wallet and accelerated options near the top of a checkout page. These experiences can reduce typing, but they introduce device, browser, domain, and payment-method requirements that need deliberate setup.

This chapter explains how to evaluate wallet support and integrate express checkout without creating a second, inconsistent payment path.

## Learning goals

After this chapter, you should be able to:

- distinguish a digital wallet from the underlying card or funding method;
- understand why a wallet button may appear for one customer and not another;
- identify domain, browser, device, and account checks for wallet setup;
- connect express checkout to the same server-owned order and payment flow;
- provide fallback payment methods and test wallet behavior.

## What a wallet does

A digital wallet lets a customer select an eligible funding source and authorize the payment through a wallet experience. The underlying transaction still needs to be represented by your payment integration and mapped to an order. A wallet does not replace your PaymentIntent, Checkout Session, security checks, or fulfillment logic.

The wallet might display a device-specific confirmation sheet, use a tokenized credential, and provide billing or shipping details according to the user's settings. Do not assume your application receives every profile field; request only what is needed and follow the wallet's and Stripe's current guidance.

## Why a wallet button may not appear

Wallet availability can depend on:

- customer device, operating system, and browser;
- wallet setup and available funding source on the device;
- the domain registration and verification required by the wallet/Stripe flow;
- Stripe account country, currency, payment method, and integration type;
- browser security context and HTTPS requirements;
- product configuration and transaction eligibility.

Therefore, a wallet button missing on a developer laptop does not automatically mean the integration is broken. Test on supported devices and use Stripe's wallet setup checklist. Also provide a standard checkout option for customers whose devices or wallets are not eligible.

## Domain and account preparation

Some wallet integrations require you to register or verify the domain where the payment UI appears. Follow the current Stripe Dashboard and wallet-provider instructions for the exact file, host, and verification process. Register production and test/staging domains as required; don't assume local development registration is sufficient for a live site.

Before enabling a wallet, verify:

1. the correct Stripe account and environment;
2. the website domain is served over HTTPS in production;
3. required domain verification has completed;
4. the payment UI uses the supported Stripe.js or native SDK flow;
5. the business and transaction support the wallet;
6. a fallback is available if the wallet is not shown.

Keep domain-verification files and configuration under change control. Recheck them if domains, subdomains, or hosting providers change.

## Express Checkout Element

Stripe's Express Checkout Element can display supported accelerated payment options in an integrated UI. It can be placed above a standard Payment Element, letting eligible customers use a faster path while others continue with the regular method selection.

The express button should feed into the same order and payment logic:

```text
Customer chooses wallet/express option
    -> client collects wallet authorization through Stripe component
    -> server-owned order/amount remains authoritative
    -> Stripe payment confirmation runs
    -> server verifies final state and updates order
```

Do not create a separate hidden pricing rule for wallet checkout. Keep inventory, taxes, shipping, order IDs, and fulfillment consistent regardless of which payment UI the customer chooses.

## Keep a fallback path

Wallets are optional for the customer and may not be available on every device. Include a conventional checkout method in the same flow. Explain the fallback clearly and preserve safe order state when the customer changes methods.

If a customer starts with a wallet and cancels, do not automatically create a new payment attempt without checking the current order and PaymentIntent state. Make method switching explicit and idempotent.

## Shipping and billing details

Wallets can provide customer-approved billing or shipping data, depending on the configuration. Decide which address source is authoritative for delivery and tax. Validate that the address is complete enough for fulfillment and handle changes or missing fields. Do not use a wallet-provided name or email as authentication.

Avoid assuming the wallet's shipping address matches the address stored in your account. Show the customer the address used for the order and allow an approved correction flow.

## Testing

Test wallet checkout in the supported browser/device combinations and Stripe test environment. Include:

- wallet available and selected;
- wallet unavailable with standard checkout fallback;
- customer cancels the wallet sheet;
- authentication or confirmation fails;
- server response times out after wallet authorization;
- shipping address differs from the saved account address;
- duplicate click or retry;
- webhook updates order when the browser closes.

Use the current Stripe and wallet-provider test instructions. Do not use a real wallet payment during development unless an explicitly approved production test plan requires it.

## Accessibility and privacy

Use Stripe's supported component so wallet buttons have appropriate behavior and labels. Ensure the rest of the page announces loading and errors, works by keyboard, and explains alternative methods. A wallet-only design can exclude customers whose device does not support it.

Request only the details needed to complete the order. Explain how billing or shipping information is used. Protect order data and do not include wallet payloads or payment tokens in analytics or logs.

## Common mistakes

- **Expecting the button on every device:** Wallet eligibility varies by browser, device, and account setup.
- **Skipping domain verification:** Complete the current domain registration process.
- **Using a wallet as the only payment option:** Provide a fallback.
- **Treating wallet approval as order fulfillment:** Verify payment state on the server.
- **Using separate wallet and card totals:** Keep one trusted server-side order calculation.
- **Trusting wallet-provided identity:** It is payment data, not application authentication.
- **Ignoring address differences:** Validate and show the address used for shipping.
- **Testing only with the developer's own device:** Cover supported platforms and unavailable-wallet behavior.

## Exercises

Try the questions, then check the answers.

1. Does a wallet replace the Stripe payment object and local order? Explain.
2. Give four reasons a wallet button might not be available to a customer.
3. Why should a checkout keep a standard fallback method?
4. What should your app do if the wallet provides a shipping address different from the saved account address?
5. Should a wallet-provided email authenticate the user to an order? Why?
6. Name four scenarios to include in wallet testing.
7. Why should the server use one trusted total for wallet and standard checkout?
8. What does domain verification accomplish at a high level?

### Exercise answers

1. No. It is a way to authorize a payment. The integration still creates Stripe payment resources, maps them to a local order, and verifies fulfillment state.
2. Unsupported device/browser, wallet not configured, no eligible funding source, missing domain verification, account/currency eligibility, or insecure context.
3. Not every customer has a compatible device or configured wallet; a fallback makes checkout broadly accessible.
4. Validate it against shipping requirements, show it to the customer, and use an approved correction/confirmation flow before fulfillment.
5. No. Wallet data is not the application's authentication mechanism. Check the signed-in session and order ownership.
6. Available wallet, unavailable fallback, canceled sheet, failed authentication, address mismatch, timeout, duplicate request, or webhook after browser close.
7. Otherwise the two paths can charge different amounts or use inconsistent tax/shipping rules.
8. It confirms the merchant domain for the wallet payment flow according to Stripe and provider requirements.

## Worked challenge: add express checkout without breaking existing orders

**Scenario:** A store adds a wallet button above its card form. The wallet handler trusts a client-sent total, creates a second order, and marks the first order paid when the wallet sheet closes.

**Solution:**

1. Use one local order created by the server and one server-calculated total for every payment method.
2. Authenticate the customer and verify the order before returning client configuration or a PaymentIntent client secret.
3. Integrate the supported Express Checkout or wallet component with the existing payment lifecycle rather than implementing a separate unverified fulfillment route.
4. When the customer chooses the wallet, confirm the associated payment using Stripe's documented flow. If they cancel, leave the order in a retryable state; do not mark it paid or create a duplicate order.
5. For a method switch, check the existing PaymentIntent and operation state, then follow the documented retry/method-update behavior with idempotency.
6. Verify payment through the backend and process events idempotently before fulfillment.
7. Register and verify domains, use HTTPS, and test eligible and ineligible devices with a fallback method.
8. Test mismatched addresses, canceled wallet sheet, timeout, duplicate event, and customer access controls.

The wallet becomes another supported way to authorize the same order, not a second pricing or fulfillment system.

## Key takeaways

- Digital wallets are customer authorization options layered into a payment flow.
- Availability depends on device, browser, wallet setup, domain, account, currency, and integration.
- Register and verify domains according to current instructions and use HTTPS.
- Keep a fallback method and one server-owned price/order path.
- Confirm and fulfill through the same trusted backend lifecycle used for other methods.

## Official references

- [Express Checkout Element](https://docs.stripe.com/elements/express-checkout-element)
- [Payment Element and wallets](https://docs.stripe.com/payments/payment-element)
- [Apple Pay with Stripe](https://docs.stripe.com/apple-pay)
- [Google Pay with Stripe](https://docs.stripe.com/google-pay)
- [Stripe.js reference](https://docs.stripe.com/js)
