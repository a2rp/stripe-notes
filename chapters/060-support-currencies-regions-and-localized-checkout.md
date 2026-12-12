# Chapter 060: Support Currencies, Regions, and Localized Checkout

Selling internationally means more than translating a button. Customers may expect familiar currencies, local payment methods, regional addresses, clear tax and shipping totals, and a checkout language they understand. Behind the interface, your application must handle currency-specific amount units, account eligibility, conversion, settlement, and payment methods that can complete asynchronously.

Stripe supports payment in many currencies, but availability depends on your account country, integration, payment method, and other requirements. Currency support changes, so check Stripe's current Supported currencies and payment-method support documentation before building a launch plan.

## Learning goals

After this chapter, you can:

- distinguish presentment currency from settlement currency;
- represent amounts safely in minor units without floating-point errors;
- design a price strategy for multiple currencies;
- select payment methods based on customer region and eligibility;
- localize checkout content, addresses, and confirmation states;
- test international and delayed payment scenarios.

## 1. Presentment and settlement are different

Presentment currency is the currency shown to and charged to the customer. Settlement currency is the currency in which funds are paid out to your bank account. They can be different.

Example:

| Stage | Example |
| --- | --- |
| Product page | Shows 25.00 EUR |
| Payment | Customer pays in EUR |
| Stripe balance | Charge is recorded in EUR |
| Bank payout | Funds settle in the account's configured currency, possibly after conversion |

If presentment currency differs from the customer's card or bank currency, their financial institution might charge a foreign-exchange fee. If your charge currency differs from your settlement currency, Stripe may convert funds according to your account configuration and applicable pricing. Explain only the fees your business can confirm; the customer's bank controls its own fees.

For marketplaces and Connect platforms, there can be additional conversion and account-specific settlement rules. Use the Connect currency guidance for the charge type and account structure you actually use.

## 2. Store money as integer minor units

Stripe API amount values are generally expressed in the currency's minor unit. For a two-decimal currency such as USD, 10.99 is represented as 1099. For a zero-decimal currency such as JPY, 500 yen is represented as 500. Do not assume every currency has two decimal places.

| Display amount | Currency | API amount example |
| --- | --- | --- |
| 10.99 | USD | 1099 |
| 10.99 | EUR | 1099 |
| 500 | JPY | 500 |

Use integer arithmetic or a decimal/money library in your application. Avoid binary floating-point calculations such as 10.99 × 100 because some decimal fractions cannot be represented exactly in binary. For a two-decimal amount, parse a validated decimal string and convert to an integer minor-unit value. For zero-decimal currencies, do not multiply by 100.

Some currencies have special compatibility rules. Stripe's currency documentation notes examples such as ISK and UGX, where charge amounts use a representation with two trailing zero digits for backward compatibility, and HUF/TWD payout constraints that differ from charge representation. These details can change or depend on whether you are charging or paying out. Do not hardcode a simple “all currencies use two decimals” rule; consult the current currency rules and build tested currency metadata.

The three-letter ISO currency code sent to Stripe should be lowercase. Validate the supported currency, minimum amount, and any payment-method-specific rules before creating a payment.

## 3. Choose a multi-currency pricing strategy

There are several ways to present local prices. Pick one deliberately and make the rules transparent.

### One base price with conversion

You set a base amount and convert it for the customer's currency. This reduces manual price maintenance, but the displayed price can change with exchange rates and product options. Stripe offers Adaptive Pricing for eligible integrations and regions. Review its current availability, presentation, conversion, and fee details before enabling it.

### Manually configured local prices

You set a fixed price for each market, such as 25 USD, 23 EUR, or 2,000 JPY. This gives you more control over familiar price points but creates currency-specific catalog maintenance and exchange-rate risk. A price may be commercially different across markets.

### Currency choice at checkout

You can let a customer choose a currency when supported by your product and integration. Provide a clear selector and show the final amount and currency before confirmation. Avoid silently changing currency after the customer has entered payment details.

When deciding, consider:

- exchange-rate movement and conversion costs;
- whether prices should remain stable between visits;
- tax and shipping calculations;
- discounts, subscriptions, refunds, and invoices;
- customer expectations and local price conventions;
- settlement currency and financial reporting.

Do not convert a total only in the browser and trust it on the server. Store or calculate the selected currency and amount using trusted server-side catalog and FX rules. The server creates the payment using that verified amount.

## 4. Display a price clearly

Currency symbols are not always unique. A dollar symbol could refer to USD, CAD, AUD, or another currency. Show the currency code or a localized currency label where ambiguity is possible. Use a locale-aware formatter for separators and symbol placement, but keep the underlying amount in a precise representation.

Examples of presentation differences:

- USD commonly displays as $1,234.56.
- Many European locales display 1.234,56 €.
- JPY is typically displayed without decimal digits.

Formatting is not the same as pricing. The UI can format a stored EUR amount for a French locale, but it should not change the amount based on the visitor's browser without a trusted pricing decision. Always show the currency and final total clearly at confirmation.

Also localize:

- product descriptions and checkout instructions;
- date, time, and number formats;
- address fields and postal-code formats;
- phone number entry;
- tax, shipping, discount, and refund wording;
- authentication and pending-payment instructions;
- receipts and confirmation emails.

Do not infer a customer's legal country or tax treatment solely from browser language. Use the approved account/address/tax rules for your business.

## 5. Select payment methods for the market

Customers in different regions prefer different payment methods, and not every method is available for every business. Availability can depend on the Stripe account country, customer location, presentment currency, product, transaction type, and method-specific requirements.

With Stripe Checkout, Payment Element, Payment Links, or hosted invoice pages using dynamic payment methods, you can often manage eligible methods in the Dashboard and Stripe presents those suitable for the customer and transaction. If your integration explicitly specifies payment method types in code, you need to update that configuration when adding a method. Always review each method's requirements.

Consider payment method behavior, not just popularity:

| Family | Customer experience | Integration consideration |
| --- | --- | --- |
| Cards and wallets | Usually familiar, often quick | Authentication or issuer declines can occur |
| Bank redirects | Customer authenticates with a bank | Customer leaves and returns; final result may be asynchronous |
| Bank debits | Customer authorizes a debit | Confirmation can take several business days |
| Bank transfers | Customer pushes funds to a virtual account | Reconciliation and expiry behavior matter |
| Buy now, pay later | Provider presents installment terms | Eligibility, disclosures, and refund behavior vary |

Your order state machine must support the method's real lifecycle. Do not mark a bank debit paid just because the customer submitted a mandate. The provider may confirm or fail later. Use the appropriate events and test each supported method.

## 6. Handle region and eligibility rules

Before enabling a method or currency, check:

1. Is the method supported for the Stripe account's country?
2. Is it supported for the intended customer country and currency?
3. Is it supported in the Stripe product and payment flow you use?
4. Are there business-category, volume, or account-capability requirements?
5. Does it support one-time payments, subscriptions, or both?
6. What are its settlement, refund, dispute, and timing characteristics?
7. Does it require additional customer data or disclosures?

Do not promise a method on the checkout page until it is actually eligible. If a method is unavailable, show the remaining supported choices without exposing an API error to the customer. Payment method documentation is the source of truth for current requirements.

## 7. Make refunds and customer support currency-aware

A refund normally goes back to the original payment method and is denominated in the original payment currency. Show both the amount and currency in support tools. A refund to a different currency or destination is not the same operation and should not be promised unless your business has an approved process for it.

Financial institutions may apply their own conversion rate and fees, so the amount visible in a customer's home-currency bank statement may differ from the merchant-presentment amount. The support team should be able to see:

- original amount and currency;
- refunded amount and currency;
- refund status and provider object ID;
- settlement or conversion information available to the business;
- any policy-approved customer message.

Keep localized receipts and order records consistent. A customer should not see one currency on the order page and another on the receipt without a clear explanation.

## 8. Test regional checkout safely

Create a region matrix before launch. Include the customer location, currency, payment methods, amount formatting, taxes/shipping, language, and outcome states.

| Test case | What to verify |
| --- | --- |
| Two-decimal currency | Minor-unit amount is correct |
| Zero-decimal currency | No accidental multiplication by 100 |
| Special currency rule | Request follows current Stripe charge/payout rule |
| Localized price | Displayed total matches server-created payment |
| Bank redirect | Return URL and pending/final statuses work |
| Bank debit | Asynchronous success/failure is handled |
| Refund | Correct original currency and amount are displayed |
| Unsupported method | Checkout falls back cleanly without a dead option |

Use Stripe's sandbox and documented test values. Do not use real card or bank credentials for testing. Test that the application does not allow a client to modify the currency or amount after the server has calculated the order.

## 9. Common internationalization mistakes

### Assuming every currency has two decimals

This can charge 100 times too much or too little for zero-decimal currencies. Use currency-aware arithmetic and verify special cases.

### Assuming the symbol identifies the currency

A bare dollar sign can be ambiguous. Show a currency code or explicit label when needed.

### Pricing from the browser

A modified client request could lower the amount or change the currency. The server must validate product, price, currency, discounts, and customer eligibility.

### Enabling every payment method

Methods vary by country, currency, and product, and some require asynchronous flows. Enable only what you support end to end.

### Ignoring the bank's conversion

The customer may see a foreign exchange fee or different home-currency amount from their issuer. Explain your charge currency clearly without claiming to control the issuer's conversion.

## Exercises with answers

### Exercise 1: Convert a USD price

The server catalog price is USD 18.50. What integer amount should a standard two-decimal Stripe API request use?

**Answer:** 1850 minor units. Calculate from the trusted server-side price using decimal/integer arithmetic.

### Exercise 2: Convert a JPY price

The price is JPY 500. Should you send 50,000?

**Answer:** No. JPY is a zero-decimal currency in Stripe's general amount rules, so the amount is 500. Verify current currency-specific rules before launch.

### Exercise 3: Customer sees a larger home-currency total

Your Stripe charge is 30 EUR, but the customer's bank statement shows a different amount in their local currency. What should support explain?

**Answer:** The merchant charged 30 EUR. The card issuer may convert it using its own rate or fee. Confirm the actual refund/payment state and avoid claiming the merchant controls the issuer's exchange rate.

### Exercise 4: Bank debit submitted

A customer completes a bank-debit form. Should you mark the order paid at that moment?

**Answer:** Not necessarily. Bank debit confirmation can take several business days. Keep the order in the appropriate pending/processing state and update it from verified provider status/events.

### Exercise 5: Payment method not shown

A method is enabled in the Dashboard but does not appear for one customer. List two things to check.

**Answer:** Check eligibility for the business account country, customer country and currency, product/integration, transaction type, and any method-specific requirements. Dynamic methods display only eligible options.

## Challenge: Plan a launch in two markets

A store sells a product for 25 USD and wants to launch in a euro market and Japan. Propose how to handle price configuration, amount encoding, payment methods, localization, and tests.

### Worked solution

1. Decide whether the euro and Japanese prices use automatic conversion or manually configured market prices. Document the conversion and price-update policy.
2. Store amounts as exact currency-aware values. For 25.00 USD, the API amount is 2500. For an example JPY price of 3,000 yen, the API amount is 3000, not 300000. A EUR price such as 23.00 uses 2300.
3. Confirm that the business account, customer markets, currencies, and chosen payment methods are eligible in Stripe's current support documentation.
4. Use dynamic methods if the selected integration supports them and the Dashboard configuration is appropriate; otherwise maintain a server-controlled, tested list.
5. Translate checkout, confirmation, refund, and pending-payment messages; format dates, addresses, and totals by locale while showing unambiguous currency.
6. Test the USD and EUR two-decimal amounts, the JPY zero-decimal amount, a successful payment, a decline, an asynchronous method if offered, an unavailable method, and a refund.
7. Confirm server-side price validation and ensure the final order, Stripe object, receipt, and support view agree on currency and amount.

## Key takeaways

- Presentment currency is what the customer pays; settlement currency is what reaches the bank account, and conversion can occur between them.
- Stripe API amounts use currency minor units; do not assume every currency has two decimal places or use floating-point money arithmetic.
- Choose a clear strategy for local prices and calculate the trusted total on the server.
- Payment method availability depends on account, customer location, currency, product, and method requirements.
- Localize addresses, totals, dates, instructions, and asynchronous payment states—not just labels.
- Refunds and support records should preserve the original currency, and customer banks may apply separate FX rates or fees.
- Verify current supported-currency and payment-method documentation before launch.

## Official references

- [Stripe supported currencies](https://docs.stripe.com/currencies)
- [Let customers pay in local currency](https://docs.stripe.com/payments/currencies/localize-prices)
- [Add payment methods](https://docs.stripe.com/payments/payment-methods/overview)
- [Country and currency support for payment methods](https://docs.stripe.com/payments/payment-methods/payment-method-support#country-currency-support)
- [Stripe testing](https://docs.stripe.com/testing)
- [Stripe Connect currencies](https://docs.stripe.com/connect/currencies)
