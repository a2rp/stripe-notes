# Chapter 054: Understand PCI Scope and Protect Cardholder Data

Payment security is part of the product design, not a final checkbox before launch. A good integration limits how much sensitive payment data touches your application, protects the data you do handle, and gives every team member only the access needed for their job.

This chapter introduces the Payment Card Industry Data Security Standard (PCI DSS) at a practical level. It is educational material, not a compliance determination or legal advice. PCI obligations depend on your business, implementation, service providers, and current assessment rules. Use the compliance information in your Stripe Dashboard and consult your qualified security assessor or compliance adviser when deciding what applies to your organization.

## Learning goals

After this lesson, you should be able to:

- explain what PCI DSS is and why Stripe does not remove every merchant responsibility;
- compare a hosted or tokenized payment flow with collecting card details on your server;
- identify sensitive card data that must not be stored in application logs or databases;
- apply TLS, webhook verification, least privilege, and safer secret handling;
- create a simple data-flow inventory and ask the right scope questions;
- choose a safe response when card data appears where it should not.

## 1. What PCI DSS means

PCI DSS is a security standard for organizations that store, process, or transmit payment cardholder data or sensitive authentication data. It defines baseline controls intended to protect payment data across the payment ecosystem. Your exact validation path depends on how your checkout is built and what your organization does with payment data.

Stripe is a PCI Level 1 service provider and maintains its own compliance program. That certification covers Stripe's environment and service-provider responsibilities. Your business still has responsibilities for its own systems and integration. In Stripe's wording, compliance is shared: the merchant must accept payments in a compliant manner and complete the validation requested for its business. Using Stripe does not automatically certify your website, servers, staff, logs, analytics, support process, or vendors.

Do not guess your exact PCI questionnaire from a blog post or from the fact that you use a popular Stripe product. Check the compliance documents and requirements shown for your account in the Stripe Dashboard. If your architecture or business changes, revisit the scope with a qualified adviser.

## 2. Reduce scope by keeping raw card data away from your server

The simplest way to reduce risk is to avoid collecting raw card numbers and security codes on systems you operate. Stripe provides integrations designed to collect payment details and send them directly to Stripe. Depending on the product and flow, examples include Stripe Checkout, Elements, and Stripe's mobile SDKs. Your application can receive a tokenized reference or a Stripe object identifier instead of handling the raw card details itself.

Compare these two conceptual flows:

```text
Lower exposure:
Customer browser -> Stripe-hosted or Stripe-controlled payment component
                 -> your server receives a safe reference and business result

Higher exposure:
Customer browser -> your server receives raw card number and security code
                 -> your server must protect that sensitive data during handling
```

The first design can reduce PCI scope because the sensitive card details do not pass through your application server. It does not mean “no PCI responsibility.” You still need to secure the page, account, code, network, and any in-scope systems, and you must complete the validation applicable to your actual integration. Stripe's integration security guide describes low-risk integrations as a way to transmit payment information directly to Stripe without it passing through your servers.

Never build a custom form that posts full card details to your backend just because it is easier to understand in a tutorial. Choose a supported Stripe integration and follow its current implementation guide. If you truly need to handle untokenized primary account numbers, pause and get expert advice before implementing it: the security controls and assessment burden can be much larger.

## 3. Know the data you should not store

For ordinary online payments, your application should not store raw card data. In particular, do not store:

- full primary account number (PAN), meaning the complete card number;
- card verification code (CVC/CVV/CID);
- track data or equivalent data from a payment card;
- PIN data or PIN blocks.

Sensitive authentication data such as card verification values has strict handling restrictions. Do not retain it after authorization, and the safest application design is to ensure it never reaches your server or logs in the first place.

You can often store non-sensitive references and limited display details returned by Stripe, such as a PaymentIntent or PaymentMethod ID, card brand, last four digits, and expiry information where appropriate. A reference such as `pm_...` is not the card number, but it is still customer/payment-related data: control access, avoid exposing it unnecessarily, and follow your retention policy. Consult Stripe's API response and compliance documentation for the exact data and conditions.

### Example: safe order record

```text
order_id: ord_82
stripe_payment_intent_id: pi_...
payment_status: succeeded
amount_minor_units: 2500
currency: usd
display_brand: Visa
display_last4: 4242
```

This record contains a provider reference and limited display information. It does not contain a card number or security code. Whether each field is necessary is still a product and privacy decision; collect only what you need.

### Example: unsafe log entry

```text
checkout payload: card_number=4111...1111, cvc=123, expiry=12/34
```

If sensitive payment data appears in logs, deleting one visible line may not remove copies from log archives, backups, monitoring tools, or exports. Treat this as an incident: restrict access, stop further collection, preserve the facts needed for response, and follow your organization's security and compliance escalation process. Do not paste real payment data into tickets or chat to ask for debugging help.

## 4. Map your payment data flow

Before launch, draw a small data-flow map. Include the browser or mobile app, your server, Stripe, databases, logs, support tools, analytics, and any third-party scripts. For every arrow, write down what data moves, who can access it, and how it is protected.

Ask these questions:

1. Does a raw card number or security code ever enter a page, server, proxy, database, log, analytics event, crash report, or support tool that we operate?
2. Which component sends the sensitive details directly to Stripe?
3. What identifier or payment state comes back to our server?
4. Could third-party JavaScript read or alter the payment page?
5. Who can access production logs, environment secrets, Stripe Dashboard, and customer records?
6. How do we remove or restrict data when it is no longer needed?
7. What evidence and validation does Stripe's Dashboard currently request for our integration?

The aim is not to declare yourself out of scope. It is to reveal unexpected paths and give your security or compliance adviser accurate information. Recheck the map if you change checkout products, add analytics, introduce a proxy, move payment code to a new service, or change how support agents view transactions.

## 5. Protect the page and network

### Use HTTPS and TLS

Payment pages must use HTTPS with a current secure TLS configuration. Stripe's integration security guide calls out TLS 1.2 or higher for payment pages. Make sure the entire page—including JavaScript, stylesheets, images, and embedded components—loads securely. Mixed content warnings can confuse users and weaken the page's security.

Your server-to-Stripe API calls should also use HTTPS. Official Stripe libraries handle the network connection when configured correctly. Avoid custom HTTP clients that disable certificate verification or accept invalid certificates.

### Limit third-party scripts

Any JavaScript that runs on your checkout page has an opportunity to affect what the customer sees and what the page sends. Adding scripts from analytics, chat, tag managers, or ad vendors expands the set of parties whose security can affect checkout. Inventory the scripts, keep them minimal, review access and updates, and use a Content Security Policy (CSP) designed for the payment integration you use.

Do not copy a generic CSP snippet without understanding it. Stripe publishes required CSP directives for its products; combine those requirements with the policy for your application and test that checkout still works. CSP is an additional layer, not a replacement for keeping dependencies and scripts under control.

### Protect webhooks

Serve production webhook endpoints over HTTPS. Verify each webhook signature using Stripe's supported library and the endpoint's signing secret. The signature verification must use the exact raw request body received; parsing and reserializing JSON before verification can change the bytes. Do not accept a request simply because its URL or user-agent looks like Stripe.

Webhook endpoint secrets are distinct from API keys. Keep both outside source control and restrict access. If a webhook signing secret is exposed, rotate it using your operational process and review event logs for suspicious traffic.

## 6. Secure credentials and human access

### Keep secret keys on trusted servers

A publishable key is designed for client-side use. A secret key can perform privileged API operations. Never put a secret key in browser JavaScript, a mobile app bundle, a public repository, screenshots, or client-visible configuration. Store it in a secret manager or protected environment variable and give it only to the services that need it.

Use restricted keys where the integration allows it, and grant only the operations required. Separate test and live environments. A test-mode key should not be silently replaced with a live key if missing. Do not print secrets in error messages or CI logs. If a key is exposed, revoke or rotate it promptly and investigate where it was used.

### Apply least privilege to Dashboard users

Every employee and contractor should have an individual account and the narrowest role that allows them to do their job. Do not share a single administrator login. Remove access when a person leaves or changes responsibilities. Enable strong multi-factor authentication; Stripe's security guidance recommends phishing-resistant passkeys or hardware security keys where available. Review access periodically and use audit/security history to investigate sensitive changes.

These measures protect more than card data. A compromised Dashboard account or API key may let an attacker alter payment settings, access customer details, or create damaging API activity.

## 7. Make logs, support, and development safe

Logs should help diagnose a request without becoming a second payment database. Log internal order IDs, Stripe object IDs when useful, event types, request correlation IDs, and safe status information. Redact authorization headers, API keys, webhook secrets, full card data, and personal information that is not needed for debugging.

Use synthetic test values in development. Do not copy live customer payloads into local fixtures, screenshots, shared documents, or public issue trackers. Give production support tools role-based access and record sensitive access where appropriate. Put retention limits on logs and ensure that deletion policies include downstream log and monitoring systems.

Review error-handling paths too. A third-party SDK exception might include request details. Before returning an error to the browser, translate it into a safe customer message and keep any detailed diagnostic information in a restricted system with redaction.

## 8. A practical pre-launch review

Use this checklist to start a team review; it is not a certification checklist:

- We use a current supported Stripe integration that avoids raw card data passing through our server where possible.
- We have confirmed the applicable PCI validation in Stripe's Dashboard and asked a qualified adviser about uncertain scope.
- No raw PAN or security code is written to databases, application logs, analytics, support tools, or crash reports.
- Checkout and webhook endpoints use HTTPS with a current TLS configuration.
- Webhook signatures are verified against the raw request body.
- Secret keys and webhook secrets are stored outside source control and accessible only to required services.
- Test and live environments are separated; test credentials never fall back to live credentials.
- Dashboard users have individual accounts, least-privilege roles, and strong MFA.
- Third-party scripts on checkout pages are inventoried and minimized; CSP is tested.
- Logging, alerting, backups, support access, and data retention have been reviewed.
- The team knows how to rotate exposed credentials and how to escalate suspected data exposure.

## Exercises with answers

### Exercise 1: Choose a checkout design

Your team is choosing between sending card details to its own API and using a Stripe-supported payment component that sends payment details to Stripe. Which design generally reduces the systems that handle sensitive card data?

**Answer:** The Stripe-supported flow that sends sensitive payment details directly to Stripe generally reduces exposure because those details do not pass through the merchant's server. The business still has PCI duties and must verify its exact validation requirements.

### Exercise 2: What is safe to log?

Choose the safer log record: (A) full card number, CVC, and `pi_...` ID; (B) internal order ID, PaymentIntent ID, event type, and outcome.

**Answer:** B is safer. Never log the full card number or CVC. Even safe references should be access-controlled and retained only as needed.

### Exercise 3: Debugging a webhook

A developer parses incoming JSON and then serializes it again before checking the Stripe signature. Why might verification fail?

**Answer:** Signature verification uses the exact raw request body. Parsing and serializing can change whitespace, key ordering, or encoding, so the verified bytes no longer match the signed bytes. Verify using the raw body and supported SDK.

### Exercise 4: Secret key in a browser bundle

Your frontend build contains a Stripe secret key. What should you do first?

**Answer:** Treat the key as exposed: revoke or rotate it promptly, investigate use, remove it from the client bundle and source history/process, and move privileged API calls to a trusted server using protected secret storage. Merely deleting the current source line does not invalidate the exposed key.

### Exercise 5: Unexpected analytics script

The marketing team adds a new tag-manager script to the checkout page. What should the engineering team review?

**Answer:** Review the script's purpose, permissions, vendor and update path, data access, and whether it can affect payment fields. Minimize checkout scripts, update and test the CSP as needed, and document the data flow and approval.

## Challenge: Draw a safe checkout data-flow map

For a store using a Stripe client-side payment component, list the key systems and describe the data that should flow between them. Then identify three security controls and one question that still requires a compliance expert or Dashboard review.

### Worked solution

```text
Customer browser
  -> Stripe payment component: customer enters payment details
  -> Stripe: payment details are collected by the supported integration
  -> Store server: receives product/order ID and a safe payment reference
  -> Stripe API: server creates or confirms the intended payment with a secret key
  -> Store database: stores order state and relevant Stripe object ID
  <- Stripe webhook: signed event updates payment state
```

Controls: use HTTPS/TLS throughout; verify webhook signatures using the raw body; store the secret key in a server-side secret store with least-privilege access. Also restrict checkout scripts and redact logs. An expert/Dashboard question: which exact PCI validation form and scope apply to this business, current integration, and operating model? Do not infer that answer from this sketch alone.

## Key takeaways

- PCI DSS applies to organizations that store, process, or transmit cardholder or sensitive authentication data; Stripe's certification does not automatically certify your business.
- Keep raw card details away from your systems by using supported low-risk payment integrations whenever suitable.
- Never store or log full card numbers, CVCs, or other prohibited sensitive authentication data.
- Protect payment pages and webhooks with HTTPS/TLS; verify webhook signatures from the raw request body.
- Keep secret keys server-side, apply least privilege to keys and Dashboard users, and use strong MFA.
- Treat checkout scripts, logs, support tools, backups, and analytics as part of the payment data-flow review.
- Confirm your actual compliance requirements in Stripe's Dashboard and with a qualified adviser.

## Official references

- [Stripe Integration Security Guide](https://docs.stripe.com/security/guide)
- [Security at Stripe](https://docs.stripe.com/security)
- [Stripe PCI Compliance Guide](https://stripe.com/guides/pci-compliance)
- [Stripe API keys and restricted keys](https://docs.stripe.com/keys)
- [Verify webhook signatures](https://docs.stripe.com/webhooks#verify-signature)
- [PCI Security Standards Council: PCI DSS](https://www.pcisecuritystandards.org/standards/pci-dss/)
