# Chapter 059: Support Customers and Investigate Payment Issues

Payment problems feel urgent to customers. They may see a bank authorization but no order, receive a decline they do not understand, or wait for a refund that has not appeared yet. A support process should be empathetic and accurate while protecting the customer's financial information. This chapter gives a step-by-step method for investigating common cases using your own order records and Stripe's Dashboard/API information.

Support procedures vary by business. Define who can issue refunds, change subscriptions, respond to disputes, and view customer data. Follow your privacy, security, and financial approval policies.

## Learning goals

You will learn to:

- gather the minimum information needed to locate a payment safely;
- distinguish a decline, pending payment, duplicate appearance, refund, and dispute;
- use internal and Stripe identifiers to investigate a case;
- communicate realistic next steps without promising bank timing;
- escalate security, webhook, and reconciliation problems;
- build a reusable support runbook and case record.

## 1. Begin with safe identification

Ask the customer for an order number, account email, approximate date, amount, and currency. Use your approved identity-verification process before sharing private order details. Do not ask for:

- full card number;
- CVC/CVV/security code;
- online banking password;
- one-time passcode or account recovery code;
- a screenshot that exposes full card or bank details.

If a screenshot helps, ask the customer to redact sensitive fields first. A partial card brand/last-four may help match a payment if your support process allows collecting it, but prefer your internal order ID and provider identifiers.

Internally, find the order and confirm the environment and Stripe account. Search using the order ID or the Stripe PaymentIntent, Checkout Session, invoice, refund, or dispute ID already stored by your application. Avoid searching by name alone when multiple customers can share a name.

## 2. Use a consistent investigation sequence

For each support case:

1. Verify the requester and identify the order.
2. Read the local order and payment state.
3. Locate the linked Stripe object in the correct account and mode.
4. Check recent events and webhook delivery/processing records.
5. Compare the provider state with local state.
6. Check whether fulfillment, refund, or another side effect already occurred.
7. Choose the approved action: explain, retry, update a payment method, refund, escalate, or reconcile.
8. Record the outcome using minimal data.
9. Give the customer a clear next step and expected follow-up point.

This sequence helps avoid duplicate actions. For example, issuing a second refund before checking the first can over-refund a customer, while retrying a payment without checking its state can create a second charge.

## 3. Understand common payment states

### Payment succeeded

Confirm the successful provider object is linked to the correct order and amount. Check that fulfillment has completed. If the payment succeeded but the order is still pending, this may be an event-processing issue rather than a payment failure. Follow the reconciliation/runbook procedure; do not charge the customer again.

### Payment requires customer action

Some payments require authentication or another customer step. Ask the customer to resume through your application’s approved flow. Do not send a client secret or private provider details in a support email. The application should create an authenticated session or a safe link that belongs to the correct customer.

### Payment is processing or pending

Some payment methods take time to reach a final result. Explain that the order is still being confirmed and state when your team will check again according to your policy. Do not describe it as paid until the verified state supports that. Do not create a replacement payment unless the integration has checked the original and its retry behavior.

### Payment failed or was declined

Stripe can provide decline information in the Dashboard and API, but issuers often return a generic reason. A decline can be caused by incorrect details, insufficient funds, suspected fraud, card restrictions, or other issuer rules. If card details appear wrong, ask the customer to correct them or use another payment method. For a generic issuer decline with correct details, the customer may need to contact the card issuer because issuers generally share specific details with their cardholder.

Do not encourage endless retries. Card networks limit retries for some declines, and repeated attempts can look suspicious or increase declines. Use Stripe's returned advice/decline information and current retry guidance. If your Billing integration manages recurring payments, use its configured collection and retry workflow rather than manually creating duplicate attempts.

### Refund is pending or not visible

First check the Refund object and payment timeline in Stripe. A refund can be pending, succeeded, or failed depending on the balance and payment method. Refunds go back to the original payment method; they cannot be redirected to a different card or bank account. The customer's bank statement may take time to update, and timing depends on the card network and issuer. Do not promise an exact posting date unless your approved policy and current provider guidance support it.

Stripe uses available balance for refunds. If that balance is insufficient, some card refunds can remain pending; a refund may also fail for reasons related to the customer's bank or payment method. Check the actual refund status and failure reason before telling the customer to contact their bank or before offering another approved refund method.

### Customer reports a duplicate charge

A bank statement can show a pending authorization alongside a completed payment, or the customer may have submitted checkout twice. Locate all matching payments, compare their statuses and IDs, and check whether both were actually captured/succeeded. Do not decide from a screenshot alone. If a genuine duplicate payment exists, follow the refund policy and approved refund process for the extra transaction.

### Dispute or chargeback

A dispute begins when the cardholder questions a payment with the issuer. It can reverse the payment amount and add a network dispute fee. Treat notices as time-sensitive. Verify the dispute, reason, deadline, and associated payment. Gather only relevant evidence, such as the order/receipt, delivery or service records, cancellation terms, and customer communications. Stripe's Dashboard guides the evidence workflow; the appropriate evidence depends on the dispute reason. Contacting the customer can be a useful first step when suitable, but do not pressure them or fabricate evidence.

## 4. Check local state and provider state together

Your application and Stripe can temporarily show different states because events are asynchronous or a webhook handler failed. A support investigation should compare:

| Local record | Provider record |
| --- | --- |
| Internal order ID and amount | PaymentIntent/Checkout Session/Invoice ID and amount |
| Order status and timestamps | Current payment status and event history |
| Fulfillment job/result | Webhook delivery and application processing record |
| Refund request and reason | Refund ID and current refund status |
| Customer-facing message | Relevant event, decline, or failure details |

If the provider shows success and your order is pending, do not ask the customer to pay again. Check the webhook delivery, queue, and event handler logs. Use an audited repair or reconciliation operation to update the internal state after verifying the object/order match. If your local state shows paid but the provider state is not successful, pause fulfillment as appropriate and escalate.

## 5. Write clear, respectful messages

A useful reply contains what you confirmed, what is happening next, and whether the customer needs to act. Avoid exposing internal errors or blaming the card issuer.

### Example: generic decline

> “The payment was declined by your card issuer, so we haven’t completed this order. Please check the details or try another payment method. If the information is correct and it still fails, your card issuer can provide more detail.”

### Example: payment still processing

> “Your payment is still being confirmed, so we have not marked the order complete yet. We’ll check the status again and update you by [approved time window]. Please avoid submitting another payment while we investigate.”

### Example: refund initiated

> “We issued a refund for [amount] to the original payment method. The bank may take time to display it. We’ll monitor the refund status; if it fails or remains unresolved, we’ll contact you with the next step.”

Do not insert a time estimate unless your policy is accurate for the method and region. Do not say “Stripe has your money” or “your bank is at fault” without evidence.

## 6. Use a case record without collecting too much

A support case can record:

- internal case and order IDs;
- verified account/customer reference;
- Stripe object and event IDs needed for investigation;
- issue category and safe status summary;
- support actions and approver when required;
- communication sent and next follow-up date.

Avoid copying raw API responses, complete webhook bodies, card data, secret keys, or unrelated personal details into a ticket. Link to restricted operational records rather than duplicating sensitive data into a broader support system. Apply retention rules to case records too.

## 7. Escalate when the issue is bigger than one order

Escalate promptly if you find:

- possible API key or webhook secret exposure;
- unauthorized Dashboard activity or payment changes;
- multiple orders stuck after a deployment;
- a spike in failed webhooks or queue backlog;
- duplicate fulfillment or unexpected successful payments;
- a mismatch that could affect financial reporting;
- customer data exposed in logs, analytics, or tickets;
- a dispute deadline or regulated obligation your team does not understand.

For technical issues, include sanitized IDs, timestamps, environment, endpoint response status, and the steps already taken. Never include credentials or raw card data. For account-specific Stripe issues, use authenticated Stripe support channels from the Dashboard rather than sending secrets by email.

## 8. Common support pitfalls

### Asking for sensitive credentials

Support should never need a customer's CVC, bank password, or one-time code. Requesting these creates security risk and destroys trust.

### Refunding before checking status

A payment may still be pending or a refund may already exist. Inspect the actual provider object first and follow approval limits.

### Promising immediate bank posting

The refund object's status is not the same as a bank statement posting. Explain what has happened on your side and use a careful timing expectation.

### Marking an order paid manually

A manual status change without verification can grant goods or access without a successful payment. Use an audited reconciliation path.

### Repeated retries

Unbounded retries can increase declines, trigger issuer defenses, or create duplicate transactions. Follow advice codes and billing retry design.

## Exercises with answers

### Exercise 1: Pending bank payment

A customer says the bank app shows a debit, but your order is pending. What should support check before creating another payment?

**Answer:** Verify the order and environment, inspect the linked Stripe payment object and its status, review events and webhook processing, and check whether the payment method is delayed. Do not create a second payment until the first attempt's state and retry behavior are understood.

### Exercise 2: Generic decline

Stripe reports a generic issuer decline, and the customer says their card details are correct. What is a reasonable next step?

**Answer:** Explain that the issuer did not authorize the payment and may have more specific information. The customer can contact the issuer or try another payment method. Avoid repeated blind retries.

### Exercise 3: Refund screenshot

A customer sends a screenshot showing a payment. Can you issue a refund immediately?

**Answer:** First verify the customer, locate the actual payment in the correct account, confirm its status and refund history, and follow approval policy. The screenshot is context, not authoritative transaction state.

### Exercise 4: Paid at Stripe, pending locally

What should the support agent do if Stripe shows success but your database says pending?

**Answer:** Do not request another payment. Escalate or follow the reconciliation runbook: verify object/order mapping, inspect webhook delivery and processing, then apply an audited repair if appropriate.

### Exercise 5: Sensitive information in a ticket

A customer pastes their full card number and CVC into support chat. What should the team do?

**Answer:** Do not copy or repeat the details. Restrict access to the message, follow the organization's incident/data-handling procedure to remove or redact it where possible, notify the security/privacy owner as required, and remind staff never to request those details.

## Challenge: Investigate a missing digital subscription

A customer reports that they paid yesterday but cannot access the service. Your database shows a pending order, the linked invoice has a payment attempt, and an event-processing queue contains a failed message. Describe an investigation and customer response.

### Worked solution

1. Verify the customer's account through the approved support process and locate the internal order.
2. Confirm the live/sandbox account and the linked Customer, Subscription, and Invoice identifiers.
3. Inspect the invoice/payment status in Stripe and check for authentication-required, failed, or successful status; do not infer payment solely from a bank screenshot.
4. Review the event ID, webhook delivery result, queue error, and whether a retry has already run.
5. If the provider state is successful, replay or reconcile through the idempotent processing path, verify the entitlement is granted once, and record the repair.
6. If the provider state is pending or failed, keep access/payment state consistent with product policy and give the customer a safe next step.
7. Send a message such as: “We found the order and are checking a delayed update. Please don't submit another payment. We'll update you by [approved follow-up time].”
8. If several customers are affected, alert engineering/on-call and check release or webhook health rather than treating the case as isolated.

## Key takeaways

- Verify the requester and use internal/provider IDs; never ask for a full card number, CVC, password, or one-time code.
- Check both local state and Stripe's actual object/event history before retrying, refunding, or marking an order paid.
- Issuers often provide generic decline reasons; communicate a safe next step and avoid repeated blind retries.
- Refund status and bank-statement timing are different; report what the provider confirms without promising unsupported dates.
- Disputes are deadline-sensitive and need evidence tied to their reason; never fabricate or over-share information.
- Keep support records minimal and escalate security, event pipeline, or multi-customer incidents quickly.

## Official references

- [Stripe card declines](https://docs.stripe.com/declines/card)
- [Refund and cancel payments](https://docs.stripe.com/refunds)
- [Stripe disputes](https://docs.stripe.com/disputes)
- [Stripe webhooks](https://docs.stripe.com/webhooks)
- [Search in the Stripe Dashboard](https://docs.stripe.com/dashboard/search)
- [Stripe API request logs](https://docs.stripe.com/development/dashboard/request-logs)
