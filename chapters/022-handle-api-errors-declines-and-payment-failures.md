# 22. Handle API errors, declines, and payment failures

Not every unsuccessful checkout means the same thing. An API request can fail before a payment attempt is created. A payment method can be declined by an issuer. A customer can abandon a required action. A network timeout can leave the result unknown. Treating all of these as “card declined” creates confusing messages and makes incidents harder to diagnose.

This chapter builds a useful failure taxonomy, explains customer-safe messaging, and shows how to choose a retry or investigation path.

## Learning goals

After this chapter, you should be able to:

- distinguish configuration/API errors from payment outcomes;
- separate a definitive failure from an unknown timeout;
- map errors to safe customer actions;
- log useful diagnostics without exposing sensitive data;
- avoid unsafe automatic retries;
- test failure and recovery paths.

## Four broad failure categories

### 1. Application input or authorization error

The request may contain an invalid quantity, inactive Price, expired order, or unauthorized order ID. Reject it before creating a Stripe object. Fix validation or ask the customer to correct their selection.

### 2. Stripe API or configuration error

The request may use a missing or incorrect credential, invalid parameter, unsupported combination, or unavailable permission. This is usually an application or operator problem, not a customer card decline. Log safe request context, return a generic message, and investigate the configuration or API call.

### 3. Payment method or issuer outcome

The payment method may be declined, require more customer input, or be unavailable for the requested transaction. The details vary by method and issuer. Stripe can expose structured error information, but it may not reveal the precise reason. Present a safe next step such as checking details or choosing another method.

### 4. Network or unknown outcome

Your server may time out or lose the response after sending a request. Stripe might have processed it. This is not the same as a confirmed failure. Reconcile the existing operation and use idempotency before retrying.

## Build a failure mapping

Create an application-level mapping rather than showing raw Stripe exception messages:

| Internal category | Customer message | Operator action |
|---|---|---|
| Invalid cart/order | “Review your order and try again.” | Inspect validation and catalog state |
| Payment method needs correction | “Check the payment details or choose another method.” | Review sanitized payment error and method |
| Authentication/action required | “Complete the verification step.” | Confirm client action flow and return state |
| Processing/pending | “Your payment is processing; we’ll update the order.” | Watch events/reconciliation |
| API configuration error | “We couldn’t start checkout. Try again later or contact support.” | Inspect request ID, endpoint, mode, permissions |
| Unknown timeout | “We’re checking the payment before you try again.” | Reconcile the operation; avoid duplicate create |

Use the actual state and method, not assumptions. A card decline and a bank redirect failure can need different actions.

## Read errors safely

Server-side SDKs can provide structured error properties such as error type, code, decline information, parameter, and request ID. The exact properties depend on the SDK version and error. Use the current Stripe error documentation and log only fields that are safe and useful.

Example of sanitized logging:

```js
logger.warn("Stripe payment attempt did not complete", {
  orderId: order.id,
  operationId,
  requestId: error.requestId,
  errorType: error.type,
  errorCode: error.code,
  environment: "test",
});
```

Do not log secret headers, client secrets, complete request bodies, card numbers, security codes, or unnecessary customer data. Keep diagnostic logs access-controlled and follow retention policy.

## Retry decisions

Classify the outcome before retrying:

- A validation error usually needs corrected input or code; repeating the same request is not useful.
- A confirmed payment-method decline might allow the customer to choose another method or correct details.
- A temporary API/service failure may be retryable with bounded backoff and the same operation identity where supported.
- A timeout is uncertain; inspect the existing operation and Stripe object before creating another payment.
- A customer-action-required state is not a failure to retry on the server; continue the documented client confirmation flow.

Do not automatically retry a customer payment repeatedly. It can create duplicate attempts, frustrate the customer, or trigger issuer/fraud controls. Follow Stripe's current retry guidance for the specific error and method.

## Decline feedback without overpromising

Issuer-provided information can be generic or incomplete. Avoid telling a customer the exact reason unless the supported response is clear and appropriate to share. A general message can suggest checking details or contacting the card issuer, while allowing another payment method.

Do not claim that a retry will work. Do not reveal internal fraud signals or rules. If the application blocks an attempt for risk or account reasons, use your reviewed customer-support policy.

## Keep attempt and order states distinct

A failed attempt does not always mean the order is permanently canceled. The customer may correct details and try again. Conversely, an order should not remain infinitely payable after it expires or inventory is released.

Model both:

```text
Order: awaiting_payment
Attempt 1: payment_method_declined
Attempt 2: requires_customer_action
Order: payment_pending
Attempt 2: succeeded
Order: paid
```

This history makes it easier to support the customer and determine whether a duplicate payment exists.

## Customer support investigation checklist

When a customer reports failure, gather only necessary facts:

1. Internal order ID and environment.
2. Stripe object ID or request ID, if available.
3. Time of attempt and local order state.
4. Whether the customer saw a redirect or authentication prompt.
5. Sanitized error category and next step already tried.
6. Whether another attempt or charge appears in Stripe.

Never ask for a full card number, security code, password, or secret credential in a support ticket. Direct customers to secure payment UI for corrections.

## Common mistakes

- **Calling every error a decline:** Configuration and network failures need different handling.
- **Showing raw exception text:** It may be confusing or reveal internal information.
- **Retrying every error automatically:** Classify first and use a safe operation identity.
- **Treating timeouts as definite failure:** The request may have succeeded remotely.
- **Creating a new payment after any client error:** Check existing server state.
- **Telling customers issuer details you do not know:** Issuer responses can be generic.
- **Losing the attempt history:** Store request and object identifiers with local state.
- **Logging full API payloads:** Keep diagnostics sanitized.

## Exercises

Try the questions, then check your answers.

1. A missing API key causes PaymentIntent creation to fail. Should the customer be told their card was declined?
2. A card issuer declines an attempt. Name two safe next steps the customer might take.
3. Why is a timeout different from a confirmed decline?
4. What diagnostic information can help operators without logging secrets?
5. When should a validation error be retried?
6. Why should the app keep payment attempt history separate from order status?
7. The customer sees “complete authentication.” What should the app do rather than create a second PaymentIntent?
8. Name three sensitive values support staff should never request through an ordinary ticket.

### Exercise answers

1. No. It is a server configuration problem. Give a neutral checkout-unavailable message and alert the operator.
2. Check the entered details, choose another supported payment method, or contact the issuer if appropriate. Do not promise a retry will succeed.
3. A timeout means the client did not receive a response and the remote operation may have succeeded. A confirmed decline is a known payment outcome.
4. Internal order ID, operation ID, request/object ID, environment, timestamp, endpoint, sanitized error type/code, and status.
5. After the underlying input or code is corrected. Repeating the same invalid request does not help.
6. An order may remain retryable after one failed attempt; history explains what happened and helps prevent duplicates.
7. Continue the documented customer action/authentication flow and verify the resulting state on the server.
8. Full card number, security code, password, secret API key, webhook secret, or client secret are examples.

## Worked challenge: diagnose a “payment failed” report

**Scenario:** A customer says checkout failed, but they see a pending bank transaction. The application logged only `payment failed` and immediately created another PaymentIntent.

**Solution:**

1. Stop creating further payment attempts until the first operation is understood.
2. Locate the local order and attempt history using the customer's support case through authorized internal tools.
3. Confirm environment, PaymentIntent ID, request ID, time, current object status, amount/currency, and any relevant pending or processing event.
4. Classify whether the first attempt is processing, requires action, definitively failed, or unknown due to a timeout. Do not infer from the generic application log or the bank's pending display alone.
5. If the first attempt can still complete, guide the customer through the supported status flow and avoid another charge. If it definitively failed, explain a safe retry option.
6. Improve the logs to include sanitized error category and operation/request IDs. Add idempotency for create requests and a reconciliation path for unknown outcomes.
7. Test a delayed result, network timeout after remote success, duplicate submit, and a confirmed decline.

The customer-facing response should be honest: the team is checking the payment before asking the customer to try again.

## Key takeaways

- Separate input errors, configuration/API errors, payment outcomes, and unknown network results.
- Use structured, sanitized diagnostics and customer-safe messages.
- Retry only after classifying the state and using a stable idempotency design.
- Preserve attempt history and keep order state meaningful.
- When the outcome is uncertain, reconcile before asking for another payment.

## Official references

- [Stripe error handling](https://docs.stripe.com/error-handling)
- [Card declines](https://docs.stripe.com/declines)
- [API error types](https://docs.stripe.com/api/errors)
- [Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Stripe request IDs](https://docs.stripe.com/api/request_ids)
