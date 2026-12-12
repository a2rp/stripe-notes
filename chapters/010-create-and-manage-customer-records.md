# 10. Create and manage customer records

A Stripe Customer is a Stripe-side record that can be associated with payments, invoices, subscriptions, and other supported flows. Your application also has its own users or customers. They are related concepts, but they are not interchangeable: your database owns login, permissions, profile state, and the mapping to Stripe.

This chapter explains when a Stripe Customer is useful, how to create one from trusted server-side data, how to prevent duplicate or orphaned records, and how to handle personal data thoughtfully.

## Learning goals

After this chapter, you should be able to:

- distinguish an application user from a Stripe Customer;
- decide when a Stripe Customer record is useful;
- create and update customers on the server;
- store the Stripe Customer ID in your own database;
- avoid creating duplicate records from untrusted input;
- handle customer data with privacy and access control in mind.

## Application user vs Stripe Customer

An application user may have a login, preferences, role, and profile. A Stripe Customer is a Stripe resource used by supported payment and billing flows. Your application can choose to create a Stripe Customer when a user begins a payment journey or when a feature requires persistent Stripe-side customer data.

Example mapping:

```text
application_users
  id: user_83
  email: learner@example.test
  stripe_customer_id: cus_example
  account_status: active
```

The application user ID remains your local primary key. The Stripe Customer ID is an external reference. Never assume that a Stripe Customer ID authenticates a user or that a matching email proves ownership.

## When to create a Stripe Customer

A Customer record can be helpful when your integration needs to associate payment activity with a reusable Stripe-side customer record, support subscriptions or invoicing, or manage customer information through Stripe-supported features.

You might not need to create one for every anonymous guest who visits the site. Consider:

- Does the user have an account or a stable application record?
- Will the user need recurring billing or saved payment methods?
- Does the chosen Stripe flow require or benefit from a Customer?
- What data will you store, and for how long?
- What is the plan for deletion, correction, or account closure?

The right timing depends on your product and Stripe integration. Avoid creating records before they provide value, and make sure the application can recover if a request partially succeeds.

## Create a customer from trusted server-side information

Only the server should use the secret key. The browser can submit user-entered profile information, but the server must authenticate the user, validate the data, and decide which local account it belongs to.

```js
async function ensureStripeCustomer(user) {
  if (user.stripeCustomerId) {
    return await stripe.customers.retrieve(user.stripeCustomerId);
  }

  const customer = await stripe.customers.create({
    email: user.verifiedEmail,
    name: user.displayName,
    metadata: { internal_user_id: user.id },
  });

  await db.users.update(user.id, {
    stripeCustomerId: customer.id,
  });

  return customer;
}
```

This is an instructional sketch. A concurrent pair of requests might both observe no stored ID and create two Stripe Customers. Production code should handle concurrency and retries using appropriate idempotency or database constraints, then reconcile safely if an external request succeeds but the local save fails.

Do not accept `stripeCustomerId` from a browser and attach it to an account without verification. Look up the ID from your own authenticated database record.

## Keep the mapping durable

Store the Stripe Customer ID in a database field or a dedicated mapping table. A mapping table can include fields such as local user ID, Stripe Customer ID, environment/account context, creation time, and status. Apply uniqueness rules that match your business model.

Keep test and live mappings separate. A test Customer should not be attached to a live user record as if it were the production counterpart. You may use separate databases by environment or an explicit environment field and strict query filters.

For a multi-account or Connect application, store enough context to identify the Stripe account that owns the Customer. The same-looking ID without account context may not be enough for every integration.

## Update customer details carefully

Customer fields can change. Your application should decide which system is authoritative for each field. For example, your app may own a verified login email, while an invoicing workflow might collect a billing address for a particular transaction. Decide how updates flow and how conflicts are resolved.

Avoid automatic overwrites that can replace a verified application email with an unverified value. Validate and authorize profile changes before syncing them to Stripe. Store only fields needed for the integration and keep a record of important business decisions in your own system.

If a Customer is deleted or cannot be retrieved, handle the response deliberately. Do not silently create a replacement without updating the local mapping and considering related payments, invoices, or subscriptions.

## Customer records and saved payment methods

A Customer object is not itself a card vault you manage directly. Stripe handles payment method details through its supported payment flows. If you allow a customer to save a payment method for future use, follow the relevant SetupIntent or other documented flow, obtain required customer consent and mandate information, and attach or use the method according to Stripe's integration rules.

Do not collect or store raw card numbers or security codes in your own Customer record or application database. Never copy payment credentials into metadata. Later chapters explain payment methods and setup flows.

## Search and support

Support staff may need to find a Stripe Customer while helping an application user. Prefer to start from the authenticated internal user or support case, retrieve the mapped Stripe Customer ID from the application, then inspect the corresponding record in the correct account and environment.

Email can help with a search, but it may be shared, changed, or duplicated. Use the stable mapping, confirm environment, and follow access policies. Do not reveal a Stripe customer's payment history to someone merely because they know an email address.

## Data minimization and privacy

Customer records can contain personal information. Before storing a field in Stripe, ask:

1. Is this field necessary for the payment or billing feature?
2. Is the value accurate and collected with an appropriate purpose?
3. Which team members and services can access it?
4. How long must it be retained?
5. How should a correction or deletion request be handled?

Do not use metadata as a shadow user profile. Keep sensitive information in the appropriate system with the access, security, and retention controls your organization requires. Follow applicable laws and your organization's privacy requirements; this chapter is technical education, not legal advice.

## Common mistakes

- **One Stripe Customer per page visit:** Creates unnecessary records and cleanup work.
- **Using email as the primary mapping:** Email can change or be shared; store a local ID-to-Stripe ID association.
- **Trusting a browser-supplied Stripe ID:** The browser is not the authority for account ownership.
- **Creating duplicates during retries:** Use a concurrency-aware, idempotent creation strategy.
- **Mixing test and live Customer IDs:** Keep environment mappings distinct.
- **Syncing unverified fields blindly:** The application should define which source is authoritative.
- **Treating a Customer as payment success:** Payment state belongs to the relevant payment or billing resources.
- **Storing card data in your database:** Use Stripe's supported payment flows; do not handle raw card credentials unnecessarily.

## Exercises

Try each question, then compare your answers.

1. What information should your app store to map its user to a Stripe Customer?
2. Why is email alone a weak key for this mapping?
3. A browser request includes `stripeCustomerId: cus_...`. Should the server trust it? Explain.
4. Two requests arrive at the same time for a user with no Stripe Customer ID. What race condition could occur?
5. Name two situations where creating a Stripe Customer may be useful.
6. Should your application store raw card number and security code in the Customer table? Why?
7. A user changes their email. What should determine whether the Stripe Customer email is updated?
8. What information might be needed to map a Customer in a Connect or multi-account integration?

### Exercise answers

1. Store the local user ID and Stripe Customer ID in a durable, access-controlled mapping, with environment/account context where necessary.
2. Email can change, be shared, be mistyped, or appear on multiple records. It is not a stable authorization key.
3. No. The server should authenticate the user and retrieve the mapping from its own database. A client can submit someone else's ID.
4. Both requests can see no mapping and each create a new Customer, leaving duplicates or an orphaned record. Use concurrency-safe logic, idempotency, and reconciliation.
5. Recurring billing or a flow that associates payment history and supported billing features with a customer are examples.
6. No. Do not store raw card credentials or security codes; use Stripe's supported collection and payment-method flows.
7. Your application's verified profile and synchronization rules should decide. Avoid copying an unverified address into billing data automatically.
8. The connected/account context or Stripe account that owns the Customer, plus the local user mapping and environment, may be needed.

## Worked challenge: create a customer without duplicates

**Scenario:** Users can purchase as guests, but signed-in users may subscribe. An occasional network timeout occurs just after Stripe creates a Customer.

**Solution outline:**

1. Define when the product needs a Stripe Customer; for example, create one when a signed-in user begins subscription setup, not on every site visit.
2. Require an authenticated local user and retrieve their Stripe Customer mapping before creating a new record.
3. Use a concurrency-safe local operation so only one creation workflow proceeds for a user at a time. Add a unique constraint for the mapping if it fits the model.
4. Use an appropriate idempotency strategy for retryable Stripe creation requests. Build the key from a stable server-side operation ID, not user-controlled arbitrary input.
5. If Stripe returns a Customer but the database write times out, retry the same logical operation safely or run reconciliation using the operation context and non-sensitive metadata.
6. Store the returned ID and account/environment context atomically in the local mapping.
7. Log the internal user ID, operation ID, and Stripe request/customer IDs, but not credentials or sensitive fields.
8. Test repeated requests, concurrent requests, and the “Stripe succeeded, local write failed” case.

The goal is one durable mapping per intended application user, not merely a successful API response.

## Key takeaways

- Your user record and Stripe Customer are separate resources connected by a local mapping.
- Create Customer records when the integration needs them and handle concurrency and retries.
- Treat email as profile data, not as authorization or the only identity key.
- Keep environment/account context clear and avoid storing sensitive data or raw card credentials.
- Make field ownership and deletion/update behavior explicit.

## Official references

- [Customers API](https://docs.stripe.com/api/customers)
- [Customer object](https://docs.stripe.com/api/customers/object)
- [Save and reuse payment methods](https://docs.stripe.com/payments/save-and-reuse)
- [Stripe privacy center](https://stripe.com/privacy)
- [Stripe metadata](https://docs.stripe.com/metadata)
