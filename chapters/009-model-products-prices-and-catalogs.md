# 9. Model products, prices, and catalogs

An online store needs a catalog that explains what is being sold and for how much. In Stripe, a **Product** describes the thing or service, while a **Price** describes how a customer is charged for it. Understanding this separation helps you model one item with multiple billing options without duplicating the product description.

This chapter focuses on catalog design and safe pricing decisions. It does not replace your own product database, inventory system, tax review, or regional pricing decisions.

## Learning goals

After this chapter, you should be able to:

- explain the difference between a Product and a Price;
- model one-time and recurring prices;
- understand amount representation and currency-specific rules;
- select a price on the server rather than trusting a browser amount;
- design product/price relationships that work for checkout and subscriptions;
- manage catalog changes without breaking historical records.

## Product describes what is sold

A Product can represent a physical item, a digital service, a membership, or another offering. It can hold human-readable fields such as a name and description and can be associated with one or more Prices.

Examples:

| Product | Possible prices |
|---|---|
| “Everyday Water Bottle” | One-time price in USD; one-time price in CAD |
| “Starter Workspace” | Monthly recurring price; annual recurring price |
| “Video Course: Foundations” | One-time lifetime-access price; installment plan if your business supports it |

The product explains the offering. A price explains the billing terms. If you make a monthly and annual plan separate products despite identical features, it can make catalog management and reporting harder. Decide whether the difference belongs in the price, product, or your application model.

## Price describes how the customer is charged

A Price captures information such as currency, amount, whether the price is one-time or recurring, and other billing configuration. A recurring price includes an interval such as monthly or yearly. The supported fields and behavior depend on the current Stripe API and billing features you use.

Conceptual examples:

```text
Product: Starter Workspace
Price A: USD 12 per month
Price B: USD 120 per year
```

The annual price is not automatically the same product at a different total. It may have different terms, discounts, cancellation behavior, tax treatment, or regional availability. Your application and customer-facing terms should state the actual offer clearly.

## One-time and recurring pricing

Use a one-time price when the customer pays once for an item or entitlement under the terms you define. Use a recurring price when the customer is billed repeatedly under a subscription model. A recurring price is not just a one-time price repeated by a timer: it brings lifecycle concerns such as renewals, failed invoices, upgrades, cancellation, and access expiration. Those topics appear in later chapters.

Before creating prices, answer:

1. Is the offer paid once or renewed?
2. What is the currency and exact customer-facing amount?
3. If recurring, what is the billing interval and when does access begin or end?
4. Can a customer change plans, and how is proration handled?
5. Are multiple currencies or country-specific terms needed?
6. How are taxes, refunds, and cancellation terms communicated?

These are product and business decisions. Do not infer them solely from the Stripe object model.

## Currency and amount representation

Stripe API amounts are represented in the currency's minor unit. For many two-decimal currencies, 10.00 USD is represented as `1000`. Some currencies use a different minor-unit convention, and some have special rules. Do not assume that multiplying every displayed amount by 100 is correct.

For a simple USD example:

```js
const usdPrice = {
  currency: "usd",
  unit_amount: 1200, // 12.00 USD in a two-decimal currency
};
```

The same number cannot be interpreted safely without its currency. For any multi-currency application, use Stripe's current currency documentation and a reliable money representation in your own system. Avoid floating-point arithmetic for prices. Represent amounts in integer minor units or use a decimal/money library with explicit currency rules.

### Displaying money safely

Keep the amount and currency together. For example:

```js
const price = { amount: 1200, currency: "usd" };
```

Do not store just `12.00` and assume every locale or currency has the same decimal rules. For display, format with locale-aware tools while keeping the server-side canonical amount and currency authoritative.

## Create a product and prices

Products and prices can be created in the Dashboard or through the API. API examples are helpful for repeatable setup, while a dashboard can be useful for manual catalog work and inspection. Choose a source of truth and document how changes are reviewed and deployed. Avoid maintaining contradictory price lists in several systems.

Conceptual Node.js example for a one-time price:

```js
const product = await stripe.products.create({
  name: "Everyday Water Bottle",
  description: "Reusable insulated bottle",
});

const price = await stripe.prices.create({
  product: product.id,
  currency: "usd",
  unit_amount: 2400,
});
```

Conceptual recurring price:

```js
const monthlyPrice = await stripe.prices.create({
  product: product.id,
  currency: "usd",
  unit_amount: 1200,
  recurring: { interval: "month" },
});
```

These examples show the shape of the relationship; use the current API reference for exact parameters and your installed SDK. Keep secret-key calls on the server and use test mode while learning.

## Your application should own the catalog experience

The Stripe catalog is not necessarily the only catalog your app needs. Your application may need inventory, images, feature flags, access rules, regional availability, or marketing content. Keep those business fields in the system designed to manage them, and store Stripe IDs as references.

Example local catalog mapping:

```text
app_plan_id: starter-monthly
stripe_product_id: prod_example
stripe_price_id: price_example
display_name: Starter
features: ["3 projects", "Email support"]
currency: usd
active_for_new_signups: true
```

The browser can submit an application plan ID such as `starter-monthly`. The server should look up the trusted Stripe Price ID and terms. Never accept a client-supplied amount or Price ID without checking that it is an allowed price for the current product, user, and environment.

## Price changes and historical records

Changing a price can have effects on future purchases, subscriptions, invoices, or reports. Do not edit a catalog value casually just to make current checkout show a different amount. Understand which existing customers and subscriptions could be affected and what historical order data you need to preserve.

A common pattern is to create a new Price for the new terms and make the old Price inactive for new purchases, while retaining historical references. The exact available update behavior depends on the Price fields and Stripe product. Before making a change, check current API behavior and plan how subscriptions or existing customers will be treated.

Maintain application-level history when needed:

```text
order_line
  product_name_at_purchase: Starter Workspace
  price_id_at_purchase: price_example
  amount_at_purchase: 1200
  currency_at_purchase: usd
```

This snapshot helps explain the original agreement even if the current catalog later changes. Follow your record retention and privacy policies.

## Catalog and checkout security

A browser is not a trusted pricing engine. A user can alter JavaScript, network requests, and submitted fields. The server should:

1. accept a product or plan identifier from the request;
2. load the selected item and active Stripe Price from trusted storage;
3. validate quantity and eligibility;
4. calculate or confirm the total using trusted data;
5. create the payment or checkout session with the server-selected Price;
6. save the local order and Stripe object mapping;
7. verify final payment state before fulfillment.

If the browser sends `amount: 1`, do not use it as the payment amount. Use a server-side Price record and validate any quantity against business rules.

## Common modeling mistakes

- **Product and Price treated as synonyms:** A product describes the offering; a price describes billing terms.
- **Using floating-point money:** Binary floating-point can produce rounding errors; keep currency-aware integer or decimal values.
- **Assuming all currencies use two decimal places:** Check Stripe's supported currency rules.
- **Trusting a Price ID from the browser:** Verify it against your server-side catalog and user context.
- **Overwriting historical terms:** Preserve enough purchase-time information for support and reconciliation.
- **One plan repeated under many slightly different Products:** Choose a consistent model that supports reporting and lifecycle management.
- **Treating a recurring price as access control:** Your app must decide whether a user currently has access based on the correct subscription and invoice lifecycle.

## Exercises

Answer these before reading the key.

1. In your own words, what does a Product represent and what does a Price represent?
2. A SaaS plan is offered monthly and annually. Give one reasonable way to model it in Stripe.
3. Why is `unit_amount: 1200` not meaningful without a currency?
4. Why should a checkout endpoint ignore a client-provided amount?
5. What is one reason to retain an old Price record even after launching a new price?
6. What additional information might your application need beyond Stripe Product and Price objects?
7. A customer paid 20 USD last year, but the current Product price is 25 USD. What should a support agent inspect to explain the original purchase?
8. Name four business questions to settle before enabling a recurring price.

### Exercise answers

1. A Product describes what the customer is buying; a Price describes the amount, currency, and one-time or recurring billing terms.
2. One Product for the plan with separate monthly and yearly Prices, with clear application mappings and customer-facing terms. Other models can work if they are consistent with the product and reporting needs.
3. Amounts use currency-specific minor units. `1200` might represent 12.00 in a two-decimal currency, while currencies with different rules need different representation.
4. Browser input can be modified. The server must derive price and currency from a trusted catalog and validate the purchase.
5. Existing subscriptions, invoices, orders, and support investigations may need to refer to the historical Price and the terms active when purchased.
6. Inventory, images, feature entitlements, regional availability, marketing text, eligibility rules, or order history.
7. Inspect the purchase-time order line snapshot, the associated Stripe Price and invoice/payment, and the customer's agreement—not only the current catalog price.
8. Billing interval, renewal date, cancellation rules, failed payment handling, plan changes/proration, taxes, refunds, and access start/end are examples.

## Worked challenge: model a small SaaS catalog

**Scenario:** Your app has a “Basic” plan and a “Team” plan. Each can be billed monthly or annually. The annual option has different terms. Customers must not change the price by editing browser requests.

**One workable design:**

1. Create two Products, Basic and Team, if they represent different feature sets.
2. Create separate monthly and annual recurring Prices for each product. Use the correct currency and interval. Keep the current terms and availability in a reviewed catalog configuration.
3. Store a local mapping from a stable plan code such as `basic_monthly` to the Stripe Price ID, feature entitlements, display terms, and active status.
4. Let the browser submit only the stable plan code. Authenticate the user, load that code on the server, and reject unknown, inactive, or unavailable plans.
5. Create the subscription/checkout flow using the server-selected Price ID. Save the local customer and Stripe object associations.
6. Preserve purchase-time amount, currency, Price ID, and agreed terms in the local order or subscription record for support and audit needs.
7. When terms change, create or activate a new Price according to current Stripe behavior, decide how existing subscribers are handled, update the mapping, and test the change before release.

This design keeps pricing decisions on the server and gives the application a stable way to identify what the customer selected.

## Key takeaways

- A Product describes the offering; a Price describes how it is billed.
- Prices can be one-time or recurring, with meaningful lifecycle consequences.
- Amounts must be interpreted with their currency and minor-unit rules.
- Keep the application catalog and Stripe IDs mapped deliberately.
- Select prices and calculate totals on the server; preserve historical purchase terms.

## Official references

- [Products and prices](https://docs.stripe.com/products-prices/overview)
- [Products API](https://docs.stripe.com/api/products)
- [Prices API](https://docs.stripe.com/api/prices)
- [Supported currencies and amount formats](https://docs.stripe.com/currencies)
- [Subscriptions and prices](https://docs.stripe.com/billing/subscriptions/build-subscriptions)
