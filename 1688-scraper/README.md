# 1688 Scraper MCP server

This server lets your AI assistant search 1688.com, Alibaba's China wholesale marketplace, the way a sourcing agent
would. It can search by keyword (English or Chinese), read offer links, or find the factory behind a product photo
from Amazon, TikTok Shop, Shopify or any other site.

Each product comes back with every SKU and its price and stock, quantity price tiers, MOQ, sold count, delivery
promise, dropshipping data, package size and weight, and the supplier's profile: years on 1688, shop scores,
repurchase rate and factory details. Titles can be translated to English.

- MCP URL: `https://mcp.apify.com/?tools=insanedev/1688-scraper`
- Transport: Streamable HTTP. Sign in with Apify (OAuth) or send `Authorization: Bearer <Apify API token>`.
- Tool: the [1688 Scraper Actor](https://apify.com/insanedev/1688-scraper). The assistant fills in the input, runs it
  and reads the products back.

## Example prompts

- "Find 20 phone stands on 1688 with English titles and sort them by the price at 100 pieces."
- "Here is an Amazon product photo: <link>. Which 1688 suppliers sell the same item, and what is their MOQ?"
- "Compare suppliers of this 1688 offer and tell me which one ships from Guangdong: <offer link>."
- "Check the price tiers and stock of these 1688 offers: <offer IDs>."

## Price

Billed by Apify to your account: $4.49 per 1,000 products, $0.99 per 1,000 filled supplier profiles, $1.49 per 1,000
search rows without details, $4.99 per 1,000 photos for image search. There is no start fee, so many small runs cost
the same as one big run. Removed offers, failed pages and duplicates cost nothing.

## Data

Product and supplier data comes from the pages 1688 shows to any visitor without an account.
