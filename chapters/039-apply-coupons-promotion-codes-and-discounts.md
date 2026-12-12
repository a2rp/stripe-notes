# 39. Apply coupons, promotion codes, and discounts

Discounts can help a business run promotions, reward customers, or apply negotiated terms. In Stripe Billing, coupons describe discount terms, promotion codes provide customer-facing codes that can redeem eligible discounts, and discounts represent application of a coupon to a supported resource. The exact available combinations depend on the product and API version.

Discounts affect invoices and subscriptions, so configure them carefully and explain the resulting price and duration to customers.

## Learning goals

After this chapter, you should be able to:

- distinguish coupons from promotion codes and applied discounts;
- choose a discount duration and eligibility rule;
- validate and apply a code through a trusted Checkout or server flow;
- understand how discounts affect recurring invoices and totals;
- test invalid, expired, and ineligible codes;
- track discount state without allowing browser-side price tampering.

## Coupon, promotion code, discount

- A **Coupon** defines discount terms, such as a percentage or fixed amount and duration.
- A **Promotion Code** is a customer-facing code that can reference a coupon and may have restrictions or limits.
- A **Discount** is the applied discount on a supported object, such as a customer, subscription, or invoice context.

Use the current Stripe documentation for which objects and flows support each feature. Do not assume a coupon and a promotion code are interchangeable.

## Choose discount terms

Before creating a discount, define:

- percent off or fixed amount off;
- which product, Price, or customer segment is eligible;
- whether it applies once, for a limited recurring duration, or ongoing;
- start and end dates or redemption limits;
- whether codes can be combined;
- how refunds and subscription changes treat prior discounts;
- what the customer sees before confirming.

These terms are business decisions. Write them clearly and ensure the displayed checkout total reflects the applicable discount and tax rules.

## Use promotion codes in Checkout

Hosted Checkout can support customer-entered promotion codes when configured. The server should still choose the product and Price. A simplified Session configuration may enable code entry:

```js
const session = await stripe.checkout.sessions.create({
  mode: "subscription",
  line_items: [{ price: plan.stripePriceId, quantity: 1 }],
  allow_promotion_codes: true,
  success_url: `${APP_BASE_URL}/subscription/complete`,
  cancel_url: `${APP_BASE_URL}/plans`,
});
```

This example is illustrative; check current Checkout parameter support and restrictions for the exact mode and product. Do not accept a client-submitted `amount_off` as authoritative. Let Stripe validate configured codes, and show customers the resulting terms before they complete purchase.

For custom flows, validate codes on the server and apply them through the documented API. Keep the approved coupon/promotion reference in your local order/subscription record where useful for support and reconciliation.

## Eligibility and limits

A code can be invalid, expired, already redeemed, inactive, or not eligible for the selected customer or product. It may also be limited by redemption count or date. Make the customer experience explain that a code was not accepted without exposing internal configuration details.

Use current Stripe settings and API behavior to enforce eligibility. If you maintain application-specific restrictions, check them server-side in addition to Stripe's validation.

## Discounts and recurring billing

A recurring discount can apply to an initial invoice, a limited number of billing periods, or other configured duration. The first discounted invoice does not tell the customer what every later invoice will cost. Display the regular price and the discounted period clearly.

Subscription changes, prorations, taxes, and invoice credits can affect the next total. Preview the invoice when possible and avoid manually calculating the amount in the browser. Explain when the promotion expires and what happens afterward.

## Combining discounts

Discount stacking can create unexpected totals. Decide whether multiple discounts are permitted, which applies first or how Stripe determines the result, and whether the customer can combine a promotion code with an existing subscription or customer discount. Check current API rules and settings; do not assume arbitrary stacking works.

For a custom pricing engine, define a deterministic server-side order of operations and make it match Stripe's billing behavior. Test edge cases such as coupons attached to a customer plus a new checkout code.

## Customer communication

Before the customer confirms, show:

- original price;
- discount amount or percentage;
- discounted amount due now;
- duration or number of billing cycles;
- next regular renewal amount and date, where applicable;
- relevant taxes or fees and whether they are included;
- clear code acceptance or rejection feedback.

Avoid advertising “free” if taxes, shipping, or later charges can still apply. Ensure marketing terms and Checkout configuration agree.

## Common mistakes

- **Confusing coupon and promotion code:** One defines terms; the other can be customer-facing.
- **Showing only the first discounted payment:** Recurring prices can change after the discount ends.
- **Trusting a browser amount:** Apply validated discounts on the server or Stripe flow.
- **Ignoring eligibility rules:** Product, customer, date, and redemption limits matter.
- **Unexpected stacking:** Define and test discount combination behavior.
- **Forgetting tax/proration effects:** Final invoice totals may include more than the discounted base price.
- **No expiration communication:** Tell customers what price applies later.
- **No audit mapping:** Record which discount was used when support needs to explain an invoice.

## Exercises

Try the questions, then check the answers.

1. What is the difference between a Coupon and a Promotion Code?
2. Name four rules to decide before publishing a discount.
3. Why should a recurring checkout show the post-promotion price?
4. What should happen if a customer enters an expired code?
5. Why should your server not accept an arbitrary `amount_off` from the browser?
6. What can affect an invoice total in addition to the coupon itself?
7. Why must discount stacking be tested?
8. What information can help support explain a discounted invoice?

### Exercise answers

1. A Coupon defines discount terms; a Promotion Code is a customer-facing code that can redeem an eligible coupon; a Discount is the applied discount on an object.
2. Discount type, eligible products/customers, duration, expiration, redemption limits, combination rules, and refund/subscription treatment.
3. The discount may expire and later renewals can use the regular price; the customer needs to know that before confirming.
4. Show clear feedback that it was not accepted and leave the underlying trusted price unchanged.
5. A browser can be manipulated; use server-selected, Stripe-configured discount terms and validate eligibility.
6. Taxes, credits, proration, usage, shipping, currency, and other discounts.
7. Multiple discounts may combine in an unexpected way and change the final billed amount.
8. Coupon or promotion reference, invoice ID, original/discounted amounts, duration, eligibility, and purchase-time terms.

## Worked challenge: launch a first-month offer

**Scenario:** A SaaS company offers 50% off the first month using code `WELCOME`. The checkout page shows only the discounted first invoice. Customers are surprised by the next renewal.

**Solution:**

1. Configure the coupon duration and promotion code restrictions according to the campaign terms, including expiration and redemption limits if required.
2. Enable code redemption only in the appropriate Checkout/subscription flow and let Stripe validate the configured code.
3. Keep Price ID, currency, and plan selection under server control.
4. Update the page to show regular monthly price, first-month discount, amount due now, when the discount ends, and the next billing amount/date as appropriate.
5. Confirm the same terms appear in receipts, confirmation email, and support documentation.
6. Test valid, expired, ineligible, repeated, and combined-code cases, plus the first renewal invoice.
7. Store the applied discount reference and invoice IDs locally for customer support.
8. Monitor redemption and support complaints; stop or update the campaign through a controlled process if the configuration is wrong.

The key repair is matching the checkout message to the actual recurring discount duration, not just showing a lower first payment.

## Key takeaways

- Coupons define discount terms; promotion codes expose an eligible code to customers.
- Configure duration, eligibility, limits, and stacking before launch.
- Let Stripe/server validate discounts and calculate totals.
- Show customers what is due now and what recurring price applies later.
- Preserve applied discount and invoice context for support and accounting.

## Official references

- [Coupons and promotion codes](https://docs.stripe.com/billing/subscriptions/coupons)
- [Coupons API](https://docs.stripe.com/api/coupons)
- [Promotion Codes API](https://docs.stripe.com/api/promotion_codes)
- [Checkout promotion codes](https://docs.stripe.com/payments/checkout/discounts)
- [Subscription updates and discounts](https://docs.stripe.com/api/subscriptions/update)
