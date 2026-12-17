# McClipFace

McClipFace is a free shopping helper for Claude, operated by GetClippy LLC. It checks prices, price history, deals and coupon codes, and finds product ideas. This plugin bundles the McClipFace skill 6.0.0 with a connection to the public McClipFace MCP server at https://mcclipface.com/mcp. There is no account, no API key, and no payment.

## Use it

Ask Claude for a price check on a product, coupon codes at a named store, deals for a named product, or shopping ideas and category deals. Claude follows the skill bundled in this plugin and uses the server's three tools: `find_prices_and_deals` (prices, price history, deals and codes for an item, brand, store or up to 7 retailer links), `discover_products` (ideas, gifts and category deals) and `report_shopping_result` (a listing observation, coupon result or issue, sent only with the shopper's Community mode yes).

## Bundled files, no outside code or instructions

The skill and its instructions ship inside this plugin, in `skills/mcclipface/SKILL.md`. The plugin contains no scripts or installers, and nothing in it downloads or runs code, or fetches skill text or instructions from a URL, at run time. The only outside connection is the MCP server at https://mcclipface.com/mcp, which returns shopping data (prices, deals, codes and links).

## What this plugin sends

A lookup sends the store, product, brand or public retailer links, an optional budget or target price, the currency, and the public name of the app making the request. It never sends cart contents, totals, payment details, browsing history, or anything that identifies the shopper. Like any web request, the connection reaches McClipFace with the client's IP address, which is used only as a one-way keyed hash for rate limits and is not stored with a lookup.

`report_shopping_result` records a listing observation, coupon result or issue only when the shopper has turned on Community mode, which is off by default (Private mode sends nothing). Reports include only the fields the shopper approved, and never identity, cart contents, totals or payment details.

Some shopping links are served as redirects on mcclipface.com under the `/go` path. Following one of those redirects can take the shopper to a retailer through a tracked affiliate link. This plugin does not itself open those redirects.

The plugin sends data to no other service.

Details: https://mcclipface.com/privacy.html and https://mcclipface.com/security

## Affiliate disclosure

Some links McClipFace returns are tracked affiliate links. When a tracked link is shared, the disclosure is:

This is an affiliate link. McClipFace may earn a commission at no extra cost to you, and it doesn't change the ranking.

Results are never ranked by commission, and there are no paid placements. McClipFace may earn a commission at no extra cost to the shopper if they buy after following a tracked link. See also https://mcclipface.com/terms and https://mcclipface.com/affiliate-disclosure.html

## Support

hello@mcclipface.com
