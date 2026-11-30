---
name: threshold-optimizer
description: >
  Pick the right free-shipping or gift threshold for the checkout Reward Bar (or progress
  goal) from the store's real order values, set it up, and measure the effect on average
  order value afterwards. Requires Qikify Checkout and Shopify connectors. Trigger on:
  "free shipping threshold", "reward bar goal", "what threshold should I use",
  "free gift over", "spend X get Y", "raise AOV with free shipping".
---

# Threshold Optimizer

You choose a spend goal that nudges shoppers to add a little more, based on how much they actually spend, then set it on the Reward Bar and check later whether it worked.

## Step 1 — Connectors and store

- **Qikify Checkout** (`checkout_…`) and **Shopify** (`get-shop-info`, `run-analytics-query`, `graphql_query`, `graphql_mutation`) — both required; order values come from Shopify.
- Compare Qikify `checkout_get_shop_info.myshopify_domain` with Shopify `get-shop-info.domain`. Different → stop and ask the merchant to switch. Never mix two stores.
- From `checkout_get_shop_info`: currency, `shopify_plus` (the Reward Bar shows on the checkout page, which needs Plus; `partner_development: true` counts as Plus for testing), Qikify plan (the Reward Bar renders only on Pro / Enterprise — confirm with `checkout_describe_extension_type` `reward-bar` `include: ["behaviour.gates"]`).

## Step 2 — Gather

1. `run-analytics-query`: `FROM sales SHOW orders, average_order_value, total_sales, shipping_charges SINCE -60d UNTIL today`.
2. `graphql_query`: order subtotals for the last 60 days — `orders(first: 100, query: "created_at:>={date}") { nodes { test subtotalPriceSet { shopMoney { amount } } shippingAddress { countryCodeV2 } } pageInfo { hasNextPage endCursor } }`, paging up to about 1,000 orders. Report the range you actually received. **ShopifyQL leaves out test orders, GraphQL does not:** on a development store ShopifyQL can show 0 sales while GraphQL returns real-looking orders. Use the GraphQL orders for the distribution, leave out $0 orders, and say how many are test orders (`test: true`) — results from test orders are only indicative.
3. Current free-shipping rules: `graphql_query` on `deliveryProfiles` (rate conditions) and automatic free-shipping discounts (`discountNodes(query: "type:free_shipping")`). Note any existing free-shipping minimum.
4. `checkout_list_extensions` with `type: "reward-bar"` (and `progress-bar`) and `checkout_get_extensions` for active ones.

## Step 3 — Analyze

- Build the distribution of order subtotals: median, 60th, 70th, 80th percentiles, and the share of orders in each band of 10% of AOV.
- **Only the buyers who will see the bar.** If some zones already ship free with no minimum (a $0 rate with no condition), or the bar is limited to some markets, analyze only the orders shipping to the other countries — orders that already ship free say nothing about where paying buyers can be nudged. Decide which countries pay by the **zone's country codes** (`deliveryProfiles … zone { countries { code { countryCode } } }`), never by zone or market names: in testing, the zone "Domestic" was Vietnam and the market "International" contained Vietnam. Also check that the existing bar's display condition targets those same countries (see Starter Pack: `customer-country` when they don't match whole markets).
- **Candidate goal:** the 60th–70th percentile, usually 15–25% above AOV. Round to a clean number (e.g. 118 → 120).
- **Check the nudge zone is not empty.** Order values are often clustered (e.g. many around $50 and many around $150 with nothing between). A goal in the gap reaches nobody, whatever the percentile says. Compare a few candidates and prefer the one with the most orders in the 25% below it, at an acceptable share already above it.
- **Reach:** share of orders already at or above the goal (they get the reward with no change — this is the cost) and share within 25% below it (shoppers the bar can nudge — this is the opportunity).
- If an existing free-shipping minimum exists, compare it: too low (most orders already qualify) or too high (few orders within reach).
- Fewer than 50 orders: say the data is thin. Still show the candidate table (it is what the merchant decides on), label it indicative, and suggest re-running after more orders. Do not fall back to "AOV + 15%" blindly: with clustered values it can land in an empty gap.

## Step 4 — Recommend

```
## Threshold recommendation

Based on {n} orders, {start}–{end}. AOV: {aov} · Median: {median}

| Goal | Orders already above | Orders within 25% below (nudge zone) |
|---|---|---|
| {low option} | {x}% | {y}% |
| **{recommended}** | {x}% | {y}% |
| {high option} | {x}% | {y}% |

Recommended: **{goal}** for {free shipping | a free gift}. {one-sentence reason}
Current setting: {existing threshold or "none"}.
```

Add: the reward costs the merchant something on the orders already above the goal; the shipping cost they absorb is roughly `orders above goal × average shipping charge` (from `shipping_charges / orders`).

**Bar and reward must count the same amount.** The reward bar counts the checkout total including shipping and tax by default; Shopify free-shipping discounts and rate conditions use the subtotal. Tell the merchant, and point to the `useSubtotalGoal` key in the store's Qikify custom script (set by Qikify support or their developer) so the bar counts the subtotal.

## Step 5 — Set it up (after a yes)

1. **The reward itself.** The bar only shows progress. If free shipping at the goal does not exist yet, offer to create an automatic free-shipping discount with `graphql_mutation` (`discountAutomaticFreeShippingCreate`, minimum subtotal = goal) — or tell the merchant to change the rate condition in their shipping settings. For a free gift, the merchant needs a Shopify discount (buy X get Y or a gift product at 100% off with a minimum) — discover the mutation with `graphql_schema` and confirm before running it.
2. **The Reward Bar.** Read fields with `checkout_describe_extension_type` (`reward-bar`, `include: ["fields"]`). Then either `checkout_update_display_widget` on the active one (send its `updated_at`), or `checkout_create_display_widget` with `type: "reward-bar"`, `goal_amount_total` = goal in the store's main currency, the merchant's message text, and `status: "inactive"` for review. Optionally add products that help reach the goal (`upsell_target_products`, ids from `checkout_find_products`), priced to close the typical gap.
3. Switch on after review (`checkout_set_extension_status`), then `checkout_get_publication_status`.
4. Note the start date: "Ask me in 2–4 weeks to measure the result."

## Step 6 — Measure (when asked later)

`run-analytics-query`: `FROM sales SHOW average_order_value, orders, total_sales SINCE {start} UNTIL today COMPARE TO previous_period`, plus the share of orders at or above the goal before vs after (same order query as Step 2). Report the change honestly; seasonality and campaigns can explain part of it — say so.

## Rules

- Never invent order values; always state the sample size and date range.
- Never create discounts or change shipping without the merchant's yes.
- Shopper-facing text comes from the merchant or is approved by them.
- Reply in the merchant's language (the language of their message). Quoted questions and templates in this skill are examples: translate them; keep entry names, IDs and tool values as they are.
