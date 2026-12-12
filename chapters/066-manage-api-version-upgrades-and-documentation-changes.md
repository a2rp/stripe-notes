# Chapter 066: Manage API Version Upgrades and Documentation Changes

Stripe APIs evolve. A new version can add fields, change response shapes, alter defaults, or remove behavior your application depends on. The safe approach is to know which version each part of your integration uses, review the changelog for the products you use, test the target version, and upgrade deliberately.

This chapter describes a repeatable upgrade process. Exact release names, SDK behavior, and Dashboard controls can change. Use Stripe's current Versioning and Upgrade documentation as the source of truth for your project.

## Learning goals

You will learn to:

- distinguish Stripe API versioning from SDK package versioning;
- discover the versions used by API requests and webhook events;
- review changelog entries relevant to your integration;
- test a major version upgrade without changing production behavior blindly;
- coordinate SDK types, endpoint versions, and event payload handling;
- plan staged rollout, rollback, and post-upgrade monitoring.

## 1. Understand the two versions

There are two related but distinct things:

1. **Stripe API version:** controls request behavior and API response shape.
2. **SDK/library version:** controls the client code, helpers, and often the API version used by requests from that library.

Upgrading the SDK package does not always mean your integration immediately uses the newest API schema. Current SDK behavior depends on the language/library and its release. Some strongly typed SDKs pin a fixed API version associated with the SDK release; changing the request API version manually may cause type mismatches. Other SDKs allow a per-client or per-request override.

Webhook events have their own API-version configuration. A snapshot event can use the version selected when the endpoint was created, or the account default if no endpoint version is specified. Thin events have their own model and handler pattern. Therefore, your API requests and webhook payloads may not be using the same version unless you deliberately align and verify them.

## 2. Inventory versions before upgrading

Create a small inventory:

| Component | Version/source | Owner |
| --- | --- | --- |
| Server-side Stripe SDK | package manifest and lockfile | Backend team |
| API request version | SDK default, explicit config, or request header | Backend team |
| Webhook endpoint version/format | Workbench endpoint configuration | Payments team |
| Stripe CLI version | developer/CI environment | Developer experience |
| API version in stored event fixtures | fixture metadata | Test owner |

Use Workbench to inspect the versions used by integrations where available. Review deployment configuration, not just local code: a production account default or endpoint version may differ from a developer's sandbox.

An explicit version policy helps prevent an accidental Dashboard default change from altering requests that were not meant to move. For each service, document the selected SDK and API version, endpoint payload format, and date of last review.

## 3. Understand release types and changelog scope

Stripe's API release process includes regular releases without breaking changes and periodic major releases that can contain breaking changes. Review the current release policy and changelog rather than assuming every version label behaves the same.

For each target version, search the changelog for the products and objects your application uses. A payments integration might need to review changes to:

- PaymentIntents and Charges;
- Checkout Sessions;
- Customers and PaymentMethods;
- refunds and disputes;
- subscriptions, invoices, and entitlements;
- Connect Accounts, transfers, and payouts;
- events, webhook payloads, and error objects.

Do not review every changelog line with equal urgency. First search for resources, parameters, event types, and fields your code reads or writes. Then read surrounding context to understand behavior and migration steps. A response field becoming nullable can break code even when the request itself is unchanged.

## 4. Review your integration's assumptions

Search the codebase for:

- fields that are assumed always present;
- enum values treated as exhaustive;
- logic that depends on default values;
- hard-coded event names or object shapes;
- API version headers or SDK initialization settings;
- webhook fixtures and generated types;
- parsers that reject unknown fields or events;
- retry/error handlers that depend on old error codes.

Prefer tolerant readers where safe: handle optional fields, preserve unknown event types for logging, and make state transitions explicit. Tolerance does not mean silently accepting an unknown payment state as successful. Unknown values should be visible and should not grant value by default.

Example compatibility check:

~~~text
Old assumption: customer.email is always a non-empty string
Safer logic: treat email as optional; use the authenticated local account mapping
              for authorization and display a fallback if email is absent
~~~

## 5. Test the target version in isolation

Before changing production defaults, test the target API version in a sandbox or through the supported per-request/SDK version configuration. Create representative objects and compare:

- request acceptance and validation;
- response field names, types, and nullability;
- event payload fields and event version;
- error categories and messages;
- pagination and expansion behavior;
- idempotency behavior;
- test-mode lifecycle results.

Capture sanitized before/after examples in tests. Do not store actual API keys, full customer data, or live payment payloads in fixtures. Use generated test data and clearly label the API version associated with each fixture.

Run scenarios from your own integration:

- create and retrieve a PaymentIntent or Checkout Session;
- authenticate a test payment if applicable;
- handle success and decline;
- process refund and dispute events;
- create or update a subscription and invoice;
- receive webhooks and verify signature handling;
- process unknown or newly introduced event types safely.

If your application uses Connect, include connected-account context, object ownership, fees, transfers, and webhook scopes in the upgrade test plan.

## 6. Upgrade SDK and API version deliberately

A safe upgrade usually has two separate changes:

1. update the SDK package to a reviewed version;
2. change the API version used by requests and/or webhook endpoints if needed.

Combining both changes in one unreviewed deployment makes failures harder to diagnose. For strongly typed languages, the SDK's types may be tied to its pinned API version. Prefer a compatible SDK release rather than forcing a mismatched API version that the types cannot represent.

Typical staged process:

1. Create a branch and update the SDK lockfile.
2. Review SDK release notes for behavior changes and deprecations.
3. Set the target API version in a non-production environment or isolated client.
4. Update code and generated types for response changes.
5. Update webhook fixtures and endpoint configuration in a sandbox.
6. Run unit, integration, webhook, billing, and Connect scenario tests.
7. Deploy to a limited environment and monitor request/event errors.
8. Roll out gradually and keep a documented rollback plan.

Example version configuration is SDK-specific:

~~~javascript
const stripe = require("stripe")(process.env.STRIPE_SECRET_KEY, {
  apiVersion: "target-version-from-current-stripe-docs"
});
~~~

Treat the value above as a placeholder. Use a version supported by your selected SDK and tested by your integration. Do not copy a release string from an old tutorial.

## 7. Upgrade webhook endpoints with extra care

Changing a webhook endpoint's API version can change snapshot event object structure. The endpoint can also receive events during a deployment, so your handler must not rely on all events switching at one instant.

Before changing a production endpoint:

- record its existing version and payload format;
- identify events handled and fields used by each handler;
- test the new format with sandbox events and the Stripe CLI;
- update parsers, event fixtures, and downstream consumers;
- verify signature handling remains based on raw request bytes;
- make the handler tolerant of retries and duplicate delivery;
- confirm dead-letter and replay paths still work.

If you maintain old and new event versions at once, route each through an explicit adapter into a normalized internal event model. Avoid a pile of scattered version checks throughout business logic.

Conceptual adapter:

~~~text
Stripe snapshot event version A -> adapter A -> internal PaymentSucceeded
Stripe snapshot event version B -> adapter B -> internal PaymentSucceeded
thin event                     -> adapter C -> internal PaymentSucceeded
~~~

Your internal event should include only the stable fields needed by the application, such as provider object ID, local order ID, payment state, currency, amount, and event ID.

## 8. Plan rollback and compatibility

Rollback can mean restoring the prior SDK deployment, switching the explicit request version back, or temporarily retaining an old webhook endpoint/adapter. It does not mean deleting payment events or undoing a valid transaction.

Before rollout, decide:

- which code and configuration can be reverted independently;
- whether the previous SDK supports the target account/API version;
- how queued events from the new version will be processed by old code;
- how to preserve already-created resources;
- who can change endpoint/API settings;
- which error rate or business mismatch pauses deployment.

Keep webhook handlers backward-compatible for as long as old events can be retried or replayed. A rollback to code that cannot parse events already delivered by the newer version can create a second outage.

## 9. Monitor after the upgrade

Compare before and after:

- API request success and error rates by endpoint and version;
- authentication/permission/invalid-request errors;
- webhook signature, delivery, and processing failures;
- missing or unexpected response fields;
- event-processing lag and unknown event types;
- payment, refund, invoice, and subscription outcomes;
- Connect balance, transfer, and payout discrepancies.

Use request IDs and event IDs to correlate issues. Do not log complete objects unless you have a specific need, access control, and redaction. For a sudden increase in payment failures, pause rollout and compare the exact request and response using Workbench logs before altering customer data.

## 10. Documentation and code ownership

Keep a short integration note in the repository or internal runbook with:

- SDK name and supported version range;
- API version used by each service;
- webhook event format and endpoint version;
- changelog entries reviewed for the last upgrade;
- tests run and their result;
- person/team responsible for upgrading;
- rollback steps and alert thresholds.

This makes future upgrades predictable. New team members should not need to infer API version behavior from a lockfile or a Dashboard setting they cannot see.

## Exercises with answers

### Exercise 1: SDK package upgrade

Does upgrading the Stripe SDK package always move every request to the newest API version?

**Answer:** No. Behavior depends on the SDK and language. Some recent SDKs pin an API version associated with the library release; others may use the account default or permit overrides. Check the current Stripe versioning docs and the selected SDK.

### Exercise 2: Webhook payload changed

Your API requests use a newer version, but your webhook object still has an older shape. Why can this happen?

**Answer:** Webhook endpoints have their own API-version/payload configuration and may use an endpoint-specific or account default version. Inspect Workbench endpoint settings and align/test the event handler deliberately.

### Exercise 3: Nullable field

A new version makes a previously required response field nullable. What test should you add?

**Answer:** Add a fixture/contract case where the field is null or absent and assert the application uses a safe fallback without treating the object as paid or authorized by default.

### Exercise 4: Forced API version in a typed SDK

Your Java/.NET SDK types do not include a field required by a newer API version. Should you force the header anyway?

**Answer:** Usually not. The request/response schema can be incompatible with the SDK's types. Use a compatible SDK release or follow Stripe's language-specific upgrade guidance.

### Exercise 5: Rollback with queued events

Why must you check the event queue before rolling back code after a webhook-format upgrade?

**Answer:** Events already received or queued may use the new schema. Old code may fail to parse them. Preserve compatible adapters or a migration path so queued and replayed events can still be processed.

## Challenge: Create an API upgrade plan

Your service uses Stripe Node SDK, Checkout, Billing, and Connect webhooks. The target major release changes an invoice field and a subscription event payload. Write a staged plan with discovery, tests, rollout, and rollback.

### Worked solution

1. Inventory the SDK version, request API version, webhook format/version, and every invoice/subscription field read by the service.
2. Search the Stripe changelog for the target release and record the exact affected field/event semantics.
3. Upgrade the SDK on a branch and set the target API version explicitly in sandbox configuration using a version supported by the SDK.
4. Add before/after fixtures for the invoice field, subscription update event, null/missing values, and unknown event types.
5. Test Checkout payment, subscription creation/renewal/failure, Connect account context, duplicate/out-of-order events, and webhook signature verification.
6. Deploy the application adapter to staging while the production endpoint remains unchanged. Verify metrics and queue processing.
7. Update the sandbox webhook endpoint to the target version, replay test events, and confirm the normalized internal event model is unchanged.
8. Roll out production application code with compatibility for old and new event shapes. Update the production endpoint only after the new handler is healthy.
9. Monitor API errors, webhook lag, invoice/subscription state, payment outcomes, and Connect reconciliation. Pause on thresholds defined before rollout.
10. If problems appear, revert the application/API configuration or route to the previous adapter while preserving support for events already queued. Reconcile affected objects and do not cancel or recreate valid subscriptions blindly.

## Key takeaways

- API versions and SDK package versions are related but not interchangeable.
- API requests and webhook events may use different version settings.
- Review changelog entries for the exact resources, fields, and events your code uses.
- Test target versions in a sandbox and use compatible SDK types.
- Normalize webhook versions through explicit adapters and tolerate unknown values safely.
- Rollback must account for queued/retried events and already-created Stripe objects.
- Record version decisions, tests, owners, and rollback instructions in the project runbook.

## Official references

- [Stripe API versioning](https://docs.stripe.com/api/versioning)
- [Upgrade your Stripe integration](https://docs.stripe.com/upgrades)
- [Stripe changelog](https://docs.stripe.com/changelog)
- [Stripe webhooks](https://docs.stripe.com/webhooks)
- [Set API versions in server-side SDKs](https://docs.stripe.com/sdks/set-version)
