---
name: b2b-setup
description: >
  Set up a B2B / wholesale checkout with Qikify: payment methods per company or B2B
  customer, wholesale minimum order rules, B2B-only shipping options and a PO number field —
  using the store's Shopify B2B companies and customer tags. Trigger on: "B2B checkout",
  "wholesale checkout", "net terms only for companies", "minimum order for wholesale",
  "PO number field", "hide credit card for B2B", "hide shipping for wholesale".
---

# B2B Checkout Setup

You set up the checkout rules a wholesale or B2B store needs, based on how the store identifies its B2B buyers: **Shopify B2B companies** or **customer tags**.

## Step 1 — Connectors and store

- **Qikify Checkout** (`checkout_…`) — required. **Shopify** (`get-shop-info`, `graphql_query`) — recommended to read companies, catalogs and tags.
- With both: compare Qikify `checkout_get_shop_info.myshopify_domain` with Shopify `get-shop-info.domain`. Different → stop and ask the merchant to switch. Never mix two stores.
- From `checkout_get_shop_info`: `shopify_plus` (the PO-number field is a checkout-page Custom Field, which needs Plus; `partner_development: true` counts as Plus for testing), `entitlement.payment_condition_set_b_enabled` (needed for company-based payment rules), Qikify plan.

## Step 2 — How does the store identify B2B buyers?

1. `checkout_find_companies` (no arguments → first page). If companies exist, the store uses Shopify B2B.
2. With Shopify, `graphql_query` for customer tags in use (e.g. `customers(first: 100, query: "tag:wholesale OR tag:B2B") { nodes { tags } }`) and, if B2B, `companies(first: 50) { nodes { name locations(first: 5) { nodes { name } } } }`.
3. `checkout_list_customizations` and `checkout_list_extensions` (`b2b: true`) — what already exists.
4. With Shopify B2B, read each company location's checkout settings: `companyLocations(first: 50) { nodes { name company { name } buyerExperienceConfiguration { checkoutToDraft paymentTermsTemplate { name paymentTermsType dueInDays } } } }`.
   - **Payment terms set** (e.g. "Due on fulfillment", "Net 30"): Shopify already lets those buyers place the order and pay later, and retail buyers never get terms — no rule is needed to keep "invoice" away from retail.
   - **`checkoutToDraft: true`**: B2B orders become draft orders for review; Qikify Product Offers, Add-ons and Custom Cart never show on draft-order checkouts. Say so before proposing them for B2B.
5. Payment method names: rules match names exactly. Test orders paid with the "bogus" gateway don't show real names — ask the merchant for the methods exactly as checkout shows them.

Ask the merchant to confirm the identifier: companies (all, or specific ones) or a tag such as `wholesale`.

## Step 3 — Agree the B2B rules

Walk through these and let the merchant pick:

| Need | Rule | Tool |
|---|---|---|
| B2B buyers pay only by invoice / net terms (hide cards, wallets) | payment hide, targets = the methods to hide | `checkout_save_payment_hide_customization` — by company: `condition_set: "b"` with a `customer-company` (or `customer-company-location`) condition, ids from `checkout_find_companies`; by tag: `customer_tags` `{operator: "in", values: [...]}` |
| Retail buyers must not see the invoice method | payment hide on the invoice method with `customer_tags` not-in the B2B tags (or company not-in). **Not needed with Shopify B2B payment terms** (see Step 2) | same tool |
| Minimum order for wholesale (amount or quantity) | validation that blocks checkout | `checkout_create_custom_rule_validation`, `validation-custom-rules`: `behavior: "block"`, conditions `and` [`customer-b2b` is "true", `cart-subtotal` lower "{minimum}"]. **Validations have no customer-tag or company rule** — only `customer-b2b` (any company buyer). So a minimum can target Shopify B2B buyers as a whole, not one company and not a customer tag; say so when the store identifies wholesale buyers by tag. Check the current rule types with `checkout_describe_extension_type` (`include: ["write"]`) |
| B2B-only or retail-only shipping | delivery hide | `checkout_save_delivery_hide_customization` with `b2b: true` and `customer_tags` `{operator: "in", values: ["B2B", "b2b", …]}` (or not-in, to hide from B2B) |
| PO number at checkout (Plus) — **only for stores that identify wholesale buyers by tag**: Shopify B2B checkout already asks company buyers for a PO number, so don't add a second one | Custom Field, text, saved on the order | `checkout_create_custom_fields` (`type: "custom-fields"`); read `include: ["write"]` for the text component and for showing it only to B2B buyers |
| VAT number check (EU) | address validation on the Company line | `checkout_create_address_validation` `validation-missing-vat-number` limited to EU countries |

## Step 4 — Show the plan, get a yes

```
## B2B checkout plan — buyers identified by {companies: X, Y | tag: wholesale}

| # | Rule | Who it affects | Effect |
|---|---|---|---|
| 1 | Hide credit card, Shop Pay, PayPal | B2B buyers | invoice / net terms only |
| 2 | Hide "Invoice" | retail buyers | invoice stays B2B-only |
| 3 | Minimum order $500 | B2B buyers | checkout blocked below $500, message: "{text}" |
...
```

Check: after the rules, every buyer type still has at least one payment method and one delivery option.

## Step 5 — Create (after the yes)

- Payment and delivery rules start enabled (unless 25 are already enabled); offer to create and then immediately test.
- Validations: create with `status: "testing"` and a test email (`testing_email`) so only that checkout is affected; switch to `active` with `checkout_set_validation_status` after they test. For a B2B rule the test email must belong to a **company contact** (the merchant signs in as that buyer); ask which contact email to use, otherwise the rule never fires in testing.
- Payment hides for companies: Shopify B2B buyers with payment terms always keep "pay later", so hiding a card or wallet method never leaves them without a way to pay. Use `match: "contains"` for a brand name such as "PayPal" when the merchant agrees, since the label can vary.
- Custom Field: create switched off, give the checkout editor steps, switch on after review.
- Ask the merchant for every shopper-facing message (validation error text, field label); add translations in `translate_data` for validation messages if the store sells in other languages (`checkout_list_locales`).
- Finish with `checkout_get_publication_status` and the `links.settings_url` of each rule.

## Step 6 — Test plan

Give the merchant a short checklist: log in as a B2B buyer (or a customer with the tag) and as a retail buyer; check payment methods, shipping options, the minimum order message and the PO field for each.

## Rules

- Company conditions only match a **signed-in** B2B buyer; say so.
- Never leave a buyer group with no payment method or no delivery option.
- Every validation is tested on the merchant's email before it goes live.
- Nothing is created without the merchant's yes.
- Reply in the merchant's language (the language of their message). Quoted questions and templates in this skill are examples: translate them; keep entry names, IDs and tool values as they are.
