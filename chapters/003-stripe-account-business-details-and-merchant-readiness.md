# 003 - Stripe Account, Business Details, and Merchant Readiness

## Learning goals

After this chapter, you should be able to explain why Stripe needs accurate account and business information, identify the kinds of details an account owner may need to prepare, find the account's verification status, and distinguish learning in test mode from being ready to accept live payments. Requirements change by country, business type, payment product, and account configuration, so this chapter teaches a safe preparation process rather than a universal document checklist.

## 1. Account setup is more than creating a login

A Stripe login gives a person access to a Dashboard. The business account represents the business using Stripe, and Stripe may need information about the people who own, control, or represent that business. The exact information is determined by Stripe's current onboarding flow and applicable requirements for the account.

For example, a business might need to provide some combination of:

- The country and legal structure of the business.
- The business's legal name, address, website, and a clear description of what it sells.
- Details about an authorized representative and, when requested, owners or other people who control the business.
- Tax or business registration information, if applicable.
- A customer support contact and statement information that helps customers recognize charges.
- Payout account details, if the business is setting up payouts.
- Additional information or documents if Stripe cannot verify information automatically.

This list is an orientation, not a promise that every account needs every item. Do not use a checklist copied from another country or another business type as the final authority. The requirements shown in the Stripe Dashboard and official Stripe guidance for your situation take precedence.

## 2. Know which account you are setting up

People often use the word “account” for several different things:

| Account or record | Meaning |
|---|---|
| Stripe user | A person who signs in and has a role or permission set |
| Stripe business/account | The Stripe account associated with a business and its payment activity |
| Customer | A customer record in your Stripe integration; it is not your Stripe login |
| Connected account | In a Connect integration, an account associated with a platform or marketplace |
| External payout account | A bank account or another supported destination for payouts |

This course mostly discusses a business using a standard Stripe Dashboard account. A marketplace using Stripe Connect has a different account model, onboarding responsibilities, and flow. Do not create a Connect integration merely to let ordinary users sign in to your website; your website's user accounts and Stripe business accounts solve different problems.

## 3. Confirm country and business support before building around it

Stripe's availability and product capabilities depend on the country and account context. Before choosing a business model, confirm that your business can create the relevant Stripe account and that the payment product you need is available for your intended region, currency, customers, and payment methods.

Also check whether the business category is supported. Some business activities are prohibited, while others may require additional review, limits, or approval. Never disguise or misclassify a business to bypass review. If your product is unusual, regulated, or potentially restricted, read the current Stripe restrictions and seek clarification from Stripe before designing a payment flow around it.

Availability is not just “can I create a login?” Check the complete use case:

1. Where is the legal business established?
2. Where are the business and its customers located?
3. What goods or services are being sold?
4. Which payment methods and currencies are needed?
5. Where should the account receive payouts?
6. Does the proposed product require a specialized Stripe product such as Billing, Connect, or Terminal?

Answering these questions early can prevent building a checkout flow that cannot be used for the intended business later.

## 4. Make business details clear and consistent

Information should be accurate and consistent with the business's official records. If the legal business name differs from the brand customers see, keep the distinction clear. Your website should explain what customers are buying, the price or pricing model, how to contact support, and relevant refund, cancellation, shipping, or service terms for your business.

A statement descriptor is text that can help a customer recognize a charge on a statement. Choose a truthful, recognizable descriptor and follow the rules shown for your account. Do not use a misleading name that customers will not associate with the purchase.

Use a fictional example for practice:

```text
Brand shown on site:       Bright Leaf Guides
Legal entity in records:   Bright Leaf Learning LLC
What the business sells:   Downloadable study guides
Support email:             help@example.invalid
Order confirmation:        Includes the product name and support path
```

The `.invalid` email domain above is reserved for examples. It is not a working support address. In a real account, use contact details that the business controls and can respond to.

If Stripe asks for a document, make sure the information matches the account details and that the document is of the accepted type for that country and requirement. Do not edit a document to make information appear different. Upload sensitive documents only through the approved Dashboard workflow; do not put identity or business documents in a source repository or send them to an unrelated person.

## 5. Find verification requirements and status

The Stripe Dashboard is the place to review account status and requests for additional information. Look for the account status or verification area and follow the instructions presented there. Stripe may verify information automatically, request clarification, or ask for documents. The process and review time can vary.

If a review is pending, do not assume the account is fully ready to accept every live payment or receive every transfer. Check the Dashboard's current status, the capabilities or requirements relevant to the products you use, and any notices from Stripe. Avoid promising customers a launch date based on an assumed review time.

When something is rejected or needs more information:

1. Read the exact request and error message in the Dashboard.
2. Compare the submitted information with the authoritative business record.
3. Check that the document matches the requested category, is current, complete, and readable.
4. Correct the source account information if it is wrong, then submit the requested evidence through the approved route.
5. If you still do not understand the request, contact Stripe through the Dashboard or official support channel.

Do not repeatedly upload random documents or create extra accounts to work around a verification hold. Preserve the actual request and follow the official path to resolve it.

## 6. Separate test readiness from business activation

You can learn the technical integration in test mode before your business is ready to process live payments. Test mode is for simulated workflows. Live mode is for real payment activity and has real operational consequences.

This creates two different readiness questions:

### Is the integration technically ready?

- Does the application create the intended payment flow?
- Are success, pending, failure, authentication, refund, and webhook paths handled?
- Are test and live credentials kept separate?
- Can you reconcile an order with the relevant Stripe records?
- Have you verified the user experience on desktop and mobile?

### Is the business account ready for live operations?

- Has the business provided the details requested for its account?
- Does the Dashboard show any outstanding requirements?
- Is the business category supportable under current terms?
- Are customer support, refund, cancellation, and fulfillment procedures ready?
- Are payout details, access controls, and financial operations prepared?

An integration can pass technical tests while the account still has an outstanding verification task. Conversely, an account can be set up while the application is not safe to launch. Check both sides.

## 7. Protect account access

The person who owns a business account should control recovery methods and account security. Give each teammate an individual account with only the access needed for their work. Do not share one login across a team. Use strong, unique authentication and enable available multi-factor authentication. Remove or adjust access when someone's role changes.

Development credentials and Dashboard access are separate control surfaces. A developer who needs to implement a test integration should not automatically receive unrestricted access to live credentials, payouts, or account ownership. Use test keys for development and keep access to live secrets limited to the backend deployment and trusted operators who need it.

If you receive an email asking for sensitive credentials, do not follow an unexpected link. Navigate to the Dashboard directly using a known address and review the account there. Stripe's official security guidance should be consulted for current account-protection options.

## 8. A practical, privacy-conscious preparation worksheet

Before starting account activation, a business owner can privately prepare a worksheet such as:

```text
Business country and legal structure: [confirm from official records]
Legal business name and address:      [confirm from official records]
Public brand and website:             [check that customers can identify the offer]
Products or services:                 [describe them plainly and accurately]
Customer support path:                [confirm that it works]
Refund/cancellation terms:            [write and publish appropriate terms]
Payout destination:                   [verify using the Dashboard instructions]
Account status:                       [review current requirements in Dashboard]
Team access:                          [assign individual users and roles]
```

Do not paste real identity numbers, bank details, passwords, or private documents into course notes, a public issue, or a code example. Keep sensitive business records in the proper secure system. The worksheet is a planning aid, not a request to share personal information with this course.

## 9. Example: a small digital shop

Maya plans to sell downloadable design templates. She first checks whether Stripe supports the business and country for the intended product. She prepares a clear website describing the templates, prices, refund terms, and a working support contact. She enters accurate business information in the Dashboard and responds to the specific verification request displayed there.

Meanwhile, her developer builds the checkout in test mode. The integration can be tested without exposing a live secret or charging real buyers. Before launch, Maya checks account status and the developer verifies the live integration checklist. If the Dashboard still shows a requirement, they do not treat the system as ready merely because the test payment succeeded.

Notice the two tracks: business readiness and technical readiness. Neither replaces the other.

## Common mistakes

- **Assuming requirements are identical worldwide.** Requirements vary. Use the current account-specific Dashboard instructions.
- **Entering a brand name where a legal entity name is requested.** Read the field label and use accurate information.
- **Uploading sensitive records into Git or a public support ticket.** Submit only through the approved secure channel.
- **Assuming technical test success means live activation is complete.** Check the business account's current status separately.
- **Ignoring restricted-business rules.** Review current restrictions before committing to a business model or accepting live payments.
- **Sharing one Dashboard login with every teammate.** Use individual users and appropriately scoped access.
- **Trying to avoid a review by opening duplicate accounts or changing the business description.** Provide truthful information and resolve the request through official support.
- **Using an unclear statement descriptor or unreachable support contact.** Customers need to recognize and ask about charges.

## Exercises

Answer these before checking the solutions.

1. What is the difference between a Stripe user, a Stripe business account, a Stripe Customer object, and a connected account?
2. A developer has successfully run a test payment. Does that prove the business can process live payments? Give two separate checks that remain.
3. Why should an example or course repository not contain real identity documents, bank details, or secret credentials?
4. Your business is registered under “North Star Learning Ltd” but its website brand is “StarPath.” How should you handle those names when a form asks for legal name versus public brand?
5. What should you do if a verification document is rejected because its address does not match the account?
6. Why is it unsafe to classify a restricted product inaccurately in order to try to pass account review?
7. Name two ways to reduce account-access risk for a development team.

## Exercise answers

1. A Stripe user is an individual who signs in. The Stripe business account is the business's Stripe relationship and payment context. A Customer object is a record used by an application integration for a buyer. A connected account is a separate account relationship used in a Connect platform or marketplace integration.
2. No. Test payments validate parts of the technical flow, not live account activation. Check the Dashboard for outstanding account requirements and verify the live integration is safely configured with the correct live environment and operational procedures.
3. Public repositories and course materials can be copied, indexed, or accessed by people who should not see the information. Secrets can enable API access, and identity or bank records are sensitive personal/business data. Use placeholders and secure, approved storage.
4. Enter “North Star Learning Ltd” when the field asks for the legal name. Use “StarPath” only where the form asks for the customer-facing brand, website, or statement information. Do not substitute one for the other without reading the field.
5. Review the exact Dashboard request, compare the account with authoritative current records, correct inaccurate account information through the Dashboard if appropriate, and submit the correct accepted document through the approved secure upload flow. Contact official support if the request remains unclear.
6. Misclassification is inaccurate and can create risk for customers and the business; it does not resolve the underlying eligibility or verification concern. Review the supported-business guidance and ask Stripe for clarification before building around the product.
7. Give each teammate an individual login with only needed permissions, enable multi-factor authentication, remove access when roles change, and restrict live secret-key access.

## Challenge: prepare a fictional shop for a safe launch

You are advising a fictional business, **Maple Notes**, which sells downloadable study planners. It has a test checkout that succeeds, but the owner has not reviewed the Stripe Dashboard's account status. The team shares one Dashboard login, and its website has no visible refund policy or support contact.

Write a launch-readiness plan in priority order. Do not invent country-specific document rules. Your plan should cover account information, supportability, test/live separation, user access, customer communication, and the decision to launch.

### Worked solution

1. **Pause live launch.** A successful test payment proves only that one test path ran; it does not show that account requirements are complete or that the customer-support flow is ready.
2. **Review the official account status.** The owner signs in directly to the Stripe Dashboard and reads the requirements shown for the account. They provide truthful, matching information and submit only requested materials through the Dashboard's approved flow.
3. **Confirm the business model.** The owner checks the current Stripe supported-business requirements for the business country and downloadable product. If anything is unclear or potentially restricted, they ask Stripe through official support before proceeding.
4. **Improve customer information.** Publish a working support contact and clear refund/cancellation terms suitable for the business. Make the product and price understandable before purchase and ensure the customer can recognize the business on their receipt or statement.
5. **Fix team security.** Replace the shared login with individual users, assign minimum required roles, enable available multi-factor authentication, and keep live secrets restricted to the trusted server deployment and operators who require them.
6. **Retest both technical and operational paths.** In test mode, test success, failure, pending states if relevant, and support/refund handling. Check that test keys and live keys are not mixed and that secrets are not exposed in browser code or source control.
7. **Make launch a deliberate decision.** Proceed only when account-specific Dashboard requirements, business supportability, customer information, access controls, and production integration checks are satisfactory. If the account status is still incomplete, continue testing without accepting live payments.

This plan avoids guessing which documents are required. The Stripe Dashboard and current country-specific guidance determine the exact account requirements.

## Key takeaways

- Stripe account setup includes a business and verification context, not just a developer login.
- Country, legal structure, business activity, and product requirements can change what Stripe asks for.
- Use accurate, consistent details and the approved Dashboard channel for sensitive documents.
- Check technical integration readiness separately from business-account readiness.
- Secure Dashboard access with individual users, scoped roles, and available multi-factor authentication.
- When requirements are unclear, consult current official Stripe guidance rather than guessing or bypassing review.

## Further reading

- [Stripe account verification guide](https://support.stripe.com/questions/stripe-verification-guide) - common verification guidance and troubleshooting.
- [What Stripe may ask for to verify an account](https://support.stripe.com/questions/what-do-i-need-to-do-to-verify-my-stripe-account) - explains that requested information depends on country and account details.
- [Business information requirements](https://support.stripe.com/questions/business-information-requirements-to-use-stripe) - overview of business identification and supportability checks.
- [Stripe global availability](https://stripe.com/global) - review the current supported-country information.
- [Stripe Restricted Businesses](https://stripe.com/legal/restricted-businesses) - check current prohibited or restricted categories.
