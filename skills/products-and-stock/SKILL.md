---
name: products-and-stock
description: Add or change products, variants, prices, stock and coupons in an Orderain store. Use when the owner wants to add a product, change a price or description, update stock, find products that are running low, organise categories, or create or switch off a discount code.
---

# Products, stock and coupons

## Before a change

Find the item first and read its current values. If more than one item matches the name, show the matches and ask which one is meant. For a price, a stock level or anything that touches several items, show the old and the new value and wait for the owner to agree.

## Products

- Find a product with `list_products`, then read it with `get_product`.
- `update_product` needs the product's category ids every time, even when the categories stay the same. Take them from `get_product`.
- `attributes` and `variants` replace the whole set. To change or add one variant, send every existing variant with its `id`, plus the new one without an `id`. A variant left out is lost.
- A new product (`add_product`) needs a name, a category from `list_categories` and a description. Ask for the price if it is missing.
- To take a product off sale, offer `update_product_status` before deleting it.

## Stock

- `list_inventory` shows stock levels in pages. To find low stock, read all the pages before answering. If the owner gives no limit, use fewer than 5 and say so.
- `update_inventory` sets the stock level for a product in one warehouse. If there are several warehouses, ask which one.

## Coupons

- Agree the code, the discount, what it applies to and the dates before calling `add_coupon`.
- The start date is today or later, and codes are 3 to 20 characters long.
- To stop a coupon, use `update_coupon_status`. The coupon stays in the list and can be switched on again.

## Afterwards

Say what changed, with the new values. If Orderain refuses a change, give its reason in plain words.

## Deleting

Name exactly what will be deleted and wait for the owner to agree, one item or one agreed list at a time. Say that it may not be possible to undo. Deleting a digital file takes the download away from customers who already bought it. Most deleting works only if the owner allowed Delete when connecting; if it is refused, explain that they can connect again and tick Delete.
