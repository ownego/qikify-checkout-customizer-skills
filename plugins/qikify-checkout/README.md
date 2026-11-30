# Qikify Checkout Customizer Plugin

AI-powered checkout insights and setup for Shopify merchants using [Qikify Checkout Customizer](https://apps.shopify.com/qikify-checkout-plus).

## What this plugin does

This plugin adds 10 skills to Claude that help merchants run, fix and improve their Shopify checkout. Every skill that changes the checkout shows a plan first, creates new pieces switched off or in test mode, and changes nothing without your yes.

### Understand

| Skill | Ask Claude… | What you get |
|---|---|---|
| **Checkout Setup Health** | "How's my checkout doing?" | A 0–100 scorecard across checkout completion, upsell performance, extension coverage, rules & validations, branding and custom fields, with the top 3 recommendations. Dimensions that don't apply to your store are left out rather than scored low. This is separate from the AI Checkout Score in the Qikify app, which benchmarks you against similar stores. |

### Fix

| Skill | Ask Claude… | What you get |
|---|---|---|
| **Troubleshooter** | "Why isn't my banner showing?" | The cause, from your store's data (switched off, schedule, plan, conditions, another entry winning, not published, block not placed…), and the fix |
| **Checkout Guardian** | "Check my checkout for problems" | A weekly-style scan for offers with archived or out-of-stock products, expired discounts in the discount list, orphan validations, rule limits and unpublished changes, with fixes |

### Grow

| Skill | Ask Claude… | What you get |
|---|---|---|
| **Smart Upsell Recommender** | "What should I upsell at checkout?" | 5 products to offer, chosen from your orders, with estimated revenue; Claude can set them up as Product Offers or Add-ons |
| **Threshold Optimizer** | "What free-shipping threshold should I use?" | A Reward Bar goal based on your real order values, the free-shipping reward set up behind it, and a before/after check later |
| **Campaign Launcher** | "Launch Black Friday: 20% off Winter, free shipping over $120" | Discount, discount list, countdown banner, reward bar and sale offer, scheduled and reviewable — and "end my campaign" to switch it all off |

### Set up

| Skill | Ask Claude… | What you get |
|---|---|---|
| **Starter Pack** | "I just installed — set up my checkout" | Five things that build trust, raise order value and cut risk from day one: checkout branding matched to your theme, trust badges (Secure checkout · Fast shipping · Easy returns), a shipping protection or gift wrapping add-on, a free-shipping progress bar, and cash on delivery only for low-value orders — created switched off (branding on a draft where possible) for review |
| **Payment & Shipping Optimizer** | "Hide cash on delivery for risky orders" | Payment and delivery rules (reorder, rename, hide) based on your payment and fulfillment data. Works on every Shopify plan |
| **Brand Sync** | "Make my checkout match my theme" | Checkout colours, fonts, logo and corner radius taken from your live theme (Shopify Plus) |
| **B2B Checkout Setup** | "Set up my wholesale checkout" | Payment methods per company or tag, wholesale minimums, B2B-only shipping and a PO number field |

## Requirements

- A Shopify store with the [Qikify Checkout Customizer](https://apps.shopify.com/qikify-checkout-plus) app installed.
- The **Qikify Checkout Customizer** connector connected in Claude (required).
- The **Shopify** connector connected in Claude, **signed in to the same store** (needed by Campaign Launcher, Threshold Optimizer, Payment & Shipping Optimizer and Brand Sync; recommended for the rest). Every skill checks that both connectors point at the same store before it starts.
- Checkout-page widgets, custom fields and branding need **Shopify Plus**; payment and delivery rules and validations work on every plan. Skills tell you when something won't show on your plan.

## Install

> The marketplace name `qikify` is the `name` in the repository's `.claude-plugin/marketplace.json`; change it here if the repository uses another name.

### Step 1 — Install the plugin

**Claude (claude.ai on the web, the Claude desktop app)**

1. Open **Customize → Plugins**.
2. Add the plugin in one of two ways:
   - **From GitHub:** add the marketplace `ownego/qikify-checkout-customizer-skills`, then install **Qikify Checkout Customizer** from it.
   - **From a file:** choose **Upload plugin** and select the `qikify-checkout.zip` file you received from Qikify.
3. Make sure the plugin is switched on. You'll see **Skills · 10** on its page.

**Claude Code**

```
/plugin marketplace add ownego/qikify-checkout-customizer-skills
/plugin install qikify-checkout@qikify
```

or from a terminal:

```
claude plugin marketplace add ownego/qikify-checkout-customizer-skills
claude plugin install qikify-checkout@qikify
```

### Step 2 — Connect your store

1. **Qikify Checkout Customizer connector** (required). Open the plugin's **Connectors** tab, or Settings → Connectors, and connect. Sign in with the Shopify store that has Qikify Checkout Customizer installed. If you're a staff member, the store owner may need to approve your connection first (Qikify app → **Settings → MCP**).
2. **Shopify connector** (recommended). Connect it from Settings → Connectors and sign in to **the same store**. If the two connectors point at different stores, the skills stop and tell you how to switch.

### Step 3 — Check it works

Ask: **"How's my checkout doing?"** You should get a Checkout Setup Health scorecard for your store. If Claude says it can't find the Qikify tools, reconnect the Qikify connector in Step 2.

### Updating

New versions are released with a higher version number. In Claude Code run `/plugin marketplace update qikify`; on claude.ai, open the plugin and click **Update** when it appears.

## How to use the skills

Type `/` in chat and pick a skill, or just ask in your own words — Claude picks the right skill automatically.

| Type | Skill |
|---|---|
| `/checkout-health` | Checkout Setup Health |
| `/troubleshoot` | Troubleshooter |
| `/checkout-guardian` | Checkout Guardian |
| `/upsell-recommend` | Smart Upsell Recommender |
| `/threshold-optimizer` | Threshold Optimizer |
| `/campaign-launcher` | Campaign Launcher |
| `/starter-pack` | Starter Pack |
| `/payment-shipping-optimizer` | Payment & Shipping Optimizer |
| `/brand-sync` | Brand Sync |
| `/b2b-setup` | B2B Checkout Setup |

## Support

- **Email:** contact@qikifysupport.on.crisp.email
- **Help center:** https://help.qikify.com/en/category/qikify-checkout-plus-ds450e/
- **MCP setup guide:** https://help.qikify.com/en/article/connect-qikify-checkout-customizer-to-ai-assistants-mcp-dhfkub
