# 47. Handle Connect webhooks and account context

Connect platforms receive events about activity on the platform account and activity on connected accounts. The objects can look similar but belong to different Stripe account contexts. If your handler retrieves or updates an object in the wrong context, it might fail, read the wrong resource, or attach an action to the wrong seller.

This chapter explains webhook scope, event payload choices, account context, and a safe processing flow. It builds on the webhook signature and event-processing patterns in Chapters 26–29. Current Stripe docs distinguish event destinations for your own account and connected accounts, and new Connect integrations should check the Accounts v2-specific guidance.

## Learning goals

After reading, you should be able to:

- distinguish platform-owned resources from connected-account resources;
- decide which event destination scopes a Connect integration needs;
- explain why object IDs alone may not identify the account context;
- process an event in a durable, idempotent worker;
- understand how snapshot and thin event payloads differ;
- troubleshoot missing events and incorrect account-context lookups.

## 1. Two event scopes

When configuring Connect webhooks, decide which account owns the resources that should produce events:

- **Your account / platform scope:** Events for resources owned by your platform account. This can include platform customers, platform-created charges, destination charges, and separate charges and transfers.
- **Connected-account scope:** Events for resources belonging to connected accounts. This can include direct charges and other resources created on a connected account. Depending on account API version, this scope can also report relevant connected-account lifecycle information.

Many platforms need both scopes. A direct charge is created on a connected account, while an indirect charge such as a destination charge is created on the platform. Subscribing to only one scope can make the application appear to “miss” important events even though Stripe delivered everything configured for that destination.

For Accounts v2, Stripe's current docs specify that a connected-account event destination scope receives snapshot events for Account objects representing connected accounts; other account lifecycle and event details can differ from older v1 patterns. Read the current Connect webhooks page for the API namespace you use.

## 2. Map each resource to its owner

Before configuring destinations, make an event ownership table for your product:

| Business action | Example resource | Likely owner/context to evaluate |
| --- | --- | --- |
| Customer pays a seller through a direct charge | PaymentIntent/Charge | Connected account |
| Customer pays through a destination charge | PaymentIntent/Charge | Platform account |
| Platform creates a separate transfer | Transfer | Platform account |
| Seller receives an external payout | Payout | Connected account, with event scope configured accordingly |
| Seller account submits new verification data | Connected account object | Connect account lifecycle event scope/version rules |

The table is a starting point, not a complete event catalog. Confirm the owner for each object based on the charge type and current API behavior. In your database, store both the Stripe object ID and the relevant account context. An ID such as `pi_...` should not be treated as sufficient context in a multi-account platform.

## 3. Event destination and payload choices

Stripe's current event destination setup supports **snapshot** and **thin** payload formats. A snapshot event contains an object snapshot rendered according to the event's API version. A thin event is a notification with a reference to an object, and your handler fetches current data when needed. Current Stripe guidance says thin events are recommended for most new integrations, while snapshots are useful when an integration needs the complete Event object payload or prior attributes without an extra API request.

Choose a payload style based on your needs and SDK support. Do not assume all events use the same shape. Keep event type matching explicit, and when using thin events, fetch the related object through the recommended SDK/API method. If the SDK does not yet have a generated class for a new event, handle its type safely rather than rejecting all unknown notifications.

For a Connect event destination, use the correct event source scope in the Dashboard or API. The exact API field and supported event types vary by API version and event format. The Stripe docs show `@self` for resources in your account and `@accounts` for resources belonging to connected accounts in event destination configuration.

## 4. Safe event processing pattern

The HTTP endpoint should do as little work as possible:

1. Read the exact raw request body.
2. Verify the Stripe signature with the endpoint's signing secret.
3. Determine the event type and account context from the verified event.
4. Persist the event ID, payload/reference, account context, and receipt time to a durable inbox.
5. Return a successful response promptly after durable acceptance.
6. Let a worker process the event with idempotent business actions.
7. Retrieve current data using the correct account context if the event snapshot is incomplete or stale.
8. Record outcome, retry transient failures, and alert on repeated failures.

This separates webhook delivery from slower work such as updating a seller ledger or sending a notification. If your endpoint returns success before the event is durably recorded, a process crash can lose work. If it waits for every downstream service, timeouts can cause unnecessary redelivery.

## 5. Account context is part of the lookup

For each event, your handler should know whether the object belongs to the platform or a connected account. Depending on event format and API version, the event includes account context or the connected account is represented in event metadata. Use the documented field and SDK support; do not infer context from the object ID prefix or customer-supplied values.

When retrieving a connected-account object, make the API request in the appropriate account context using the supported Connect request option/header or the current Accounts v2 context mechanism. When working with an event from an organization or using thin events, current Stripe SDK guidance can require context propagation for follow-up API requests. The event's verified context is security-sensitive: validate that it maps to an account your platform knows before performing any local action.

Example conceptual flow:

```text
verified event
    ├── type: payment_intent.succeeded
    ├── account context: acct_connected_123
    └── object reference: pi_example
            ↓
load local seller mapped to acct_connected_123
            ↓
retrieve/use the PaymentIntent in that account context
            ↓
deduplicate event and fulfill the matching order
```

For a platform-created destination charge, the event context may instead be your platform account, and the connected account appears as a destination/transfer relationship. Use the charge model to interpret the event correctly.

## 6. Select only needed events

Subscribing to every event creates noise and increases maintenance. Start with a list of product decisions your platform must make. Examples include:

- payment succeeded or failed;
- refund created or updated;
- dispute opened or changed;
- transfer or reversal created;
- payout created, paid, or failed;
- connected account requirement or capability changed;
- subscription or invoice state changed if the platform bills connected accounts.

Select the events that actually map to these business transitions. Some older `account.updated`-style behavior applies to legacy integration paths, while Accounts v2 uses version-specific account events. Check the event catalog and Connect webhook guide for the exact event types supported by your endpoint and account API version.

## 7. Idempotency, ordering, and current state

Stripe can redeliver events, and events are not guaranteed to arrive in the order your application expects. Use an event inbox table with a unique event ID. For each event, define an idempotent state transition: “mark this payment paid if it is not already paid,” not “increment paid-order count every time a succeeded event arrives.”

When one event makes a later action possible, persist the prerequisite first. For example, a transfer worker should load the current order and seller allocation and verify the payment state rather than assuming a previous webhook arrived first. For events that contain a snapshot, the snapshot reflects the resource at the event's API version and time; retrieve the latest resource if current state is what your decision requires.

## 8. Testing and debugging Connect scope

Use the Stripe CLI or Dashboard to test both platform and connected-account event streams. The CLI provides options to forward events from connected accounts to a local listener; check the current CLI version and command syntax. Test that:

- a direct-charge event reaches the connected-account destination;
- a destination-charge event reaches the platform destination;
- transfer and payout events are observed in the intended context;
- duplicate deliveries do not duplicate fulfillment or transfers;
- a request in the wrong account context fails safely and creates an actionable alert;
- an unknown connected account context is quarantined rather than applied to another seller;
- the raw body is preserved for signature verification;
- snapshot and thin event flows are handled with their correct parser.

When an event is missing, inspect the event destination scope, enabled event list, event payload format, live/test mode, API version, and Workbench delivery status. A successful `2xx` only confirms that the endpoint accepted delivery; verify that your worker completed the intended business action too.

## Common mistakes

- **Configuring only platform events:** Direct-charge and connected-account lifecycle events may use a connected-account scope.
- **Configuring only connected-account events:** Platform-owned destination charges, transfers, or customers may use platform scope.
- **Treating an object ID as globally sufficient:** Store account context with the resource ID.
- **Using the wrong account context on API retrieval:** Retrieve the connected resource in its owner context.
- **Assuming all event payloads are identical:** Snapshot and thin events need different handling.
- **Trusting an unverified context value:** Verify the signature and confirm the account maps to your platform.
- **Doing slow work before returning:** Persist first, acknowledge promptly, and process asynchronously.
- **Assuming events arrive once and in order:** Deduplicate and design order-independent transitions.
- **Subscribing to all event types:** Choose a deliberate, minimal event set and add events as requirements arise.

## Exercises

Answer first, then check the key.

1. What is the difference between platform scope and connected-account scope?
2. Why might a platform with direct and destination charges need both event scopes?
3. Which account context is associated with a direct charge?
4. What should your application store along with a Stripe object ID?
5. What is one major difference between snapshot and thin events?
6. Why should a webhook endpoint persist the event before returning `2xx`?
7. A verified event identifies an account ID that is not in your database. What is a safe response?
8. Why is it unsafe to assume a `payment_intent.succeeded` event will always arrive after another related event?
9. Name four checks to make when an expected Connect webhook seems missing.
10. How should an API request retrieve an object owned by a connected account?

### Exercise answers

1. Platform scope reports resources owned by your platform; connected-account scope reports resources owned by participating connected accounts, subject to API version and event type.
2. Direct charges are created on connected accounts, while destination charges are created on the platform. Other resources such as transfers and payouts also have their own ownership contexts.
3. The connected account where the direct charge is created.
4. The owner/account context, along with your local order/seller mapping and relevant status history.
5. A snapshot includes an event-time object snapshot; a thin event is a notification/reference and usually requires retrieving current related object data.
6. If the process crashes after returning success but before durable storage, Stripe may consider the event delivered and the business action can be lost.
7. Quarantine or reject it for investigation, log a safe diagnostic, and do not map it to another seller or perform financial actions.
8. Events can be delivered in different orders and may be retried; each handler must verify current prerequisites and tolerate duplicates.
9. Destination scope, enabled event types, test/live mode, payload format, API version, endpoint URL, signing secret, and Workbench delivery attempts are examples.
10. Use the appropriate Connect account context or current API v2 context mechanism in the server-side request, following the account/API version's official docs.

## Worked challenge: missing direct-charge success events

**Scenario:** A marketplace sees direct-charge payments succeed in Stripe, but its application never marks the corresponding seller orders paid. Destination-charge orders work normally.

**Solution outline:**

1. Confirm the seller payments are direct charges created on connected accounts, while destination charges are platform-owned.
2. Inspect the event destination. If it listens only to platform resources, add/configure the appropriate connected-account event scope and enable the required event types.
3. Confirm events are being created in the same mode (test or live) as the endpoint and that the signing secret corresponds to that exact endpoint.
4. Verify the request signature using the raw body and identify the verified connected-account context from the event according to the API version.
5. Map that account ID to the seller and order in the platform database. If the account is unknown or the mapping is missing, quarantine the event and alert support.
6. Store the event in a durable inbox with a unique event ID, return `2xx`, and process it in a worker.
7. Retrieve the PaymentIntent in the connected account context if necessary, then make the paid transition idempotently.
8. Test a duplicate event, an event from an unknown account, a malformed body, a delayed event, and a retry after a transient database error.
9. Review Workbench delivery status and worker processing status separately; a delivered webhook does not guarantee the application updated the order.

This diagnoses scope separately from delivery and processing, which prevents a misleading “Stripe did not send it” conclusion.

## Key takeaways

- Connect webhooks have platform and connected-account resource scopes; many platforms require both.
- Store account context with every Stripe object reference and use it for API retrieval.
- Thin and snapshot events have different payload handling; follow the API-version-specific Connect guide.
- Verify, persist, acknowledge quickly, and process with idempotency and out-of-order tolerance.
- Debug delivery configuration and worker execution as separate parts of the event pipeline.

## Official references

- [Connect webhooks](https://docs.stripe.com/connect/webhooks)
- [Receive Stripe events](https://docs.stripe.com/webhooks)
- [Event formats: snapshot and thin](https://docs.stripe.com/events/how-events-work#event-formats)
- [Connect charge types](https://docs.stripe.com/connect/charges)
- [Connect account balances](https://docs.stripe.com/connect/account-balances)
- [Stripe CLI listen and forward](https://docs.stripe.com/cli/listen)
- [Accounts v2 webhooks](https://docs.stripe.com/connect/webhooks?accounts-namespace=v2)
