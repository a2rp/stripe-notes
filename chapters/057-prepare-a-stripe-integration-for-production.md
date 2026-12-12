# Chapter 057: Prepare a Stripe Integration for Production

Moving from a sandbox to live payments is a release of a financial workflow. A working demo is not enough: production must use the correct keys and account, handle asynchronous events, protect customer data, recover from errors, and give the team a way to monitor and support transactions. This chapter provides a structured readiness process for a small web integration.

This is an engineering checklist, not a legal, tax, banking, or PCI approval. Your business may have additional requirements depending on its country, product, payment methods, and operating model. Confirm those items with the responsible experts before enabling live payments.

## Learning goals

You will learn to:

- prepare separate live and sandbox configuration;
- review checkout, webhooks, and fulfillment behavior;
- validate failure and recovery paths, not just a successful card;
- configure safe production credentials and event destinations;
- monitor API requests, webhook delivery, and order reconciliation;
- release gradually with an owner, rollback plan, and support playbook.

## 1. Define what “ready” means

Before launch, write down the customer journey and the system actions that count as success. For example:

> The order becomes paid only after payment is confirmed by the server. Fulfillment happens once, even if a webhook is delivered more than once. An interrupted checkout remains pending or recoverable, not falsely paid. Support can locate an order by internal ID and Stripe object ID.

This prevents a common mistake: treating the checkout success page as the only truth. Browser redirects can be interrupted, refreshed, or manipulated. The server must make payment and fulfillment decisions based on verified provider state and a design that accounts for asynchronous events.

Assign an owner for every part of the release: application deployment, Stripe configuration, support, finance/reconciliation, and incident response. A launch without named owners often leaves failed events or customer questions unnoticed.

## 2. Separate live configuration from test configuration

Stripe uses separate credentials for sandbox/test and live environments. In general, your production browser receives the live publishable key, while the trusted server receives the live secret or restricted key. The test environment uses its corresponding test keys. Keep webhook signing secrets separate for each endpoint and environment.

Use explicit names and avoid fallback logic:

| Component | Production setting |
| --- | --- |
| Browser | Live publishable key |
| Server | Restricted live secret key |
| Webhook receiver | Live endpoint signing secret |

The values belong in a protected secret store, never in the repository. The server should fail closed if production credentials are missing or malformed. It must not silently substitute a sandbox key or read a developer's local environment file in production.

Before deploying, verify the key belongs to the intended Stripe account and that the application is not using organization-level or account-level credentials with broader scope than needed. Use a restricted key where supported. Keep credentials in a secrets manager or protected deployment configuration, and restrict who can read or change them.

## 3. Review the payment flow end to end

Walk through the production code and answer:

- Does the server calculate the amount from trusted product and order data?
- Does it validate currency, quantity, availability, and customer ownership?
- Does it use idempotency for operations that may be retried?
- Does the client receive only data intended for that customer, such as the client secret for the correct payment flow?
- Can a customer load or alter another customer's order by changing an ID?
- Does the application handle authentication-required and delayed payment outcomes?
- Is an order fulfilled only after the appropriate verified event or server-side state check?
- Are refunds, cancellations, and partial payments reflected consistently?

For a basic one-time card flow, test success, decline, customer authentication, cancellation, duplicate submit, browser refresh, network timeout, and a delayed webhook. If your product supports bank redirects or other asynchronous payment methods, test their pending, success, and failure states too. Do not assume every payment method confirms immediately.

Use Stripe's supported hosted or client-side collection integration so raw payment details do not pass through your server where possible. Make sure production pages use HTTPS, secrets are never sent to the browser, and webhook signatures are verified.

## 4. Prepare production webhook endpoints

Production webhook endpoints must be publicly accessible over HTTPS. Create an endpoint or event destination in the intended live account/environment and select only event types your application actually handles. Use the current Workbench/Webhooks workflow and current Stripe event documentation to choose payload format and API version. Stripe's current webhook guidance recommends thin events for most new integrations; snapshot events may be useful when a consumer requires the full object at event time or previous attributes.

Checklist for each endpoint:

1. Confirm the URL is the production HTTPS URL, not localhost or a staging URL.
2. Subscribe to required events only, such as the payment or invoice lifecycle events the app handles.
3. Store that endpoint's signing secret in the production secrets manager.
4. Verify signatures using Stripe's library and the raw body bytes.
5. Return a successful 2xx response quickly after safe receipt/recording; move slow downstream work to a queue.
6. Make processing idempotent so retries do not duplicate fulfillment.
7. Monitor delivery attempts and provide a replay/reconciliation procedure.
8. Test endpoint behavior in the correct environment before opening traffic.

Do not reuse the local Stripe CLI signing secret as your production endpoint secret. Do not accept all event types “just in case”; it expands work and creates noise. Keep webhook event handling version-aware and avoid assuming events arrive exactly once or in a strict order.

## 5. Make retries and fulfillment safe

Networks fail. A request may time out after Stripe processed it but before your application received the response. The safe response is not always “create a new payment.” Use a stable idempotency key for the same logical operation, persist the relationship between your order and Stripe object, and define how to look up the final state.

For webhook handling, store event IDs or another deduplication record and guard business actions with database constraints or transactions. Imagine the same payment success event is delivered twice. The customer should not receive two shipments or two entitlements. Use a state transition that only allows a valid transition from unpaid to paid and a unique fulfillment record per order.

Example state sketch:

| Current state | Trigger | Next state |
| --- | --- | --- |
| pending | payment processing starts | processing |
| pending or processing | customer action needed | requires action |
| processing | verified success | paid |
| processing | verified failure | failed; retry may be allowed |
| paid | approved refund completes | partially refunded or refunded |
| paid | fulfillment succeeds | fulfilled |

The exact states vary by product. The important rule is that every transition has a defined source, trigger, and retry behavior. Avoid making a terminal decision from an unverified browser parameter.

## 6. Confirm business and account readiness

Stripe may require account information, capabilities, or business details before certain functions are available. Check the live account's Dashboard for outstanding setup or verification tasks and confirm that your business model and product descriptions accurately match what you sell.

Review operational topics such as:

- customer-facing business name and statement descriptor;
- support contact and refund/cancellation policy;
- shipping and fulfillment expectations;
- subscription terms, renewal timing, and cancellation path if applicable;
- tax calculation and invoicing requirements for your markets;
- accepted currencies and payment methods;
- dispute evidence ownership and response process;
- financial reporting and payout reconciliation;
- privacy notices, PCI validation, and data-retention responsibilities.

These items have legal and regional implications. Engineering should make sure the product behavior matches approved policy, while the relevant business/compliance owners decide the policy itself.

## 7. Test one final production-like rehearsal

Before launch, rehearse the complete release using a sandbox that resembles production configuration. Use the same deployment shape, database migrations, webhook handler version, queues, feature flags, and monitoring. Test the following scenarios:

| Scenario | Expected result |
| --- | --- |
| Successful payment | Correct order becomes paid once and fulfillment runs once |
| Declined payment | Order remains unpaid; customer sees a recoverable message |
| 3DS/authentication | Customer can complete the action and return safely |
| Customer closes tab | Server still handles final provider state correctly |
| Duplicate webhook | No duplicate side effect |
| Invalid signature | No business state change; event is observable as rejected |
| API timeout | Retry/reconciliation does not create duplicate logical payment |
| Refund | Order and support/finance views reflect the refund consistently |
| Delayed payment | Order remains pending until final status is known |
| Webhook outage | Failed delivery is detected and a recovery path exists |

Use Stripe test PaymentMethods or documented test scenarios, never real card details. Do not use test environments for load testing; Stripe's testing guidance points to separate load-testing guidance because rate limits apply.

## 8. Observe the system after release

Prepare a small dashboard or operational view for:

- checkout attempts and completed payments;
- failure and authentication-required rates;
- API errors by category (authentication, permission, rate limit, invalid request, network);
- webhook delivery failures, retries, and handler latency;
- orders stuck in pending or processing beyond expected time;
- duplicate idempotency or duplicate fulfillment protections;
- refund and dispute volume;
- payout and balance reconciliation exceptions.

Use internal order IDs and Stripe request/object IDs for correlation. Avoid logging secret keys, payment details, or unnecessary customer data. Create alerts for meaningful conditions and assign a responder. Too many noisy alerts train the team to ignore the important ones.

Review Stripe Workbench/request logs and webhook delivery logs when diagnosing issues. Keep enough information to distinguish an application bug from an authentication, permission, request, or provider-side problem. Document where the team should look first.

## 9. Use a staged release and have a rollback plan

If your architecture permits, enable production checkout for a limited cohort or behind a feature flag. A staged rollout can reveal configuration and user-experience problems before all customers use the flow. Define what metrics will pause the rollout, who can disable the feature, and what happens to customers with payments already in progress.

Rollback does not mean deleting payment records or abandoning in-flight payments. You may need to disable new checkout while keeping webhooks and reconciliation running for existing payment objects. Preserve the ability to process refunds, respond to disputes, and complete valid orders. The rollback plan should explicitly say which components remain active.

An incident runbook should include:

- how to disable new payment creation safely;
- how to verify that the correct live and webhook credentials are configured;
- where to view API requests and webhook delivery attempts;
- how to identify pending or duplicated orders;
- how to recover missed events or reconcile status;
- who can approve refunds and customer communications;
- how to rotate an exposed key and review resulting activity.

## 10. Production launch checklist

### Application

- Amounts and currencies come from trusted server-side data.
- Authentication and authorization checks protect order access.
- Secrets do not appear in source, browser code, logs, or error pages.
- Idempotency and duplicate event handling are implemented.
- Payment state and fulfillment transitions are explicit and tested.
- The customer experience covers failure, authentication, pending, and refund states.

### Stripe configuration

- Correct live account, live publishable key, and live restricted secret key are configured.
- Required account setup and capabilities are complete.
- Production webhook endpoints use correct HTTPS URLs and their own signing secrets.
- Webhook event selection and payload/version handling match the code.
- API key permissions are reviewed for least privilege.

### Operations

- Support, refund, dispute, and reconciliation owners are identified.
- Monitoring, alerting, and a recovery path are available.
- Deployment, rollback, and key rotation procedures are documented.
- PCI, privacy, tax, and business-policy requirements have been reviewed by the right owners.
- A production-like sandbox rehearsal has passed.

## Exercises with answers

### Exercise 1: The success redirect

The browser reaches a success URL with a query parameter saying the order is paid. Can the server fulfill the order based only on this parameter?

**Answer:** No. The parameter is client-controlled and does not prove payment. The server should use its persisted provider object and verified event/state flow.

### Exercise 2: One key for every environment

Why is it dangerous to let staging fall back to a production key when its own key is missing?

**Answer:** Staging code or test data could create real payments or modify live records. Missing configuration should fail clearly, not use a more powerful environment as a fallback.

### Exercise 3: Webhook timeout

Your webhook handler takes a long time to update an external warehouse. What production design would improve reliability?

**Answer:** Verify the request, durably record or enqueue the event, return a successful response promptly, and process slower work asynchronously with retries and idempotency. Monitor queue and webhook failures.

### Exercise 4: Rollback

During an incident, you disable new checkout. Should you also stop webhook processing for existing payments?

**Answer:** Usually not automatically. Existing payments can still complete or change state. Keep the webhook and reconciliation path operating unless there is a specific security reason to stop it; define the behavior in the rollback plan.

### Exercise 5: Live-key permissions

Your checkout backend only creates and retrieves payment objects for one flow. What should you review before launch?

**Answer:** Confirm which API operations it actually performs, choose a restricted live key with only the required permissions, inspect request logs and failed requests if available, and keep the key in production secret storage.

## Challenge: Write a go-live decision sheet

Prepare a one-page decision sheet for a new Stripe checkout. Include environment configuration, webhook plan, three must-pass scenarios, monitoring metrics, rollback trigger, and named release owners.

### Worked solution

> **Environment:** Production receives the live publishable key in the browser; the backend receives a restricted live secret from the secret manager; the webhook receiver uses the live endpoint's own signing secret. Staging uses an isolated sandbox and fails closed if its key is absent.
>
> **Webhook:** HTTPS endpoint; subscribe only to events the order state machine handles; verify raw-body signatures; save event ID; enqueue slow work; alert on repeated failures.
>
> **Must-pass scenarios:** successful payment gives one paid order and one fulfillment; decline or authentication-required produces a recoverable customer state without false fulfillment; duplicate event/retry produces one logical payment and one fulfillment.
>
> **Monitoring:** payment success/failure and authentication rates, webhook delivery/latency, stale pending orders, API authentication/permission errors, and reconciliation exceptions.
>
> **Rollback trigger:** unexplained duplicate fulfillment, incorrect amount/currency, or sustained webhook processing failure. Disable new checkout through the feature flag but keep existing payment webhooks and reconciliation active.
>
> **Owners:** engineering release owner; Stripe configuration owner; support/refund owner; finance reconciliation owner; security/privacy escalation contact.

The exact thresholds, policy, and business approvals must be chosen by your team. The sheet should be usable during an incident without needing someone to guess what “rollback” means.

## Key takeaways

- Production readiness includes the whole order and event lifecycle, not just a successful card test.
- Pair live publishable and secret keys with the correct live account; store secrets securely and use least privilege.
- Configure a separate production HTTPS webhook endpoint and signing secret; verify and process events safely.
- Retries, duplicates, delayed outcomes, and browser interruption must not create false paid states or duplicate fulfillment.
- Review business, privacy, PCI, tax, support, and reconciliation responsibilities with their owners.
- Monitor API and webhook health, and plan rollback so existing payments can still be reconciled.
- Rehearse production-shaped behavior in a sandbox before enabling real payments.

## Official references

- [Stripe API keys and switching to live mode](https://docs.stripe.com/keys#switch-to-live-mode)
- [Best practices for managing secret API keys](https://docs.stripe.com/keys-best-practices)
- [Receive Stripe events at a webhook endpoint](https://docs.stripe.com/webhooks)
- [Stripe testing](https://docs.stripe.com/testing)
- [Stripe integration security guide](https://docs.stripe.com/security/guide)
- [Stripe Workbench](https://docs.stripe.com/workbench)
