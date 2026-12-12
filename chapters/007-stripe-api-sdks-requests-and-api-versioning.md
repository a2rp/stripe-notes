# 7. Stripe API, SDKs, requests, and API versioning

Stripe exposes an HTTP API for creating and retrieving resources. Server-side SDKs wrap that API in language-specific methods so you can write application code without manually building every HTTP request. Understanding the request underneath the SDK helps you debug errors, recognize version changes, and build integrations that can be maintained safely.

## Learning goals

By the end of this chapter, you should be able to:

- explain the relationship between an SDK call and an HTTP API request;
- identify the main parts of a request and response;
- distinguish your SDK package version from your Stripe API version;
- use request identifiers to investigate failures;
- pin and upgrade dependencies intentionally;
- plan a safe API version change.

## The API request model

A typical API interaction has a client, a request, Stripe's API, and a response:

```text
Your server -- HTTPS request + authentication --> Stripe API
Your server <-- HTTP status + response body ------ Stripe API
```

The request generally identifies an HTTP method and endpoint, includes parameters, and authenticates using a server credential. The response includes a status and structured data or an error. Exact fields depend on the endpoint and API version.

For example, conceptually, creating a customer is a request to a customer-creation endpoint with fields such as an email address or metadata. The response contains a Stripe Customer object and a generated ID. An SDK lets you write a method call instead of manually encoding the HTTP request:

```js
// Server-side example. Initialize the client with a secret key from protected config.
const customer = await stripe.customers.create({
  email: "learner@example.test",
  metadata: { internal_user_id: "user_83" },
});

console.log(customer.id); // Store the Stripe ID in your own database.
```

This sample illustrates the shape of an SDK call. Use the currently supported SDK and endpoint documentation for your chosen language. Never initialize this client in browser code with a secret key.

## What an SDK does and does not do

An official server SDK typically provides language-friendly request methods, serializes parameters, sends HTTPS requests, and parses Stripe responses and errors. It can also expose helpers for features such as webhook signature verification.

An SDK does **not** decide your business rules. It does not know whether a payment corresponds to an order in your database, whether an item is in stock, whether an event has already been processed, or whether a user is authorized to access a page. Your application must make those decisions.

An SDK also does not remove the need to understand the API version, protect credentials, handle errors, or validate inputs. A successful method call still needs to be mapped to a durable application record.

## Anatomy of a request and response

When debugging an API call, collect the smallest useful set of facts:

- HTTP method and endpoint;
- environment and Stripe account context;
- sanitized parameter names and non-sensitive values;
- HTTP status and Stripe error type/code;
- Stripe request ID, if returned;
- your internal order or operation ID;
- timestamp and relevant application log correlation ID.

Do not collect secret authorization headers, full payment credentials, or unnecessary personal data. Stripe request IDs are useful for correlating a request with logs and support investigations. Store them in a controlled log context when available.

An example sanitized log record:

```text
operation=customer_create
method=POST
endpoint=/v1/customers
environment=test
internal_user_id=user_83
stripe_request_id=req_example
http_status=200
```

Never write a log statement that dumps the full SDK client, process environment, or all request headers.

## SDK package version and API version are different

These two version numbers solve different problems:

1. **SDK package version** identifies the release of the library installed in your project. It can change method signatures, runtime behavior, and supported features.
2. **Stripe API version** determines the request and response schema Stripe uses for an API interaction and related event data. It can affect field names, defaults, and behavior.

Upgrading the SDK does not automatically mean your account's API version has changed, and changing an API version is not the same as upgrading a package. Review both separately. API version behavior can also apply to webhook event payloads, so the HTTP response and event your code receives must be considered together.

## Pin dependencies and review changes

For an application, use the package manager's lockfile to reproduce the tested SDK version across developer machines and deployments. Do not let a production deployment silently install an unreviewed new dependency release.

An upgrade should include:

1. reading the SDK release notes and relevant Stripe API changelog entries;
2. updating the dependency in a branch;
3. reviewing breaking changes and security advisories;
4. running unit and integration tests in test mode;
5. deploying to a non-production environment and observing behavior;
6. rolling out through your normal release procedure.

Keep the SDK reasonably current according to your maintenance policy. Pinning a version for reproducibility does not mean never updating it.

## API versioning and changelogs

Stripe publishes API changes and upgrade guidance. API versions can have a codename or date label, and Stripe's current conventions may evolve. Avoid copying a version string from an old tutorial and assuming it is the right one for a new account. Check the version used by your own account and endpoints in the current Dashboard and official documentation.

Before upgrading an API version, review:

- resource fields added, changed, or removed;
- parameter validation and default changes;
- webhook event payload behavior;
- SDK compatibility guidance;
- Connect account context if your platform uses Connect;
- the rollback and monitoring procedure available for the change.

An API version update is a behavior change. Treat it like a code release: assess impact, test representative flows, and have an owner for the rollout.

## Example: request through a server route

The following Express route shows the request boundary. It is a teaching example; add authentication, input validation, CSRF protections where relevant, durable order handling, idempotency, and error mapping before using a real application flow.

```js
app.post("/api/customers", async (req, res) => {
  try {
    const email = validateEmail(req.body.email);
    const user = await requireSignedInUser(req);

    const customer = await stripe.customers.create({
      email,
      metadata: { internal_user_id: user.id },
    });

    await db.users.update(user.id, {
      stripeCustomerId: customer.id,
    });

    res.status(201).json({ customerId: customer.id });
  } catch (error) {
    logSanitizedStripeError(error, { operation: "customer_create" });
    res.status(400).json({ error: "Unable to create customer" });
  }
});
```

Notice that the client receives only the ID needed by the application, not a secret key. The server validates the user and input, stores the association, and returns a generic safe error rather than dumping internal error details to the browser. A production design should also account for a Stripe request succeeding while the database write fails; later chapters cover persistence and retry patterns.

## Error classes and debugging direction

An API failure can come from different layers:

- **Network or timeout:** the client did not receive a response in time; the server may not know whether the operation completed.
- **Authentication or permission:** the credential is missing, invalid, restricted, or from the wrong environment.
- **Validation:** a parameter is missing, invalid, or incompatible with the request.
- **Business/payment outcome:** the API request may be valid while a payment cannot complete for a customer-specific reason.
- **Rate or temporary service condition:** the application may need controlled retry handling.

Do not retry every error blindly. Use Stripe's returned error information, the SDK's typed error properties, request IDs, and the operation's idempotency design. A timeout is especially important: the server's client may not know whether Stripe received the request. Retrying a non-idempotent operation carelessly can create duplicates.

## Exercises

Answer first, then review the key.

1. What does a Stripe server SDK do when your code calls a method such as `customers.create`?
2. Name two decisions an SDK cannot make for your application.
3. Explain the difference between SDK package version and Stripe API version.
4. Why should the dependency lockfile be committed for an application?
5. A request times out. Why is it unsafe to assume Stripe did nothing and blindly repeat the call?
6. List four useful, non-secret facts to include in a request investigation.
7. An API version changelog changes a response field used in your webhook handler. Which systems need testing?
8. Why is logging the entire Stripe error object or HTTP request potentially unsafe?

### Exercise answers

1. It builds and sends an authenticated HTTPS API request, then parses the response into language-friendly data or an error object.
2. Examples: whether the local order is valid, whether inventory is available, whether a user may access a resource, and whether a webhook was already processed.
3. The SDK version is the installed library release. The API version controls the Stripe request/response and related event schema/behavior. They need separate review.
4. It makes dependency resolution reproducible so development, CI, and deployment use the tested package versions.
5. A timeout means the client did not receive a timely response; Stripe might still have processed the request. Use a safe idempotency strategy and reconcile state before duplicating work.
6. Method, endpoint, environment, HTTP status, error type/code, Stripe request ID, timestamp, and internal operation ID are useful examples.
7. Test the webhook handler, event fixtures, any database mapping or downstream business logic that reads the field, and the full integration flow using the intended API version.
8. Errors and requests can contain credentials, customer information, client secrets, or other sensitive fields. Log only a sanitized subset.

## Worked challenge: choose a safe SDK upgrade path

**Scenario:** Your Node application uses a Stripe SDK release installed a year ago. A team member wants to upgrade the package and API version in one production deployment because a new API feature looks useful.

**Solution:**

1. Inventory the current SDK package version, lockfile, account API version, webhook endpoint versions, and any explicit request-level version settings.
2. Read the SDK changelog and API changelog separately. List affected endpoints, fields, and events.
3. Create a branch and upgrade the SDK first, preserving the API version where possible. Run unit tests and test-mode integration tests to isolate SDK changes.
4. In a second controlled step, evaluate the API version upgrade. Update test fixtures and verify webhook payload handling as well as synchronous responses.
5. Test checkout, failure, cancellation, refunds, subscriptions, and Connect behavior if those are used. Include representative delayed events and retry paths.
6. Deploy to staging, compare sanitized request IDs and outcomes, and monitor errors.
7. Write a rollout plan with a rollback owner and documented recovery steps before changing production.

Separating changes makes failures easier to attribute and provides a way to validate compatibility before real customer traffic depends on it.

## Key takeaways

- An SDK is a convenient client for the HTTP API; it does not own business logic.
- Use request IDs and sanitized logs to investigate behavior.
- SDK package version and API version are separate controls.
- Lock dependencies, read release notes, and test upgrades deliberately.
- Consider webhook payloads, idempotency, and possible timeouts when changing or debugging requests.

## Official references

- [Stripe API reference](https://docs.stripe.com/api)
- [Stripe server-side libraries](https://docs.stripe.com/sdks)
- [Stripe API versioning](https://docs.stripe.com/api/versioning)
- [Stripe API changelog](https://docs.stripe.com/changelog)
- [Stripe request IDs](https://docs.stripe.com/api/request_ids)
