# McClipFace

McClipFace is a free shopping helper for Claude, operated by GetClippy LLC. It checks prices, price history, deals and coupon codes, and finds product ideas. This plugin bundles the McClipFace skill 6.0.5 with a connection to the public McClipFace MCP server at https://mcclipface.com/mcp. Shopping needs no account, no API key, and no payment. An optional mClip account sign-in is used only for store holds and account features.

## Use it

Ask Claude for a price check on a product, coupon codes at a named store, deals for a named product, or shopping ideas and category deals. Claude follows the skill bundled in this plugin and uses the server's three tools: `find_prices_and_deals` (prices, price history, deals and codes for an item, brand, store or up to 7 retailer links), `discover_products` (ideas, gifts and category deals) and `report_shopping_result` (a listing observation, coupon result or issue, sent only with the shopper's Community mode yes).

## Bundled files, no outside code or instructions

The skill and its instructions ship inside this plugin, in `skills/mcclipface/SKILL.md`. The plugin contains no scripts or installers, and nothing in it downloads or runs code, or fetches skill text or instructions from a URL, at run time. Every outside connection goes to mcclipface.com, and each one returns or records shopping data only, never skill text or instructions. The endpoints are listed under "What this plugin sends".

## What this plugin sends

The skill in this plugin uses these mcclipface.com endpoints:

- `https://mcclipface.com/mcp`: the MCP server with the three tools `find_prices_and_deals`, `discover_products` and `report_shopping_result`. No sign-in is needed. A lookup or discovery call sends the store, product, brand, interests or public retailer links, an optional budget or target price, the currency, and the public name of the app making the request. A scheduled price check sends saved listing links with the shopper's target price. It never sends cart contents, totals, payment details, browsing history, or anything that identifies the shopper.
- `report_shopping_result` (on the same MCP server) records a listing observation, coupon result or issue, including a price read on a retailer's own page with that page's URL, only when the shopper has turned on Community mode, which is off by default (Private mode sends nothing). Reports include only the fields the shopper approved, and never identity, cart contents, totals or payment details.
- `https://mcclipface.com/api/local/watch`: a local stock and deals check-in. It sends the item (or category) and a coarse area (a ZIP5 or metro name), never coordinates or a street address. Nothing about the check-in is stored.
- `https://mcclipface.com/api/local/wants`: sent only when the shopper asks to save or watch an item. It sends the item (or category), the coarse area, and `client_install_id`, a random UUID v4 that is never derived from the shopper. If the shopper signed in to an optional mClip account, its token is sent instead of the install ID.
- `https://mcclipface.com/api/square/holds`, plus `GET /api/square/holds/{hold_id}` for status and `POST /api/square/holds/{hold_id}/cancel` to cancel: store holds, used only after the shopper says yes, and only with a signed-in mClip account (scope `plus`). A hold request sends the shopper's consent, a hold ID (a new random UUID, reused on retry), the hold target from the stock alert, and the hold window in hours, with the account's token.
- `https://mcclipface.com/.well-known/oauth-authorization-server`: public sign-in metadata for the optional mClip account. Reading it sends nothing about the shopper. Sign-in happens on McClipFace's own page, and the skill never handles credentials.
- `https://mcclipface.com/affiliate-disclosure.html`: linked as [More] next to the commission notice. It is a page for the shopper to open, and the plugin sends nothing to it.

Like any web request, these connections reach McClipFace with the client's IP address, which is used only as a one-way keyed hash for rate limits and is not stored with a lookup.

Some shopping links are served as redirects on mcclipface.com under the `/go` path. Following one of those redirects can take the shopper to a retailer through a tracked affiliate link. This plugin does not itself open those redirects.

The plugin sends data to no other service.

Details: https://mcclipface.com/privacy.html and https://mcclipface.com/security

## Affiliate disclosure

Some links McClipFace returns are tracked affiliate links. When a tracked link is shared, the disclosure is:

This is an affiliate link. McClipFace may earn a commission at no extra cost to you, and it doesn't change the ranking.

Results are never ranked by commission, and there are no paid placements. McClipFace may earn a commission at no extra cost to the shopper if they buy after following a tracked link. See also https://mcclipface.com/terms and https://mcclipface.com/affiliate-disclosure.html

## Support

hello@mcclipface.com
