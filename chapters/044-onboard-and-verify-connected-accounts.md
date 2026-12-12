# 44. Onboard and verify connected accounts

Before a seller, contractor, or business can accept payments or receive payouts through your platform, Stripe may need to collect and verify business, identity, and payout information. This process is called connected account onboarding. It is a core part of the Connect integration, not a profile form that can be completed once and forgotten.

Requirements depend on factors such as the platform and connected account countries, legal entity, requested capabilities, and changing compliance rules. Stripe's current Connect guidance recommends hosted or embedded onboarding for many platforms because these flows adapt when requirements change. A custom API onboarding flow gives control but leaves the platform responsible for much more ongoing work. The examples below describe the concepts; consult the current Accounts v2 documentation for implementation details.

## Learning goals

After this chapter, you should be able to:

- explain why a connected account needs onboarding and verification;
- choose between hosted, embedded, and fully custom API onboarding;
- distinguish account creation from payment or payout readiness;
- build an application status model around requirements and capabilities;
- communicate missing information and re-verification to account holders;
- protect sensitive onboarding data and test incomplete-account flows.

## 1. Why onboarding exists

Payment providers must know who receives funds and whether the recipient is eligible for the requested financial services. Stripe may collect information about an individual or business, its representatives or owners, its website, and an external payout account. The exact fields and verification rules vary, so do not hard-code a universal list of identity fields based on one country's sample.

The platform also needs to explain its service clearly. A connected account should understand what the platform does, how it charges fees, what payment and payout timing to expect, who supports customers, and what happens when a payment is refunded or disputed. Good onboarding combines required verification with understandable product terms.

## 2. Select the onboarding experience

Stripe offers three broad approaches:

| Approach | What the account holder sees | Platform effort | Good fit |
| --- | --- | --- | --- |
| Stripe-hosted | A Stripe-hosted, localized onboarding form reached from your platform | Lowest | Get started quickly and let Stripe manage the verification flow. |
| Embedded | An onboarding component inside your application | Moderate | Keep the user in your product while using Stripe's maintained onboarding flow. |
| API onboarding | Your own custom form and logic using Stripe APIs | Highest | Only when you need deep control and can maintain country-specific requirements, validation, and compliance updates. |

Stripe recommends hosted or embedded onboarding for many platforms because they automatically adapt to applicable requirement changes. API onboarding can require ongoing engineering and operational maintenance; Stripe's guide says a platform using it should plan to review and update requirements regularly. A custom visual design is not by itself a reason to rebuild identity verification; an embedded component may provide a branded experience with less compliance maintenance.

Check that the chosen onboarding approach supports your account configuration, country, capabilities, and terms. New platform integrations should follow current Accounts v2 guidance. If you maintain a legacy Standard, Express, or Custom integration, use docs that explicitly match that existing account setup.

## 3. Create and link the connected account

When a seller joins, create or locate the Stripe connected account through a trusted server workflow. Save its Stripe account ID against the platform's own seller or business record. Your own `seller_id` remains the identifier for your application; the Stripe account ID is an external reference.

Example data relationship:

```text
platform seller: seller_482
stripe connected account: acct_...
onboarding state: information_required
requested capabilities: card payments, payouts
```

The precise API shape and configuration depend on your Accounts API version and platform. Do not create connected accounts from a browser using secret credentials. Prevent duplicate account creation if the signup request is retried: use an internal onboarding record and idempotent server-side logic.

After account creation, create or obtain the appropriate onboarding link or embedded onboarding session on the server. Send it only to the authenticated seller who owns that account. Treat redirect or return URLs as navigation aids; after the user returns, retrieve the account's latest status from Stripe or process its verified event. A redirect does not prove that all requirements are satisfied.

## 4. Requirements and capabilities

A **requirement** is information Stripe needs from an account, either now or later. A **capability** describes a function the account can use, such as accepting a specific type of payment or receiving transfers, depending on the account configuration. A capability may be pending or inactive until the associated requirements are satisfied.

Think in terms of the account's current state, not a one-time “complete” checkbox. A seller may:

- have provided some information, but still owe more;
- have submitted details that Stripe is reviewing;
- be able to accept payments but not yet receive payouts;
- become restricted after new or changed requirements appear;
- regain access after resolving outstanding requirements.

The exact fields and capability states are account- and version-specific. Retrieve current account data and respond to relevant Connect events. Display only the actions the account is currently permitted to take. Do not assume that one green UI badge implies every capability is enabled.

## 5. Design a useful platform status model

Store Stripe's account ID and the status information your product needs, but avoid treating a local copy as more current than Stripe's account state. A simplified product-level model could be:

```text
not_started
  -> onboarding_link_created
  -> information_required
  -> under_review
  -> ready_for_selected_actions
  -> additional_information_required (can happen later)
  -> restricted (if a required action is not completed)
```

These are your application labels, not a promise that Stripe uses exactly these enum values. Map actual account requirements and capabilities to clear user-facing states. Keep timestamps and event history for troubleshooting. Refresh status from Stripe when needed and process verified account updates asynchronously.

In the UI, tell the seller what action is needed and provide a safe way to continue onboarding. Avoid exposing raw internal requirement keys. For example, “Stripe needs you to confirm your business address” is more useful than “requirements currently_due is non-empty.” Be precise about whether payments, payouts, or both are affected.

## 6. Handle changing requirements

Verification is not always a one-time event. A new country, business type, capability, ownership change, regulation, or expiring document can require additional information. Subscribe to the relevant Connect account events, update local status, and notify the account holder when they need to act.

Build a reminder flow that:

1. identifies the account and outstanding requirement;
2. explains the business impact and any deadline Stripe provides;
3. links the account holder back to the hosted or embedded flow;
4. records notice delivery without repeating messages on webhook retries;
5. refreshes the account status after submission or review;
6. escalates restrictions to support when the seller cannot resolve them.

Do not promise that submitting a document immediately enables a capability. Verification may take time or require more information.

## 7. Protect sensitive information

Prefer Stripe-hosted or embedded flows for collecting identity and bank information, when appropriate. This reduces the amount of sensitive information passing through your application. If you build API onboarding, apply strict access controls, encryption, retention limits, audit logging, secure file handling, and jurisdiction-appropriate privacy practices. Never put identity documents, tax identifiers, or bank details in application logs or analytics.

Use least-privilege access for support staff. A support dashboard should show the minimum status details needed to help, not unrestricted sensitive documents. A seller must be authenticated before you create or display an onboarding link for the seller's connected account.

## 8. Test onboarding and readiness

In test mode or a sandbox, exercise the lifecycle rather than only the happy path:

- create an account and generate an onboarding link;
- begin onboarding but leave required fields incomplete;
- complete information and observe review or capability state;
- simulate additional information requests where supported;
- test a country/business combination with different requirements;
- verify that an account missing a payment capability cannot start the related flow;
- verify payout restrictions are presented separately from payment status;
- test expired or repeated onboarding links;
- deliver account-update webhooks more than once;
- test the seller returning by a different browser or device;
- ensure one seller cannot access another seller's onboarding link or status.

Use Stripe's current testing procedures for the account configuration you use. Keep test and live data separate, and never use real identity documents in development unless your legal and security process specifically allows it.

## Common mistakes

- **Treating a form submission as verification:** Stripe may still be reviewing or request more information.
- **Equating account creation with readiness:** Check the relevant current requirements and capabilities.
- **Using an old hard-coded country checklist:** Requirements vary and change; use the current account requirements flow.
- **Building a fully custom flow only for branding:** Hosted or embedded onboarding can reduce maintenance while still supporting a polished experience.
- **Ignoring future requirements:** Accounts can become restricted or need updated information after initial activation.
- **Trusting the return URL:** Retrieve current account state and process signed events.
- **Sending one seller another seller's link:** Authorize account ownership server-side every time.
- **Logging verification data:** Keep sensitive identity and bank details out of logs and analytics.
- **Hiding which capability is unavailable:** Explain whether payments, transfers, or payouts are affected using current state.

## Exercises

Answer the questions, then check the solutions.

1. What are the three common Connect onboarding approaches?
2. Why does Stripe recommend hosted or embedded onboarding for many platforms?
3. A connected account was created successfully. Can the platform assume it can accept payments and receive payouts? Why?
4. Explain the difference between an account requirement and a capability.
5. A seller completes onboarding and returns to your website. What should the backend do before enabling seller actions?
6. Name three reasons an account might need additional information after initial onboarding.
7. What sensitive information should be kept out of logs and analytics?
8. Why should your product status names be treated as your own simplified labels rather than assumed Stripe enum values?
9. Name two authorization checks needed before creating or showing an onboarding link.
10. What should your platform do if a connected account's requirements change later?

### Exercise answers

1. Stripe-hosted onboarding, embedded onboarding, and API onboarding.
2. They adapt to changing requirements and can reduce the platform's burden of maintaining localized identity-verification forms and compliance updates.
3. No. Check the account's current requirements and the specific capabilities needed for the action; creation alone does not establish readiness.
4. A requirement is information or an action Stripe needs. A capability is a function the account may use when eligible and enabled.
5. Retrieve current status from Stripe or consume a verified account update, confirm the needed capability is active, and update local state idempotently.
6. Regulation changes, an ownership/business detail change, adding a capability, expired information, or new verification review.
7. Identity documents, bank details, tax identifiers, credentials, and other sensitive personal or business verification data.
8. Stripe's exact state fields can vary by API version/configuration; the application should map them into clear product states without pretending they are Stripe's native values.
9. Authenticate the seller and confirm that the connected account ID belongs to that seller; also ensure the requested link/action matches the account's valid setup.
10. Process the account event, refresh requirements/capabilities, explain the needed action, provide a secure continuation link, and notify/escalate when relevant.

## Worked challenge: onboard a new service provider

**Scenario:** A local-services marketplace adds a provider who wants to receive appointment payments. The provider begins signup but leaves before submitting business details.

**Solution outline:**

1. Create a platform seller record, then create or retrieve its connected account using a trusted backend workflow. Store the Stripe account ID with the seller record and prevent duplicate creation on retries.
2. Choose a supported onboarding configuration for your platform and country. For a typical new integration, evaluate Stripe-hosted or embedded onboarding first; use API onboarding only if the team can maintain its compliance and verification responsibilities.
3. Generate an onboarding link/session server-side and return it only to the authenticated seller tied to that account.
4. Mark the seller as `information_required` in the product until current Stripe account data indicates the necessary capabilities are ready.
5. If the seller leaves, show a “Continue verification” action. Generate a fresh valid onboarding link when they return rather than storing and reusing a stale link indefinitely.
6. Process verified account updates and refresh the account's current requirements/capabilities. Notify the seller if information remains due or new requirements arise.
7. Allow provider-specific payment or payout actions only when the capability required for that action is available.
8. Test incomplete signup, retry, link expiration, duplicate event delivery, additional verification, cross-seller authorization, and account restriction.
9. Keep identity documents and bank details in Stripe's supported collection flow; let support staff see only the status needed to assist.

This design separates the marketplace's own seller onboarding experience from Stripe's regulated verification process while keeping capability checks authoritative.

## Key takeaways

- Onboarding collects and verifies information required for a connected account's selected capabilities.
- Hosted or embedded onboarding can reduce maintenance as requirements change; fully custom API onboarding carries more responsibility.
- Account creation, information submission, verification, and capability readiness are distinct states.
- Use verified webhooks and current Stripe account data, not redirects alone.
- Protect identity and bank information, authorize every onboarding link, and plan for future requirements.

## Official references

- [Choose a Connect onboarding configuration](https://docs.stripe.com/connect/onboarding)
- [Required verification information](https://docs.stripe.com/connect/required-verification-information)
- [Stripe-hosted onboarding](https://docs.stripe.com/connect/hosted-onboarding)
- [Embedded onboarding](https://docs.stripe.com/connect/embedded-onboarding)
- [Connect account capabilities](https://docs.stripe.com/connect/account-capabilities)
- [Accounts v2 overview](https://docs.stripe.com/connect/accounts-v2)
- [Manage connected accounts](https://docs.stripe.com/connect/manage-accounts)
