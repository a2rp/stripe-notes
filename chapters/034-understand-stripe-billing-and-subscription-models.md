# 34. Understand Stripe Billing and subscription models

Subscriptions let a business charge customers on a recurring schedule. Stripe Billing provides objects and workflows for subscriptions, prices, invoices, payment collection, trials, changes, and customer self-service. A subscription is more than a repeating card charge: your application must connect billing state to access, communication, support, and accounting.

This chapter introduces the core model before later lessons create subscriptions and handle lifecycle events.

## Learning goals

After this lesson, you should be able to:

- describe the relationship between Customer, Product, Price, Subscription, and Invoice;
- distinguish recurring billing from a one-time payment;
- explain why subscription status and invoice payment status are related but different;
- design an application entitlement mapping;
- plan for renewals, failures, cancellation, and customer communication;
- identify key questions before launching a subscription product.

## The basic subscription model

A typical Stripe Billing relationship looks like:

```text
Stripe Customer
   └── Subscription
        └── Subscription Item(s)
             └── recurring Price(s) attached to Product(s)
        └── Invoices over time
             └── payment attempts and outcomes
```

- **Customer:** Stripe-side customer record for billing relationships.
- **Product:** The service or plan being offered.
- **Recurring Price:** The amount, currency, and billing interval.
- **Subscription:** The ongoing billing relationship and its items/status.
- **Invoice:** A bill for a billing period or related subscription activity.
- **Payment:** The attempt to collect an invoice amount.

Your application also needs its own user, subscription mapping, and entitlement rules. Stripe is not your authentication or authorization database.

## Recurring billing vs repeated one-time payments

A subscription has recurring billing behavior: it creates invoices according to its configuration and can change state based on payment, trial, cancellation, or other lifecycle events. Repeating one-time PaymentIntents from a cron job is not automatically equivalent. It would require your application to recreate billing-cycle behavior, invoices, retries, proration, customer communication, and billing history.

Use Stripe Billing when its subscription model fits your product. If you intentionally build a custom billing system, design all lifecycle and compliance behaviors rather than only sending a repeated charge.

## Price and interval design

A recurring Price defines billing terms such as currency, amount, and interval. Examples might be:

```text
Basic plan: 10 USD per month
Team plan: 100 USD per year
```

These are illustrative examples only. Real prices, taxes, currency rules, and terms must be chosen by your business and configured according to current Stripe documentation. Keep application plan IDs mapped to Stripe Price IDs and preserve the terms the customer accepted.

Decide whether the plan includes fixed seats, usage-based charges, a trial, discounts, or mid-cycle changes. Later chapters cover those features individually.

## Invoices and payment collection

Invoices represent amounts due and billing details for a period or subscription activity. A subscription can exist while an invoice is open, past due, or otherwise awaiting a result. A subscription status alone does not tell your application every detail about the latest invoice.

Your integration should listen for relevant subscription and invoice events and define how invoice payment state affects access. If payment fails, decide whether access continues during a grace period, is limited, or ends. Make the policy explicit and communicate it to customers.

## Subscription status and entitlements

Your app should map Stripe subscription and invoice events to local access entitlements. Avoid directly treating `active` as the only fact that matters or granting access just because a Subscription object exists. Trials, incomplete payments, scheduled cancellation, past-due states, and collection settings can all affect the experience.

Example local records:

```text
user_subscriptions
  user_id: user_83
  stripe_subscription_id: sub_example
  plan_code: team_monthly
  status: trialing
  access_until: ...

entitlements
  user_id: user_83
  feature: team_workspace
  source_subscription_id: sub_example
  state: enabled
```

The status mapping is a product decision. Use signed webhooks, idempotent updates, and current Stripe state to maintain it.

## Customer and application responsibilities

Stripe can collect recurring payment and generate billing records, but your application needs to:

- identify which local user owns the subscription;
- show plan details and billing terms;
- provision and revoke product access;
- handle account deletion or transfer according to policy;
- support cancellation and plan changes;
- send product-specific notices;
- reconcile local state with invoices and payments.

Do not trust a client-supplied subscription ID to grant access. The backend must map it to the authenticated user and verify current state.

## Cancellation and customer expectations

Cancellation can take effect immediately or at a period boundary depending on configuration. The customer should understand when access ends and whether another invoice may be generated. A cancellation request is a distinct lifecycle event; it does not necessarily refund past payments.

Before launch, document:

- renewal date and time zone behavior;
- trial length and billing start;
- cancellation effective date;
- failed invoice/grace period behavior;
- upgrade/downgrade timing;
- refund policy and access after refund;
- customer support and self-service options.

Use current Stripe docs for the exact subscription settings and event behavior.

## Common mistakes

- **Treating subscription as a saved card:** A subscription includes recurring items and billing lifecycle.
- **Assuming subscription creation means payment collected:** Check invoice/payment state.
- **Granting access directly from the browser:** Use backend records and verified events.
- **Using Product IDs as plan IDs in every app feature:** Keep a clear local plan mapping.
- **Ignoring trials and incomplete states:** Access rules must account for lifecycle.
- **Confusing cancellation with refund:** They are separate actions.
- **Building recurring charges without lifecycle logic:** Billing needs invoices, failures, retries, and communication.
- **No reconciliation:** Local subscription state can drift from Stripe.

## Exercises

Try the questions, then check the answers.

1. What resources commonly relate to a Stripe subscription?
2. How is a Subscription different from an Invoice?
3. Does creating a Subscription prove its first invoice was paid?
4. Why does your app need its own entitlement mapping?
5. Give four policies a subscription product should define before launch.
6. Is cancellation the same as a refund? Explain.
7. Why should a browser-supplied Subscription ID not grant access?
8. What events or records should an application inspect when access and billing state differ?

### Exercise answers

1. Customer, Product, recurring Price, Subscription Items, Invoices, and related payment objects.
2. A Subscription describes the ongoing billing relationship; an Invoice describes an amount billed for a period or related activity.
3. No. Inspect the relevant invoice and payment status.
4. Your application controls user identity and feature access; Stripe billing objects do not directly define your app's permission rules.
5. Trial, renewal, cancellation timing, failed payment/grace period, upgrades, refunds, access end, and support are examples.
6. No. Cancellation changes future subscription behavior; refunding returns a prior payment under policy.
7. A user could submit another customer's ID. The server must authenticate, check ownership, and verify current billing state.
8. Verify subscription and invoice/payment state through signed events or current Stripe data, compare the local mapping, and reconcile discrepancies.

## Worked challenge: map recurring billing to app access

**Scenario:** A learning app launches monthly and yearly plans. It grants all users access as soon as the checkout browser redirects to `/success`. A failed renewal does not change local access.

**Solution:**

1. Create local plan codes mapped to the correct recurring Stripe Price IDs. Display amount, currency, interval, trial, and cancellation terms before checkout.
2. Create the subscription flow on the server for the authenticated user and mapped Stripe Customer.
3. Store the Stripe Subscription ID and local user/plan mapping. Do not grant access from a redirect.
4. Verify relevant subscription and invoice webhook signatures. Process events idempotently and update a local subscription state.
5. Define entitlement rules for trialing, active with paid invoice, past-due, incomplete, canceled, and scheduled cancellation states.
6. For failed renewals, apply the documented grace/access policy and communicate with the customer. Do not treat the subscription object alone as evidence of payment.
7. When canceled, revoke access at the policy-defined time; do not assume cancellation issues a refund.
8. Add reconciliation between local subscriptions, Stripe subscriptions, invoices, and entitlement records.
9. Test initial checkout, trial conversion, renewal success, renewal failure, cancellation, duplicate events, and delayed browser return.

The application now connects billing state to product access through a deliberate, auditable mapping.

## Key takeaways

- A subscription connects a customer to recurring Prices and produces invoices over time.
- Subscription status, invoice status, payment status, and app entitlement are related but distinct.
- Your backend owns user mapping, access rules, and customer experience.
- Define cancellation, trials, failures, and upgrades before launch.
- Use verified events and reconciliation to keep local access aligned with billing.

## Official references

- [Stripe Billing subscriptions](https://docs.stripe.com/billing/subscriptions/overview)
- [Build subscriptions](https://docs.stripe.com/billing/subscriptions/build-subscriptions)
- [Subscription object](https://docs.stripe.com/api/subscriptions/object)
- [Invoice object](https://docs.stripe.com/api/invoices/object)
- [Subscription events](https://docs.stripe.com/billing/subscriptions/webhooks)
