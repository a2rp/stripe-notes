# 38. Create invoices and understand invoice states

An invoice is a record of amounts billed to a customer for products, services, subscription periods, or other invoice items. In Stripe Billing, invoices connect line items, tax/discount calculations, payment collection, and customer communication. An invoice is not the same as a payment: an invoice can exist before payment succeeds, and a zero-due invoice can be paid without a new payment attempt.

This chapter introduces invoice contents, common lifecycle states, automatic vs manual collection, and the events your application may need.

## Learning goals

After this chapter, you should be able to:

- explain how an invoice relates to a subscription and a payment;
- identify common Invoice status values;
- distinguish draft, open, paid, void, and uncollectible states;
- understand finalization and collection at a high level;
- read invoice lines, totals, due amounts, and associated payment references;
- connect invoice events to local entitlements and accounting.

## What an invoice contains

An Invoice can include:

- a customer and, where relevant, a subscription;
- line items from recurring Prices, one-time items, or usage;
- billing period information;
- discounts, taxes, credits, and totals;
- payment collection configuration and due date;
- an associated PaymentIntent or payment record when applicable;
- status transitions and customer-facing document details.

The Invoice object is detailed and changes with API versions. Use the current API reference for exact fields and calculation rules. For reporting, preserve the invoice ID and local relationship rather than attempting to recreate a final invoice from current product settings.

## Common invoice statuses

Stripe's Invoice status can include:

- **`draft`:** invoice is being prepared and can have editable fields depending on configuration;
- **`open`:** finalized and awaiting payment or otherwise outstanding;
- **`paid`:** marked paid according to Stripe's invoice state;
- **`uncollectible`:** the amount is considered unlikely to be collected under the chosen workflow;
- **`void`:** invoice is voided and should not be collected as an active invoice.

These states have specific transition rules. Check the current API reference and Dashboard. An invoice marked paid out of band may not mean Stripe collected a payment through the usual PaymentIntent path; understand how the invoice reached its state before granting access or reconciling money.

## Draft, finalize, and collect

An invoice often begins as a draft, then gets finalized to create a customer-facing bill. Finalization locks or changes some invoice fields and can create a payment object for collection. The exact sequence depends on automatic vs manual invoicing and Billing settings.

Conceptually:

```text
draft invoice -> finalize -> open invoice -> payment attempt -> paid
                                      |                  |
                                      |                  -> remains open/past due after failure
                                      -> void or uncollectible under an explicit workflow
```

Do not assume every invoice follows precisely this timeline. Subscription settings, free invoices, manual collection, trials, credits, and payment methods affect the flow.

## Automatic collection vs send an invoice

With automatic collection, Stripe attempts to collect payment using the configured payment method after the invoice lifecycle reaches the relevant point. With manual collection or send-invoice behavior, the customer may receive instructions to pay by another method or by a due date.

Choose a collection method based on your business and customer needs. It changes the customer experience, reminders, payment timing, and access decisions. Do not mark an invoice paid because an email was sent or a customer said they submitted payment; verify its current state.

## Invoice lines and totals

Invoice totals can include more than the sum of product unit prices. Discounts, credits, taxes, shipping, proration, usage, and currency rules can affect the final amount due. Read the finalized invoice's lines and totals rather than recalculating it in the browser.

Example conceptual breakdown:

```text
Base subscription line       20.00
Proration adjustment          5.00
Discount                     -2.00
Tax                           2.30
Amount due                   25.30
```

This is an illustrative arithmetic example, not a tax or currency calculation rule. Use the actual Invoice object and your accounting/tax procedures.

## Preview vs finalized invoice

An upcoming invoice preview can help show customers the expected next charge or plan-change impact. It is an estimate based on current billing state and may change before finalization if subscription items, usage, discounts, taxes, or payment settings change.

Use a preview for explanation, then use the finalized invoice as the authoritative billing record. Keep customer-facing UI clear about whether an amount is an estimate or a finalized amount due.

## Invoice events and access

Depending on the workflow, useful event types can include invoice creation/finalization, payment success, payment failure, and action required. Event names and behaviors evolve; select the current events needed by your application.

An event handler should verify signatures, deduplicate event IDs, map the Invoice to a local subscription/order, and apply an allowed access transition. An `invoice.paid` event can indicate an invoice was paid or marked paid out of band, so your business may need to inspect related payment data before describing how funds were collected.

## Uncollectible and void are not the same

An uncollectible invoice represents an amount treated as unlikely to be collected under the configured accounting workflow. A void invoice is canceled as a bill that should not be collected. Neither should be used casually as a synonym for a refund. If a customer was already charged, investigate the payment and use the appropriate refund process separately.

## Common mistakes

- **Treating Invoice and Payment as one object:** They are related but distinct.
- **Granting access when a draft invoice exists:** Check final billing/payment state.
- **Assuming `open` means failed:** It can be awaiting an attempt or manual payment.
- **Assuming `paid` always means a card payment succeeded:** It may be marked paid out of band; inspect context.
- **Recalculating totals from current prices:** Use the invoice's final lines and totals.
- **Treating preview as final:** Label previews as estimates.
- **Using void/uncollectible as a refund:** Refunds are separate operations.
- **Ignoring invoice events:** Subscription access often depends on invoice outcomes.

## Exercises

Try these questions, then check the answers.

1. What is the difference between an Invoice and a PaymentIntent?
2. Name five common invoice status values.
3. What generally happens between a draft invoice and an invoice awaiting collection?
4. Why can a finalized invoice total differ from a simple product-price sum?
5. Is an upcoming invoice preview guaranteed to be the final amount? Explain.
6. Why might `invoice.paid` require further inspection in an application?
7. How does void differ from uncollectible at a high level?
8. Does voiding an invoice refund a payment that was already collected?

### Exercise answers

1. An Invoice records billed line items, totals, and due state; a PaymentIntent tracks a payment attempt. The invoice may be associated with a PaymentIntent.
2. `draft`, `open`, `paid`, `uncollectible`, and `void`.
3. It is finalized, then becomes open/awaiting collection or otherwise transitions according to its configuration.
4. Taxes, discounts, credits, shipping, proration, usage, and currency rules can change the total.
5. No. It is an estimate based on current data; changes before finalization can affect it.
6. An invoice can be marked paid out of band or have different payment context. The app should inspect the related records relevant to its business rule.
7. Void means the invoice is canceled as a bill; uncollectible means the amount is treated as unlikely to be collected under the workflow.
8. No. A refund is a separate operation on a collected payment.

## Worked challenge: investigate an open subscription invoice

**Scenario:** A customer says they paid for a monthly plan, but your app shows no access. Stripe shows an invoice with status `open` and a PaymentIntent reference.

**Solution:**

1. Confirm the correct Stripe account/environment and retrieve the local subscription mapping for the customer.
2. Inspect the current Invoice status, amount due/remaining, line items, and associated PaymentIntent state.
3. Determine whether automatic collection is configured or the customer must pay manually. Do not assume an invoice email means payment was collected.
4. Check relevant invoice/payment events and your webhook inbox for delivery or processing failures.
5. If payment requires customer action, provide the approved secure route to complete it. If the payment is processing, keep the order/access in the corresponding pending policy state.
6. If Stripe shows paid but the app remains pending, verify the event signature/ID and repair the local mapping through the normal reconciliation process.
7. Update access only according to your written policy and verified current invoice/payment context.
8. Test open, paid, failed, action-required, manual collection, and duplicate event cases.

The investigation follows the invoice and payment records separately and does not infer payment from an invoice being created.

## Key takeaways

- An invoice is the bill; a payment object records collection activity.
- Understand status, collection mode, line items, final totals, and related payment state.
- Preview amounts are estimates; finalized invoices are the billing record.
- Void, uncollectible, and refund are distinct workflows.
- Use verified invoice events and local mappings to update subscription access.

## Official references

- [Invoice object](https://docs.stripe.com/api/invoices/object)
- [Invoices overview](https://docs.stripe.com/invoicing/overview)
- [Finalize and pay invoices](https://docs.stripe.com/invoicing/integration)
- [Invoice events for subscriptions](https://docs.stripe.com/billing/subscriptions/webhooks)
- [Create an invoice preview](https://docs.stripe.com/api/invoices/create_preview)
