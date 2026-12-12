# 32. Manage disputes and chargebacks

A dispute occurs when a customer challenges a payment through their bank or payment provider. The process can lead to a chargeback, evidence request, funds movement, and deadlines for responding. Disputes are time-sensitive and financial; use the Dashboard's current deadline and your organization's response process rather than relying on a remembered timeline.

This chapter explains a practical dispute workflow, evidence quality, customer communication, and how to record the outcome. It is educational and does not replace Stripe's current instructions, card-network rules, or legal advice.

## Learning goals

After this chapter, you should be able to:

- distinguish a dispute from a refund;
- identify the response deadline and dispute reason in Stripe;
- gather evidence relevant to the specific claim;
- submit a truthful, concise, well-organized response;
- track dispute status and financial consequences in your systems;
- prevent missed deadlines and preserve dispute history.

## Dispute vs refund

A refund is initiated by the merchant through Stripe. A dispute is initiated by the customer through their financial institution or payment provider. A customer might contact the merchant first, but they may also dispute a charge directly. A refund can sometimes resolve a customer's concern before a dispute, but once a dispute is open, follow the process and guidance shown for that dispute.

Do not assume that issuing a refund automatically closes a dispute or that a dispute can be ignored because you already contacted the customer. Check the current dispute state and follow Stripe's instructions.

## First-response checklist

When a dispute arrives:

1. Open the correct Stripe account and environment and inspect the dispute object.
2. Record the response deadline shown in the Dashboard or API.
3. Read the dispute reason and the exact evidence fields Stripe requests.
4. Locate the internal order, payment, receipt, customer communication, and fulfillment records.
5. Decide whether you will accept the dispute or submit evidence according to your policy.
6. Assign an owner and backup so the deadline is not missed.
7. Submit only accurate, relevant evidence and keep a copy of what was sent.

Dispute requirements vary by reason and payment method. The Dashboard may show evidence fields and a deadline specific to the case. Treat those as the source for action.

## Match evidence to the claim

Evidence should address why the customer says the payment is invalid. Examples include:

- **Product not received:** shipping address, carrier, dispatch date, tracking, and delivery record.
- **Service not received:** service date, usage/access logs, contract, work record, or communication.
- **Duplicate payment:** separate order receipts and evidence that the transactions represent distinct purchases.
- **Credit not processed:** refund record and status, customer communication, or cancellation data.
- **Product unacceptable or not as described:** product listing, terms, correspondence, and documented resolution offer.
- **Fraud/unauthorized claim:** relevant order/device/account activity and authentication records where appropriate.

The strongest response is specific, factual, and tied to the reason code. Do not submit a large unrelated archive. Do not fabricate, alter, or overstate evidence. If the record is incomplete, do not claim facts you cannot support.

## Evidence quality and privacy

Prepare evidence before submission:

- use readable documents and dates;
- show the relationship between the evidence and the disputed order;
- redact information not needed for the response, consistent with Stripe's instructions;
- avoid passwords, full card numbers, security codes, or unrelated customer data;
- use concise explanations with a timeline;
- check uploaded files and text for accuracy before submitting.

After submission, the evidence may be difficult or impossible to change depending on the process. Use a second reviewer for high-value or complex cases when your policy allows.

## Communicate with the customer

If appropriate, contact the customer promptly through a verified support channel. Ask what outcome they seek and share factual order details. Do not pressure them, threaten them, or ask them to share bank credentials. If the issue can be resolved with a refund or replacement, follow your policy and record the action.

Communication does not replace the formal response deadline. If a dispute must be answered, continue the documented process even while waiting for the customer.

## Accept or counter

Not every dispute should be contested. Consider the evidence quality, dispute reason, amount, customer relationship, time cost, and your company's policy. Accepting a dispute may be appropriate when the customer's claim is valid or the evidence does not support a response. If you counter, provide the requested evidence by the deadline and follow Stripe's exact submission process.

Do not create evidence merely to improve a metric. A factual, policy-compliant response is more important than contesting every dispute.

## Track the dispute lifecycle

Store a local dispute record linked to the original payment and order. Track the dispute ID, reason, amount/currency, deadline, assigned owner, evidence status, submission time, and result. Update the customer support case and accounting/reconciliation workflow.

Stripe can send dispute-related events as the case changes. Verify webhook signatures, process events idempotently, and avoid overwriting a more recent state with a delayed notification. Use the current event documentation for relevant event types.

## Prevention and learning

Dispute prevention starts before checkout:

- use clear billing descriptors and recognizable receipts;
- describe products, renewal terms, cancellation, and refund policy clearly;
- provide accessible customer support and easy cancellation where relevant;
- retain relevant order, delivery, and customer-consent records;
- use appropriate fraud tools and authentication for your business;
- review dispute reasons periodically to find product or fulfillment problems.

Do not use one dispute-prevention tactic as a guarantee. Investigate trends and change the underlying customer experience when repeated complaints point to a real issue.

## Common mistakes

- **Missing the deadline:** Assign an owner and monitor the date shown for the dispute.
- **Submitting generic evidence:** Address the exact reason and requested fields.
- **Overloading the response:** A concise timeline and relevant records are easier to assess.
- **Making unsupported claims:** Use only truthful evidence.
- **Ignoring customer communication:** A quick, respectful contact may resolve a misunderstanding.
- **Assuming a refund closes an open dispute:** Verify the current dispute state.
- **Exposing sensitive data in evidence:** Include only relevant information and redact appropriately.
- **Treating dispute events as one-time:** Update your system idempotently as the case changes.

## Exercises

Try the questions, then compare your answers.

1. What is the difference between a dispute and a merchant-issued refund?
2. Which deadline should your team follow when preparing evidence?
3. A customer says an item never arrived. Name four relevant evidence items.
4. Why should you avoid submitting unrelated documents?
5. Should the team contest every dispute automatically?
6. Does customer contact remove the need to meet a formal response deadline?
7. Name five fields to store in a local dispute case record.
8. Why should uploaded evidence be truthful and carefully reviewed?

### Exercise answers

1. The merchant initiates a refund; a dispute is initiated by the customer through their financial institution/payment provider.
2. Use the specific deadline currently shown for that dispute in Stripe's Dashboard or API and your internal process.
3. Shipping address, carrier, dispatch date, tracking number, delivery confirmation, and customer messages are examples.
4. It can obscure the relevant facts, expose unnecessary personal data, and make the response harder to assess.
5. No. Decide based on evidence, reason, policy, amount, and business context; accept when appropriate.
6. No. Continue the formal response process and meet the deadline even while communicating.
7. Dispute ID, reason, amount/currency, response deadline, assigned owner, evidence status, submission time, result, and linked order/payment.
8. The formal process relies on accurate evidence; fabricated or misleading information can create serious business and legal consequences.

## Worked challenge: respond to a “product not received” dispute

**Scenario:** A customer disputes a 75.00 order as not received. The store has a shipping label, a tracking number, and an internal note saying “probably delivered,” but no delivery scan. The response deadline is approaching.

**Solution:**

1. Confirm the dispute ID, reason, amount, payment, order, and deadline shown in Stripe.
2. Retrieve the actual carrier record and check the shipping address supplied for this order. Do not treat “probably delivered” as evidence.
3. Contact the customer through the verified support channel to ask whether the package arrived and whether they prefer replacement/refund under policy.
4. Determine whether the evidence supports a response. If no delivery proof exists, do not claim confirmed delivery. Follow company policy on accepting or countering.
5. If contesting, submit the accurate shipment record, address, date, tracking, product description, receipt, and concise timeline requested for the case.
6. If issuing a refund or replacement, verify how that interacts with the open dispute and follow the current Stripe process; do not assume the dispute closes automatically.
7. Record the submission/action, owner, and final status in the local dispute record. Update accounting and support after the result.
8. Review fulfillment procedures to decide whether carrier confirmation should be required for future orders above a risk threshold.

The response is based on actual evidence, not an internal guess, and the team does not miss the formal deadline while waiting for the customer.

## Key takeaways

- Disputes and refunds are different workflows; inspect the current dispute before acting.
- Use the deadline and evidence requirements shown for the specific case.
- Submit accurate, relevant, concise evidence and protect customer privacy.
- Make a deliberate decision to accept or contest; not every dispute should be fought.
- Track dispute state and use prevention trends to improve the customer experience.

## Official references

- [Disputes](https://docs.stripe.com/disputes)
- [Respond to disputes](https://docs.stripe.com/disputes/responding)
- [Dispute evidence](https://docs.stripe.com/disputes/stripe-dashboard)
- [Disputes API](https://docs.stripe.com/api/disputes)
- [Dispute event types](https://docs.stripe.com/api/events/types)
