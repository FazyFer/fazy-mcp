---
name: fazy-deals
description: Find price-checked deals for a US shopper with Fazy and show them well. Use when someone asks for deals, discounts, the best price on a product, whether a price is good, or alternatives to something they are looking at.
---

# Finding and showing Fazy deals

Fazy's MCP server (`fazy`) is read-only and needs no login.

## Find

- `search_deals` for what the shopper asked, in their words. Narrow with
  `brand`, `type`, `min_price` / `max_price` (dollars) and `in_stock: true`.
- `catalog_slice` for a category, brand or price band without search words.
- `similar_deals` to offer alternatives to one deal.
- `get_price_history` only when the shopper asks whether a price is good and
  the deal's `price_fact` does not already answer it.

One search is usually enough: every deal already carries `price_fact`.

## Show

- Choose the best 3 to 6, then call `show_deals` with their ids in your order
  and a layout: `row` to browse, `grid` for more, `single` for one clear pick,
  `compare` when the shopper is choosing between a few.
- Where the host draws no tiles, use each deal's ready picture as a markdown
  tile: `[![<title>](<tile_image>)](<page_url>)`, then the price, the shop and
  the `price_fact`.
- In a longer answer, group deals by one thing (type, brand, shop, or the
  biggest drops) under a short header.

## Rules

- Give `page_url` (the deal on Fazy) and `url` (the retailer) unchanged.
- Repeat `price_fact` exactly as written. When it is null, do not call a price
  a record low, verified, or a real discount. Never invent a price.
- When a deal carries `merchant.promo`, repeat it exactly, with its code and
  end date.
- Say once per answer: "Prices checked by Fazy. Fazy may earn a commission on
  links."
