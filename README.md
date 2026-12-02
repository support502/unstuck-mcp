# Unstuck

Lead finding for agents — tech leads, email find/verify, Maps, SEC, web. Pay-per-call, free sample.

Unstuck is a remote [MCP](https://modelcontextprotocol.io) server. Add one URL and your agent can find companies by the software they run, look up and verify work emails, pull local businesses and reviews, search the web, read pages, and look up SEC filings. There is no subscription. Failed calls are free.

This repository is documentation only. It does not contain the server's source code.

## Who it's for

Anyone whose agent needs lead and research tools inside Claude, Cursor, VS Code, Windsurf, ChatGPT, Codex, or any other client that can add a remote Streamable HTTP MCP connector.

## Connect

**MCP URL:** `https://unstuckapi.com/mcp` (Streamable HTTP)

You can connect with no API key. Free tools, tool listing, and the `leads_by_tech` sample work without one. A paid tool called without a key returns a new API key and a payment link. Nothing is charged.

For paid calls, send:

```
Authorization: Bearer YOUR_API_KEY
```

If the client cannot send headers, use this URL instead and keep it private — it contains your key:

```
https://unstuckapi.com/mcp?key=YOUR_API_KEY
```

Buy credit at [unstuckapi.com/top-up](https://unstuckapi.com/top-up).

### 1. Claude Desktop or Claude.ai

1. Open **Customize → Connectors → Add → Custom → Web**.
2. Paste `https://unstuckapi.com/mcp`.
3. Choose **No sign in** to try the free tools. When a paid tool is needed, Claude can open the top-up page and continue in the same chat after you add credit.

### 2. Claude Code

```bash
claude mcp add --transport http unstuck https://unstuckapi.com/mcp
```

### 3. Cursor

Add this to `.cursor/mcp.json` in a project, or `~/.cursor/mcp.json` for all projects. You can omit `headers` until you have a key.

```json
{
  "mcpServers": {
    "unstuck": {
      "url": "https://unstuckapi.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

### 4. VS Code

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "unstuck": {
      "type": "http",
      "url": "https://unstuckapi.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

### 5. Windsurf

Add this to `~/.codeium/windsurf/mcp_config.json` (or open Cascade's MCP settings and edit the same file):

```json
{
  "mcpServers": {
    "unstuck": {
      "serverUrl": "https://unstuckapi.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

### 6. Any Streamable HTTP client

- URL: `https://unstuckapi.com/mcp`
- Optional header: `Authorization: Bearer YOUR_API_KEY`
- The server is stateless. `initialize` is optional; a single `tools/call` request is enough. Send `Accept: application/json, text/event-stream`.

Tested clients also include ChatGPT (custom connector) and Codex. Other MCP apps that support remote HTTP connectors should work, but have not been tested.

Developers can call the same tools over REST: `POST https://unstuckapi.com/v1/tools/{name}`. See [the docs](https://unstuckapi.com/docs).

## Billing

- Credit is prepaid by card through Stripe in **$5, $10, $20, or $50** amounts. One-time payments; no subscription and no automatic charges.
- A call costs the tool's listed price only when it succeeds. **Failed calls are free.**
- Each successful paid call tells the agent what it charged and the remaining balance, for example: `Charged $0.03 for this call. Balance: $4.97.`
- Credit never expires. Unused credit is refundable for 30 days.
- A $5 pack covers about 500 web searches, or about 166 tech-stack lead rows (`leads_by_tech` at $0.03 each).

### Free sample

A new key gets **3 masked sample rows from `leads_by_tech`, once**. Emails look like `j***@store.com`, and phones show only their last two digits. The response includes a `sample` object and a `next_step.top_up_url` so a person can unlock the full, unmasked results. The new key is returned on that first call — keep it and reuse it.

### Daily free tools (no key)

These work with no key, a few times a day: `read_page`, `domain_check`, `domain_info`, `pdf_to_text`, `paper_search`, and `vulnerability_lookup`. When the daily allowance runs out, the same tools cost their listed price if the key has credit.

`get_balance` and `get_top_up_link` are free account utilities. They appear only on connections that already have a valid key.

## Tools

Prices are in USD and match the live catalog at [unstuckapi.com/pricing](https://unstuckapi.com/pricing). Failed calls are never charged.

| Tool | What it does | Price |
| --- | --- | --- |
| `web_search` | Live Google results (title, URL, snippet) for a query, country, or city. | $0.01 per call |
| `read_page` | Fetch a URL and return the main content as markdown, including JavaScript-heavy pages. | $0.005 per call (free to try) |
| `screenshot` | Capture a web page as a PNG (viewport or full page). | $0.01 per call |
| `domain_check` | Check whether a domain name is available to register. | $0.005 per call (free to try) |
| `domain_info` | Registrar and dates, DNS, SPF/DMARC, and SSL issuer and expiry. | $0.01 per call (free to try) |
| `pdf_to_text` | Extract a PDF's text (from a URL) as markdown, page by page. Text-layer PDFs only; no OCR. | $0.005 per call (free to try) |
| `email_verify` | Check whether an email will be delivered; flags throwaway, role-based, catch-all, and free-mail addresses. Unknown results are not charged. | $0.02 per address |
| `email_find` | Find a named person's work email from first name, last name, and company domain, confirmed deliverable. Unconfirmed guesses are not charged. | $0.10 per confirmed address |
| `keyword_volume` | Monthly Google search volume, cost per click, and competition for up to 100 phrases. | $0.15 per call |
| `shopping_prices` | Google Shopping listings for a product: price, seller, and link. | $0.25 per call |
| `business_listings` | Local businesses from Google Maps: name, address, phone, website, rating, and review count. | $0.03 per call |
| `business_reviews` | Recent Google reviews of a local business (stars, text, date). | $0.05 per call |
| `leads_by_tech` | Find sites that run given software (Shopify, HubSpot, WordPress, Klaviyo…), with published emails, phones, and socials. Scraped emails are unverified. Zero results are free. New keys get 3 masked sample rows, once. | $0.03 per company |
| `tech_stack` | What a website is built with, plus published phones, emails, and socials. | $0.05 per call |
| `company_reviews` | Recent Trustpilot reviews for a company domain. | $0.03 per call |
| `company_filings` | A US public company's recent SEC filings (10-K, 10-Q, 8-K, proxies). Source: SEC EDGAR; not endorsed by the SEC. | $0.02 per call |
| `insider_trades` | Recent insider buys and sells (Form 4) by ticker or CIK. Source: SEC EDGAR; not endorsed by the SEC. | $0.03 per call |
| `company_financials` | Key financials for a US public company from SEC XBRL. Source: SEC EDGAR; not endorsed by the SEC. | $0.03 per call |
| `vulnerability_lookup` | Look up a CVE by id, or search CVEs by keyword. Uses NVD data; not endorsed or certified by the NVD. | $0.002 per call (free to try) |
| `paper_search` | Search scholarly papers by topic or title (title, authors, year, venue, DOI, link, citation count). Source: Crossref. | $0.002 per call (free to try) |
| `company_search` | Find companies by industry, location, keyword, and headcount. | $0.005 per company |
| `find_leads` | Find owners, founders, and CEOs with a checked work email. Use `dry_run: true` first for a free quote. Runs as a background job; `get_lead_job` fetches the rest. Quotes and unverifiable leads are free. | $0.25 per verified lead |
| `get_lead_job` | Status and leads of a `find_leads` job (running, done, or stopped), and what it has charged. | Free |

## Example prompts

Ask in plain words. The agent picks the tool. The JSON below is **illustrative example output**, not a live result. Emails are masked the way the free sample masks them.

### Find Shopify stores that use Klaviyo

> Find 25 Shopify stores in the US that use Klaviyo, with their contact emails.

The first call on a new key returns a free, masked sample from `leads_by_tech`:

```json
{
  "technologies": ["Shopify", "Klaviyo"],
  "total_matching": 18420,
  "leads": [
    {
      "domain": "willowandpine.example",
      "title": "Willow & Pine Soap Co.",
      "description": "Handmade soaps and candles.",
      "country": "US",
      "emails": ["s***@willowandpine.example"],
      "phone_numbers": ["***-***-**14"],
      "social_links": { "instagram": "https://instagram.com/willowandpine.example" },
      "technologies": ["Shopify", "Klaviyo"],
      "last_checked": "2026-11-20"
    },
    {
      "domain": "harbor-goods.example",
      "title": "Harbor Goods",
      "description": "Outdoor apparel.",
      "country": "US",
      "emails": ["h***@harbor-goods.example"],
      "phone_numbers": ["***-***-**08"],
      "social_links": {},
      "technologies": ["Shopify", "Klaviyo"],
      "last_checked": "2026-11-18"
    }
  ],
  "next_offset": 3,
  "sample": {
    "is_sample": true,
    "rows_in_this_response": 3,
    "free_rows_left_for_key": 0,
    "message": "These 3 rows are a free sample with masked contact details. Add credit to unlock the full, unmasked list.",
    "next_step": {
      "who": "A person",
      "do": "Add credit at the top-up link.",
      "top_up_url": "https://unstuckapi.com/top-up",
      "top_up_amount_usd": 5,
      "then": "Reuse the same API key and repeat the call for full results."
    }
  },
  "charged_usd": 0,
  "balance_usd": 0
}
```

### Find a work email, then verify it

> Find Jane Smith's work email at acme.example, then check that it is deliverable.

Example `email_find` result (paid only if the address is confirmed):

```json
{
  "domain": "acme.example",
  "best_match": "j***@acme.example",
  "confidence": 0.92,
  "verified": true,
  "note": "Confirmed deliverable.",
  "charged_usd": 0.10,
  "balance_usd": 4.90
}
```

Charged $0.10 for this call. Balance: $4.90.

Example `email_verify` result:

```json
{
  "email": "j***@acme.example",
  "status": "deliverable",
  "reason": "mailbox_exists",
  "flags": {
    "disposable": false,
    "role": false,
    "catch_all": false,
    "free_provider": false
  },
  "charged_usd": 0.02,
  "balance_usd": 4.88
}
```

### Find local businesses

> Find plumbers in Houston, TX on Google Maps and read the reviews of the top three.

Example `business_listings` result:

```json
{
  "query": "plumbers",
  "location": "Houston, TX",
  "results": [
    {
      "name": "Harbor Street Plumbing",
      "address": "1200 Harbor St, Houston, TX",
      "phone": "(713) 555-0142",
      "website": "https://harborstreetplumbing.example",
      "rating": 4.7,
      "review_count": 186,
      "place_id": "ChIJexample0001"
    }
  ],
  "charged_usd": 0.03,
  "balance_usd": 4.85
}
```

### Check a domain (free to try)

> Is mycoolstartup.com available to register?

Example `domain_check` result:

```json
{
  "domain": "mycoolstartup.com",
  "available": false,
  "note": "The domain is registered.",
  "source": "rdap",
  "charged_usd": 0,
  "balance_usd": 0
}
```

Other useful prompts:

- "Find 10 owners of construction companies in Texas with verified work emails. Quote it first." (`find_leads` with `dry_run: true`)
- "What is example.com built with, and what contact details are on the site?" (`tech_stack`)
- "Show Apple's latest 10-K filing and recent insider trades." (`company_filings`, `insider_trades`)

## Links

- [Unstuck](https://unstuckapi.com)
- [Connect your agent](https://unstuckapi.com/docs)
- [Pricing](https://unstuckapi.com/pricing)
- [Email finder MCP](https://unstuckapi.com/email-finder-mcp)
- [A pay-per-call alternative to a monthly email-data subscription](https://unstuckapi.com/hunter-alternative)
- [Lead generation MCP for Claude](https://unstuckapi.com/lead-generation-mcp-for-claude)
- [Glama listing](https://glama.ai/mcp/connectors/com.unstuckapi/unstuck)
- Official MCP Registry: [`com.unstuckapi/unstuck`](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.unstuckapi%2Funstuck) (v1.0.2)

Support: [support@unstuckapi.com](mailto:support@unstuckapi.com). Built by Brian in Texas.

Results come from public sources and data providers and can be incomplete or out of date. Check anything important before you rely on it. A found or verified address is not permission to contact someone. See the [terms](https://unstuckapi.com/terms) and [privacy policy](https://unstuckapi.com/privacy).
