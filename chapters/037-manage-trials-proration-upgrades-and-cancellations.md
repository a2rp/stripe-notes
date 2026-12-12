# 37. Manage trials, proration, upgrades, and cancellations

Subscription changes affect when customers are billed and how much they owe. A plan upgrade can trigger a prorated amount, a trial can delay the first invoice, and cancellation can happen immediately or at a future boundary. These changes should be predictable to customers and explicit in your application logic.

Stripe's exact billing behavior depends on subscription settings and API parameters. Preview changes using the current Stripe tools and documentation, and communicate the resulting terms before applying a change.

## Learning goals

After this chapter, you should be able to:

- explain trial, upgrade, downgrade, proration, and cancellation concepts;
- choose a customer-facing policy before writing update code;
- preview the billing effect of a plan change;
- distinguish immediate cancellation from end-of-period cancellation;
- update entitlements according to effective dates;
- test changes, failed collection, and cancellation races.

## Trials

A trial gives a customer temporary access before recurring billing begins. Decide whether a payment method is collected upfront, what happens at trial end, and how a customer can cancel before billing starts. State the trial duration and future price clearly at signup.

Trial policies should answer:

- when trial access starts and ends;
- whether a payment method is required;
- whether the first invoice is generated automatically;
- how the customer is reminded before conversion;
- what happens if payment fails at trial end;
- how cancellation before billing affects access.

A trialing subscription is not a paid invoice. Model the trial entitlement separately so support and reporting remain clear.

## Proration in plain language

Proration adjusts billing when a subscription changes partway through a billing period. For example, if a customer moves from a lower-price plan to a higher-price plan halfway through a period, the system can calculate a charge for the unused higher-tier time and/or a credit for unused lower-tier time. The exact calculation and when it is invoiced depend on the selected behavior and billing configuration.

Do not calculate the final prorated amount by hand in the browser. Use the current Stripe invoice preview or documented API to show the expected change, then apply the update using a matching configuration. Taxes, discounts, billing anchors, usage, and currency rules can affect the total.

## Choose a plan-change policy

Before enabling upgrades and downgrades, decide:

- whether an upgrade takes effect immediately or next renewal;
- whether the customer is charged immediately for the difference;
- whether a downgrade credit is applied to the next invoice;
- whether the billing date changes;
- what happens if the immediate invoice cannot be paid;
- when feature access changes;
- what price and timing the confirmation screen shows.

Stripe provides proration behaviors for creating adjustments, invoicing immediately, or disabling prorations for an update. The available values and default behavior depend on the API version; consult the current subscription update reference instead of memorizing one default.

## Preview before applying a change

A preview helps explain the expected invoice before the customer confirms. A safe flow is:

1. authenticate the user and load their current subscription from your database;
2. verify the requested target plan is available;
3. request an invoice preview from Stripe using the intended change;
4. show the amount, currency, effective date, and next renewal terms;
5. obtain customer confirmation;
6. apply the same plan change and proration settings on the server;
7. process resulting invoice and subscription events;
8. update local entitlements according to the effective state.

The preview is an estimate based on current data and can change if relevant billing inputs change before applying. Handle that possibility with clear UX.

## Immediate vs scheduled cancellation

An immediate cancellation ends the subscription according to the configured behavior. A cancellation at the period boundary schedules the subscription to end later; access may continue until that date depending on your policy. A cancellation request is not itself a refund.

Communicate:

- whether access ends now or on a date;
- whether another invoice is expected;
- how a refund or unused time is handled;
- how the customer can reverse or change the request if allowed;
- what confirmation record they will receive.

Store the cancellation request and its effective date locally. Use verified events or current Stripe state to keep the application aligned.

## Access transitions

Billing and entitlement changes are related but not identical. For an immediate upgrade, access may change after the update succeeds or after payment is collected, depending on your policy. For a scheduled downgrade or cancellation, access can remain unchanged until the effective date.

Use a local plan history or entitlement timeline:

```text
current_plan: basic_monthly
requested_plan: pro_monthly
effective_at: next_renewal
proration_behavior: no_immediate_invoice
status: scheduled
```

Do not let a browser-submitted plan ID directly change a Stripe Subscription. The server must verify ownership, allowed transition, and the customer's confirmation.

## Failed payment during a plan change

An immediate invoice can require authentication or fail. Your application must handle a pending or incomplete update according to the chosen Stripe behavior. Do not grant higher-tier entitlements simply because an update request was submitted. Confirm the subscription and invoice/payment state first.

Similarly, do not assume a downgrade has taken effect just because the customer clicked a button. Wait for the effective transition and update access at the correct time.

## Common mistakes

- **Unexpected proration:** Applying a plan change without previewing or communicating the amount.
- **Hand-calculating billing in the browser:** Use Stripe's preview and server-side update flow.
- **Changing access before billing state is confirmed:** Separate request state from effective entitlement.
- **Assuming cancellation means refund:** These are different operations.
- **No effective-date record:** Scheduled changes can be lost in local UI.
- **Trial terms hidden or ambiguous:** Tell customers when billing begins and how to cancel.
- **Using stale API defaults:** Check current behavior for your version and configuration.
- **No race handling:** A customer can submit multiple plan changes or cancel while an update is pending.

## Exercises

Try these questions, then review the answers.

1. What is proration intended to adjust?
2. Why should a customer see a preview before confirming an upgrade?
3. What billing questions must a trial policy answer?
4. How does scheduled cancellation differ from immediate cancellation?
5. Does canceling a subscription automatically refund the latest invoice?
6. Why should upgraded access wait for an appropriate confirmed state?
7. What should the server verify before changing a subscription plan?
8. Name three sources of change that can affect a proration preview.

### Exercise answers

1. It adjusts charges/credits for changing a subscription partway through a billing period, according to configured behavior.
2. So the customer understands the expected amount, currency, timing, and next renewal before the change is applied.
3. Start/end time, payment-method collection, billing at trial end, reminders, cancellation, and failure behavior.
4. Immediate cancellation ends according to the current operation; scheduled cancellation remains in effect until a future period boundary or configured date.
5. No. Cancellation and refund are separate actions governed by policy.
6. The immediate invoice may fail or require authentication. The product should not grant paid access based only on a submitted update request.
7. User ownership, current subscription state, target Price validity, business eligibility, customer confirmation, and idempotent operation identity.
8. Billing time, plan/quantity, discounts, taxes, usage, billing anchor, and currency/rounding are examples.

## Worked challenge: upgrade now, cancel later

**Scenario:** A customer on Basic wants Pro immediately and also asks to cancel at the end of the current period. The application currently changes the Price and revokes access as soon as the form is submitted.

**Solution:**

1. Authenticate the customer and retrieve the local-to-Stripe subscription mapping.
2. Clarify whether the customer wants Pro for the remainder of the period and cancellation at the period boundary. Show the expected prorated amount and effective dates.
3. Request a Stripe invoice preview for the intended Price/proration behavior and present it for confirmation.
4. Apply the upgrade using the server-selected Price and chosen payment behavior. Handle any invoice authentication or payment failure.
5. Update Pro entitlements only when the verified subscription/payment state meets the policy.
6. Schedule cancellation for the intended period boundary only after the upgrade result is known, and save the effective date.
7. Keep access through the agreed date; do not revoke access at the moment the cancellation request is saved.
8. Process subscription and invoice events idempotently. If operations race, retrieve current state and resolve the latest customer intent.
9. Test immediate invoice success, action required, failure, cancellation undo if supported, and duplicate requests.

The customer sees the billing impact before confirmation, and local access follows the effective billing state rather than form submission timing.

## Key takeaways

- Trials, plan changes, prorations, and cancellation need explicit product policies.
- Preview billing effects and show the timing and amount before applying a change.
- Apply changes on the server and handle invoice payment/action states.
- Schedule access changes according to their effective dates.
- Cancellation does not automatically refund a payment.

## Official references

- [Subscription trials](https://docs.stripe.com/billing/subscriptions/trials)
- [Change a subscription](https://docs.stripe.com/billing/subscriptions/change-price)
- [Preview invoices](https://docs.stripe.com/api/invoices/create_preview)
- [Cancel a subscription](https://docs.stripe.com/billing/subscriptions/cancel)
- [Update a Subscription API](https://docs.stripe.com/api/subscriptions/update)
