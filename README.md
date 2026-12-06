# Hekana Shop for Gemini CLI

Shop independent online stores in Egypt from Gemini CLI. This extension connects the Hekana shop MCP server and adds skills for finding a product, checking delivery to your area and its cost, and preparing a cash-on-delivery order.

The assistant never places an order and never takes payment. It gives you a link to the store's own checkout with your cart and details filled in. You review the total there and confirm it, paying the courier in cash on delivery. Prices are in Egyptian pounds and come live from each store. Only stores that chose to work with assistants appear.

## Install

```
gemini extensions install https://github.com/hekanahq/hekana-shop-gemini
```

## What it adds

- **MCP server `hekana-shop`** (streamable HTTP): `https://api.hekana.com/api/v1/agent-commerce/shop/mcp`. No account and no key. It can search stores and products, check delivery areas and quotes, and build or cancel a checkout. It cannot place or read orders.
- **Skills**: `find-and-buy-from-egyptian-stores`, `compare-delivery-cost`, `shop-with-ucp`.
- **Context** (`GEMINI.md`): how to quote prices, check delivery and hand off checkout.

Docs: https://developers.hekana.com/mcp/shop

## Data

The server receives what you type into a search or a checkout (product words, your governorate, and the name, phone and address you give for delivery). The extension runs no local scripts.

## Support

[Contact](https://hekana.com/en/contact) | [Privacy](https://hekana.com/en/privacy) | [Terms](https://hekana.com/en/terms)

---

# هيكانا للتسوّق على Gemini CLI

تسوّق من المتاجر المصرية المستقلة المبنية على هيكانا مباشرة من Gemini CLI. يبحث المساعد عن المنتج، ويتحقق من التوصيل إلى منطقتك وتكلفته، ويجهّز طلبًا بالدفع عند الاستلام. لا يؤكد المساعد الطلب ولا يتقاضى أي مبلغ: يمنحك رابط صفحة الدفع في المتجر نفسه، فتراجع الإجمالي وتؤكد الطلب هناك.

```
gemini extensions install https://github.com/hekanahq/hekana-shop-gemini
```

[تواصل معنا](https://hekana.com/en/contact) | [الخصوصية](https://hekana.com/en/privacy) | [الشروط](https://hekana.com/en/terms)
