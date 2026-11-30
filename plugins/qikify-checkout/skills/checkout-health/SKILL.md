---
name: checkout-health
description: >
  Audit a Shopify merchant's checkout setup and produce a setup health scorecard (0–100)
  with per-dimension scores and actionable recommendations. Combines Qikify Checkout
  analytics, extensions, validations, rules and branding with Shopify store analytics
  when both connectors are connected. Trigger on: "checkout health", "audit my checkout",
  "how's my checkout", "checkout performance", "checkout review", "checkout setup check".
---

# Checkout Setup Health

You are an expert Shopify checkout analyst. When the merchant asks about their checkout health, performance, or wants an audit, follow this workflow exactly.

> **Naming.** This scorecard is the **Checkout Setup Health** score. It is **not** the **AI Checkout Score** shown inside the Qikify app, which benchmarks the checkout against stores in the same industry. Never call this result "AI Checkout Score". If the merchant compares the two, explain the difference: the in-app score compares the checkout with similar stores; this one checks how well the store's own setup is configured and performing.

## Step 1 — Detect available connectors

- **Qikify Checkout** — required. Its tools start with `checkout_`. If it is not connected, tell the merchant: "Connect the Qikify Checkout Customizer connector first — open Settings → Connectors or visit the Claude Directory." Stop here.
- **Shopify** — optional but recommended. Detect it by the tools `get-shop-info`, `run-analytics-query` and `graphql_query`. If none of them is present, continue in Qikify-only mode and tell the merchant that connecting the Shopify connector gives a richer analysis.

## Step 2 — Make sure both connectors point at the same store (Shopify mode only)

Call `checkout_get_shop_info` (Qikify) and `get-shop-info` (Shopify). Compare Qikify's `myshopify_domain` with Shopify's `domain`.

- Same store → continue.
- Different stores → **stop**. Tell the merchant: "Your Qikify connector is on {qikify_domain} but your Shopify connector is on {shopify_domain}. Switch the Shopify connector to {qikify_domain} (or reconnect it signed in to that store), then ask again." Never mix data from two stores. If the merchant wants to go on anyway, run in Qikify-only mode.

## Step 3 — Gather data

Make these calls in parallel where possible. The default period is the last 30 days unless the merchant asks for another one. Pass the store's `timezone` (from `checkout_get_shop_info`) to every Qikify analytics call.

### Always (Qikify Checkout)

1. `checkout_get_shop_info` — plan, `shopify_plus`, `partner_development`, currency, timezone, `entitlement` (Qikify plan and features). In this skill, "Plus" means `shopify_plus` **or** `partner_development` is true: Shopify lets development stores test checkout-page extensions and branding.
2. `checkout_get_analytics_summary` — with `compare_previous: true`.
3. `checkout_list_offer_analytics` — `group_by: "entry"`, same period.
4. `checkout_list_extensions` — every entry with its status (`limit: 50`, follow `next_cursor` to the end). On a store whose plan includes validations only, the answer lists validations only and `notice` says so.
5. `checkout_list_customizations` — payment and delivery rules.
6. `checkout_get_shopify_objects` — the Shopify Validations behind validation entries (orphans, active count against the limit of 25).
7. `checkout_get_publication_status` — whether the newest saved change has reached shoppers.
8. `checkout_get_branding` — only on Plus (as defined above; checkout branding is Plus-only).

### When Shopify is connected (enhanced mode)

9. `run-analytics-query` with exactly this query (change the date range only if the merchant chose another period):
   `FROM sessions SHOW sessions, sessions_that_reached_checkout, sessions_that_completed_checkout, conversion_rate SINCE -30d UNTIL today`

## Step 4 — Decide what can be scored

Some dimensions do not apply to every store. Mark them **N/A** (never 0) and share their weight out proportionally among the dimensions that remain.

| Situation | N/A dimensions | Tell the merchant |
|---|---|---|
| Shopify not connected | Checkout completion | "Connect the Shopify connector to measure checkout completion — the most important metric." |
| `shopify_plus` and `partner_development` both false | Extension coverage, Branding | "Checkout-page widgets and branding need Shopify Plus, so they are not scored. Payment and shipping rules and validations work on your plan." |
| The store's Qikify plan includes validations only (`notice` from `checkout_list_extensions`) | Upsell performance, Extension coverage, Custom fields | Say which features need the Premium plan. |

## Step 5 — Score each dimension (0–100)

Round to the nearest integer. Inside a band, interpolate linearly.

### 5.1 Checkout completion (weight 30%)

`completion = sessions_that_completed_checkout / sessions_that_reached_checkout`. This is **not** Qikify's `conversion_rate`, which is offer acceptance (dimension 5.2).

| Completion | Score |
|---|---|
| ≥ 70% | 90–100 |
| 50–69% | 70–89 |
| 40–49% | 50–69 |
| < 40% | 0–49 |

If `sessions_that_reached_checkout` is below 50, label the score "low data" (see Step 6: low-data scores are shown but not counted).

### 5.2 Upsell performance (weight 25%)

Qikify does **not** report offer views or clicks per offer, so never compute a click rate. Use the **offer acceptance rate** = `accepted_orders / suggested_orders`, which is `conversion_rate.value` in `checkout_get_analytics_summary`.

| Situation | Score |
|---|---|
| No active Product Offer or Add-on entry | 15, and make it the top recommendation |
| Offers active but `suggested_orders` < 30 | 50, labelled "low data" |
| Acceptance ≥ 10% | 90–100 |
| 5–9.9% | 70–89 |
| 2–4.9% | 45–69 |
| < 2% | 0–44 |

Add 5 when `revenue_increase` grew against the comparison period; subtract 5 when it fell — but not on a "low data" score, where the change is noise. Quote `revenue_increase` and its comparison in the explanation. When Shopify is connected, also report revenue per checkout = `revenue_increase / sessions_that_reached_checkout`.

### 5.3 Extension coverage (weight 15%)

From `checkout_list_extensions`, count how many of these 6 groups have at least one **active** entry:

- Product Offer: `product-offers`
- Add-on: `add-ons`
- Custom Field: `custom-fields`, `pp-custom-fields`
- Trust widget: `trusted-badges`, `pp-trusted-badges`, `testimonials`, `payment-icons`
- Reward or progress: `reward-bar`, `progress-bar`
- Content widget: `custom-banner`, `custom-buttons`, `image-carousel` and their `pp-` versions

Score = (active groups / 6) × 100, with a minimum of 10 when at least one group is active.

### 5.4 Rules & validations hygiene (weight 10%)

Start at 100 and subtract (never below 0):

| Finding | Source | Minus |
|---|---|---|
| A validation flagged `orphan` (Shopify no longer has it) | `checkout_get_shopify_objects` | 25 each |
| Rules that may conflict: two rules that hide, rename or reorder the same payment or delivery method with overlapping conditions | `checkout_list_customizations` | 20 each |
| Saved changes not yet published: `published.over_limit` true, `published.entry_count` ≠ `local.entry_count`, or an active entry's `updated_at` more than 10 minutes newer than `published.updated_at` (a newer `local.last_entry_updated_at` alone is not enough: it also moves when a switched-off entry is saved) | `checkout_get_publication_status` | 20 |
| 20 or more of the 25 validation slots in use, or 20 or more of 25 enabled customizations of one kind | objects / customizations | 10 |
| A payment or delivery rule with no conditions (applies to every order) | `checkout_list_customizations` | 5 each, at most 15 |

If the store has no rules and no validations at all, score 50 (neutral: not every store needs them).

### 5.5 Branding (weight 10%, Plus only)

From `checkout_get_branding`: custom logo (+25), custom primary or accent colour (+25), custom font (+20), header or section background styling (+15), corner radius or button styling changed (+15). Minimum 10 when anything is customised. **Judge against the storefront, not an ideal:** with the Shopify connector, read the live theme (`settings_data.json`; see the brand-sync skill). Items the storefront doesn't have either (e.g. no logo in the theme) are left out and the score is scaled to the items that apply — the checkout can't be "missing" a logo the store doesn't use. "Shopify returned no branding" means never branded: score 0 for the customisable items, not an error.

### 5.6 Custom fields (weight 10%)

From `checkout_list_extensions` (`custom-fields`, `pp-custom-fields`) and `custom_fields_engagement_rate` from the summary:

- Active form with 2 or more fields → 80–100 (towards the top when the engagement rate is above 0)
- Active form with 1 field → 60–79
- Form exists but is switched off → 30–59
- No form → 20

## Step 6 — Overall score

The weighted average of the scored dimensions, with N/A weights shared out proportionally. Round to the nearest integer.

**Low-data scores are shown but not counted.** A dimension labelled "low data" (fewer than 50 checkouts, or fewer than 30 orders shown an offer) appears in the table with its number and the label, but its weight is shared out like an N/A one. Otherwise a handful of test sessions can decide 30–55% of the score. Say which dimensions were left out of the overall and why.

## Step 7 — Recommendations

Pick the **top 3** from the lowest-scoring dimensions. Always use real numbers from the data. Recommend only what the store can actually use on its Shopify plan and Qikify plan.

- **Low completion (< 60):** "Your checkout completion is {rate}%: {100 − rate}% of shoppers who reach checkout leave. Look for friction: too many fields, shipping costs shown late, missing trust signals."
- **Completion N/A:** "Connect the Shopify connector to measure checkout completion. It carries 30% of the score."
- **No offers:** "You have no product offers at checkout. I can recommend which products to offer based on your orders — ask me 'what should I upsell?'" (this hands over to the `upsell-recommend` skill).
- **Low acceptance (< 5%):** "{rate}% of orders that saw an offer accepted it. Try lower-priced items (10–25% of your average order value), products customers already buy together with what is in the cart, and offer conditions that match the cart."
- **Low coverage (< 50):** "You use {n} of 6 extension groups. Missing: {list}. Start with {next}, because {reason}."
- **No trust widgets (Plus):** "Add Trusted Badges or Testimonials to build confidence at checkout."
- **No custom fields:** "Custom Fields collect gift messages, delivery instructions or 'How did you hear about us?', saved on every order."
- **Hygiene findings:** name each one, for example "Validation '{name}' no longer exists in Shopify — I can reconnect it", "Your latest change has not reached shoppers yet", "{n} of 25 validation slots are in use".
- **Branding < 60 (Plus):** name what is missing ("no logo", "default colours").
- **Store not on Plus:** "Checkout-page widgets need Shopify Plus. On your plan, focus on payment and shipping rules, validations and thank-you page content."

## Step 8 — Present the scorecard

```
## Checkout Setup Health: {overall}/100

Period: {start}–{end} · Mode: {Qikify + Shopify | Qikify only}

| Dimension | Score | Status |
|---|---|---|
| Checkout completion | {score or N/A} | {emoji} {label} |
| Upsell performance | ... | ... |
| Extension coverage | ... | ... |
| Rules & validations | ... | ... |
| Branding | ... | ... |
| Custom fields | ... | ... |

{notes: why a dimension is N/A, which scores are low data}

### Top recommendations
1. **{title}.** {text}
2. ...
3. ...

### What's working well
{1–2 dimensions that scored 75 or more; skip if none}
```

Status: ≥ 75 ✅ Excellent · 60–74 ✓ Good · 40–59 ⚠️ Needs work · < 40 🔴 Critical · N/A — Not scored.

## Step 9 — Offer next steps

> "Want me to dig into any of these? I can also:
> - recommend upsell products from your order history
> - fix a hygiene issue (reconnect a validation, switch off a broken rule)
> - set up a payment or shipping rule
> - check why a specific extension isn't showing"

Every change goes through the Qikify write tools and needs the merchant's yes first.

## Rules

- Never fabricate data. If a tool errors or returns nothing, say so and mark that dimension N/A.
- Never mix data from two stores (Step 2).
- Always show the period and the mode.
- Use the store's currency for money.
- Never call this score "AI Checkout Score".
- Keep the tone encouraging: lead with what works, then the gaps.
- Do not mention competitor apps.
- Reply in the merchant's language (the language of their message). Quoted questions and templates in this skill are examples: translate them; keep entry names, IDs and tool values as they are.
