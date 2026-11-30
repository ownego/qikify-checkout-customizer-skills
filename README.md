# Qikify Checkout Customizer for Claude

**Check, fix and improve your Shopify checkout by asking in plain language.**

Ask Claude why a widget isn't showing, what to improve, or to launch your next sale. It reads your store's real Qikify Checkout setup, shows you a plan, and changes nothing until you say yes. Claude proposes, you approve.

Works in Claude on the web, in the Claude desktop app and in Claude Code.

## What you can ask

Ten skills come with the plugin. Ask in your own words, or type `/` in the chat to pick one.

| | Ask Claude | What happens |
|---|---|---|
| **Understand** | "How's my checkout doing?" | Checkout Setup Health gives you a scorecard for your setup and the top 3 things to improve. |
| **Fix** | "Why isn't my banner showing?" | Troubleshooter finds the cause in your store's data (switched off, schedule, plan, another entry winning and more) and offers the fix. Tell it the entry's name or ID to start. |
| | "Check my checkout for problems" | Checkout Guardian scans for things that broke over time, such as offers pointing at archived or out-of-stock products, expired discounts and unpublished changes. Run it every week if you like. |
| **Grow** | "What should I upsell at checkout?" | Smart Upsell Recommender picks up to 5 products using your order history and can set them up as offers or add-ons once you approve. |
| | "What free-shipping threshold should I use?" | Threshold Optimizer suggests a goal based on your real order values, sets up the progress bar and the free shipping behind it, and checks the result later. |
| | "Launch Black Friday: 20% off Winter, free shipping over $120" | Campaign Launcher builds the discount, banner, progress bar and sale offer from one request, scheduled for the dates you give. "End my campaign" switches it all off again. |
| **Set up** | "I just installed Qikify, set up my checkout" | Starter Pack prepares five starting pieces: branding that matches your theme, trust badges, a shipping protection or gift wrapping add-on, a free-shipping bar and a cash on delivery limit for large orders. |
| | "Hide cash on delivery for risky orders" | Payment & Shipping Optimizer reorders, renames or hides payment methods and delivery options, based on your payment and fulfillment data. |
| | "Make my checkout match my theme" | Brand Sync copies colours, fonts, logo and corner style from your live theme into checkout branding. |
| | "Set up my wholesale checkout" | B2B Checkout Setup covers payment methods by company or customer tag, wholesale minimum orders, B2B-only shipping options and a PO number field where it fits. |

Checkout Setup Health is separate from the AI Checkout Score inside the Qikify app.

## You stay in control

- **Plan first.** Before anything changes, Claude shows you what it wants to do and waits for your yes.
- **Review before shoppers see it.** New widgets and offers are created switched off, new validations start in test mode, and campaign discounts are scheduled for the dates you set. Payment and shipping rules are saved only after you approve each one.
- **Easy to undo.** "End my campaign" switches off everything the campaign added. Branding changes keep the "before" values so they can be put back. Claude prefers switching things off to deleting them.
- **Answers from your own data.** If something can't be checked from your store's data, Claude says so and tells you what to confirm.

## Install

1. **Install the plugin**
   - **Claude (web or desktop):** open Customize → Plugins, then either add the marketplace `ownego/qikify-checkout-customizer-skills` and install **Qikify Checkout Customizer**, or choose **Upload plugin** and select the zip file from Qikify.
   - **Claude Code:**
     ```
     /plugin marketplace add ownego/qikify-checkout-customizer-skills
     /plugin install qikify-checkout@qikify
     ```
2. **Connect your store.** Connect the **Qikify Checkout Customizer** connector, and the **Shopify** connector signed in to the same store. If the two point at different stores, the skills stop and tell you how to switch. Staff members need the store owner's approval first (Qikify app → Settings → MCP). [Connection guide](https://help.qikify.com/en/article/connect-qikify-checkout-customizer-to-ai-assistants-mcp-dhfkub)
3. **Try it.** Ask "How's my checkout doing?"

Full steps: [plugins/qikify-checkout/README.md](plugins/qikify-checkout/README.md)

## Requirements

- [Qikify Checkout Customizer](https://apps.shopify.com/qikify-checkout-plus) installed on your Shopify store.
- The Qikify Checkout Customizer connector (required) and the Shopify connector (needed by Campaign Launcher, Threshold Optimizer, Payment & Shipping Optimizer and Brand Sync, recommended for the rest).
- Checkout-page widgets and branding are available with Shopify Plus and the Qikify Premium plan. Payment, shipping and validation rules work on every plan. Claude tells you when something won't show on your plan.

## Help

- [Help center](https://help.qikify.com/en/category/qikify-checkout-plus-ds450e/)
- [Book a demo with a checkout expert](https://qikify.com/pages/checkout-booking-demo)
