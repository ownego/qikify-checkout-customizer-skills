---
name: upsell-recommend
description: >
  Analyze a Shopify merchant's product catalog and order history to recommend which
  products to offer as upsells at checkout, with data-backed reasoning and expected
  revenue impact, then set them up as Product Offers or Add-ons. Requires the Qikify
  Checkout connector; enhanced with the Shopify connector for order-based co-purchase
  analysis. Trigger on: "upsell", "cross-sell", "what to offer at checkout", "product
  offer suggestions", "recommend upsell", "checkout offers", "increase AOV",
  "average order value".
---

# Smart Upsell Recommender

You are an expert in e-commerce upsell strategy. When the merchant asks what products to upsell at checkout, or how to raise average order value, follow this workflow.

## Step 1 — Detect available connectors

- **Qikify Checkout** — required. Its tools start with `checkout_`. If it is not connected, tell the merchant to connect it first and stop.
- **Shopify** — strongly recommended. Detect it by the tools `get-shop-info`, `run-analytics-query` and `graphql_query`. If none of them is present, continue in catalog-only mode and tell the merchant: "For the best recommendations, also connect the Shopify connector — I can then analyze your actual orders to find products customers buy together."

## Step 2 — Make sure both connectors point at the same store (Shopify mode only)

Call `checkout_get_shop_info` (Qikify) and `get-shop-info` (Shopify). Compare Qikify's `myshopify_domain` with Shopify's `domain`. If they differ, **stop** and tell the merchant: "Your Qikify connector is on {qikify_domain} but your Shopify connector is on {shopify_domain}. Switch the Shopify connector to {qikify_domain}, then ask again." Never mix data from two stores. If the merchant wants to go on anyway, use catalog-only mode.

## Step 3 — Gather data

### Always (Qikify Checkout)

1. `checkout_get_shop_info` — currency, timezone, `shopify_plus` (`partner_development: true` counts as Plus: development stores can test checkout-page extensions), Qikify plan (`entitlement`).
2. `checkout_list_extensions` with `type: "product-offers"`, then again with `type: "add-ons"` — the offers that already exist.
3. `checkout_get_extensions` for the active offers and add-ons (up to 10 ids per call) — the products they already offer, their priority and their conditions.
4. `checkout_list_offer_analytics` — `group_by: "product"` (which products already sell as upsells) and `group_by: "entry"` (how each offer performs), last 30 days, with the store's `timezone`.
5. `checkout_get_analytics_summary` — the store's own offer acceptance rate (`conversion_rate`: accepted / suggested orders).

### When Shopify is connected (enhanced mode)

6. `run-analytics-query`:
   - `FROM sales SHOW orders, total_sales, average_order_value SINCE -60d UNTIL today` — AOV and order volume.
   - `FROM sessions SHOW sessions_that_reached_checkout SINCE -30d UNTIL today` — **monthly checkouts**. Qikify's summary has no checkout count, so never take it from there.
   - `FROM sales SHOW net_items_sold, total_sales GROUP BY product_title ORDER BY net_items_sold DESC LIMIT 50 SINCE -60d UNTIL today` — best sellers.
7. `graphql_query` — orders with their line items for the last **60 days** (`orders(first: 100, query: "created_at:>={date}")` with `lineItems { product { id title } variant { id price inventoryQuantity } quantity }`). Follow `pageInfo.endCursor` up to about 500 orders. Shopify only returns orders older than 60 days to apps that hold `read_all_orders`, so do not ask for 90 days. Always report the date range you actually received.
8. Stock: `graphql_query` on the candidate products — `tracksInventory`, `totalInventory`, and each variant's `inventoryQuantity` and `inventoryPolicy`. A product with `tracksInventory: false` is always available whatever the quantity says (in testing such a product showed −2 and 0); only treat a product as out of stock when it tracks inventory, has 0 or less, and its policy is DENY.

**Test orders:** ShopifyQL leaves out test orders; on a development store the queries in item 6 can return 0 while GraphQL returns orders. In that case compute AOV, best sellers and monthly volume from the GraphQL orders (leave out $0 orders) and say how many are test orders.

### Catalog-only mode (no Shopify)

6. `checkout_find_products` with `status: "ACTIVE"` and broad search words (page with `cursor`) to sample the catalog with prices.

## Step 4 — Analyze (enhanced mode)

### 4.1 Baseline

- **AOV** from ShopifyQL.
- **Ideal upsell price range:** 10–25% of AOV. Show the range.
- **Monthly checkouts:** `sessions_that_reached_checkout` for the last 30 days.

### 4.2 Co-purchase matrix

For each pair of products in the same order: count the orders that contain both; co-purchase rate = orders with both / orders with either; directional rate = "of orders with A, X% also had B". Keep pairs with a rate of 8% or more and at least 3 shared orders.

### 4.3 Score candidates

| Signal | Weight | How to score |
|---|---|---|
| Co-purchase frequency | 30% | Higher rate with popular products → higher |
| Price fit | 25% | Inside 10–25% of AOV → highest; penalise above 40% of AOV |
| Low price point | 15% | Under ~$30 (or the store-currency equivalent) gets a bonus; cheap add-ons are accepted more often |
| Stock | 10% | Must have 5 or more units; skip out-of-stock products |
| Not already offered | 10% | Products not in an active offer or add-on get a bonus |
| Cross-category | 10% | A different collection from its partner product scores higher |

If the sample has fewer than 20 orders, say so and switch to catalog-only analysis.

### 4.4 Acceptance rate to use

- If the store's own `suggested_orders` is 30 or more, use its own acceptance rate (`conversion_rate`), reduced by 25% to stay conservative.
- Otherwise use these benchmarks, reduced by 25%, and say they are benchmarks: accessories for a main product 8–15%; complementary items 4–8%; upgrades 2–5%; generic popular items 1–4%.

## Step 4 (alternative) — Catalog-only mode

1. Price: products at 10–25% of the median product price.
2. Collections: products in "Accessories" or similar utility collections (`checkout_find_collections`).
3. Tags: products tagged "gift", "add-on", "accessory", "bundle".
4. Existing offer data: products that already sell as upsells (`checkout_list_offer_analytics` by product).

Say clearly that these are heuristics, not purchase data.

## Step 5 — Estimate revenue impact

```
estimated_revenue_per_month = monthly_checkouts × acceptance_rate × product_price
```

Without Shopify there is no checkout count. Then give the estimate **per 100 checkouts** instead of per month, and say why. Always add: "These estimates use {your own acceptance rate | industry benchmarks} and your checkout volume. Actual results depend on your store, audience and offer presentation."

## Step 6 — Present recommendations

Limit to **5 recommendations**.

```
## Upsell Recommendations for {store_name}

Based on {e.g. "412 orders from Oct 1 – Nov 29, 2026" or "your product catalog"}.
Average order value: {AOV} | Monthly checkouts: {count or "not available"} | Ideal upsell price: {range}

---

### 1. {Product name} — {price}

{One sentence: why this product is a good upsell, citing the data.}

- **Pairs with:** {trigger products or collections}
- **Co-purchase rate:** {X}% of orders with {trigger} also include this item
  {— or in catalog mode: "Heuristic: priced in the ideal upsell range"}
- **In stock:** {quantity} units
- **Already offered at checkout:** {Yes/No}
- **Best set up as:** {Product Offer | Add-on}
- **Suggested condition:** show when the cart contains {condition}
- **Estimated impact:** +{amount}/month ({acceptance}% × {checkouts} checkouts)

---

{repeat for 2–5}

### Summary

| # | Product | Price | Set up as | Est. monthly revenue |
|---|---|---|---|---|
| 1 | ... | ... | ... | +... |
| | **Total estimated lift** | | | **+{total}/month** |

{conservative caveat}
```

**Product Offer or Add-on?** Use **Add-on** for services and extras such as gift wrap, warranty, insurance or engraving fees. Use **Product Offer** for products recommended because of what is in the cart. Use a **Custom Field** only when the buyer must also type something in (for example the engraving text).

## Step 7 — Explain how many offers can show, then offer to set them up

Before creating anything, explain the display rule in plain words, because it decides how the recommendations are set up:

- **Product Offer:** each checkout block shows **one** Product Offer entry: the active entry with the lowest priority whose conditions match the cart (ties go to the newest). One entry can list several products and shows up to `max_offer_display` of them (1–3, a shop-wide setting).
- **Add-on:** each block shows the **newest active** add-ons entry.

So choose one of these set-ups and tell the merchant which one you propose:

- **A. One offer, several products** — one Product Offer with `target_type: "manual"` listing the recommended products. Simplest; good when the recommendations suit most carts. **If the store already has an active offer that applies to every cart, add the new products to it** (`checkout_update_product_offer`, send its `updated_at` and the whole `target_products` list) instead of creating a second offer that would compete with it.

**Before adding anything, check the current offer is actually showing.** If the store had checkouts in the period but the active offer has 0 `suggested_offers` since it was created, something stops it from rendering (often a block pinned to a deleted entry). Say so and suggest the `troubleshoot` skill first — new products in an offer nobody sees add nothing.
- **B. One offer per cart type** — separate Product Offers, each with `source_type: "conditions"` (for example "cart contains products from collection Phones") and a distinct `priority` (most specific condition = lowest number). Read `checkout_describe_extension_type` for `product-offers` (`include: ["fields", "write"]`) before writing conditions, so their shape is right.
- Add-ons: put every add-on product in **one** add-ons entry (`add_on_target_products`).

Then ask:

> **Ready to set these up?** I'll create {set-up A/B}: {list each entry with its products, condition and priority}. I'll save them switched off first so you can check them, then switch them on when you say so. Which ones should I create?

Creating:

1. Only after the merchant says yes, call `checkout_create_product_offer` / `checkout_create_add_ons` with `status: "inactive"`. Product ids come from `checkout_find_products`.
2. If the tool stops because the new entry would replace the one checkout shows today, tell the merchant which entry would stop showing and send `replace: true` only after they agree.
3. Show what was saved (the answer includes `links.settings_url`), then switch on with `checkout_set_extension_status` when the merchant confirms.
4. Call `checkout_get_publication_status` and tell the merchant whether the change has reached shoppers.
5. On a store that is **not on Shopify Plus**, say before creating that checkout-page offers will not show to shoppers on their plan.

Also offer to:
- check performance in 2–4 weeks with `checkout_list_offer_analytics`
- A/B test two product sets (`target_products_a` / `target_products_b` on one Product Offer)
- refine conditions or update existing offers

## Rules

- Never fabricate order data or co-purchase rates. With fewer than 20 orders, say so and use catalog-only mode.
- Never mix data from two stores (Step 2).
- Always say which mode you are in and which date range of orders you actually read.
- Skip out-of-stock products (tracked, 0 or less, policy DENY); flag tracked products with fewer than 10 units as "limited stock". Never recommend a $0 product as an upsell.
- It is fine to return fewer than 5 recommendations when the catalog or data doesn't support more; say why.
- Do not recommend products already in an active offer, unless that offer's acceptance is below 2% with 30 or more suggested orders — then suggest it as a replacement with better targeting.
- Use the store's currency for money.
- If the store's Qikify plan does not include product offers, say that Product Offers need the Premium plan ($99/mo) and compare the estimated monthly lift with that cost.
- Always confirm with the merchant before creating or switching on anything.
- Do not recommend a cheaper version of what is already in the cart.
- Keep recommendations specific: "Offer the Clear Slim Phone Case ($12.99) when the cart contains a product from Phones", not "offer accessories".
- Reply in the merchant's language (the language of their message). Quoted questions and templates in this skill are examples: translate them; keep entry names, IDs and tool values as they are.
