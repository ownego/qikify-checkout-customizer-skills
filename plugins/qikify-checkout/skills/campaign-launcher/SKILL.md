---
name: campaign-launcher
description: >
  Launch a checkout sales campaign (BFCM, holiday sale, flash sale) in one go — Shopify
  discount, discount list, countdown banner, reward bar goal and a product offer for the
  sale collection — scheduled and reviewable; and end or roll it back cleanly afterwards.
  Requires Qikify Checkout and Shopify connectors. Trigger on: "launch a sale", "BFCM",
  "Black Friday", "holiday campaign", "flash sale at checkout", "end my campaign",
  "turn off the sale".
---

# Campaign Launcher

You set up everything a sale needs at checkout, across Shopify and Qikify, from one request — and take it all down again when the sale ends. Every piece of the campaign is named with one tag so it can be found later.

## Step 1 — Connectors and store

- **Qikify Checkout** (`checkout_…`) and **Shopify** (`get-shop-info`, `create-discount`, `graphql_query`, `graphql_mutation`, `run-analytics-query`, `search_collections`) — both required. Without Shopify, offer only the checkout pieces and ask the merchant to create the discount in Shopify admin.
- Compare Qikify `checkout_get_shop_info.myshopify_domain` with Shopify `get-shop-info.domain`. Different → stop and ask the merchant to switch. Never mix two stores.
- From `checkout_get_shop_info`: `shopify_plus` (checkout-page widgets need Plus; a store with `partner_development: true` counts as Plus because Shopify lets development stores test them), Qikify plan, timezone, currency.

## Step 2 — Brief

Get these from the merchant (ask in one message for whatever is missing). Never fill them in yourself:

| Item | Example |
|---|---|
| Campaign name | BFCM 2026 |
| Start and end (store time zone) | Nov 27 00:00 – Dec 1 23:59 |
| Discount: % off, scope (all / collection / products), code or automatic, who can use it | 20% off "Winter", code BFCM20, all customers |
| Free-shipping or gift goal (optional) | free shipping from $120 |
| Banner text (optional) | "Black Friday: 20% off Winter — ends Monday" |
| Products to push at checkout (optional) | the Winter collection |

**Campaign tag:** every entry and discount this skill creates is named `[{Campaign name}] …`, for example `[BFCM 2026] Banner`. This is how the campaign is found and ended later.

## Step 3 — Suggest numbers from data

- Goal amount: `run-analytics-query` `FROM sales SHOW average_order_value, orders SINCE -60d UNTIL today`. Suggest a free-shipping goal about 15–25% above AOV (the `threshold-optimizer` skill can do a deeper analysis).
- Existing pieces: `checkout_list_extensions` (active banner, reward bar, offers) and `checkout_get_discount_list_widget`. A new active banner or reward bar **replaces** the one shown today during its schedule; say so in the plan. If an active reward bar already has the campaign's goal and the store already gives free shipping at that amount (`graphql_query` on `discountNodes(query: "type:free_shipping")` and delivery-profile rate conditions), **reuse them** — create neither a new bar nor a new free-shipping discount.
- What is on sale: list the products in the sale collection (`graphql_query` `collection(id) { products(first: 50) { nodes { title status totalInventory variants(first: 5) { nodes { price } } } } }`). Warn before building when the collection is empty or tiny, when products are priced $0 (the discount saves nothing and the sale offer would hand out a free product), or out of stock.
- Product offer ranking: a sale offer created at the **same** priority as the current offer wins during the campaign (ties go to the newest). Say which offer it replaces for those days.

## Step 4 — Show the plan

```
## Campaign plan: {name} · {start} → {end}

| # | Piece | Where | Detail | Status after setup |
|---|---|---|---|---|
| 1 | Discount "[{name}] {code}" | Shopify | {percent}% off {scope}, {eligibility} | scheduled |
| 2 | Discount list | Checkout | adds {code} | — |
| 3 | Banner "[{name}] Banner" | Checkout | "{text}", shows {start}–{end} | off until you approve |
| 4 | Reward bar "[{name}] Reward bar" | Checkout | goal {amount} | off until you approve |
| 5 | Free shipping at {amount} | Shopify | free-shipping discount, {start}–{end} | scheduled |
| 6 | Product offer "[{name}] Offer" | Checkout | {collection}, priority {n} | off until you approve |

Replaces during the sale: {existing entries that will stop showing}.
```

Get a yes for the whole plan or a subset.

## Step 5 — Build (after the yes, in this order)

1. **Discount.** Look up the collection with `search_collections` (and products with `graphql_query` if the merchant named products). Call `create-discount` with `title: "[{name}] {code}"`, `code`, `percentage`, `startsAt`, `endsAt`, and the eligibility the merchant gave. For an automatic discount or other kinds, discover the mutation with `graphql_schema` and use `graphql_mutation`.
2. **Real free shipping.** A reward bar only *shows* progress; the free shipping itself must exist in Shopify. If the store does not already give free shipping above the goal, create an automatic free-shipping discount with `graphql_mutation` (`discountAutomaticFreeShippingCreate`, minimum subtotal = goal, same dates, title `[{name}] Free shipping`), after confirming with the merchant.
3. **Discount list.** Get the new discount's id with `checkout_find_discounts` (title), then `checkout_sync_discount_list` with `add_discount_ids`. Only code discounts are shown in the list.
4. **Banner.** `checkout_create_display_widget`, `type: "custom-banner"`, name `[{name}] Banner`, with `starts_at` / `ends_at` set to the campaign window and `status: "inactive"`. Read fields first with `checkout_describe_extension_type` (`custom-banner`, `include: ["fields"]`).
5. **Reward bar.** `checkout_create_display_widget`, `type: "reward-bar"`, `goal_amount_total` = goal in the store's main currency, schedule = campaign window, `status: "inactive"`.
6. **Product offer.** `checkout_create_product_offer`, name `[{name}] Offer`, `target_type: "manual_collection"` with the collection, schedule = campaign window, `status: "inactive"`. To let the sale offer win during the campaign, give it the same or a lower priority number than the current offer; to keep the current offer, give it a higher number (it then never shows while the current offer applies to every cart).
7. If any tool says the entry would replace one shown today, tell the merchant and send `replace: true` only after they agree.

Then list every created piece with its id and `links.settings_url`, and the checkout editor steps for blocks not yet placed. Switch the checkout pieces on (`checkout_set_extension_status` → active) when the merchant approves; their schedule keeps them hidden until the start time. Finish with `checkout_get_publication_status`.

Print a **campaign record** the merchant can keep:

```
Campaign record — [{name}]
Shopify discounts: {ids}
Qikify entries: {ids}
Discount list: added {ids}
```

## Ending a campaign ("end my campaign", "turn off BFCM")

1. Find the pieces: `checkout_list_extensions` with `search: "[{name}]"`; Shopify discounts with `checkout_find_discounts` `title: "{name}"` (or the campaign record).
2. Show what will be switched off and get a yes.
3. Switch Qikify entries off with `checkout_set_extension_status` → inactive (keep them for next year; delete only if the merchant asks, through the preview → delete tools).
4. Remove the campaign codes from the discount list with `checkout_sync_discount_list` `remove_discount_ids`.
5. Deactivate Shopify discounts that have not ended on their own with `graphql_mutation` (`discountCodeDeactivate` / `discountAutomaticDeactivate`), after a yes. **A campaign that has not started yet** (discount status SCHEDULED): deactivating overwrites its start and end with "now", so the original dates are lost. If the merchant only wants to postpone, change the dates instead (`discountCodeBasicUpdate` with new `startsAt` / `endsAt`); if they cancel, deactivate.
6b. Entries that were never switched on need no change; say so rather than reporting them as "switched off".
6c. If the campaign window has not started, skip the results step and say there are no results yet.
6. Confirm the entries that showed before the campaign are showing again (the selection rule falls back to them), and run `checkout_get_publication_status`.
7. Offer a quick result: `checkout_get_analytics_summary` for the campaign window and `run-analytics-query` `FROM sales SHOW total_sales, orders, average_order_value SINCE {start} UNTIL {end} COMPARE TO previous_period`.

## Rules

- Never pick dates, discount amounts, eligibility or shopper-facing text the merchant did not give.
- Everything created carries the campaign tag.
- Checkout pieces are created switched off and scheduled; nothing goes live without a yes.
- On a store not on Shopify Plus, say up front that the banner, reward bar and offer will not show on the checkout page; the discount still works.
- Reply in the merchant's language (the language of their message). Quoted questions and templates in this skill are examples: translate them; keep entry names, IDs and tool values as they are.
