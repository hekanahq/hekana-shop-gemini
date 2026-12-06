---
name: shop-with-ucp
description: Shop a Hekana store through the Universal Commerce Protocol (UCP) with a UCP client such as the Shopify ucp-cli or any UCP-capable agent: discover the store's profile, search, build a checkout and hand the buyer to the store to pay on delivery. Use when the task mentions UCP, /.well-known/ucp, or a store's UCP endpoint.
---

# Shop a Hekana store with UCP

Every Hekana store that works with assistants publishes a UCP business profile (release 2026-08-25) on its own host, whether that is a `*.hekana.com` subdomain or a custom domain.

## Steps

1. **Discover.** Fetch `https://<store-host>/.well-known/ucp`. It lists the REST and MCP endpoints and the capabilities: catalog search and lookup, checkout, fulfillment (delivery in Egypt, EGP), and order status. A store that has not opted in answers 404.
2. **Search.** `search_catalog` (REST `POST /catalog/search`) with a `query`. Prices are integers in piastres and currency is `EGP`. Item ids are opaque: use the variant `id` from the result as `line_items[].item.id`.
3. **Create the checkout.** `create_checkout` with `line_items`. Add `buyer` and a `fulfillment` shipping destination inside Egypt (`address_country: "EG"`, region = governorate, locality = city) to get delivery options; select one with `selected_option_id`.
4. **Hand off.** Payment is cash on delivery and no payment handler is declared: never send payment data, it is ignored. Whenever the checkout is ready the status is `requires_escalation` with a `requires_buyer_review` message. Give the buyer `continue_url`; they confirm the order on the store. `complete_checkout` never places an order, it only answers with the same handoff.
5. **Follow up.** `get_checkout` shows the current state; `cancel_checkout` abandons it; once the buyer has placed the order, `get_order` reads its status for the same session.

## Rules

- Send the platform profile with every request: the `UCP-Agent` header on REST, `meta["ucp-agent"].profile` on MCP. The store supports only release 2026-08-25 and answers `version_unsupported` otherwise.
- Show buyers pounds, not piastres, and never quote a price the checkout did not return.
- Do not retry a rate-limited call at once; wait the time the error gives.
