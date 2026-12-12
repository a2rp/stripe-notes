# 50. Reconcile balances, transactions, and payouts

Reconciliation means proving that your application, Stripe account, accounting records, and bank activity agree. It is more than checking whether a payout amount looks right. A Stripe balance includes payments, processing fees, refunds, disputes, transfers, adjustments, reserves, and payouts—often across different dates and currencies.

Stripe provides Balance summary and Payout reconciliation reports, BalanceTransaction API resources, and payout objects. Each answers a different question. This chapter teaches how to choose the right report and trace money from customer activity through the Stripe balance to a bank deposit.

## Learning goals

After this chapter, you should be able to:

- explain what a BalanceTransaction represents;
- distinguish gross, fee, and net amounts;
- choose between a balance report and payout reconciliation report;
- use payout IDs to find associated balance transactions;
- reconcile timing differences and currency conversions;
- design a repeatable month-end reconciliation checklist.

## 1. What is a BalanceTransaction?

A Stripe **BalanceTransaction** is Stripe's record of funds moving into or out of a Stripe account balance. It represents the financial effect of an underlying object or activity, such as a charge, refund, Stripe fee, dispute, transfer, or payout. One PaymentIntent may relate to more than one balance transaction over time—for example, an initial charge and later refund or dispute.

Useful fields commonly include:

- `amount`: gross amount of the balance movement;
- `fee`: fees associated with the transaction;
- `net`: amount that affects the balance after the fee;
- `currency`: the balance transaction currency;
- `type` or `reporting_category`: classification of the activity;
- `source`: the related object, such as a Charge, Refund, or Payout;
- `available_on`: when the net funds are expected to become available;
- `created`: when the balance transaction was created.

The exact field shape and reporting categories depend on the API/report version. Read the current object reference and reporting docs when building a data pipeline.

## 2. Gross, fee, and net

For a simple transaction, the relationship is:

```text
net = amount - fee
```

Example: a `$100` charge has a `$3` processing fee, so its net balance impact is `$97`. A refund or fee may appear as a separate balance movement, so do not assume every account period can be reconciled by subtracting one fee from one charge. Use each balance transaction and its source.

Stripe may convert a transaction from its presentment currency into a settlement currency. Reports can show both customer-facing and settlement values when relevant. Never sum amounts across different currencies without applying the correct accounting treatment and conversion records.

## 3. Stripe balance is not the bank account

Stripe balances can have **pending** and **available** funds. A payment can be successful while its net funds are still pending. Payouts move available Stripe funds to an external account; the payout's creation date, Stripe-balance effect date, expected bank arrival, and bank statement posting date can differ.

Think about the lifecycle like this:

```text
customer payment -> balance transaction -> pending balance
                 -> funds become available
                 -> payout created -> payout affects Stripe balance
                 -> bank receives deposit -> bank statement posts it
```

This is why a sale date is not always the same date as the payout settlement date. Weekends, holidays, payout schedules, bank processing, and currency conversion can all add timing differences.

## 4. Choose the correct report

### Balance summary report

Use the Balance summary report when you want a bank-statement-like view of the Stripe account over a selected period. It shows starting balance, activity, payouts, and ending balance, with itemized activity available for export. However, this report does not associate payouts with the transactions that settled into each payout.

The high-level equation is:

```text
ending Stripe balance = starting balance + net activity - payouts
```

Use this report for period-level balance reconciliation and to understand the activity that changed the Stripe balance.

### Payout reconciliation report

Use the Payout reconciliation report when you need to answer: “Which transactions were included in this automatic payout?” It groups the transactions by payout and includes itemized rows. It is available for automatic payout setups and some platform connected-account payout configurations. It groups a payout by the time the payout affects the Stripe balance, which can differ from the date the bank receives it.

For manual payouts, you control timing and amount, so Stripe cannot always determine exactly which transactions were included. Reconcile manual payouts against transaction history yourself. Instant payouts also require special handling because you control their timing and amount.

## 5. Reconcile an automatic payout

The API workflow is:

1. Get the payout ID (`po_...`) from your database, a payout event, or the payout list.
2. List BalanceTransactions filtered by that payout ID.
3. Inspect each transaction's amount, fee, net, currency, source, and reporting/type category.
4. Sum the net movements associated with the payout and compare them to the payout amount and bank deposit, accounting for the report's grouping rules.
5. Expand or separately retrieve source objects when you need details such as the charge or refund ID.
6. Store the reconciliation result and the time it was checked.

Illustrative `curl` request:

```bash
curl -G https://api.stripe.com/v1/balance_transactions \
  -u "$STRIPE_SECRET_KEY:" \
  -d "payout=po_example123" \
  -d "limit=100"
```

Use pagination for more results. Do not put a real secret key in a shared script or command history; use a secure environment or approved secret manager. If you need source object details, consult the API's `expand` support. For Connect, use the correct connected-account context and payout ID when reconciling that account.

## 6. Example payout reconciliation

Suppose the Stripe balance activity for a payout batch includes:

| Activity | Gross or movement | Fee | Net balance impact |
| --- | ---: | ---: | ---: |
| Charge A | `$80.00` | `$2.64` | `+$77.36` |
| Charge B | `$50.00` | `$1.75` | `+$48.25` |
| Refund | `-$10.00` | `$0.00`* | `-$10.00` |
| Other adjustment | `-$1.00` | `$0.00` | `-$1.00` |

```text
net available from these movements = 77.36 + 48.25 - 10.00 - 1.00
                                    = $114.61
```

`*` Refund fee treatment can depend on the original transaction and current Stripe pricing; the row is simplified for arithmetic practice. The actual payout amount depends on all eligible balance activity, pending-to-available timing, reserves, prior balance, and payout settings. Use the Stripe report/API, not this simplified example, as the source for an actual deposit.

## 7. Timing, dates, and report windows

When reviewing payout reconciliation, select the period based on when the payout affects your Stripe balance, not merely the date you expect a bank deposit. Stripe's reports use payout balance transaction timing and can include transactions created before the selected period when they belong to a payout in the period. A payout may reach your bank before its report data is ready.

Use the payout ID to match data rather than assuming that date windows align. When a date boundary is unclear, widen the report range and compare the payout ID, `available_on`, and bank posting date. Preserve timezone assumptions in your accounting process.

## 8. Manual payouts and Connect accounts

With manual payouts, your team decides when and how much to send. Stripe may not know which individual transactions you intend to associate with the payout. Maintain your own ledger tying the payout to the seller, amount, currency, reason, and source funds. Include authorization and approval records if your business requires them.

Connect platforms have separate balances for the platform and each connected account. Reconcile the account that owns the charge or payout. For direct charges, payment activity may be on the connected account; destination and separate charges generally use platform activity. When retrieving connected-account balance transactions, pass the correct connected account context and ensure your restricted API key has the required read permissions.

Do not combine connected-account and platform balances in one unlabelled total. A platform transfer, application fee, and connected-account payout are distinct movements in different account ledgers.

## 9. Reconciliation checklist

For a daily or monthly close:

1. Select the correct Stripe account, mode, currency, and report period.
2. Compare starting balance, activity, payouts, and ending balance.
3. Export itemized balance activity and payout reconciliation data as needed.
4. Match charges to orders/Invoices/PaymentIntents through stored Stripe IDs.
5. Match refunds, disputes, transfers, application fees, and adjustments separately.
6. Match automatic payout IDs to bank statement deposits; account for expected timing differences.
7. Reconcile manual or instant payouts against your own payout ledger.
8. Compare totals by currency, reporting category, seller, and accounting period.
9. Investigate orphan rows, duplicate local records, failed payouts, and unmatched bank deposits.
10. Save report metadata: account, mode, date/time window, timezone, export date, and reviewer.

Stripe's reports support CSV export and customizable columns. Store only the data needed for accounting and audit, and follow your data retention and access policies.

## 10. Common mismatch causes

- **Timing difference:** charge funds became available in a later payout window.
- **Currency conversion:** customer currency differs from settlement currency.
- **Refund or dispute:** a negative transaction affects a later period or payout.
- **Fee or adjustment:** fees, reserves, or other balance activity were omitted from the calculation.
- **Wrong date column:** bank arrival date used instead of Stripe balance-effect date.
- **Wrong account context:** platform transactions mixed with connected-account activity.
- **Pagination gap:** API query read only the first page of BalanceTransactions.
- **Manual payout:** no automatic association exists, so your own ledger is required.
- **Mode mismatch:** test data compared to live reports or the wrong sandbox.
- **Source mapping gap:** local order did not store the correct PaymentIntent, Charge, Refund, or Transfer ID.

## Common mistakes

- **Reconcile a payout using only its `amount`:** inspect its associated transactions and balance effect.
- **Use the Balance summary report to identify payout constituents:** use Payout reconciliation for automatic payout batches.
- **Assume bank arrival date equals Stripe settlement date:** match by payout ID and balance-transaction timing.
- **Ignore gross, fee, and net distinction:** reconcile net balance impact while separately categorizing fees.
- **Forget pagination:** retrieve every transaction in a payout/report range.
- **Mix currencies:** report and reconcile each currency consistently.
- **Assume Stripe associates manual payouts with transactions:** keep your own allocation ledger.
- **Mix platform and connected-account funds:** preserve owner/account context throughout reporting.

## Exercises

Answer, then check the key.

1. What does a BalanceTransaction record?
2. A `$75` payment has a `$2.50` fee. What is its net balance impact?
3. Which report should you use to list transactions grouped into an automatic payout?
4. Which report is better for a bank-statement-like summary of Stripe balance activity over a month?
5. Does payout reconciliation group payouts by the date the bank receives them?
6. Why is a payout ID more reliable than matching only on dates and total amounts?
7. A list BalanceTransactions call returns a page of results. What should you check before declaring the payout reconciled?
8. What extra record is necessary for manual payouts?
9. Why should a Connect platform reconcile platform and connected-account balances separately?
10. Starting Stripe balance is `$25`, net activity is `+$200`, and payouts are `$180`. What is the ending balance under the simplified equation?

### Exercise answers

1. A funds movement into or out of a Stripe account balance, with details such as amount, fee, net, currency, source, category, and timing.
2. `$75 - $2.50 = $72.50` net.
3. The Payout reconciliation report (or API payout reconciliation method for an automatic payout).
4. The Balance summary report.
5. No. It groups by when the payout affects the Stripe balance; bank receipt may occur later.
6. Date windows and bank arrival times can differ, and different activity can have similar totals. The payout ID identifies the specific payout batch.
7. Check whether pagination has more pages and retrieve all results; also confirm account context, currency, and period.
8. Your own ledger linking the manual payout to its amount, currency, seller/account, reason, approval, and intended transaction history.
9. Connect accounts have separate balances and charge types place activity in different account contexts; mixing them hides ownership and reconciliation errors.
10. `$25 + $200 - $180 = $45`.

## Worked challenge: explain a bank deposit mismatch

**Scenario:** Accounting expects a `$4,200` bank deposit on the last day of the month, but the payout reconciliation report for that day shows `$3,950`. The Dashboard shows another `$250` payout affected the Stripe balance late on the final day but is expected to arrive at the bank the next business day.

**Solution outline:**

1. Do not force the report to match the bank date. The payout reconciliation report groups payouts by when they affect the Stripe balance, which can differ from bank arrival.
2. Identify both payout IDs and their statuses. Confirm which payout is expected in the bank and which has already arrived.
3. Retrieve the BalanceTransactions for each payout ID, paginate all results, and inspect charges, refunds, fees, disputes, and adjustments.
4. Compare the `$3,950` payout to the bank record using payout ID and amount, allowing for bank posting timing.
5. Record the `$250` payout in the accounting system as in transit or expected, not as already deposited, until bank evidence confirms arrival.
6. Reconcile the period's starting balance, net activity, payouts, and ending Stripe balance separately from the bank reconciliation.
7. If a payout fails or its amount differs from the bank deposit, inspect the Payout object, failure/status events, and underlying BalanceTransactions; open an investigation with Stripe/bank as needed.

The apparent mismatch is a timing boundary, not necessarily missing money. A payout ID connects Stripe's balance movement with the later bank credit.

## Key takeaways

- BalanceTransactions are Stripe's ledger entries for money movement; reconcile their net amounts, fees, sources, currencies, and timing.
- Balance summary answers “what changed my Stripe balance?” Payout reconciliation answers “what transactions settled in this payout?”
- Use payout IDs, not only calendar dates, because Stripe balance timing and bank arrival differ.
- Manual and instant payouts may require your own allocation ledger.
- Keep platform and connected-account reconciliation separate, and retrieve all pages of API results.

## Official references

- [Balance summary report](https://docs.stripe.com/reports/balance)
- [Payout reconciliation report](https://docs.stripe.com/reports/payout-reconciliation)
- [Payout reconciliation through the API](https://docs.stripe.com/payouts/reconciliation)
- [BalanceTransaction API](https://docs.stripe.com/api/balance_transactions)
- [Balance transaction types](https://docs.stripe.com/reports/balance-transaction-types)
- [Select a Stripe report](https://docs.stripe.com/reports/select-a-report)
- [Connect account balances](https://docs.stripe.com/connect/account-balances)
