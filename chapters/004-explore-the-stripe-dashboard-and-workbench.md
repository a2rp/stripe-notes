# 4. Explore the Stripe Dashboard and Workbench

The Stripe Dashboard is the human-facing workspace for managing an account and investigating what happened. You can inspect payments, customers, invoices, disputes, balances, and other resources there. Workbench is the developer-focused area for understanding API activity and events. Exact navigation labels and available tools can change, so use the Dashboard's current navigation and Stripe's documentation when a control has moved.

This chapter teaches a safe way to explore the Dashboard, search for a resource, read a payment record, and investigate an API request without treating a screenshot or a browser redirect as proof that your own application completed an order.

## Learning goals

After this chapter, you should be able to:

- distinguish the Stripe Dashboard from your application's own admin panel;
- check which Stripe account and environment you are viewing;
- search for a payment or customer using a useful identifier;
- read the important fields on a payment record;
- use developer request and event information to form a debugging hypothesis;
- capture enough context for a support or engineering investigation without exposing secrets or unnecessary personal data.

## Dashboard, your app, and Workbench

There are three separate places to keep straight:

1. **Your application** owns your users, orders, inventory, access rights, and fulfillment rules.
2. **The Stripe Dashboard** lets authorized people manage and inspect Stripe resources for an account.
3. **Workbench and developer tools** help engineers inspect requests, events, and integration behavior.

The Dashboard can show that Stripe created or updated a payment object. Your application still needs to associate that object with the correct local order and apply its own fulfillment rules. The two systems have related records, but one is not a replacement for the other.

For example, suppose order `ORD-2048` is for a pair of headphones. Your database might store:

```text
order_id: ORD-2048
customer_id: user_83
stripe_payment_intent_id: pi_...
status: awaiting_payment
```

In Stripe, the PaymentIntent has a Stripe-generated identifier and a payment status. A reliable investigation compares the Stripe object to the local order using a server-stored association. It does not assume that a customer email or amount alone uniquely identifies an order.

## First safety check: account and environment

Before creating, editing, refunding, or investigating anything, confirm which Stripe account you opened and whether you are viewing test data or live data. The Dashboard can expose real customer and financial information to anyone who has access, and actions in live mode can affect real transactions.

Use this short checklist:

1. Confirm the account or business name shown in the Dashboard.
2. Confirm the current mode or environment indicator.
3. Check that the resource you are searching for belongs to that account and mode.
4. For learning and debugging, prefer test data and read-only inspection.
5. Before any live action, follow the organization’s review and authorization process.

Test and live resources are separate. A test customer or payment will not be the same object as its live counterpart, even if you used similar email, amount, or product details.

## A practical Dashboard tour

The exact menu can differ by account and evolve over time, but the underlying resource families are useful to recognize:

| Resource family | Questions it helps answer |
|---|---|
| Payments | Was a payment created? What state is it in? Which payment method and amount were recorded? |
| Customers | Which Stripe customer record is associated with a flow? What saved details or history are available to authorized staff? |
| Products and prices | What catalog items and prices are configured for the integration? |
| Billing and invoices | What subscription or invoice state was recorded? Was an invoice paid, open, or otherwise updated? |
| Disputes | Is there a dispute that needs a timely, documented response? |
| Balances and payouts | What balance activity and payout records exist? |
| Developers / Workbench | What API requests and events can help diagnose an integration issue? |

Treat this as an investigation map, not permission to change a resource. Begin with read-only inspection. If a task requires editing, refunding, or responding to a dispute, verify that you have permission and understand the consequences.

## Search for a resource

Dashboard search is often faster than opening menus one by one. Stripe documents searches using resource identifiers and other matching information. Prefer a stable identifier from your own system or Stripe rather than a broad search such as “John” or “$20.”

Useful examples include:

- a Stripe object ID such as `pi_...` or `cus_...`;
- an internal order ID if you deliberately recorded it as searchable metadata;
- a date range plus a known amount and currency;
- an email address, only when you are authorized to use it and it is necessary.

Searches by amount, date, or email may return multiple results. Time zones, currency conversion, repeated purchases, and shared addresses can make those fields ambiguous. Confirm the result by comparing several independent fields.

### Example investigation

An authorized support engineer receives an internal ticket saying: “Order `ORD-2048` is still marked unpaid, but the customer says the bank shows a charge.” A careful first pass is:

1. Open the correct Stripe account and mode.
2. Find `ORD-2048` in the application database.
3. Read its stored Stripe PaymentIntent ID.
4. Search for that PaymentIntent in the Dashboard.
5. Compare amount, currency, creation time, and current payment state.
6. Inspect relevant request or event details in Workbench if the application and Stripe appear out of sync.
7. Record the conclusion and next action in the support ticket, avoiding full card or bank details.

Do not create a second payment just because the first lookup is confusing. First determine whether the original request succeeded, failed, or is still processing.

## Read a payment record carefully

When viewing a payment, read it as a set of related facts rather than as one big “paid” label. Common questions include:

- What is the Stripe object ID?
- What amount and currency were requested?
- What is its current status?
- Was additional customer action required?
- Is the payment still processing or awaiting a later result?
- Is there a related refund, dispute, or balance transaction?
- Which customer or application record does your own system associate with it?

The available fields depend on the object and integration. A payment state can change over time, and some payment methods take longer to reach a final result. Use the current object state and relevant events; do not infer success from a checkout page being closed, a “thank you” screen, or a client-side message.

## Workbench for API investigations

Workbench is intended to help developers inspect how an integration interacts with Stripe. Depending on the current tools available to the account, request logs can help answer questions such as:

- Did the application make an API request?
- Which endpoint and method did it call?
- Did Stripe return a success response or an error?
- Which request or idempotency identifier can connect a log entry to the application log?
- Did a relevant event get created or delivered?

Read a request log in context. A failed request can point to an invalid parameter, permission issue, wrong environment, or a temporary condition. A successful API response proves that Stripe accepted that request; it does not by itself prove that your application stored the result or fulfilled the correct order.

### A useful correlation record

For a test checkout, your server logs might safely record:

```text
internal_order_id=ORD-2048
stripe_request_id=req_...
payment_intent_id=pi_...
result=requires_action
environment=test
```

Use a request ID returned by Stripe when available. Do not log secret API keys, full card data, security codes, authentication secrets, or entire customer records. Follow your data-retention and privacy rules when recording identifiers.

If a request fails, preserve the error type, request ID, endpoint, time, and a sanitized description of the operation. Those details are more useful for debugging than copying a secret header or a full payload containing personal information.

## Events are a timeline, not an instruction to trust blindly

Events help explain that a Stripe resource changed. Workbench and the Dashboard can help developers inspect events, while a properly verified webhook endpoint is how an application receives events for its own automation. Seeing an event in a dashboard does not mean your webhook handler processed it successfully.

When investigating a mismatch, distinguish these questions:

1. Did Stripe create the event?
2. Was it delivered to the expected endpoint?
3. Did your endpoint verify it and return a successful response?
4. Did your application process it idempotently and update the correct local record?

This distinction will be developed further in the webhook chapters. For now, remember that dashboard observation and application processing are separate steps.

## A safe investigation worksheet

Use a small worksheet when a payment looks wrong:

```text
Stripe account and mode:
Internal order ID:
Stripe object ID:
Expected amount and currency:
Observed Stripe status:
Relevant request ID / event ID:
Application status:
What is confirmed:
What is still unknown:
Next safe action:
```

Write only information needed for the investigation. Limit access to the worksheet according to your organization's policies. If you are practicing, use fake data and test mode.

## Common mistakes

- **Forgetting the environment:** A test payment cannot explain a live order, or vice versa.
- **Searching only by amount:** Many unrelated purchases can share an amount.
- **Treating the Dashboard as your order database:** Stripe does not know every rule in your application.
- **Assuming a successful API response equals a fulfilled order:** Your server may still fail before saving or fulfilling it.
- **Treating an event as a webhook delivery:** Event creation, delivery, and application processing are different steps.
- **Copying secrets into a ticket:** Share request IDs and sanitized errors, not credentials.
- **Taking an action while investigating:** Start read-only and confirm context before refunds or other changes.

## Exercises

Try each question first, then compare your answer.

1. A payment appears in test mode, but the customer says they paid on the live website. What should you check before drawing a conclusion?
2. You have an internal order ID but no Stripe ID. What local record should you inspect first, and why?
3. Two payments have the same amount and were created minutes apart. Name three additional fields or identifiers you can compare.
4. Workbench shows a successful API response, but the order is still unpaid locally. Give two possible places where the failure may have occurred after the Stripe request.
5. A dashboard event exists, but the application did not update. What are the four separate event-processing questions from this chapter?
6. What information is useful in a sanitized debugging ticket, and what must never be included?
7. A coworker asks you to issue a refund while you are only trying to find a payment. What should you do before changing anything?

### Exercise answers

1. Confirm the correct Stripe account and mode, then find the live resource using the application’s stored Stripe ID. Test and live objects are separate.
2. Inspect the application database or order service for the payment record linked to that order. The local system should own the mapping between its order ID and Stripe’s object ID.
3. Compare the Stripe object ID, customer or internal order association, currency, timestamp, payment method details, and status. Use only fields needed and permitted for the investigation.
4. The application might have failed to save the returned PaymentIntent ID or state, or it might have failed during a later webhook or fulfillment step. A successful Stripe response does not prove local persistence.
5. Did Stripe create the event? Was it delivered to the intended endpoint? Did the endpoint verify and acknowledge it? Did the application process it idempotently and update the correct record?
6. Include environment, internal order ID, Stripe object or request ID, endpoint, timestamp, sanitized error, and what is confirmed. Never include secret keys, full card data, security codes, or authentication secrets.
7. Confirm the correct account, mode, payment, amount, refund policy, authorization, and effect on the order. Investigation alone does not authorize a financial action.

## Worked challenge: investigate an order mismatch

**Scenario:** Your test application says `ORD-3051` is unpaid. The developer sees a successful Stripe request in Workbench, but no confirmation email was sent.

**Solution approach:**

1. Find `ORD-3051` in the local database and verify that it is a test order. Check whether a Stripe object ID was stored.
2. Open the matching test PaymentIntent in the Dashboard and inspect its current state, amount, and currency. Do not create a duplicate payment.
3. In Workbench, identify the successful request and its request ID. Confirm it refers to this exact order by checking the application logs and the PaymentIntent ID.
4. If the PaymentIntent is not in a final successful state, the application should not mark the order paid or send a fulfillment email. Continue the payment flow according to its state.
5. If the PaymentIntent succeeded, check whether the application received and processed the relevant event, whether its event handler found the correct order, and whether the email job failed separately.
6. Record a concise sanitized incident note: test mode, internal order ID, Stripe object ID, request/event IDs, confirmed state, and the remaining failing component.

The outcome is not “the Dashboard says success, so send the email.” It is a traceable explanation of which system step is confirmed and which one still needs repair.

## Key takeaways

- Confirm account and mode before investigating or changing resources.
- Use stable identifiers and compare several fields when searching.
- Use the Dashboard to inspect Stripe-side resources; use your own database to inspect application orders.
- Use Workbench request and event details as evidence, then trace whether your application persisted and processed the result.
- Keep investigations read-only until an authorized next action is clear, and never expose secrets or raw payment credentials.

## Official references

- [Search in the Stripe Dashboard](https://docs.stripe.com/dashboard/search)
- [Stripe Dashboard overview](https://docs.stripe.com/dashboard)
- [Stripe Workbench](https://docs.stripe.com/workbench)
- [Stripe API events](https://docs.stripe.com/api/events)
- [View test payments in the Dashboard](https://docs.stripe.com/testing)
