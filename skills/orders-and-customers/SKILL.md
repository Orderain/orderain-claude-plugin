---
name: orders-and-customers
description: Work through orders, customers and reviews in an Orderain store. Use when the owner asks about new orders, what still has to ship, one order's details or history, changing an order's status, finding or adding a customer, emailing a customer, or answering, hiding or showing a product review.
---

# Orders, customers and reviews

## Orders

- `list_orders` shows orders in pages, `get_order` shows one in full, and `get_order_activity_logs` shows its history.
- For "what still has to ship", list the orders that are not shipped, delivered, cancelled, rejected or returned, with number, customer, total and status.
- Before `update_order_status`, name the order and the new status, say that the customer is usually emailed about it, and wait for the owner to agree. Some statuses need more, so ask for it:
  - shipped: tracking number, courier and contact number
  - rejected, cancelled or returned: a reason
  - accepted: the order's items, with a warehouse for each physical item
- `create_order` places a real order, as cash on delivery or manual payment, and the customer is usually emailed. Show the customer, items and address first and wait for the owner to agree.
- Orderain's tools don't charge cards or issue refunds. If the owner asks for a refund, say that it is made with their payment provider. Changing an order to returned or cancelled does not send money back.

## Customers

- Find a customer with `list_customers` before adding one, to avoid a duplicate.
- Show only the customer details the question needs.
- `send_email` sends one email to one recipient from the store's connected Gmail account. Check the connection with `gmail_status`, show the recipient, subject and full text, and send only after the owner agrees. Don't use it repeatedly for a mailing list.

## Reviews

- `reply_to_review` posts a public reply. Show the text first.
- `update_review` shows or hides a review, and `delete_review` removes it. Wait for the owner to agree before either. The customer's words and stars can't be changed.
- Don't write reviews in a customer's name.
