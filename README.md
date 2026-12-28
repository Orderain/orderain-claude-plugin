# Orderain

Run your Orderain online store by asking. This plugin connects Claude to your store and adds four skills that show Claude how to work in it safely.

[Orderain](https://orderain.com) is a platform for building and running an online store. You need an Orderain account with a store, and you must be the store's owner. Staff accounts can't connect.

## What you can do

- **Check the store:** sales, visitors, best sellers, search terms and low stock.
- **Manage the catalogue:** add and change products, variants, categories, prices, stock and coupons.
- **Work through orders:** see new orders, check their details and update their status.
- **Look after customers and reviews:** find a customer, email one customer at a time, reply to a review, and hide or show reviews.
- **Edit your website:** change text, sections, pictures and SEO, preview the result, and publish when you are happy with it.

## Try it

- "How were my sales over the last 30 days?"
- "Which of my products have fewer than 5 in stock?"
- "Show my latest orders and tell me which still need to ship."
- "Create a coupon for 15% off everything, starting tomorrow and ending a week later."
- "Change the headline on my home page and show me a preview."

## Connect your store

1. Add the plugin, then connect **Orderain** under Connectors. In Claude Code, run `/mcp` and choose orderain.
2. Sign in to Orderain and pick one store.
3. Choose what Claude may do: read, edit, delete, or edit website pages. Delete is off unless you tick it.

You can revoke the connection at any time in your Orderain dashboard, under Settings, then MCP.

## What is inside

- **store-checkup:** how the store is doing and what needs attention
- **products-and-stock:** products, prices, stock and coupons
- **orders-and-customers:** orders, customers, emails and reviews
- **website-editing:** draft, preview, publish and go back

The skills ask Claude to show you what will change and to wait for your agreement before it changes orders or prices, sends an email or publishes your website.

## Good to know

- Website edits stay in a draft until you publish them.
- The plugin does not charge cards, move money or issue refunds. An order it creates is recorded as cash on delivery or manual payment.
- Email is sent only if your store has connected its own Gmail account, to one recipient at a time.
- It can't write a customer's review or change a customer's words or stars.

## Data

The plugin contains only text files and an icon. It runs no code on your computer and stores nothing itself. When Claude uses your store, it sends the request to Orderain's server at mcp.orderain.com and gets your store's data back, which can include customer names, contact details and orders. The plugin connects to no other service. An email you approve goes out through your store's connected Gmail account.

See the [privacy policy](https://orderain.com/privacy-policy) and the [terms of service](https://orderain.com/terms-of-services).

## Help

Read the [setup guide](https://orderain.com/mcp) or write to hello@orderain.com.
