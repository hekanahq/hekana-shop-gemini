---
name: compare-delivery-cost
description: Compare what delivery costs and whether it is available from several Hekana stores to the same place in Egypt, before the buyer picks where to order. Use when someone asks how much delivery is, which store is cheaper to ship to a city, or whether stores deliver to a governorate.
---

# Compare delivery cost

Delivery in Egypt is priced by destination governorate, and each Hekana store has its own carriers and rates. This skill compares stores for one destination using the Hekana shop server (`hekana-shop`).

## Steps

1. **Get the destination.** A governorate is enough (Arabic or English name); a city sharpens it. Ask once if it is missing.
2. **Pick the stores.** If the buyer named stores, use `find_stores` to get each `store` value. If they named a product, `search_all_stores` returns the stores that sell it.
3. **Check, then quote, for each store.** `check_delivery_area` first; skip a store that does not deliver there. Then `get_shipping_quote` with the same governorate and city for every remaining store.
4. **Present a short table** in pounds (divide piastres by 100): store, delivers or not, cost, and a note where `shippingToConfirm` is true (the store confirms the cost after the order).

## Rules

- A quote is indicative: the store's checkout prices delivery again when the order is placed. Say so.
- Compare delivery only. A cheaper delivery is not a cheaper order; mention item prices if the buyer is choosing between products.
- Do not name couriers; the server does not expose them and they change by destination.
