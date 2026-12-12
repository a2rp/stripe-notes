# 33. Reduce fraud with Stripe Radar

Payment fraud can create losses, customer harm, disputes, and operational work. Stripe Radar uses available transaction signals to help assess risk and apply controls. It can support a broader fraud program, but no tool can guarantee that every fraudulent transaction is blocked or every legitimate customer is approved.

This chapter introduces risk decisions, rules, reviews, false positives, and responsible monitoring. Exact features depend on the Stripe account and product configuration; use the current Radar documentation and Dashboard.

## Learning goals

After this chapter, you should be able to:

- explain the role of automated risk evaluation;
- distinguish allow, block, and review outcomes;
- understand that risk decisions have false positives and false negatives;
- build a cautious rule and review process;
- use feedback and disputes to improve controls;
- protect customers and avoid unnecessary data collection.

## Fraud controls are layered

A fraud system is only one layer. A complete approach can include:

- account security and authentication;
- velocity and abuse controls in your application;
- clear product descriptions and billing terms;
- Stripe's risk evaluation and authentication capabilities;
- manual review for selected cases;
- customer support, refund, and dispute processes;
- monitoring and periodic rule review.

Do not expect a risk score alone to decide every business outcome. Combine risk signals with order context and appropriate policy.

## Risk outcomes: allow, block, review

At a high level, a payment decision can be:

- **Allowed:** continue through the payment flow, while still handling later failures or disputes.
- **Blocked:** prevent the payment under a configured rule or risk decision.
- **Reviewed:** hold for an authorized person or process to inspect before proceeding.

The actual Radar terminology and behavior can vary by feature and settings. A blocked payment can frustrate a legitimate customer; an allowed payment can still be disputed. A review queue needs clear owners and response targets so orders do not remain stuck indefinitely.

## Build rules carefully

Rules can automate decisions, but every rule can affect real customers. Before adding or changing a rule:

1. define the risk pattern you are trying to address;
2. use Stripe's documented rule syntax and available signals;
3. estimate the effect on legitimate customers as well as fraud;
4. test in a safe environment or use supported simulation tools;
5. start with a review or limited rollout when appropriate;
6. monitor approval, decline, dispute, and support outcomes;
7. document who may change the rule and how to roll it back.

Avoid writing overly broad rules based on one weak signal. Device, location, email, or purchase patterns can be shared by legitimate customers and can change for benign reasons. Do not use sensitive personal traits or proxies in a way that violates policy or applicable law.

## Manual review operations

Manual review is useful only if the process is workable. Define:

- which cases enter review;
- who can approve or block them;
- what evidence is needed and where it comes from;
- how long an order may remain pending;
- what the customer sees while waiting;
- how the review decision is audited;
- how false positives are escalated and corrected.

Reviewers should see the minimum information needed to decide. Avoid copying full card data, passwords, or unnecessary personal information into internal tools.

## Fraud decision vs payment state

A Radar outcome is not the same as a final payment result. A payment that is allowed can still require authentication, fail, or remain processing. A review may be waiting on your team. A blocked attempt does not necessarily mean the whole order should be deleted.

Model separate state:

```text
risk_decision: review
payment_status: requires_payment_method
order_status: awaiting_payment_review
```

Map these concepts into your application's workflow. Keep a record of the decision, the rule or review source when available, and the next action.

## Use feedback to improve

Review outcomes over time:

- confirmed fraud and disputes;
- legitimate orders blocked or challenged;
- customer support contacts about failed checkout;
- review queue age and workload;
- payment acceptance and authentication behavior;
- changes after a rule update.

Do not optimize only for a low fraud count. A very strict rule might block many legitimate customers and harm conversion. Use appropriate measures together and investigate changes by method, product, region, and customer journey where your data and policies allow.

When a customer reports a false positive, follow a secure support path. Do not ask them to send payment credentials in email. Correct the underlying account or rule only through an authorized process.

## Authentication and risk

Authentication such as 3DS can be part of risk management, but the issuer and payment context influence the final flow. Do not promise that authentication guarantees a payment cannot be disputed. Use Stripe's supported authentication behavior and current SCA guidance rather than forcing unsupported decisions from your own code.

## Common mistakes

- **Treating Radar as a guarantee:** Risk systems reduce risk but cannot eliminate it.
- **Blocking on one weak signal:** Legitimate customers can share or change signals.
- **No review owner:** Manual decisions become a queue that never clears.
- **Conflating risk and payment state:** A risk decision does not equal a successful charge.
- **Optimizing only for fraud rate:** False declines and customer impact matter too.
- **Collecting excessive data to improve a score:** Minimize data and respect policy.
- **Changing live rules without monitoring or rollback:** Rule updates need controlled rollout.
- **Assuming 3DS prevents all disputes:** Authentication is not an absolute guarantee.

## Exercises

Try the questions before checking the answers.

1. Name three layers of a fraud-prevention approach besides an automated risk score.
2. What is the difference between an allowed payment and a successful payment?
3. Why can a broad rule create false positives?
4. What should a manual review process define before launch?
5. Why is a low fraud rate not enough to prove a rule is good?
6. Should a customer send full card details to support to clear a review?
7. How are risk decision, payment state, and order state different?
8. Name four metrics or outcomes to monitor after changing a rule.

### Exercise answers

1. Account security, velocity controls, clear billing terms, authentication, manual review, support, dispute handling, and monitoring.
2. An allowed payment may continue but can still require action, fail, or process later. Successful means the payment reached a confirmed successful state.
3. A legitimate customer can share the same signal or exhibit unusual behavior for a benign reason.
4. Eligibility, owner, evidence, response time, customer messaging, audit, and escalation/false-positive handling.
5. A strict rule can also block legitimate customers. Measure customer impact and false positives alongside fraud.
6. No. Use the secure payment UI and never request full card details or security codes in ordinary support channels.
7. Risk is an assessment/decision, payment state is Stripe's payment lifecycle, and order state is your application's business lifecycle.
8. Fraud/disputes, legitimate declines/support, acceptance, review queue age, authentication outcomes, and conversion are examples.

## Worked challenge: tune a high-decline fraud rule

**Scenario:** A new rule blocks every order above a chosen amount. Disputes have fallen, but many long-term customers report failed checkout and the review queue is growing.

**Solution:**

1. Pause further rule expansion and review the rule's scope, rationale, and recent changes with an authorized owner.
2. Compare blocked transactions with known legitimate purchase history, support contacts, dispute outcomes, and product context using privacy-approved analysis.
3. Determine whether amount alone is too broad. Use Stripe's documented signals and policies to evaluate a more targeted rule or review threshold.
4. Consider moving uncertain cases to a staffed review flow instead of automatically blocking them, if the risk and operational capacity allow.
5. Define a queue owner, maximum review age, and clear pending message before relying on manual review.
6. Test the revised rule in a safe mode or controlled rollout and monitor fraud, false positives, customer conversion, disputes, and queue volume.
7. Document an immediate rollback path and review access to rule changes.

The goal is a measurable risk reduction without turning one signal into a blanket decision that silently excludes legitimate customers.

## Key takeaways

- Radar is one layer in a broader fraud and customer-support strategy.
- Risk decisions, payment states, and order states are separate concepts.
- Rules can create false positives; test, monitor, document, and roll back changes.
- Manual review needs owners, limits, privacy controls, and customer messaging.
- Evaluate both fraud outcomes and legitimate customer impact.

## Official references

- [Stripe Radar](https://docs.stripe.com/radar)
- [Radar risk evaluation](https://docs.stripe.com/radar/risk-evaluation)
- [Radar rules](https://docs.stripe.com/radar/rules)
- [Review payments](https://docs.stripe.com/radar/reviews)
- [3D Secure authentication](https://docs.stripe.com/payments/3d-secure)
