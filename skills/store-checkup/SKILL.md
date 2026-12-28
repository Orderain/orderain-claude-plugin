---
name: store-checkup
description: Check how an Orderain store is doing. Use when the owner asks how the store or sales are going, what sold best, where visitors come from, what is running low, or what needs attention today, or has just connected Orderain and wants to know where to start.
---

# Store checkup

1. Read the store with `get_shop` and name it in the answer, so the owner knows which store is connected.
2. Pick the period. Use the one the owner gave, otherwise the last 30 days. One report covers a year at most.
3. Get only the reports the question needs, with `get_shop_analytics`:
   - sales: `getSalesReport`
   - best sellers: `getSalesByProduct`
   - visitors: `getTrafficReport`
   - what shoppers searched for: `getSearchTerms`
   - effect of coupons: `getCouponImpact`
4. For "what needs attention", also look at the newest orders with `list_orders` and at stock with `list_inventory`. Both come in pages, so read on until the question is answered.

## The answer

- Start with the answer in one or two sentences, then a short table if there are several numbers.
- Give the dates the numbers cover and the store's own currency.
- To compare periods, get the same report for an earlier period of the same length.
- If a report is empty, say there is no data for those dates. Don't estimate.
- End with at most three things the owner could do next. A checkup changes nothing in the store.
