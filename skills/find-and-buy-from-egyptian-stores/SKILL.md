---
name: find-and-buy-from-egyptian-stores
description: Find products and stores among independent Egyptian online stores on Hekana, check that a store delivers to the buyer's area, and prepare a cash-on-delivery order that the buyer confirms on the store's own checkout. Use when someone wants to shop in Egypt, names a store or a product, asks what a store sells, or asks to buy something delivered in Egypt.
---

# Find and buy from Egyptian stores

Hekana powers independent online stores across Egypt. This skill uses the Hekana shop server (`hekana-shop`, no key needed) to search stores, check delivery, and prepare an order. You never place the order and never take payment: the buyer confirms it on the store.

## Facts that never change

- Currency is Egyptian pounds (EGP). Every amount the server returns is in piastres: `12345` means `123.45 EGP`. Show buyers pounds.
- Payment is cash on delivery. The buyer pays the courier. Do not ask for card details.
- Buyers write Arabic or English. Reply in the language they used and keep product names as the store spells them.
- Phones are Egyptian mobiles: `01XXXXXXXXX` or `+201XXXXXXXXX`.
- Only stores that chose to work with assistants appear. A store that does not appear is not available here.

## Steps

1. **Find the store or the product.** If the buyer names a store, call `find_stores` with that name. If they name a product, call `search_all_stores`. Each result carries a `store` value: pass it to every later call.
2. **Learn what the store supports.** `get_store_info` returns the currency, accepted payment methods, whether delivery is available and the address fields a checkout asks for. Read it before offering anything the store may refuse.
3. **Look closer.** `search_products` inside one store (use `list_categories` to browse), then `get_product` for variants, options and availability. Never state a price the server did not return.
4. **Check delivery before building anything.** `check_delivery_area` for the buyer's governorate, `get_shipping_quote` for the cost. Quotes are indicative; the checkout prices delivery again. If a store does not deliver there, say so now and offer another store.
5. **Build the checkout.** `create_checkout` with the product ids and quantities. The reply lists `requirements`: ask the buyer for exactly those fields, nothing else, then call `update_checkout`. For an address, `search_districts` or `resolve_district` turns free text into a district the courier recognises.
6. **Hand over.** Give the buyer the `checkoutUrl` from the checkout. It opens the store with their cart and details filled in; they choose delivery, review the total and confirm there. Say what is in the cart and the total the checkout returned.

## Rules

- Never say an order is placed. Only the buyer does that, on the store.
- If the buyer changes their mind, `cancel_checkout` removes the cart you built.
- If a tool reports a rate limit, tell the buyer to wait the number of seconds given and try again. A limit is not an empty result.
- If nothing matches, say so plainly and suggest other words, in Arabic or English.
