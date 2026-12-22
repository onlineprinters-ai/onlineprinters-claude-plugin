# Onlineprinters

Find and configure print products from Onlineprinters (flyers, business cards, posters, banners, stickers, cards, brochures), see the shop's list price and estimated delivery date, check whether a print file fits, and open the configured product in the Onlineprinters shop or put it into the shop basket with one click through a cart link. After you connect your Onlineprinters customer account, see your own orders, invoices and quotes and, if your account has its own price conditions, your own price next to the list price.

## Example questions

Ask in everyday words. These work without signing in:

- "I need 500 A5 flyers, printed on both sides, for our summer party in Nuremberg. What do they cost, when would they arrive, and where can I order them?"
- "We need 250 business cards for our office in Vienna: price with VAT, delivery date and shop link, please."
- "What do 1,000 A6 postcards cost, delivered to Lyon?"
- "My PDF is 152 x 214 mm including 2 mm bleed and has 2 pages. Does it fit an A5 flyer?"
- "Which countries and languages do you have Onlineprinters shops for?"

Name the delivery country or place and the quantity in your first question: price, VAT and delivery date depend on them.

## What is in this plugin

- A connector that points to the public Onlineprinters MCP server at https://mcp.onlineprinters.com/claude/mcp.
- A skill, print-advice, that tells Claude how to use the tools: pick the shop of the delivery country first, quote only the prices the tools return, and end with the shop link and the cart link.

The connector has three groups of tools:

- **Catalogue (works without signing in, read-only):** `search_articles_by_text`, `find_articles_by_geometry`, `list_categories`, `get_category`, `list_main_articles`, `get_article_categories`, `get_article_datasheet`, `get_configuration_schema`, `refine_configuration`, `map_selections`, `get_delivery_date`, `assess_article_fit`, `get_product_geometry`, `get_preflight_specification`, `get_shop_deeplink`, `parse_shop_deeplink`, `list_subshops`.
- **Customer account (connected account, read-only):** `get_my_orders`, `get_my_order`, `get_my_invoices`, `get_my_quotes`.
- **Shop switch (connected account):** `switch_shop` connects Claude to your account in another Onlineprinters shop, or to your own account if you connected without signing in, when you ask for it. You sign in there, and the new connection replaces the current one. It is the only tool that changes something: the connection, not your customer account.

## Shops, languages and prices

As of December 2026 the plugin covers 17 shops:

- Prices in EUR: Germany, Austria, France, the Netherlands, Spain, Belgium (French, Dutch), Luxembourg (German, French), Italy (Italian, and German for South Tyrol) and the European shop onlineprinters.org (English)
- Prices in CHF: Switzerland (German, French, Italian)
- Prices in DKK: Denmark
- Prices in SEK: Sweden

The server holds the current list; the last example question above shows it. Prices are net and gross with the shop's VAT rate. Product names and options come in the language of the shop. Business shops (Pro) and brand shops are not included.

## Connecting

Products, prices, delivery dates and the cart link work without signing in. If an Onlineprinters page asks which shop your customer account is in, you can continue there without signing in.

For orders, invoices, quotes and your own price, connect your Onlineprinters customer account once: you sign in to the shop and choose the permissions. If you have no account yet, you register in the shop while connecting. This works in the Claude apps; Claude Code cannot connect the account yet and uses the catalogue tools only.

If Claude does not use Onlineprinters, open the plugin in Claude under Plugins (called Customize in some accounts), check that its connector is connected, and allow its tools when Claude asks.

## What it sends and stores

The plugin runs no local code and reads no files or credentials from your computer. It sends the tool requests Claude makes to the server above, which Onlineprinters GmbH operates: search words, chosen options, quantities, delivery country, file dimensions, shop links you paste and, for the account tools, the order number, period or status you ask about. The server asks Onlineprinters' own product catalogue service for the answer. Search queries may be stored in operational logs for up to 30 days. The hosting service also records technical connection data such as the IP address of the calling system (in Claude Code, your own public IP address) and uses it to limit the number of requests per caller; the server also limits the calls of the account tools per customer account. Please leave names, addresses and payment data out of your questions: the plugin does not need them.

After you connect your customer account, the server reads the parts you allowed (orders, invoices, quotes) to answer your questions about them. If your account has its own price conditions, the shop passes them on when you connect, and the server uses them to show your own price. Addresses, contact and payment data are removed before an answer goes to Claude. Your shop login and the price conditions are stored encrypted for the connection and deleted when you disconnect (each account answer has a disconnect link) or after 90 days without use.

## Limits

No ordering, payment or file upload, and nothing in your customer account is changed (no cancelling, no reordering): basket, vouchers, upload, payment and the order stay in the Onlineprinters shop; a cart link fills the shop basket only when you click it, and works for 24 hours. Prices are before vouchers; shipping costs and the binding price are shown in the shop basket. Delivery dates are estimates. Some promotional items, such as pocket knives, multitools and lighters, are not available through the plugin.

## Install

In the Claude apps and in Claude Code, add it from the plugin directory.

## Licence

Apache License 2.0, see LICENSE. The Onlineprinters name and logo are trademarks of Onlineprinters GmbH and are not licensed under it.

## Privacy and support

Privacy notice: https://www.onlineprinters.org/c/about-us/legal-information/ai-connector/privacy-ai-connector
Help and support: https://www.onlineprinters.org/c/faq/ai-plugins/ai-plugin-claude
