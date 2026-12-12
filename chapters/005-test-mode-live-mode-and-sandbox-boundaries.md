# 5. Test mode, live mode, and sandbox boundaries

Stripe integrations have a boundary between test activity and real financial activity. Test mode lets you exercise an integration with simulated data and test payment details. Live mode is for real business operations and real customer transactions. Treat the boundary as a security and operational control, not as a cosmetic switch in the Dashboard.

This chapter gives you a practical method for keeping environments separate, preventing test code from affecting real customers, and investigating the common “I can’t find my payment” problem caused by looking in the wrong mode.

## Learning goals

By the end, you should be able to:

- explain what test and live modes are for;
- recognize why test objects and live objects are separate;
- configure separate credentials and data stores by environment;
- avoid accidentally displaying live payment controls in a local test application;
- plan a test matrix without sending real charges;
- review environment separation before a production release.

## What test mode does

In test mode, your application can make Stripe API requests against test resources. You can simulate successful and unsuccessful flows with Stripe-provided test details, inspect test objects in the Dashboard, and exercise integration behavior without treating them as real customer transactions. Test mode is for validating your application logic and integration, not for determining every operational, legal, or real-world outcome.

For example, a test checkout can help verify that:

- your server creates the expected payment object;
- the browser can complete the supported test flow;
- your webhook endpoint receives a test event;
- your database associates the correct Stripe ID with the local order;
- your application handles success, failure, cancellation, or delayed processing states.

Use the current Stripe testing documentation for supported test payment details and scenarios. Do not use real card numbers or real customer payment credentials in tests.

## What live mode means

Live mode is for real Stripe resources and real financial activity. A live payment can affect a customer and your business. Live mode may also involve account readiness, enabled payment methods, operational monitoring, customer support, and other requirements that do not disappear just because the code worked in a test environment.

Before using live mode, verify your account and business setup, integration behavior, policies, support process, and deployment configuration. Stripe availability and requirements vary by region, account, product, and payment method, so consult the current official requirements that apply to your situation.

## Why the data is separate

Test and live data are separate environments. A test Customer, PaymentIntent, Product, Price, or other resource is not the same object as a similarly named live resource. The identifiers may look structurally similar, but they refer to distinct records in distinct environments.

That separation is useful: it allows realistic integration practice without changing live data. It also means you must search the correct environment. If you created a test PaymentIntent and then search the live Dashboard for its ID, the record will not appear there.

Do not design your application around the assumption that a test object can be promoted into a live object. When your application goes live, it must use live configuration and create or select the corresponding live resources under a deliberate release process.

## Environment configuration: keep one source of truth per environment

Your application should receive its Stripe configuration from environment-specific settings. A local example might use a `.env` file that is excluded from source control:

```dotenv
APP_ENV=development
STRIPE_MODE=test
STRIPE_SECRET_KEY=sk_test_replace_with_your_test_secret
STRIPE_PUBLISHABLE_KEY=pk_test_replace_with_your_test_publishable_key
STRIPE_WEBHOOK_SECRET=whsec_replace_with_your_local_test_endpoint_secret
```

The values above are examples, not usable credentials. Never commit real secrets. A production environment should receive its own live configuration from a protected secret manager or deployment settings, not from a developer’s laptop or a checked-in file.

Example Node.js configuration validation:

```js
const required = [
  "APP_ENV",
  "STRIPE_MODE",
  "STRIPE_SECRET_KEY",
  "STRIPE_PUBLISHABLE_KEY",
];

for (const name of required) {
  if (!process.env[name]) {
    throw new Error(`Missing required setting: ${name}`);
  }
}

const isProduction = process.env.APP_ENV === "production";
const mode = process.env.STRIPE_MODE;

if (isProduction && mode !== "live") {
  throw new Error("Production must use the approved live Stripe configuration.");
}

if (!isProduction && mode !== "test") {
  throw new Error("Non-production environments must use test configuration.");
}
```

This check demonstrates a policy boundary. Adapt it to your deployment setup and include a controlled, documented release path. In some organizations, production may be provisioned through a separate deployment pipeline rather than a single `APP_ENV` setting.

Do not log the values of secret variables. A startup log can safely report the environment name and whether a key is present, but it should not print the key itself.

## Separate more than keys

Correct API keys are necessary but not enough. A strong environment boundary considers:

- **Credentials:** test credentials in development and staging; live credentials only in approved production services.
- **Webhook endpoints:** local and staging listeners should use their own endpoint secrets and test events.
- **Databases:** test orders and customers should not be mixed into production records.
- **Frontend configuration:** a browser bundle should receive only the appropriate publishable key, never a secret key.
- **Logs and analytics:** label environment clearly so a test alert is not confused with a live incident.
- **Access:** limit who can read or change production secrets and live Dashboard settings.
- **Email and fulfillment:** test flows should not ship goods, grant paid access, or send confusing messages to real customers.

An environment label should travel with important operational records. For example, your application might store `environment = test` on a test order. Never use this field as the sole authorization control; configuration and server-side checks must also be correct.

## Frontend and backend responsibilities

The publishable key is intended for client-side use where the Stripe integration requires it. A secret key belongs on a trusted server. The browser must never receive a secret key. This rule applies in test mode too: a test secret can still permit someone to create or inspect test resources, and code habits learned with exposed test secrets can later expose live credentials.

Your server should create payment objects using the credentials configured for that environment. The browser should use the matching public configuration. If a page is built with a test publishable key but calls a backend configured with live credentials, the integration is inconsistent and should fail safely rather than guessing.

## Testing without real charges

Build tests that cover the behavior around the Stripe call, not just one happy-path response:

| Scenario | What your app should verify |
|---|---|
| Successful test payment | Correct order association and one fulfillment action |
| Declined or failed test payment | Clear error state; no fulfillment |
| Customer abandons checkout | Order remains unpaid or pending according to your design |
| Additional action required | Application continues the supported confirmation flow |
| Delayed payment result | Do not fulfill prematurely; process the final result later |
| Duplicate request | Safe retry behavior without an accidental second order/payment |
| Webhook delivery retry | Event can be processed idempotently |

The exact test details and expected outcomes depend on payment method and integration. Consult Stripe’s current test documentation rather than hard-coding a remembered card number into a public lesson or production code.

## A release boundary checklist

Before deploying a live integration, review each of these with the people responsible for the service:

1. The deployment target and secret store are the intended production environment.
2. Live credentials are present only in approved production services.
3. The frontend publishable key matches the backend environment.
4. The production webhook endpoint and signing secret are configured correctly.
5. Test credentials and test objects are not used to represent production customers or orders.
6. Database migrations, order reconciliation, retry behavior, and monitoring are ready.
7. A controlled test plan exists for failures and delayed outcomes.
8. Support staff know how to identify account, environment, order, and Stripe object IDs.
9. Any live smoke test has been approved and has an explicit, limited plan.
10. Rollback and incident contacts are documented.

This is a technical checklist, not a substitute for account-specific compliance, legal, or financial review.

## Common environment mistakes

- **Wrong Dashboard mode:** The resource exists, but you are looking in the other environment.
- **Mixed key pair:** A test publishable key is paired with a live server key, or the reverse.
- **Secret in browser code:** A server-only credential is included in a frontend bundle or public repository.
- **Local secret committed:** A developer `.env` file is tracked by Git.
- **Test fulfillment reaches a real system:** A test payment triggers shipping, paid account access, or customer email in production.
- **Shared database confusion:** Test records are written to production tables without clear separation.
- **Assuming test success proves readiness:** A successful simulation does not validate account configuration, monitoring, customer support, or every real-world payment outcome.

## Exercises

Answer from the chapter, then check the key.

1. You created a test Customer and cannot find it in live mode. Is that evidence of a failed request? Explain.
2. Your frontend uses a test publishable key, but the API server has a live secret key. What is wrong with this setup?
3. Which key can be used in browser code, and which key must remain server-side?
4. Name four parts of an environment boundary beyond the API key itself.
5. A local test payment succeeds and your order service sends a real shipping label request. What design boundary failed?
6. Why should a staging event endpoint have a separate signing secret from production?
7. Your production deploy prints the secret key in a startup log. What should you do immediately, and what should you change afterward?
8. Name three payment scenarios a useful integration test plan should cover besides a successful payment.

### Exercise answers

1. No. Test and live resources are separate. Confirm that the request used test credentials and search the test environment for its identifier.
2. The frontend and server are using different environments. The application should fail configuration validation and use a consistent test pair in development or the approved live pair in production.
3. The publishable key may be used by the client as required by the integration. The secret key must remain on a trusted server and in protected configuration.
4. Examples include webhook endpoint secrets, database separation, frontend configuration, logs/analytics, access control, and fulfillment/email side effects.
5. The application did not isolate test side effects from real fulfillment. Use a test fulfillment adapter or environment guard so test payments cannot create real shipments.
6. Each endpoint should verify signatures using the secret assigned to that endpoint. A separate secret isolates environments and prevents test configuration from being mistaken for production verification.
7. Stop further exposure, follow the organization's credential incident procedure, rotate or replace the exposed credential as appropriate, and remove secret logging. Then add redaction and tests that ensure secrets never appear in logs.
8. Examples: failure/decline, abandonment, additional customer action, delayed result, duplicate retry, webhook retry, and refund behavior.

## Worked challenge: design a two-environment configuration

**Scenario:** A small team has local development, a shared staging deployment, and production. Developers need to test checkout and webhooks. Production orders must never be generated from a test transaction.

**One reasonable design:**

| Setting | Local | Staging | Production |
|---|---|---|---|
| Stripe mode | Test | Test | Live |
| Secret storage | Ignored local environment file or developer secret store | Deployment secret store | Restricted production secret store |
| Webhook | Local test listener and its secret | Dedicated staging endpoint and secret | Production endpoint and secret |
| Database | Local test database | Separate staging database | Production database |
| Fulfillment | Fake adapter | Test/sandbox adapter | Approved real adapter |
| Logs | Label `local/test` | Label `staging/test` | Label `production/live` |

**Implementation outline:**

1. Define one validated configuration module that reads environment variables and rejects missing or mismatched settings.
2. Add a startup check that allows only test mode outside production and only live mode in the approved production deployment.
3. Keep secret values out of source control and logs; share access through approved secret management.
4. Configure each webhook destination independently and verify events with that destination's signing secret.
5. Make order records and background jobs environment-aware. A test order must use a fake delivery, messaging, and entitlement adapter.
6. Add automated tests that deliberately try mismatched keys and assert that startup fails safely.
7. Document a production release review and limited smoke-test procedure before enabling real traffic.

The exact architecture can differ, but the invariant is stable: test activity must not have a path to create real financial or fulfillment side effects.

## Key takeaways

- Test and live are separate data environments with different consequences.
- Keep credentials, webhook endpoints, databases, logs, and side effects separated too.
- Pair the frontend publishable key and server secret key from the same intended environment.
- Use test scenarios for more than the happy path, and validate configuration before requests run.
- A successful test flow is one important check, not proof that a live service is production-ready.

## Official references

- [Stripe testing](https://docs.stripe.com/testing)
- [Test mode and live mode](https://docs.stripe.com/keys#test-live-modes)
- [API keys and key safety](https://docs.stripe.com/keys)
- [Set up webhooks](https://docs.stripe.com/webhooks)
- [Stripe security guide](https://docs.stripe.com/security/guide)
