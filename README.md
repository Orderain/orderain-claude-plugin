# Orderain

Run your Orderain online store by asking. This plugin connects Claude to your store and adds five skills that show Claude how to work in it safely.

[Orderain](https://orderain.com) is a platform for building and running an online store. You need an Orderain account with a store, and you must be the store's owner. Staff accounts can't connect.

## What you can do

- **Check the store:** sales, visitors, best sellers, search terms and low stock.
- **Manage the catalogue:** add and change products, variants, categories, prices, stock and coupons.
- **Work through orders:** see new orders, check their details and update their status.
- **Look after customers and reviews:** find a customer, email one customer at a time, reply to a review, and hide or show reviews.
- **Edit your website:** change text, sections, pictures and SEO, preview the result, and publish when you are happy with it.
- **Adjust settings:** shipping rates, taxes, extra charges, warehouses, staff and your web address.

## Try it

- "How were my sales over the last 30 days?"
- "Which of my products have fewer than 5 in stock?"
- "Show my latest orders and tell me which still need to ship."
- "Create a coupon for 15% off everything, starting tomorrow and ending a week later."
- "Change the headline on my home page and show me a preview."

## What the connector can do in your name

The Orderain server behind this plugin has tools that send, publish, delete and change access. This is what they can do in the one store you connect, if you allow it.

**Send**

- Send an email to one recipient per call from the Gmail account your store has connected, with that address shown as the sender.
- Send a customer the download email for a digital order again.
- Create an order or change an order's status. Orderain then emails the customer about it, unless your store has switched that email off.
- Add a staff member. Orderain emails that person an invitation with a link to set a password.

**Publish and change what shoppers see**

- Publish your website. This puts every page with unpublished changes live.
- Post a public reply to a customer's review, show or hide reviews, and let a customer edit their review again.
- Add and change products, prices, stock, categories, catalogues, upsells and coupons, and switch them on or off. These changes can show in your live store straight away, without a separate publish step.
- Change the store's name, logo, colours and browser icon.
- Connect your own web address (custom domain) to the store.

**Delete**

- With the Delete permission: products, categories, catalogues, coupons, reviews, shipping rates, taxes, extra charges, warehouses, staff members and the custom domain. With website editing as well: whole pages, both the draft and the live page.
- With the Edit permission: a digital product's download file. Customers who bought it lose the download.
- With the website editing permission: sections of a page, in the draft, and design branches.
- It has no tool to delete orders or customers.

**Change access**

- Add staff members, choose what each one may do in your store, change that, switch their access on or off, and remove them.
- It can't change your own password or your Orderain plan.

**Money**

- It has no tool that charges a card, takes a payment, moves money or issues a refund. An order it creates is recorded as cash on delivery or manual payment.
- It can change prices, discounts, taxes, shipping rates and extra charges, which change what your customers pay.

**Read**

- Sales reports, products, stock, orders, customers' names and contact details, reviews, staff, settings, the list of emails sent, and your website's pages.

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
- **store-settings:** staff access, shipping, taxes, charges, warehouses and the web address

The skills ask Claude to show you what will change and to wait for your agreement before it changes orders or prices, sends an email, publishes your website, deletes anything or changes staff access.

## Good to know

- Website edits stay in a draft until you publish them.
- Emails you ask Claude to write need a Gmail account connected to your store. Orderain sends its own order emails and staff invitations without it.
- It can't write a customer's review or change a customer's words or stars.

## Data

The plugin contains only text files and an icon. It runs no code on your computer and stores nothing itself. When Claude uses your store, it sends the request to Orderain's server at mcp.orderain.com and gets your store's data back, which can include customer names, contact details and orders. The plugin connects to no other service. Emails go out from Orderain or through your store's connected Gmail account, as described above.

See the [privacy policy](https://orderain.com/privacy-policy) and the [terms of service](https://orderain.com/terms-of-services).

## Help

Read the [setup guide](https://orderain.com/mcp) or write to hello@orderain.com.
