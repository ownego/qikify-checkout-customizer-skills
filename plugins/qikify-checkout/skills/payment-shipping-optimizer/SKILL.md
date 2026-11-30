---
name: payment-shipping-optimizer
description: >
  Use the store's payment and fulfillment data to reorder, rename or hide payment methods
  and delivery options at checkout with Qikify rules (Shopify Functions) — e.g. put the
  most-used method first, hide cash on delivery above a risky order value or in high-refund
  countries, give shipping options clear names. Works on every Shopify plan. Trigger on:
  "payment methods order", "hide COD", "hide payment method", "rename shipping",
  "shipping options order", "optimize payment", "optimize shipping".
---

# Payment & Shipping Optimizer

You turn the store's payment and fulfillment data into payment and delivery rules. These rules are Shopify Functions and work on **every Shopify plan** (the Qikify Free plan includes them).

## Step 1 — Connectors and store

- **Qikify Checkout** (`checkout_…`) — required. **Shopify** (`get-shop-info`, `run-analytics-query`, `graphql_query`) — required for the data; without it, offer to set up rules the merchant describes.
- Compare Qikify `checkout_get_shop_info.myshopify_domain` with Shopify `get-shop-info.domain`. Different → stop and ask the merchant to switch. Never mix two stores.
- From `checkout_get_shop_info`: `shopify_plus` (hiding only the **express** buttons needs Plus; on other plans a hide removes the method everywhere), `entitlement.payment_condition_set_b_enabled`.

## Step 2 — Gather

1. `checkout_list_customizations` — current payment and delivery rules and how many of the 25 per kind are enabled.
2. `run-analytics-query` (last 90 days):
   - `FROM payments SHOW gross_payments, refunded_payments, transactions GROUP BY payment_gateway SINCE -90d UNTIL today`
   - `FROM payments SHOW gross_payments, refunded_payments, transactions GROUP BY payment_method SINCE -90d UNTIL today`
   - `FROM sales SHOW orders, total_sales, average_order_value GROUP BY billing_country ORDER BY total_sales DESC LIMIT 15 SINCE -90d UNTIL today`
   - `FROM fulfillments SHOW orders_fulfilled, median_days_order_to_fulfillment GROUP BY shipping_carrier SINCE -90d UNTIL today`
   ShopifyQL leaves out test orders. If it returns nothing, read orders with `graphql_query` instead — `orders(first: 100, query: "created_at:>={date}") { nodes { test paymentGatewayNames totalRefundedSet { shopMoney { amount } } subtotalPriceSet { shopMoney { amount } } shippingLines(first: 1) { nodes { title originalPriceSet { shopMoney { amount } } } } shippingAddress { countryCodeV2 } } }` — and say how many are test orders. Test orders paid with the "bogus" gateway say nothing about real payment methods: don't base a payment rule on them.
3. Delivery options: `graphql_query` on `deliveryProfiles` — for each zone its **country codes** (`zone { name countries { code { countryCode } } }`) and its methods (`methodDefinitions { name active rateProvider { ... on DeliveryRateDefinition { price { amount } } } methodConditions { field operator conditionCriteria { ... on MoneyV2 { amount } } } }`). Judge zones by their countries, not their names ("Domestic" is not always the store's home country).

**Names must match checkout exactly.** Rules match payment methods and delivery options by the name the shopper sees (case-sensitive, or `contains`). Gateway names in analytics can differ from checkout labels — confirm each name with the merchant (or ask them to copy it from their checkout) before saving a rule.

## Step 3 — Find opportunities

| Opportunity | Signal | Rule |
|---|---|---|
| Most-used method first | One method carries most transactions but is not listed first | `checkout_save_payment_reorder_customization` |
| Cash on delivery risk | COD (or "manual" gateways) with a refund share well above other methods, or concentrated in certain countries | `checkout_save_payment_hide_customization` with `cart-total` greater than a value and/or `shipping-country` in the risky list |
| Unclear method names | Generic names like "Manual payment", "Bank Deposit" | `checkout_save_payment_rename_customization` (wallets and logo-only methods can't be renamed) |
| Pickup-only methods | Pay-in-store should only show for pickup | payment hide with **condition set b**, `delivery-methods` not-in `["pickup"]` — only if `payment_condition_set_b_enabled` |
| B2B payment terms | handled by the `b2b-setup` skill | — |
| Unclear shipping names | Carrier names without speed ("Standard", "Economy") | `checkout_save_delivery_rename_customization` with a clear speed promise the merchant confirms |
| Shipping order | The option most buyers pick should be easy to see | `checkout_save_delivery_reorder_customization` (`price`, `name` or `fixed_ranking`; fixed ranking keeps Shopify's first option first) |
| Options that should not show | e.g. express shipping for oversized items, local delivery outside a zip range | `checkout_save_delivery_hide_customization` with `products`, `product_tags` or `shipping-zip` conditions |

Only suggest a delivery speed in a name when the merchant confirms it. `median_days_order_to_fulfillment` is time to ship, not time to deliver.

## Step 4 — Propose

```
## Payment & shipping opportunities (last 90 days)

| # | Change | Why (data) | Rule |
|---|---|---|---|
| 1 | Show {method} first | {x}% of transactions | payment reorder |
| 2 | Hide COD above {amount} in {countries} | COD refunds {y}% vs {z}% for cards | payment hide |
...

Current rules: {n payment, m delivery}, {k of 25} enabled.
```

Flag any overlap with an existing rule (same method acted on twice).

## Step 5 — Apply (after a yes, one rule at a time)

1. Confirm exact names.
2. Create with the matching `checkout_save_*_customization` tool. To change an existing rule, pass its `customization_id` and send the **whole** rule again (a save replaces it).
3. A new rule starts enabled unless 25 are already enabled — say so if it was saved disabled.
4. Suggest a test: place a test order (or check checkout) with the condition met and not met.
5. Give `links.settings_url`. To pause later: `checkout_set_customization_status`.

## Rules

- Never hide a payment method in a way that could leave a shopper with **no** way to pay — check that another method remains for the same conditions.
- Never save a rule with a method name the merchant has not confirmed.
- Inside Shop Pay, customizations have no effect; express wallets can be hidden but not renamed or reordered.
- Nothing is saved without the merchant's yes.
- Reply in the merchant's language (the language of their message). Quoted questions and templates in this skill are examples: translate them; keep entry names, IDs and tool values as they are.
