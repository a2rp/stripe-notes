# Chapter 055: Secure Dashboard Access and API Credentials

Your Stripe integration is only as safe as the credentials and people who can control it. A leaked API key can let an attacker make requests as your integration. An overpowered Dashboard user can change account settings or expose customer information. This chapter shows how to give people and software only the access they need, keep credentials out of code, and respond quickly if a secret is exposed.

This is a practical security lesson, not a substitute for your organization's security policy. Review Stripe's current Dashboard screens and key documentation before making production changes because available key types and permissions can evolve.

## Learning goals

You will learn to:

- distinguish publishable keys, secret keys, restricted keys, and webhook signing secrets;
- separate sandbox/test credentials from live credentials;
- choose least-privilege permissions for a service;
- store keys in a secrets vault or protected environment variables;
- grant and review Dashboard team access safely;
- rotate keys and respond to suspected exposure;
- reduce accidental leaks in Git, logs, CI, and local development.

## 1. Credentials are different tools for different jobs

An API key authenticates an API request. Stripe's common account key types include:

| Credential | Typical prefix | Intended location | Treat as |
| --- | --- | --- | --- |
| Publishable key | `pk_test_...`, `pk_live_...` | Browser or mobile app | Public identifier; still use the correct environment |
| Secret API key | `sk_test_...`, `sk_live_...` | Trusted server process | Confidential credential |
| Restricted API key | `rk_test_...`, `rk_live_...` | Trusted server or narrowly scoped service | Confidential credential with limited API permissions |
| Webhook signing secret | Often `whsec_...` | Webhook receiver configuration | Confidential verification secret; not an API key |

Prefixes are useful for recognizing a credential type, but they are not a reason to print or publish a value. Do not share even test secrets casually: test data may still include private customer information or allow unwanted changes inside a sandbox.

A publishable key is designed for client-side use and cannot perform privileged reads or writes. A secret key authenticates server-side requests. A restricted key is a secret key whose permissions can be limited. A webhook signing secret verifies that an incoming webhook was signed for a specific endpoint; it does not authorize general Stripe API calls.

## 2. Separate sandbox and live environments

Stripe sandboxes provide isolated test environments. New development and tests should use test keys from the intended sandbox. Live keys are for real operations. A common mistake is a single environment variable whose value is copied by hand between local, staging, and production environments. That makes it easy to send a test request to the wrong account or to use a live key during development.

Prefer explicit configuration names and environment-specific secret stores:

```text
Local development: STRIPE_SECRET_KEY = sandbox/test secret
Staging:           STRIPE_SECRET_KEY = staging sandbox secret
Production:        STRIPE_SECRET_KEY = live secret, restricted to required actions
```

The application should fail at startup when a required key is absent. It should never silently load a live key as a fallback for missing test configuration. You can also validate the expected environment in deployment configuration and expose a safe environment label in health checks, but never display the key itself.

For browser setup, use the publishable key matching that same environment. A test publishable key paired with a live secret key—or vice versa—will produce confusing errors and can lead to unsafe release mistakes. Keep configuration paired and clearly named.

## 3. Give each service the smallest useful permission set

Imagine a background job that reads disputes and sends a report to your finance team. It does not need permission to create customers, change subscriptions, or move money. A full-access secret key for this job would make a compromise much more damaging than necessary.

Before creating a restricted key, write down:

1. Which service will use it?
2. Which Stripe resources does the service touch?
3. Does it need read access, write access, or both?
4. Could an operation move money, modify account ownership, or make another high-impact change?
5. Who owns the service and will review its access later?

Choose a permission template or individual permissions matching the real workload. Prefer read over write whenever possible. Keep elevated-risk permissions isolated in a dedicated key used by a service that truly needs them. Do not distribute one broad key to every microservice: separate keys make it easier to limit impact, rotate one component, and understand request logs.

Example permission inventory:

| Service | Work | Candidate access |
| --- | --- | --- |
| Checkout backend | Create and retrieve the payment objects needed for checkout | Narrow payment-related permissions required by its flow |
| Reporting worker | Read balance and transaction data for reports | Read-only access to required resources |
| Customer portal backend | Read allowed customer/subscription state and request approved changes | Only customer and billing permissions needed for portal actions |
| Webhook receiver | Verify signed events | Webhook signing secret; API access only if handler separately retrieves an object |

The exact permission names should come from the current Stripe key-creation screen and docs. Do not copy this table into a permission template without checking the operations your code actually calls.

## 4. Store secrets outside source code

Never commit a secret key to Git. Public repositories are scanned for credentials, and private repositories can still be copied, compromised, or exposed through a developer environment. Do not place keys in frontend bundles, mobile application packages, screenshots, chat, email, issue trackers, test snapshots, or documentation.

For production, use your cloud or hosting platform's secrets manager when available. A secrets vault keeps the value separate from the application source, controls which service can read it, may record access, and can support rotation. If a vault is unavailable, use protected environment variables provided by the deployment platform.

The application should read a named variable rather than contain a key literal:

```python
import os

stripe_secret_key = os.environ["STRIPE_SECRET_KEY"]
stripe_client = StripeClient(stripe_secret_key)
```

The SDK initialization shown here is illustrative; use the constructor for the SDK version installed in your project. The important property is that the key value comes from a protected runtime setting, not a checked-in source file.

For local development, a `.env` file may be convenient if your framework supports it. Add it to `.gitignore`, restrict its file permissions where practical, and never paste a real live secret into a shared repository. A `.env.example` should contain variable names and placeholders only:

```dotenv
STRIPE_PUBLISHABLE_KEY=pk_test_replace_me
STRIPE_SECRET_KEY=sk_test_replace_me
STRIPE_WEBHOOK_SECRET=whsec_replace_me
```

Do not run `Get-ChildItem Env:` or print the whole environment when debugging. Error pages, diagnostic endpoints, crash reports, and CI logs must not expose environment variables.

## 5. Prevent leaks before they happen

Security works best when the normal developer workflow catches mistakes early:

- Add `.env`, secret files, local credential exports, and generated build output to `.gitignore`.
- Use a maintained secret scanner locally and in CI.
- Add a pre-commit check that blocks recognized credentials from being committed.
- Review deployment configuration and CI workflow permissions.
- Keep logs and exception messages free of authorization headers and secret values.
- Use different credentials for local, staging, and production.
- Review Stripe Workbench/API request logs for unexpected activity.
- Document who owns every credential and how to rotate it.

`.gitignore` reduces accidental tracking; it cannot remove a key already committed to Git history. If you discover a key in a commit, treat it as exposed even if you later delete the file. Rotate or revoke the key first, then clean the repository history if needed and inspect every place the key may have been copied.

## 6. Control Dashboard access

Dashboard access is a separate security boundary from API key access. A developer who only needs to inspect test payments should not automatically receive account-wide administrative permissions. Use individual team accounts rather than shared logins so that actions can be attributed to a person and access can be revoked without disrupting everyone else.

For each teammate:

1. Identify the tasks they need to perform.
2. Review the available roles and the specific actions each role can perform.
3. Grant the lowest permission that supports those tasks.
4. Use separate roles only when justified by the work.
5. Require strong sign-in protection and MFA.
6. Remove access when the work ends or the person leaves.
7. Review membership and security history periodically.

Use phishing-resistant MFA such as a passkey or hardware security key when available. Do not share backup codes in a group chat. Keep recovery information under the organization's account-recovery procedure. For larger teams, consider SSO and centrally managed access according to your Stripe account capabilities.

Stripe records team activity in its security history, and Dashboard roles can be changed. Audit logs are useful evidence when investigating a configuration change or unexpected account activity, but they do not replace prevention and alerting.

## 7. Rotate keys with a plan

Key rotation means replacing a credential and ensuring every dependent service switches safely. A planned rotation is easier when you know which deployment, worker, webhook-adjacent service, and local tool uses each key.

A safe rotation plan:

1. Identify the key, environment, owner, permissions, and every consumer.
2. Create a replacement with the required narrow permissions.
3. Store the new key in the appropriate secret store.
4. Deploy or configure consumers to use it.
5. Verify a low-risk request and monitor error rates and request logs.
6. Expire or revoke the old key when all consumers have switched.
7. Record the rotation date and update the inventory.

Stripe's Dashboard provides key rotation controls, and the exact behavior can depend on key type and rotation option. Read the current instructions before rotating production credentials. For some keys, a short overlap window can prevent downtime; do not assume an old key remains valid indefinitely.

## 8. Respond to exposed or compromised keys

If a secret key appears in a repository, log, screenshot, or message, assume it may be compromised even if it was visible briefly. Do not wait to prove misuse.

An incident response checklist:

1. Revoke or rotate the exposed secret key promptly.
2. Create a replacement with only required permissions and update the secret store.
3. Review API request logs, account activity, and relevant deployment logs for unexpected use.
4. Check for customer, payment, refund, subscription, or account changes that require follow-up.
5. Remove the exposed value from current files and copies where possible; if committed, consider Git history cleanup after revocation.
6. Notify the appropriate security/account owner and follow incident-response and customer-notification procedures.
7. Find how it was exposed and add a preventive control, such as scanner, pre-commit hook, or safer secret injection.

Changing the source file alone is insufficient because the old credential may still work. Deleting a commit does not revoke a key. Rotate first, investigate, then clean up copies.

## 9. A simple credential inventory

Keep an access-controlled inventory with metadata, not secret values:

| Field | Example |
| --- | --- |
| Credential label | `checkout-prod-payments` |
| Environment | Production |
| Type | Restricted API key |
| Owner | Checkout service team |
| Permissions | Required payment operations only |
| Storage location | Production secrets vault path/reference |
| Consumers | Checkout API deployment |
| Created/last rotated | Date from approved inventory |
| Rotation procedure | Link to internal runbook |

Do not store the actual secret value in the inventory. The inventory exists to answer who owns a key and how to rotate it, not to create another place where the credential can leak.

## Exercises with answers

### Exercise 1: Which key belongs in browser code?

Your app initializes Stripe.js in the browser. Which key type should the browser receive: publishable or secret?

**Answer:** A publishable key matching the current environment. A secret or restricted secret key must remain in a trusted server environment.

### Exercise 2: A reporting worker

A job reads payment records and creates a daily report. Should it use your checkout server's full-access key?

**Answer:** No. Give it a separate restricted key with only the read permissions required for the report. If possible, keep it read-only and isolate any elevated-risk permission.

### Exercise 3: Key in a public commit

You accidentally committed a test secret and deleted it in a follow-up commit. Is the issue resolved?

**Answer:** No. The old value may remain in Git history, clones, or caches. Revoke/rotate it, inspect its activity and scope, clean up the repository history and copies as appropriate, and add prevention such as secret scanning.

### Exercise 4: Shared Dashboard login

Three developers share one administrator login. Name two problems and a better approach.

**Answer:** Individual actions cannot be attributed reliably, and removing one person's access requires changing credentials for everyone. Give each person an individual account with a role limited to their job, require MFA, and revoke access individually when needed.

### Exercise 5: Missing key in staging

The staging `STRIPE_SECRET_KEY` is missing. Should your app try the production secret as a fallback?

**Answer:** No. Fail clearly during startup or integration-test setup. Silent fallback risks making real operations from staging and hides configuration errors.

## Challenge: Design a credential plan for a small SaaS

A SaaS has a browser checkout, a billing backend, a reporting worker, a webhook receiver, and three Dashboard users: an engineer, a support agent, and a finance analyst. Propose where credentials belong, which access each component/person needs, and one response step if the billing backend key leaks.

### Worked solution

- **Browser checkout:** Use the environment-matched publishable key. No secret key is bundled in JavaScript.
- **Billing backend:** Load a restricted secret key from the production secret manager. Grant only the API permissions required for the configured customer/subscription/payment flows.
- **Reporting worker:** Use a separate restricted key with read-only permissions for the report's required resources, if the reporting method requires API access.
- **Webhook receiver:** Store its endpoint signing secret in the server secret manager and verify signatures. Give it a separate API key only if the handler must retrieve Stripe objects.
- **Dashboard:** Individual accounts; the engineer gets only the development/operations role required, support gets the limited support role needed for customer investigation, and finance gets the finance permissions needed for reconciliation. All use MFA and reviewable individual identities.
- **Leak response:** Immediately rotate/revoke the billing backend key, update the secret store and deployment, inspect API request logs and account activity, investigate effects, and add a secret-scanning control if the leak came from code or logs.

Before implementing, check current Stripe permission options and confirm that each role and restricted key supports the exact work. Do not store the secret values in the plan.

## Key takeaways

- Publishable keys are for client-side initialization; secret and restricted keys stay on trusted servers.
- Webhook signing secrets verify endpoint events and are separate from API keys.
- Keep test and live credentials separate, and never use a live credential as an automatic fallback.
- Use restricted keys, least privilege, one key per service/use case where practical, and protected secret storage.
- Give each Dashboard user an individual identity, least-privilege role, and strong MFA.
- If a key is exposed, rotate/revoke it promptly, investigate usage, and then remove copies and fix the process that leaked it.
- Maintain an inventory of owners and consumers, never of secret values.

## Official references

- [Stripe API keys](https://docs.stripe.com/keys)
- [Best practices for managing secret API keys](https://docs.stripe.com/keys-best-practices)
- [Start a Stripe team](https://docs.stripe.com/get-started/account/teams)
- [Stripe user roles](https://docs.stripe.com/get-started/account/teams/roles)
- [Stripe security](https://docs.stripe.com/security)
- [Stripe Workbench request logs](https://docs.stripe.com/development/dashboard/request-logs)
