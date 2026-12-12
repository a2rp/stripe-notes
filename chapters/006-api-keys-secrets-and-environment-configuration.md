# 6. API keys, secrets, and environment configuration

An API key identifies and authorizes an application when it talks to Stripe. A key is not just a string needed to make code run: it is a credential that must be stored, delivered, rotated, and protected. This chapter explains the key types you will encounter, where each belongs, how to configure development safely, and what to do if a secret is exposed.

The examples use placeholder values only. Never paste a real Stripe secret into this course, a chat, an issue, a screenshot, a source file, or a terminal command that might be recorded in shell history.

## Learning goals

After this lesson, you should be able to:

- distinguish publishable and secret keys;
- keep secret credentials out of browser code and version control;
- load configuration safely in a Node.js application;
- add local secret files to `.gitignore` and check that they are not tracked;
- understand why test and live keys must not be mixed;
- explain a basic process for rotating an exposed key.

## What a key does

When a trusted server makes a Stripe API request, it authenticates the request with a secret key. Stripe uses the credential to determine which account and environment the request belongs to and what the caller can do. A publishable key is designed for client-side use in Stripe.js integrations. It is not a substitute for a secret key and does not authorize arbitrary server-side operations.

The exact capabilities and key-management controls depend on Stripe's current account settings. Read Stripe's current API key documentation before changing keys or access controls.

Typical key names reveal their purpose and environment. For example, publishable test keys have a `pk_test_` prefix and secret test keys have an `sk_test_` prefix. Prefixes are useful clues, not a reason to expose or casually copy a secret. Treat every secret key as confidential, including test secrets.

## Where each key belongs

| Credential | Typical location | Safe to expose to browser? |
|---|---|---|
| Publishable key | Client configuration for a Stripe.js flow | Yes, when the integration calls for it |
| Secret key | Server-side Stripe SDK or API client | No |
| Webhook signing secret | Server-side webhook verification configuration | No |
| Restricted key | A server-side integration limited to specific permissions, if supported and appropriate | No |

Never put secret keys in HTML, JavaScript bundled for a browser, mobile app binaries, public repository files, client-side logs, or frontend environment variables that are compiled into a downloadable bundle. A secret placed in a browser is public, regardless of whether the page source looks minified or difficult to read.

## Local development with environment variables

Environment variables separate configuration from source code. A local `.env` file can be convenient during development if it stays on your machine and is excluded from Git.

Example `.env.example` file, which contains placeholders and can be committed:

```dotenv
APP_ENV=development
STRIPE_MODE=test
STRIPE_PUBLISHABLE_KEY=pk_test_replace_me
STRIPE_SECRET_KEY=sk_test_replace_me
STRIPE_WEBHOOK_SECRET=whsec_replace_me
```

The actual local `.env` contains the values assigned to your own test environment. Add it to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

Git ignore rules prevent new untracked files from being added by accident; they do not remove a file that is already tracked. If `.env` was previously committed, remove it from the Git index and follow the credential-rotation procedure. Deleting the file in a later commit does not erase it from earlier history or invalidate the exposed key.

## Load and validate configuration on the server

Read settings once during server startup and fail early if required values are missing. This is safer than discovering halfway through a checkout that the server has no usable credentials.

```js
function requiredSetting(name) {
  const value = process.env[name];
  if (!value) throw new Error(`Missing required environment setting: ${name}`);
  return value;
}

const stripeMode = requiredSetting("STRIPE_MODE");
const stripeSecretKey = requiredSetting("STRIPE_SECRET_KEY");
const publishableKey = requiredSetting("STRIPE_PUBLISHABLE_KEY");

if (stripeMode !== "test" && stripeMode !== "live") {
  throw new Error("STRIPE_MODE must be test or live");
}

const looksLikeTestSecret = stripeSecretKey.startsWith("sk_test_");
const looksLikeLiveSecret = stripeSecretKey.startsWith("sk_live_");

if (stripeMode === "test" && !looksLikeTestSecret) {
  throw new Error("Test environment is not configured with a test secret key");
}
if (stripeMode === "live" && !looksLikeLiveSecret) {
  throw new Error("Live environment is not configured with a live secret key");
}

// Initialize the Stripe SDK on the server with stripeSecretKey.
// Do not print stripeSecretKey in logs or return it from an API route.
```

This is a simple guard, not complete secret management. Do not assume a prefix check proves that a key is valid, authorized, or appropriate for a deployment. It only helps catch a common configuration mismatch. Protect the secret with the platform's secret storage and access-control features.

Your frontend should receive only the publishable key it needs. For example, a server-rendered page can expose a publishable key through a safe configuration field. It should never serialize `stripeSecretKey` into the page.

## Production secret storage

For deployed applications, use the secret-management facility provided by your cloud host or deployment platform. Prefer controls that support:

- access limited to the production service and selected operators;
- encrypted storage and transport;
- audit history for reads and changes;
- separate values for development, staging, and production;
- controlled updates and deployment restart or reload behavior;
- clear ownership and a recovery process.

Avoid putting secrets into container images, checked-in YAML, build logs, public CI output, or command-line arguments visible to other users. Make sure your CI system masks secret values, but do not rely on masking as permission to print them.

## Separate credentials by environment and purpose

At minimum, keep test and live credentials separate. Use distinct configuration for local development, staging, and production. Where the integration and account support narrower credentials, consider using restricted keys for services that need less access. A read-only reporting task, for example, should not automatically receive a credential with broad write permissions.

Do not share one production secret across every developer laptop. A shared secret makes access difficult to audit and increases the impact of one lost device. Use individual access mechanisms and an approved secrets system where possible.

The publishable key and secret key must also match the same intended environment. A test browser configuration paired with a live server key is a dangerous mismatch. Add a startup or deployment check that fails closed instead of silently using a different environment.

## Rotation and key lifecycle

A key lifecycle includes creation, secure delivery, use, review, rotation, and revocation. Rotate a key when it is exposed, when access should be removed, or when required by your organization's schedule or security policy. Follow the current Stripe procedure and coordinate the change so all dependent services receive the new value before the old one is revoked, unless an active exposure requires urgent action.

A planned rotation typically looks like this:

1. Identify every service and environment that uses the credential.
2. Create or provision a replacement using the approved Dashboard or secret-management process.
3. Update the secret store and deploy the dependent services.
4. Confirm requests use the new credential and monitor errors.
5. Revoke the old credential when safe and verify it is no longer used.
6. Record the change without recording the secret value itself.

Do not copy keys into long-lived notes or tickets as a reminder. Record a secret name or reference instead.

## If a secret is exposed

Treat a published secret as compromised, even if you believe it was visible for only a short time or it was a test key. Follow your incident policy. A general response is:

1. Notify the people responsible for the Stripe account and application security.
2. Revoke or rotate the exposed credential promptly according to Stripe's current instructions.
3. Update every authorized service that still needs access.
4. Check relevant account activity and application logs for unexpected requests.
5. Remove the secret from current files and prevent repeat exposure; if it entered Git history, address the repository history as well.
6. Review CI logs, deployment artifacts, screenshots, and other places the value may have been copied.
7. Document the incident using a credential identifier or timestamp, never the secret itself.

Deleting a key from a file is not enough. An attacker may already have copied it, and a key in Git history remains visible to anyone who can access that history until the credential is revoked. For an active live-key exposure, use the account's current emergency process rather than waiting for a routine cleanup.

## Safe logging and debugging

Useful logs report what happened without printing secrets. Prefer:

```text
environment=test
operation=create_payment_intent
internal_order_id=ORD-447
stripe_request_id=req_...
result=configuration_error
```

Avoid:

```text
Authorization: Bearer <secret key>
full environment dump: {...}
full request headers and customer payload
```

Also avoid logging webhook signing secrets, client secrets, full card numbers, security codes, or authentication material. Redact credentials in exception reporting and HTTP tracing tools. Establish retention limits so logs do not become an unnecessary customer-data archive.

## Exercises

Try the questions, then check the answers.

1. Which Stripe key is designed for a browser integration, and which belongs on a trusted server?
2. Can a test secret key be committed because it cannot charge a real card? Explain.
3. What is the difference between `.env.example` and `.env`?
4. Your `.env` file appears in `git status` even though you added it to `.gitignore`. What is a likely reason?
5. Why should a frontend build not contain a secret key in its environment configuration?
6. A staging deployment is accidentally configured with live credentials. Name two defenses that can catch or limit the mistake.
7. What should you do if a real secret was pushed to a public repository?
8. During a planned rotation, why should you identify every dependent service before revoking the old key?
9. Give three examples of useful debugging information that do not require printing a secret.

### Exercise answers

1. A publishable key may be used in the browser when required by the integration; a secret key must remain server-side.
2. No. A test secret is still a credential that can access or modify test resources and teaches an unsafe practice. Keep all secret keys out of source control.
3. `.env.example` contains safe placeholder names and is intended to document required settings. `.env` contains local values and should be ignored and kept private.
4. Git may already track the file. Ignore rules do not untrack existing files. Remove the file from the index and rotate any credentials that were exposed.
5. Browser bundles can be downloaded and inspected. Anything included in a frontend build must be treated as public.
6. Validate mode/key prefixes at startup and use deployment-specific secret stores with restricted access; a staging policy can also reject live configuration.
7. Treat the key as compromised, notify the responsible team, rotate or revoke it, update dependent services, inspect activity, and clean the repository and logs. Removing the text alone does not invalidate it.
8. A service that still depends on the old key may fail after revocation. Inventory, staged update, verification, and then revocation reduces avoidable outage risk.
9. Environment label, operation name, internal order ID, Stripe request ID, sanitized error type, endpoint, or timestamp.

## Worked challenge: repair a leaked-key configuration

**Scenario:** A developer accidentally committed `.env` containing a test secret. The same file is used on two laptops. A staging job reads production settings from a shared CI variable, and a startup log prints the full configuration object.

**Solution:**

1. Treat the committed test secret as exposed. Notify the account owner and rotate or revoke it through the approved Stripe process.
2. Search the repository, Git history, CI output, build artifacts, and issue attachments for copies. Remove the file from current code and follow the repository's history-removal policy where appropriate, while remembering that history cleanup does not replace rotation.
3. Add `.env` and local secret files to `.gitignore`. Commit only a placeholder `.env.example` and document how a developer obtains their own test configuration.
4. Replace the shared laptop secret with individually managed local configuration or an approved developer secret tool.
5. Split staging and production secrets into separate protected CI/deployment environments. Restrict which workflows and operators can read production values.
6. Change startup logging to report only safe facts, such as `STRIPE_SECRET_KEY present=true`, environment, and mode. Never dump `process.env`.
7. Add a startup check that rejects test/live mismatches and tests that assert secret values do not appear in logs.
8. Review account activity for unexpected use and document the incident with timestamps and credential identifiers, not the key.

This repair addresses both immediate exposure and the conditions that made it easy to repeat.

## Key takeaways

- Publishable keys and secret keys have different intended locations and capabilities.
- Secret credentials stay on trusted servers and in protected secret storage.
- Keep `.env` out of Git; commit only a placeholder example.
- Separate environments, limit permissions, and validate configuration before making requests.
- If a secret leaks, rotate it; deleting text from the latest file does not revoke access.
- Logs should include useful request context and exclude credentials and unnecessary customer data.

## Official references

- [Stripe API keys](https://docs.stripe.com/keys)
- [API key best practices](https://docs.stripe.com/keys#limit-access)
- [Stripe security guide](https://docs.stripe.com/security/guide)
- [Use restricted API keys](https://docs.stripe.com/keys#restricted-api-keys)
- [Stripe webhook signature verification](https://docs.stripe.com/webhooks/signature)
