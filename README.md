# TrustFirm MCP server

**Find companies to prospect in Europe, today in France and the United Kingdom, with the business contact details they publish, and follow your prospects towards the meeting.**

TrustFirm is a B2B prospecting tool that starts from companies that were just created or just changed (new company, move, new branch, public contract won). This repository documents its hosted [Model Context Protocol](https://modelcontextprotocol.io) server, so you can use TrustFirm from Claude, Claude Code or any MCP client that supports remote servers with OAuth. There is nothing to install: the server is remote.

![A chat where the assistant quotes a search for free, then adds ten companies to the prospect list](assets/ask-in-a-chat.png)

| | |
|---|---|
| Server (with account, OAuth 2.0) | `https://mcp.trustfirm.io/account` |
| Server (free preview, no account) | `https://mcp.trustfirm.io` |
| Server for ChatGPT (with account, OAuth 2.0) | `https://mcp.trustfirm.io/chatgpt` |
| Official MCP registry name | `io.trustfirm/trustfirm` |
| Website | https://trustfirm.io |
| Documentation | https://docs.trustfirm.io |
| Support | support@trustfirm.io |

## Connect

**Claude (web, desktop, mobile)**: Settings → Connectors → Add custom connector → paste `https://mcp.trustfirm.io/account`, then approve the access on the TrustFirm screen.

**Claude Code**

```bash
claude mcp add --transport http trustfirm https://mcp.trustfirm.io/account
```

**ChatGPT** (custom connector, developer mode): add a connector with the address `https://mcp.trustfirm.io/chatgpt`, then sign in to your TrustFirm account and approve the access. This address needs an existing TrustFirm account (free plan included).

**Other clients** (`mcp.json` or equivalent)

```json
{
  "mcpServers": {
    "trustfirm": { "url": "https://mcp.trustfirm.io/account" }
  }
}
```

No API key is pasted anywhere: you sign in to TrustFirm in your browser and approve the access. You can revoke it at any time in the application (API keys).

**Try it without an account**: point your client to `https://mcp.trustfirm.io` and ask for a preview of the companies created last month in a French department.

## What an answer looks like

The free preview (`preview_leads`, no account) for software companies created in Gironde in November 2026 starts like this. The counts are the real answer, translated here from French; company names are replaced.

```text
About 140 companies created in 2026-11 (department 33), 135 of them with no website detected.
- [Company name] (SIREN 000000000), BORDEAUX, activity 62.01Z
- [Company name] (SIREN 000000000), MERIGNAC, activity 62.10Y
- [Company name] (SIREN 000000000), PESSAC, activity 62.90Y
… 20 lines in all, always the same 20 for the same search

Full list, signals and export: https://trustfirm.io/app/
```

With an account, `quote` gives the total and the exact price for free, and nothing is charged before you say so.

## What you can ask

- "Find web agencies created in the last three months in Gironde that have an email address."
- "Which cleaning companies won a public contract this year in the Rhône department?"
- "How many companies were registered in Leeds since September in software? Show me ten with an email."
- "Add these five companies to my prospects and draft a first message for each."
- "What changed this week among my prospects?"

## Tools

| Tool | What it does |
|---|---|
| `preview_leads` | Free preview, no account: newly created companies in a French department |
| `quote` | Free count and exact price of a search, before anything is delivered |
| `find_leads` | Companies in France from a plain-language request (sector, area, size, age, signals) |
| `find_uk_leads` | Active UK companies by sector, postcode area and incorporation date |
| `export_leads` | CSV export of a whole search, under a credit ceiling you set |
| `search_company` | Look up a company by name, trade name, address or registration number |
| `get_company` | Company profile; with contacts, the details the company publishes |
| `get_company_events` | History of a French company's events (creation, move, activity change…) |
| `backtest_companies` | What monitoring would have reported for a list over a past period |
| `watch_company` | Put companies under watch and get new events by email |
| `reveal_contacts` | Buy the published contact details of a list of companies, under a ceiling |
| `enrich_companies` | Match your own list of companies and add what is known about them |
| `find_lookalikes` | Companies similar to your won customers |
| `verify_emails` | DNS check of email domains before sending |
| `list_prospects`, `add_prospects`, `update_prospect` | Your prospect list: statuses, notes, follow-up dates |
| `get_daily_list` | Today's list: follow-ups due, new signals, new companies from your searches |
| `get_prospect_signals` | What just changed among your prospects, as a reason to write |
| `log_call`, `log_returned_message` | Record the outcome of a call you made or an email that bounced |
| `get_prospecting_results` | What works: replies and meetings by template, signal, sector, channel |
| `list_projects`, `create_project` | Projects to keep several prospecting efforts apart |
| `get_sender_profile` | Your sender details and offer, for drafting messages |
| `push_to_crm` | Send prospects to your own HubSpot or Pipedrive |
| `get_balance`, `create_trial_key` | Credits left; create a trial account |

TrustFirm never sends a message for you: your assistant drafts, you send from your own mailbox.

## Pricing

Searching, counting and following prospects are free. One credit is charged once per company delivered with at least one contact detail (email, phone, website or social link). Free plan: 50 credits every month. Paid plans from €19 per month, or one-off packs. Details: https://trustfirm.io/en/tarifs/

TrustFirm is for professional use only.

## Data and privacy

Contact details are the ones companies publish themselves. Companies that object to prospecting are excluded from every output, and each message drafted with TrustFirm carries an opt-out link specific to its recipient. Privacy policy: https://trustfirm.io/en/confidentialite/ · About the crawler: https://trustfirm.io/en/bot/

## Also available

- REST API (OpenAPI 3.1): https://docs.trustfirm.io/openapi.yaml
- Monthly barometer of company creations in France: https://trustfirm.io/en/barometre/

## License

The contents of this repository (documentation and configuration examples) are released under the Apache License 2.0. The TrustFirm service itself is proprietary.
