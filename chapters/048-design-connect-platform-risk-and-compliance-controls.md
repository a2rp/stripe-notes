# 48. Design Connect platform risk and compliance controls

A Connect platform's risk does not come only from stolen cards. A connected business might fail to deliver, disappear after collecting payments, accumulate refunds, or become unable to cover disputes. A compromised seller account can change payout details and divert funds. The platform's charge type, account configuration, and negative-balance responsibility influence who absorbs these losses and who must operate the controls.

Risk is a product and operations concern as much as an API concern. Stripe provides onboarding, Radar, risk tools, and workflows, but your platform still needs a business-specific approach to account screening, monitoring, customer support, and financial recovery. This chapter is an educational framework, not legal, underwriting, or compliance advice.

## Learning goals

After this chapter, you should be able to:

- distinguish transaction risk from connected-account risk;
- explain how charge type and negative-balance responsibility affect exposure;
- identify controls for onboarding, account takeover, payment fraud, and fulfillment risk;
- describe risk monitoring and intervention response;
- design safe payout pauses and seller communication;
- plan a risk review and incident workflow.

## 1. Understand the main risk categories

### Transaction risk

Transaction risk comes from individual payments: stolen card details, card testing, disputes, and other unauthorized or unsatisfactory transactions. Direct charges generally affect connected account balances; platform-created indirect charges generally affect platform balances. Confirm the exact behavior for your Connect configuration.

### Connected-account risk

Account risk is the possibility that a connected business cannot or will not cover its obligations. Examples:

- **Credit/fulfillment risk:** A seller takes preorders, closes, and cannot ship goods or provide the service; customers request refunds or file disputes.
- **Fraud risk:** A seller intentionally lists unavailable goods, collects money, and withdraws it before complaints arrive.
- **Account takeover:** An attacker compromises a legitimate seller's login and changes bank details or creates unauthorized activity.
- **Compliance and eligibility risk:** A business has incomplete, changed, or invalid verification information, or operates in a prohibited/restricted category.

A payment processor's fraud tools mainly address transaction-level signals. They do not replace platform checks for whether sellers are real, whether orders are fulfilled, or whether a marketplace business is permitted.

## 2. Decide negative-balance responsibility before onboarding

A negative balance can result from refunds, disputes, fees, or other adjustments. Your platform design determines who is responsible for unrecoverable connected-account negative balances, subject to eligibility and configuration. Stripe's risk guidance advises many new platforms to consider assigning this responsibility to Stripe and taking it on themselves only when they have the expertise and resources to manage merchant risk. This is an important design and commercial choice; verify current account requirements and options before creating accounts.

When Stripe is responsible, Stripe manages connected-account payments risk and certain operational interventions under the applicable arrangement. When the platform is responsible, the platform may have more control but must invest in screening, ongoing monitoring, risk specialists, communications, and loss reserves. A platform remains responsible for its own negative balances regardless of who is responsible for connected-account balances.

Charge type also matters. Direct charges happen on connected accounts. Destination and separate-charge flows happen on the platform, so the platform is exposed to its own balance impacts for those charges. Do not assume that selecting Stripe as connected-account loss collector eliminates all platform risk.

## 3. Build a seller onboarding review

Before a seller accepts payments, use a risk-based process appropriate for your product and applicable law. Connect onboarding supports identity and business verification. Your platform can also review signals relevant to whether the seller can fulfill the product or service, for example:

- whether the seller has a real, consistent business presence;
- whether the website, catalog, and advertised goods match the platform's category;
- whether required business licenses or registrations are present;
- whether the contact address and domain email can be verified;
- whether inventory, service capacity, delivery history, or refund policy is plausible;
- whether the seller's activity fits the platform's acceptable use rules.

Apply proportionate checks. Do not collect sensitive data without a defined purpose and appropriate controls. Use Stripe-hosted or embedded onboarding when suitable so Stripe can handle identity collection and update workflows.

## 4. Protect seller accounts from takeover

An attacker who controls a seller account may alter payout information or create harmful payments. Use strong authentication for platform users, require or encourage multifactor authentication, watch for unusual login patterns, and add extra checks for high-risk changes such as a new bank account, email address, or password.

Examples of controls:

- step-up authentication before changing payout details;
- notification to the previous verified email when payout information changes;
- short review delay or risk review for a suspicious change, where permitted;
- alerts for a new device, unusual country, or sudden account activity;
- support verification that does not rely only on information an attacker may have changed.

If a payout detail change coincides with a sudden volume spike, treat those signals together rather than as separate routine updates.

## 5. Monitor accounts over time

Risk changes after onboarding. Establish metrics and alert thresholds for your product, such as:

- dispute and refund rates;
- sudden increase in payment volume or average order value;
- unusually high authorization or decline patterns;
- fulfillment delays, cancellations, or customer complaint rates;
- rapid payout requests or bank-detail changes;
- negative, pending, or reserved balances;
- newly restricted capabilities or requirements due;
- seller inactivity after receiving a surge of orders.

Use Stripe Radar for payment-level risk scoring and review Connect-specific Radar guidance. Connect's Dashboard and event streams can help monitor account status. No single metric proves fraud. Combine signals with product context, human review, and a clear investigation record.

## 6. Make interventions safe and explainable

When risk rises, your platform may need to pause new payments, delay payouts, require more information, reserve funds where permitted, or reject/offboard an account. The right action depends on contractual authority, Stripe configuration, legal requirements, and the evidence available. A false positive can harm an honest seller; a delayed intervention can increase customer and financial loss.

Build a controlled intervention workflow:

1. record the signal and supporting facts;
2. identify the affected seller, payments, orders, and balances;
3. choose an action with appropriate approval and a defined duration;
4. notify the seller with clear next steps, unless communication is restricted for a valid reason;
5. provide a resolution path, such as completing verification or submitting evidence;
6. monitor the review deadline and reassess the decision;
7. record the final outcome and restore capabilities when appropriate.

Do not promise that a payout hold or payment pause will solve every problem. Payout timing controls must comply with Stripe's rules and local law. Stripe advises platforms not to hold funds arbitrarily; hold funds only for a clear purpose and commitment, and get legal advice if uncertain.

## 7. Stripe risk tools and Managed Risk

Stripe Radar helps detect payment fraud. Connect-specific tools and Managed Risk may be available for platforms that meet relevant requirements. Managed Risk can include onboarding screening, ongoing monitoring, risk operations, and responsibility for unrecoverable negative connected-account balances. Eligibility depends on account setup, requested capabilities, charge type, onboarding method, commercial arrangement, and supported flows. Some options may be limited or in preview, so verify current availability with Stripe.

If your platform has responsibility for connected-account losses, Stripe's docs describe a more extensive operational model: screening and detection systems, ongoing monitoring, mitigation workflows, and risk specialists. You need the capacity to communicate interventions and provide resolution paths. If you don't have that capacity, reconsider your liability configuration and consult Stripe before onboarding sellers.

## 8. Webhooks, restrictions, and seller support

Use Connect webhooks to learn about account changes, verification requirements, and payout or payment activity. Verify and deduplicate every event, map the connected-account context to the correct seller, and fetch current state where needed. An event may indicate that an account is restricted or needs more information; your app should identify which action is blocked.

Support staff need a safe view of account status, risk review history, associated orders, and Stripe support cases where visible. They should not need unrestricted access to identity documents or full banking information. Use role-based access and audit sensitive operations.

For every seller intervention, support should know:

- what changed and when;
- which payment or payout actions are affected;
- what the seller can do next;
- who owns the review and expected follow-up time;
- which facts may be shared with the seller or customer.

## 9. Incident response and loss scenarios

Prepare playbooks for a seller who stops fulfilling orders after a large sales spike, a wave of disputes, a compromised seller account, or a negative balance that cannot be recovered. A useful playbook includes:

- an incident owner and escalation path;
- a way to identify impacted customers and transactions;
- criteria for pausing further payments or payouts;
- customer communication and refund decision process;
- evidence preservation and dispute response;
- seller review and appeal path;
- accounting and reserve reconciliation;
- post-incident changes to onboarding or monitoring.

Run tabletop exercises before you have a live incident. For example, simulate a seller receiving `$20,000` in orders, changing bank details, then receiving a sudden dispute spike. Decide who notices, what data they inspect, who can pause activity, and how customers and the seller are informed.

## Common mistakes

- **Thinking Radar handles all marketplace risk:** It helps with payment risk, not every seller fulfillment or credit risk.
- **Choosing loss responsibility as a coding shortcut:** The decision has financial and operational consequences.
- **Assuming a Stripe risk setting eliminates platform exposure:** Platform-created charge losses can still affect the platform.
- **Only screening at signup:** Seller behavior and risk can change over time.
- **Ignoring account takeover:** Payout changes and login anomalies need protection.
- **Pausing funds without a policy:** Actions must be authorized, proportionate, time-bound, and communicated.
- **No seller resolution path:** A legitimate account needs a way to provide information and appeal where appropriate.
- **Treating a webhook as full investigation evidence:** Retrieve current account/payment facts and preserve audit context.
- **No operations owner:** Risk alerts without trained responders do not reduce exposure.

## Exercises

Try each prompt, then check the answer key.

1. Explain transaction risk and connected-account risk with one example of each.
2. Why should a platform decide negative-balance responsibility before onboarding accounts?
3. Does Stripe taking responsibility for connected-account losses remove a platform's own balance responsibility?
4. A seller has a sudden order spike and changed payout bank details from a new device. Name three possible control actions or investigation steps.
5. Why is Radar not a substitute for seller screening and fulfillment monitoring?
6. Give four signals a platform might monitor after onboarding.
7. What should an intervention notice tell a seller?
8. Why should payout holds not be used arbitrarily?
9. What is Managed Risk intended to provide, and why must a platform check eligibility?
10. A connected-account event shows a restriction. What should the application do before marking every seller action unavailable?

### Exercise answers

1. Transaction risk is a payment-specific threat, such as a stolen card dispute. Account risk is the connected business's inability or unwillingness to fulfill orders or cover losses.
2. The choice affects liability, funds flow, onboarding, supported features, reserve exposure, and the risk operations the platform must build.
3. No. The platform always remains responsible for its own negative balances, including exposures from platform-created indirect charges.
4. Review seller and transaction history; verify the payout change using a trusted channel; step up authentication; pause or delay a payout when authorized and justified; contact the seller; assess pending orders and disputes.
5. Radar focuses on payment-level fraud signals; it cannot determine by itself whether a seller has inventory, delivers services, or is a legitimate business over time.
6. Dispute/refund rates, volume spikes, fulfillment delays, negative balances, payout changes, unusual login events, account restrictions, and complaint rates.
7. What is affected, why or what information is needed where it can be disclosed, next steps, a resolution channel, and expected follow-up.
8. Holding funds can create legal, contractual, and user-trust issues; Stripe advises holding only for a clear purpose and commitment and seeking legal advice if uncertain.
9. It can provide end-to-end connected-account risk operations and negative-balance coverage for eligible accounts. Eligibility depends on account configuration, charge type, capabilities, onboarding, and commercial terms.
10. Verify and deduplicate the event, map it to the correct account, retrieve current requirements/capabilities, determine which specific actions are restricted, and update only the affected product behavior with a resolution path.

## Worked challenge: respond to a suspicious seller

**Scenario:** A new seller sells high-value electronics, receives a sudden volume increase, has delayed shipments, and changes its payout bank account shortly before several customers dispute their payments.

**Solution outline:**

1. Open an incident and preserve relevant login, seller, order, payment, fulfillment, account-change, and webhook records.
2. Check whether the bank change came from an unusual device and whether step-up authentication or prior-address notification occurred. Secure the seller login and route ownership verification through trusted channels.
3. Review payment and account risk together: volume, authorization/decline pattern, shipment tracking, complaints, refund requests, dispute evidence, seller history, and account balance.
4. Use Radar and Connect account status as signals, not as the entire decision. Verify current Stripe requirements and capabilities.
5. If evidence and policy justify intervention, pause new payments or delay payouts only within Stripe configuration and legal/contractual authority. Record the reason, scope, approver, and review deadline.
6. Contact the seller with clear steps to verify the bank change and provide shipping evidence. Give customer support an accurate script and prepare a consistent refund/dispute review.
7. Notify affected customers as appropriate, fulfill legitimate orders, and submit accurate dispute evidence by the applicable deadline.
8. Reconcile the platform and connected-account balances, expected reserves, refunds, disputes, and any loss exposure.
9. After the incident, improve controls: higher-risk seller review, volume ramp limits, shipment milestones, payout-change alerts, and operations escalation.

The response balances loss prevention with fair treatment and traceable decisions. It does not presume guilt solely from a signal or rely on one fraud score.

## Key takeaways

- Connect risk includes both payment-level transaction risk and seller-level fraud/credit risk.
- Charge flow and negative-balance responsibility shape where losses land and which operations your platform must run.
- Screen sellers at onboarding and monitor behavior, fulfillment, disputes, balances, and sensitive changes over time.
- Interventions need authority, evidence, approvals, seller communication, and a resolution path.
- Radar and Managed Risk can help where supported, but check eligibility and maintain your own product controls.

## Official references

- [Connect risk and liability management](https://docs.stripe.com/connect/risk-management)
- [Connect risk management best practices](https://docs.stripe.com/connect/risk-management/best-practices)
- [Managed Risk](https://docs.stripe.com/connect/risk-management/managed-risk)
- [Radar with Connect](https://docs.stripe.com/connect/radar)
- [Connect account balances and negative balances](https://docs.stripe.com/connect/account-balances)
- [Connect webhooks](https://docs.stripe.com/connect/webhooks)
- [Connect charge types](https://docs.stripe.com/connect/charges)
