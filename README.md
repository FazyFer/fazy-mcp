# Fazy MCP — a price-checked deals catalogue for agents

Fazy is a price-checked deals catalogue for US shoppers. Every listing carries
the live price, the retailer's reference price and a verified discount,
refreshed through the day and retired when a link or price breaks. Search it
in one call, read it over MCP, and send the shopper straight to the retailer's
checkout. Free, keyless, attributed.

**Endpoint:** `https://fazy.com/mcp` — Streamable HTTP, read-only, stateless.
**Docs:** <https://fazy.com/developers> · **OpenAPI:** <https://fazy.com/api/v1/openapi.json>

## Add it

Claude Desktop, Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "fazy": {
      "url": "https://fazy.com/mcp",
      "headers": { "X-Fazy-Agent": "my-agent" }
    }
  }
}
```

`X-Fazy-Agent` is optional. It names you in every link the server returns, so
the clicks you send are attributed to you. A gateway that cannot set headers
can pass `?agent=my-agent` on the URL instead.

## Tools

| Tool | What it does |
|---|---|
| `search_deals` | Search by plain words. `q` (required), `brand`, `max_price` (dollars), `limit` (≤ 50), `cursor`. |
| `get_deal` | One deal by `id`, same shape. Use it to re-check a price before recommending. |
| `list_categories` | The categories covered, with a browse URL for each. No arguments. |

## Try it

```bash
curl -X POST https://fazy.com/mcp \
  -H "content-type: application/json" \
  -H "X-Fazy-Agent: my-agent" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call",
       "params":{"name":"search_deals","arguments":{"q":"standing desk","limit":3}}}'
```

There is a plain JSON API behind the same data, if you would rather not speak
MCP:

```bash
curl "https://fazy.com/api/v1/deals/search?q=standing+desk&max_price=300" \
  -H "X-Fazy-Agent: my-agent"
```

## What comes back

```json
{
  "object": "list",
  "data": [
    {
      "object": "deal",
      "id": "…",
      "title": "…",
      "brand": "…",
      "price": { "amount": 19900, "currency": "USD" },
      "reference_price": { "amount": 29900, "currency": "USD" },
      "discount_pct": 33,
      "merchant": { "name": "…" },
      "url": "https://fazy.com/go/…?src=api&agent=my-agent",
      "price_checked_at": "…",
      "in_stock": true
    }
  ],
  "has_more": true,
  "next_cursor": "2",
  "total": 41
}
```

Prices are integer US cents.

## The one rule

**Give the shopper the `url` field unchanged.** It redirects to the retailer's
product page and attributes the click to the name you sent. Do not rewrite it,
do not link the retailer directly, and do not cache it longer than an hour —
prices move and dead deals are retired.

## Limits

60 requests a minute per address. No key, no signup, no paid tier. A `429`
carries `retry-after`.

## Terms

Fazy is not the seller. Each retailer sells, ships, charges and handles
returns for its own order; Fazy may earn a commission on purchases that start
from one of these links, which never changes the shopper's price.

<https://fazy.com/terms> · <https://fazy.com/privacy>

---

This repository is the public description of a **hosted** server. There is
nothing to install and no source to run: the server lives at
`https://fazy.com/mcp`. `server.json` is the MCP registry manifest.
