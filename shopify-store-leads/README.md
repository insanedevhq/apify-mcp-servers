# Shopify Store Leads MCP server

This server gives your AI assistant a searchable list of Shopify stores. The October 2026 index has 644,547 stores, and every store
in a result is checked live on its storefront. You can ask for stores in a country, stores that run an app such as
Klaviyo, Recharge or Yotpo (or don't run it), stores with a given theme, stores that sell a brand, or stores that
joined the index in the last 30 days.

Each lead has the store's name and URL, country, city, currency, product count, installed apps, theme, payment
methods, public e-mails and phone numbers, street address, Instagram, TikTok, Facebook and other profiles, top brands,
price range, and a popularity rank from the Chrome UX Report.

- MCP URL: `https://mcp.apify.com/?tools=insanedev/shopify-store-list`
- Transport: Streamable HTTP. Sign in with Apify (OAuth) or send `Authorization: Bearer <Apify API token>`.
- Tool: the [Shopify Store Leads Actor](https://apify.com/insanedev/shopify-store-list). The assistant fills in its
  filters, runs it and reads the leads back.

## Example prompts

- "Find 50 US Shopify stores that use Klaviyo but not Attentive and have a public e-mail."
- "List coffee shops on Shopify in Germany with more than 100 products, most visited first."
- "Which of these stores run Recharge, and what theme do they use? store-one.com, store-two.com, ..."
- "Show me UK skincare stores that were added to the index in the last 30 days."

## Price

Pay per lead, billed by Apify to your account. The first 25 leads are free on every Apify account, then $5.50 per
1,000 leads ($4.50 on the Gold plan). Stores whose site couldn't be read cost nothing, and with **Only new leads** on
(the default) you never pay twice for a store your account already received.

## Data

Store data comes from public storefront pages: what a shop publishes on its homepage, contact and policy pages, and
its product catalogue. Popularity comes from the public Chrome UX Report and Tranco lists.
