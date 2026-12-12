# 41. Build usage-based and metered billing

Usage-based billing charges a customer according to measured product use. An email platform might charge per email sent, an AI service per token, and a storage product per gigabyte-month. It can feel fair because the bill follows consumption, but it creates a new responsibility: your measurement and billing pipeline must agree about what happened.

Stripe's current documentation recommends **Metronome** as the starting point for new usage-based billing integrations. Stripe Billing Meters remain supported for existing integrations with straightforward usage pricing. This chapter explains the common concepts, how to choose a path, and the meter workflow so you can understand or maintain it. Check the linked current Stripe documentation before choosing an implementation.

## Learning goals

By the end, you should be able to:

- distinguish flat-rate, per-seat, and usage-based pricing;
- define a billable usage event and its unit;
- describe meters, aggregation, recurring prices, and invoices;
- decide when a new project should evaluate Metronome versus maintaining Billing Meters;
- design a trustworthy pipeline that records usage without losing or duplicating it;
- calculate a simple usage bill and test edge cases.

## 1. Understand the pricing model

In a flat-rate model, a customer pays a fixed amount for a period. In per-seat pricing, the bill depends on the number of licensed seats. In usage-based pricing, the bill depends on a measured quantity during a billing period.

Example: A service charges `$0.02` per image generated. If a customer generates 350 images during April, usage charges are `350 × $0.02 = $7.00`, before taxes, discounts, credits, or other line items.

Common models include:

- **Per unit:** a fixed price for every unit, such as `$0.02` per image.
- **Per package:** a fixed amount for a bundle, such as `$0.40` per 100 API calls. Decide how partial bundles round.
- **Tiered:** the per-unit rate changes at defined usage levels.
- **Volume:** one rate applies to all units after the tier is determined.
- **Graduated:** each tier's rate applies only to units within that tier.
- **Hybrid:** a recurring base fee plus measured usage.

Write the pricing rule in plain language and in a spreadsheet before configuring it. Clarify whether an allowance is included, how overage is calculated, whether units are rounded, and which timezone defines a billing period.

## 2. Define what counts as usage

A billable event should answer a precise business question. For “one API request,” decide whether failed requests count, whether retries count, and whether internal health checks count. For “storage,” decide whether the meter measures peak capacity, average capacity, or every byte uploaded over time. Ambiguous event definitions lead to disputed invoices.

An event usually needs:

1. a stable event name that identifies the measurement;
2. the Stripe customer or account to bill;
3. a numeric usage value and unit;
4. an occurrence time or billing period;
5. an optional unique identifier or dimensions used for safe processing and reporting.

For example, `image_generated` might report a value of `1` for each successful image, while `api_tokens` might report a value of `1200` for a request. Never accept the billable value or customer identity directly from an untrusted browser without verifying it on your server.

## 3. Choose an implementation path

Stripe's current guidance says to evaluate Metronome for new usage-based integrations. The guidance specifically includes adding metering to an existing flat-rate subscription, needing real-time usage visibility, prepaid credits, enterprise commits, dimensional/composite pricing, or high-volume ingestion. Metronome handles usage ingestion and rating through a billing platform and integrates with Stripe for payment collection and tax.

Basic Stripe Billing Meters are still supported for existing integrations. They are a lower-level option: your system reports Meter Events, and Stripe aggregates the events for billing. Recent usage can take time to appear in summaries or upcoming invoices because processing is asynchronous. Compare current product documentation and business requirements before building. Avoid starting a new system from an older tutorial without checking Stripe's latest recommendation.

## 4. How the Billing Meters model fits together

For an existing Billing Meters integration, the conceptual pieces are:

- A **meter** defines an event name, customer mapping, value field, and aggregation formula.
- A **Meter Event** reports a measured event or batch of quantity.
- A **metered recurring Price** ties usage to the product's billing interval and unit price.
- A **Subscription** associates the customer with that Price.
- An **invoice** totals the billable usage according to the meter and price configuration.

Aggregation decides how the period's events become a quantity. With `sum`, values `2`, `3`, and `5` produce `10`. With `count`, three submitted events produce `3` regardless of their values. With `last`, the last reported value is used. Pick the formula based on the meaning of your metric, not convenience.

The general setup is: define the meter; create a product and recurring usage-based Price connected to it; create or find the customer; subscribe that customer to the Price; then report real usage. Use test mode first and confirm the invoice's line items and totals.

## 5. Illustrative Meter Event request

The following `curl` request illustrates the basic Meter Events API for an existing Billing Meters integration. Do not copy it as a recommendation to start a new integration; consult Stripe's current guidance first. Replace placeholders with test-mode values, and keep the secret key on a server or in a secure local environment variable.

```bash
curl https://api.stripe.com/v1/billing/meter_events \
  -u "$STRIPE_SECRET_KEY:" \
  -d event_name=images_generated \
  -d "payload[value]=4" \
  -d "payload[stripe_customer_id]=cus_test_example" \
  -d identifier=usage_event_order_123
```

This example says that the mapped customer generated four images for this event. The event name and payload keys must match the configured meter. A stable identifier helps avoid treating a retried business event as a new event. Stripe processes events asynchronously, so a successful API response does not mean every dashboard summary or invoice preview instantly reflects the new total.

## 6. Build a reliable usage pipeline

Do not make “call Stripe once for each browser click” your only record of usage. A safer architecture is:

1. The application performs the billable action.
2. Your server validates that the action actually succeeded and determines the customer and quantity.
3. Your system writes an immutable usage record to its own database or durable queue.
4. A worker sends the event to the chosen billing system.
5. The worker records delivery state and retries temporary failures using a stable event identity.
6. A reconciliation job compares source usage totals with billing-system totals.

Keep enough information to explain a bill: internal event ID, account mapping, measurement, unit, event time, delivery status, and any correction or adjustment. Minimize stored personal data. Avoid changing historical records silently; use explicit corrections with an audit trail.

Think about late events and period close. Define what happens when a job is delayed, an event arrives after invoice finalization, a user is deleted, or an operation is reversed. Current Stripe docs describe event acceptance windows and invoice timing rules; acceptance alone does not guarantee a finalized invoice will change.

## 7. Example calculation: package pricing

Suppose a product charges `$0.40` for every package of 100 images, rounding partial packages up. A customer generated 251 images:

```text
packages = ceiling(251 / 100) = 3
usage charge = 3 × $0.40 = $1.20
```

If instead the product charges `$0.004` per image, the same use costs `251 × $0.004 = $1.004`, then the currency and invoice rules determine how the amount is represented and rounded. These are different commercial promises. State the rule before launch, show customers understandable usage information, and test boundary values such as 99, 100, and 101 units.

## 8. Test cases and operational checks

At minimum, test:

- no events during the period;
- one event and multiple events;
- a zero, fractional, or unexpectedly large quantity if your model permits it;
- duplicate delivery of the same internal event;
- temporary Stripe/network failure followed by retry;
- an unknown customer or wrong event name;
- usage near a tier or package boundary;
- a late event near invoice finalization;
- canceled, paused, or unpaid subscriptions;
- refunds or reversals if your business makes usage reversible.

For a Billing Meters integration, monitor meter error events, unexpected quantity spikes, rate limits, and invoice discrepancies. Pre-aggregate where appropriate, but preserve enough raw source records to audit a total. Add an alert for a worker that is falling behind; a silent queue backlog can become a billing incident.

## Common mistakes

- **Starting from an old Billing Meters tutorial:** first compare the current Metronome recommendation and your requirements.
- **Unclear event definition:** specify successful versus failed actions, retries, reversals, units, and period boundaries.
- **Trusting browser-supplied amounts:** calculate billable usage from verified server-side outcomes.
- **No durable source record:** a transient API call should not be the sole evidence of usage.
- **Double-counting retries:** give internal events a stable identifier and make delivery idempotent.
- **Assuming a request updates an invoice immediately:** asynchronous aggregation can introduce delay.
- **Testing only an average month:** exercise boundaries, no usage, large usage, and late events.
- **Hiding how charges are calculated:** publish clear units, included allowances, tiers, rounding, and overage rules.

## Exercises

Answer first, then check the answer key.

1. A customer generates 2,500 API calls and pays `$0.003` per call. What is the usage charge before taxes and other adjustments?
2. A meter's `sum` aggregation receives values `4`, `1`, and `7`. What quantity does it produce?
3. When would `count` be a more accurate aggregation than `sum`?
4. Why does a new usage-based project need to read current Stripe product guidance before implementing Billing Meters?
5. Name at least four fields or facts your usage pipeline should retain for audit and retry safety.
6. Why should the backend determine the customer and billable quantity rather than trusting the browser?
7. A package costs `$2` per 500 units, with partial packages rounded up. Calculate the charge for 501 units.
8. Why might a meter summary or upcoming invoice not immediately show a recently reported event?
9. What is the difference between preserving raw usage records and sending pre-aggregated batches?
10. Give two tests that probe pricing boundaries or period-close behavior.

### Exercise answers

1. `2,500 × $0.003 = $7.50` before taxes or adjustments.
2. `4 + 1 + 7 = 12` units.
3. When each event represents one billable occurrence and the value field is not meaningful, such as counting successfully completed jobs.
4. Stripe currently recommends Metronome for new usage-based integrations and documents Billing Meters mainly for existing integrations. Product capabilities and guidance change, so check the current official docs.
5. Examples: internal event ID, customer mapping, quantity and unit, event timestamp, delivery status, retry count, and correction/audit history.
6. The browser is under customer control and can be modified. Server-side validation ties usage to a real successful action and authorized customer.
7. `ceiling(501 / 500) = 2` packages, so the charge is `$4`.
8. Meter events are processed asynchronously; aggregation and invoice previews can lag behind recently submitted events.
9. Raw records preserve each billable action for audit and replay. Pre-aggregation reduces API calls by reporting a combined quantity, but the system still needs trustworthy source records and a clear deduplication strategy.
10. Examples: test 499/500/501 units; test events arriving just before and after invoice finalization; test retry after timeout; test zero usage.

## Worked challenge: meter successful document exports

**Scenario:** A document product wants to charge `$0.01` for each successful export. Failed exports should not count. Usage should be auditable, and retrying a job must not charge twice.

**Solution outline:**

1. Check current Stripe usage-based billing guidance and compare Metronome with Billing Meters. Use Billing Meters only if it fits an existing or otherwise suitable integration under current guidance.
2. Define the billable event as `document_export_succeeded`; define one event as one exported document. Explicitly exclude failed and canceled jobs.
3. After an export succeeds, have the server write a durable event with a unique export-job ID, customer mapping, quantity `1`, and timestamp.
4. A worker sends the event using the configured event name and payload mapping. Reuse the same stable identifier for retries of that export job.
5. Store delivery outcomes, retry transient failures with backoff, and alert on permanent validation errors or a growing backlog.
6. Reconcile the sum of successful export records with reported billable usage. Investigate mismatches rather than silently editing historical totals.
7. Test success, failure, timeout after success, duplicate queue delivery, late delivery, unknown customer mapping, and package/tier boundaries if pricing later changes.
8. Show customers the unit price and a useful usage history; make billing-period and correction policies clear.

## Key takeaways

- Usage pricing bills measured consumption; define each unit and boundary precisely.
- Stripe currently recommends evaluating Metronome for new usage-based integrations; Billing Meters remain supported for existing integrations.
- A meter's event name, customer mapping, value, and aggregation formula must agree with your event producer.
- Preserve durable source records, use stable event identity, retry safely, and reconcile totals.
- Meter processing can be asynchronous. Test invoice timing, failure recovery, and pricing boundaries.

## Official references

- [Stripe usage-based billing and Metronome](https://docs.stripe.com/billing/usage-based)
- [Basic usage-based billing overview](https://docs.stripe.com/billing/subscriptions/usage-based)
- [Pay-as-you-go implementation guide](https://docs.stripe.com/billing/subscriptions/usage-based/implementation-guide)
- [Record usage with the API](https://docs.stripe.com/billing/subscriptions/usage-based/recording-usage-api)
- [Meter Event API](https://docs.stripe.com/api/billing/meter-event/create)
- [Compare Billing Meters and Metronome](https://docs.stripe.com/billing/subscriptions/usage-based/compare-metronome)
