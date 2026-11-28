# Contact Details Scraper MCP server

Give your AI assistant a list of company websites and it gets back one row per site: emails tagged by role (sales,
support, legal, HR, press and more), phone numbers, WhatsApp and other messengers, LinkedIn and other social profiles,
contact-form pages, and the company's legal name, postal address and VAT number. Every value comes with the page it
was found on.

- MCP URL: `https://mcp.apify.com/?tools=insanedev/contact-details-scraper`
- Transport: Streamable HTTP. Sign in with Apify (OAuth) or send `Authorization: Bearer <Apify API token>`.
- Tool: the [Contact Details Scraper Actor](https://apify.com/insanedev/contact-details-scraper). The assistant passes
  the domains, runs it and reads the contacts back.

## Example prompts

- "Find the sales email and LinkedIn page for these companies: hetzner.com, zapier.com, teamviewer.com."
- "Here are 200 domains from my CRM export. Add a support email and a phone number to each."
- "Which of these German shops publish a VAT number and a legal address in their imprint?"

## Price

Billed by Apify to your account: $1.50 per 1,000 websites with contacts. Websites where nothing was found cost
nothing, and the first 10 websites on every Apify account are free.

## Data

Contacts come from public pages each company publishes itself: the homepage, contact, imprint, about, team and
policy pages.
