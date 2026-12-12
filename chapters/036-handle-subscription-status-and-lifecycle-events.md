# 36. Handle subscription status and lifecycle events

A subscription changes over time. It can begin in an initial state, enter a trial, become active after billing succeeds, move into a payment problem, be paused, or end. Your application must translate Stripe's lifecycle into a clear local subscription record and product-access policy.

This chapter introduces subscription states, webhook signals, entitlement mapping, and safe updates. Status names and behavior depend on current Stripe Billing configuration, so always check the current Subscription object documentation.

## Learning goals

After this chapter, you should be able to:

- recognize common subscription lifecycle states;
- distinguish subscription state from invoice and payment state;
- process subscription and invoice events through a verified webhook;
- map billing status to local product entitlements;
- handle duplicate and out-of-order events;
- design customer communication for trial, payment failure, and cancellation.

## Common lifecycle states

Stripe's Subscription object can use states such as:

- **`incomplete`:** initial setup or payment is not complete;
- **`incomplete_expired`:** the initial attempt did not complete within the applicable flow;
- **`trialing`:** the subscription is in a trial period;
- **`active`:** the subscription is active under its current billing state;
- **`past_due`:** payment is due or has not been collected according to the configured behavior;
- **`unpaid`:** collection has reached a state where invoices remain unpaid under the configured settings;
- **`canceled`:** the subscription has ended;
- **`paused`:** subscription status is paused where that feature is used.

This list is an introduction, not a full state machine specification. Read the current API reference and subscription settings for exact meanings, transitions, and exceptions. Also distinguish pausing a subscription from pausing payment collection.

## Subscription, invoice, payment, and entitlement

These are separate but connected facts:

- Subscription status describes the billing relationship.
- Invoice status describes a bill and its collection state.
- Payment status describes an attempt or payment object.
- Entitlement describes whether your application grants a product capability.

Example: a subscription may be trialing while the application grants trial access; a renewal invoice may fail while a grace period keeps access temporarily; a canceled subscription may retain access until period end. Those are product policies mapped from verified billing data, not automatic assumptions.

## Select relevant events

Depending on your model, you might use events such as:

- `customer.subscription.created`;
- `customer.subscription.updated`;
- `customer.subscription.deleted`;
- `customer.subscription.trial_will_end`;
- `invoice.paid`;
- `invoice.payment_failed`;
- `invoice.payment_action_required`.

Stripe's event catalog evolves. Subscribe to the events needed by the workflow and confirm their meanings in current documentation. A subscription update event and an invoice payment event communicate different facts; one should not be substituted for the other without a deliberate rule.

## Design a local entitlement mapping

Store the Stripe Subscription ID against a local user and plan. Then maintain an entitlement record or calculate access from a reviewed local subscription state. Keep the last event ID and update timestamp for troubleshooting.

```text
local_subscription
  id: apps_123
  user_id: user_83
  stripe_subscription_id: sub_example
  plan_code: pro_monthly
  stripe_status: trialing
  access_state: enabled_trial
  current_period_end: ...
  last_event_id: evt_example
```

Store only the fields needed for your app and support workflow. Retrieve the current Stripe Subscription or Invoice when an event snapshot is insufficient.

## Build an explicit policy table

Before writing webhook logic, decide how billing states map to access:

| Billing condition | Possible local behavior |
|---|---|
| Initial payment incomplete | Do not grant paid access; show pending/action required |
| Trialing | Grant trial access until the defined trial end |
| Active and billing in good standing | Grant paid access according to the plan |
| Past due/payment action required | Notify customer; apply documented grace or limited access policy |
| Unpaid | Restrict access according to contract and product policy |
| Canceled at period end | Keep access until the agreed end date, then revoke |
| Canceled immediately | Revoke or transition according to cancellation policy |

These are examples, not universal Stripe behavior. Your organization must decide and communicate the policy.

## Webhook processing sequence

For a subscription or invoice event:

1. verify the webhook signature;
2. deduplicate the event ID;
3. determine the Stripe account/environment context;
4. locate the local subscription by Stripe Subscription ID or invoice mapping;
5. retrieve current state if needed to avoid relying on a stale snapshot;
6. apply an allowed local state transition;
7. update or enqueue entitlement changes and customer notifications idempotently;
8. record an audit trail and reconcile any missing mapping.

Do not grant access based on an arbitrary subscription ID submitted by a browser. Webhook events and trusted server retrieval should update local state.

## Trials and trial ending

Trials add a time-based transition. Decide whether customers provide a payment method at signup, what is billed when the trial ends, and how the customer can cancel before that date. If Stripe emits a trial-ending event, use it for reminders if appropriate, but maintain your own communication policy and check event availability in the current docs.

A trial is not the same as a paid invoice. If a customer receives trial access, record that entitlement distinctly so later access decisions reflect the billing state.

## Payment failures and recovery

An invoice payment failure can require an update to the payment method, customer authentication, or another recovery step. Use the Stripe Billing settings and events to determine the next action. Do not immediately delete the subscription or permanently revoke access without considering your documented grace policy and customer communication.

When a customer fixes their method or completes authentication, later events can update the subscription/invoice state. Process them idempotently and re-enable access only according to the current verified result.

## Common mistakes

- **Using subscription status alone for every decision:** Check invoice/payment context as needed.
- **Granting access on subscription creation:** Initial payment may be incomplete or require action.
- **Treating trialing as paid:** Keep trial access distinct from paid entitlements.
- **Revoking access on any invoice failure immediately:** Define and communicate a policy.
- **Listening to only subscription events:** Invoice payment outcomes may matter too.
- **Blindly overwriting state from an old event:** Retrieve current state or guard transitions.
- **Granting access from a browser-supplied ID:** Enforce user ownership on the server.
- **No trial/cancellation messages:** Customers need advance notice and clear next steps.

## Exercises

Try these questions, then check the answers.

1. Name four common Stripe subscription statuses.
2. How does `trialing` differ from `active` in a product's entitlement model?
3. Why do subscription status and invoice status both matter?
4. Which event types might inform a renewal payment failure?
5. Why should an old event not blindly overwrite a newer local status?
6. What should the server check before granting access for a subscription ID?
7. Give three product policies needed for trial and failed-payment handling.
8. Why might your application retrieve the current Subscription object while processing an event?

### Exercise answers

1. `incomplete`, `trialing`, `active`, `past_due`, `unpaid`, `canceled`, and `paused` are examples; check current docs for the full behavior.
2. Trial access may be granted under a trial policy without a paid invoice; active billing is a different lifecycle state and still may require invoice context.
3. A Subscription describes the ongoing relationship, while an Invoice describes a particular billed amount and collection state.
4. `invoice.payment_failed` and potentially `invoice.payment_action_required`, plus related subscription updates.
5. Event delivery can be delayed or out of order; stale data might move access backward or forward incorrectly.
6. Authenticate the user, verify the local mapping belongs to them, and use verified current Stripe state and the app's policy.
7. Trial access and end date, payment method requirement, reminders, grace period, failure messaging, cancellation timing, and access restriction.
8. The event snapshot can be stale or insufficient, and current resource state can help make a valid transition.

## Worked challenge: recover access after a failed renewal

**Scenario:** A customer is on a monthly plan. The renewal invoice fails and a webhook arrives. Your app instantly deletes its local subscription row. The customer updates their payment method the same day and Stripe later reports successful invoice payment.

**Solution:**

1. Preserve the local subscription mapping instead of deleting it when payment fails. Mark the billing state as `past_due` or another appropriate local state.
2. Apply a written grace/access policy and tell the customer how to update payment details.
3. Process invoice failure and subscription update events idempotently, recording event IDs and timestamps.
4. When the later payment-success event arrives, locate the same subscription and invoice, verify current state, and apply the allowed recovery transition.
5. Re-enable entitlements according to policy and send a confirmation if appropriate.
6. If events arrive out of order, retrieve current Subscription/Invoice state and avoid applying stale transitions.
7. Reconcile the local record with Stripe and test duplicate delivery, delayed success, failed authentication, and cancellation while past due.

Retaining the mapping lets the application recover when the customer resolves billing instead of treating a temporary payment problem as permanent deletion.

## Key takeaways

- Subscription statuses represent a lifecycle; invoice and payment state add important context.
- Define a deliberate mapping from billing state to local entitlements.
- Use verified, deduplicated events and current resource state where needed.
- Trials, renewals, failed payments, and cancellation need explicit customer policies.
- Preserve subscription mappings so recovery and reconciliation remain possible.

## Official references

- [Subscription object and status](https://docs.stripe.com/api/subscriptions/object)
- [Use webhooks with subscriptions](https://docs.stripe.com/billing/subscriptions/webhooks)
- [Subscription lifecycle](https://docs.stripe.com/billing/subscriptions/overview)
- [Invoice events](https://docs.stripe.com/billing/subscriptions/webhooks#events)
- [Handle failed payments](https://docs.stripe.com/billing/subscriptions/overview#handle-failed-payments)
