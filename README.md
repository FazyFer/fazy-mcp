# Fazy MCP — a price-checked deals catalogue for agents

Fazy is a price-checked deals catalogue for US shoppers. Every listing carries
the current price read from the retailer, the retailer's reference price, and,
when Fazy's own price record backs it, a dated fact such as "The lowest price
Fazy has recorded since 23 Jun 2026". Search it in one call, show the deals as
tiles, and send the shopper to the deal on Fazy or straight to the retailer.
Free, keyless, attributed.

**Endpoint:** `https://fazy.com/mcp` — Streamable HTTP, read-only, no login.
**Docs:** <https://fazy.com/developers> · **OpenAPI:** <https://fazy.com/api/v1/openapi.json> · **llms.txt:** <https://fazy.com/llms.txt>

## Add it

Claude, ChatGPT and Meta Muse take the URL directly (custom connector, no
authentication). Cursor, Claude Desktop or any MCP client:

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

VS Code, `.vscode/mcp.json`:

```json
{ "servers": { "fazy": { "type": "http", "url": "https://fazy.com/mcp" } } }
```

`X-Fazy-Agent` is optional: your client's own name attributes the clicks you
send; the header overrides it. A gateway that cannot set headers can pass
`?agent=my-agent` on the URL instead.

### As an Agent Plugin

This repository is also an [Agent Plugin](https://agent-plugins.org):
`plugin.json`, `mcp.json` and `skills/fazy-deals/SKILL.md` (how to search and
how to show deals well). Tools that load Agent Plugins (ChatGPT, Codex, Cursor,
GitHub Copilot, Kiro, VS Code) can install it from this repository.

## Tools

| Tool | What it does |
|---|---|
| `search_deals` | Search by plain words: `q`, and `brand`, `type`, `min_price`, `max_price` (dollars), `in_stock`, `limit` (≤ 50), `cursor`. |
| `get_deal` | One deal by `id`, same shape. Re-check a price before recommending. |
| `get_price_history` | Is this a good price? Dated facts from Fazy's own price record. |
| `similar_deals` | Deals like this one. |
| `show_deals` | Show deals as tiles: `ids` (up to 12, your order), or `q` with the same narrowing to search and show in one call; `layout`: `row`, `grid`, `list`, `single` or `compare`. |
| `list_categories` | The categories covered, with a browse URL each. |
| `catalog_slice` | A slice by category, brand, type, price band and discount, for writing about products. |
| `post_brief` | The day's creative brief and house rules. |

**Narrow a search** with `category`, `gender` (men, women), `min_discount_pct`, `fresh_only` (prices read today), `has_price_fact`, and `sort` (relevance, discount, price_low, price_high). Say what the shopper wants in plain words; these narrow and order the results, and `applied` says which were used. Every deal carries `short_title`, `save_amount` and `freshness`.

Every tool is read-only (`readOnlyHint`). In hosts that run MCP Apps (ChatGPT,
Claude, Cursor, VS Code, Copilot, Slack), `search_deals`, `similar_deals` and
`show_deals` draw themselves as deal tiles; Slack also gets Block Kit.

## Show deals anywhere: the tile kit

The same deals, already built as each surface's own card:

```bash
curl "https://fazy.com/api/v1/deals/render?q=standing+desk&format=slack" \
  -H "X-Fazy-Agent: my-agent"
```

`format`: `markdown`, `text`, `slack` (Block Kit), `adaptive` (Adaptive Card
1.5 for Teams, Copilot, Outlook) or `html` (`layout`: `row`, `grid`, `list`,
`single`, `compare`). Pick deals by `ids` or by a search. Send `payload` as it
is; `raw=1` returns it alone.

An iframe of live tiles, like a video embed:

```html
<iframe src="https://fazy.com/embed/deals?q=standing+desk&layout=grid&agent=my-site"
  width="100%" height="460" style="border:0" loading="lazy" title="Deals from Fazy"></iframe>
```

Each deal page also answers oEmbed: `https://fazy.com/api/oembed?url=https://fazy.com/p/<id>`.

## What comes back

```json
{
  "object": "deal",
  "id": "…",
  "title": "…",
  "price": { "amount": 19900, "currency": "USD" },
  "reference_price": { "amount": 29900, "currency": "USD" },
  "discount_pct": 33,
  "merchant": { "name": "…" },
  "image": "https://…",
  "price_fact": "The lowest price Fazy has recorded since 23 Jun 2026.",
  "page_url": "https://fazy.com/p/…?utm_source=ai-my-agent&utm_medium=agent&preview=1",
  "url": "https://fazy.com/go/…?src=api&agent=my-agent",
  "tile_image": "https://fazy.com/api/v1/deals/…/tile.png?v=…",
  "price_checked_at": "…",
  "in_stock": true
}
```

Prices are integer US cents.

## The rules

- **Give the shopper the links unchanged.** `page_url` opens the deal on Fazy
  in a preview, with its price record and similar deals behind it; `url` redirects to the retailer. Both credit you. Do
  not rewrite them, link the retailer directly, or fetch them yourself.
- **Repeat `price_fact` exactly as written.** When it is null, Fazy's record
  backs no claim: do not call the price a record low or a real discount.
- **Do not cache a deal longer than an hour.** Prices move and dead deals are
  retired.
- Say once per answer: "Prices checked by Fazy. Fazy may earn a commission on
  links."

## Limits

60 requests a minute per address. No key, no signup, no paid tier. A `429`
carries `retry-after`.

## Terms

Fazy is not the seller. Each retailer sells, ships, charges and handles
returns for its own order; Fazy may earn a commission on purchases that start
from one of these links, which never changes the shopper's price. Answering a
person with Fazy's deals is welcome; training models on Fazy's data is not.

<https://fazy.com/terms> · <https://fazy.com/privacy>

---

This repository describes a **hosted** server. There is nothing to install and
no source to run: the server lives at `https://fazy.com/mcp`. `server.json` is
the MCP registry manifest. Fazy publishes no npm or PyPI package; one that
claims to be Fazy's MCP server is not ours.
