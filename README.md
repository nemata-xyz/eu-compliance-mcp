# EU Compliance MCP Server: VAT, e-invoices, EUDR, battery passports, official journals

<!-- mcp-name: io.github.nemata-xyz/eu-compliance -->

**One MCP server that gives your AI agent five EU compliance checks**, built on official public sources. Connect it once to Claude, Cursor, ChatGPT, n8n or your own agent, and the agent can check a supplier's VAT number, validate an e-invoice, prepare EUDR plot data or watch the BOE and the EU Official Journal, in the middle of a conversation or a workflow.

- **Always on (Standby mode):** answers in seconds, no Actor run to start for each call.
- **Pay per tool call.** No subscription. Format errors in VAT numbers are free.
- **Privacy-first:** no personal data is returned. VAT checks never return the registered name or address.
- Each tool is also available as a standalone Actor for bulk jobs (see below).

## Tools

| Tool | What it does | Source |
|---|---|---|
| `validate_eu_vat` | Is this EU VAT number valid and active for intra-EU trade? Optionally, does it match the company name you expect? | VIES (European Commission) |
| `validate_e_invoice` | Validate a UBL, CII or Factur-X / ZUGFeRD invoice with the official EN 16931 rules, plus XRechnung rules when declared. Rule-by-rule errors and an invoice summary. | CEN EN 16931 and KoSIT XRechnung artefacts |
| `check_eudr_geolocation` | Check plot data before uploading a due diligence statement: GeoJSON structure, 6 decimals, valid polygons, self-intersections, plots over 4 ha given as points, area, plot inside the declared country. Can return corrected GeoJSON. | EU Deforestation Regulation (2023/1115) specifications |
| `check_battery_passport` | Readiness of battery passport data against the Annex XIII data points for EV, LMT and industrial batteries: missing, invalid and to-check items. | Battery Regulation (2023/1542) and the Commission's data-point guidance |
| `search_official_journals` | New publications in the Spanish BOE and the EU Official Journal (L and C series) that match your keywords, accent-insensitive. | BOE open data and EUR-Lex |

## Connect your agent

MCP endpoint (Streamable HTTP):

```
https://nemata--eu-compliance-mcp.apify.actor/mcp
```

Send your Apify API token as a bearer token. For example, in Claude Desktop, Cursor or any client that supports remote MCP servers:

```json
{
  "mcpServers": {
    "eu-compliance": {
      "url": "https://nemata--eu-compliance-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer <YOUR_APIFY_API_TOKEN>" }
    }
  }
}
```

**No Apify account?** Agents can pay per use through Apify with x402 (stablecoins) or Skyfire, and call the server with the temporary token they receive.

## Links

- Apify Store page, pricing and full documentation: https://apify.com/nemata/eu-compliance-mcp
- Standalone tools for bulk jobs: [EU VAT Number Validator](https://apify.com/nemata/eu-vat-number-validator), [E-Invoice Validator](https://apify.com/nemata/e-invoice-validator-en16931)
- Contact: hello@nemata.xyz

This repository holds the registry metadata (`server.json`). The server itself runs on Apify.
