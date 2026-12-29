# KR B2B DATA — South Korea Real-Time B2B, Trade & Logistics MCP Servers (Apify)
Glama MCP Connector: [https://glama.ai/mcp/connectors/io.github.jhkmailx-glitch/kr-b2b-data-mcp](https://glama.ai/mcp/connectors/io.github.jhkmailx-glitch/kr-b2b-data-mcp)
Official Model Context Protocol (MCP) tools, Pay-Per-Event APIs, and **free n8n workflow templates** for **South Korea supply chain, supplier KYB, K-Beauty 9-region regulatory compliance, maritime port VTS, live Incheon Airport (ICN) air cargo & passenger flights, and KICOX industrial factory registry** — powered by official Korean government open data (`data.go.kr`, 100% commercial use allowed) and hosted on Apify Cloud.

## Live Directory Listings

- **Official MCP Registry:** `io.github.jhkmailx-glitch/kr-b2b-data-mcp` (`v1.0.0`)
- **Glama MCP Directory:** [KR B2B DATA — South Korea B2B & Logistics MCP](https://glama.ai/mcp/connectors/io.github.jhkmailx-glitch/kr-b2b-data-mcp) (browse tools, check quality score, and test online)
- **Apify Store Profile:** [KR B2B DATA on Apify](https://apify.com/kr_b2b_data)

## Available Paid MCP / API Actors (5 Production Tools)

| # | Actor Name | Official Data Source (`data.go.kr`) | Pricing (Pay-Per-Event) | Apify Store |
|---|---|---|---|---|
| 1 | **Korea Supplier KYB & K-Beauty 9-Region Export Compliance** | NTS Business Verification (`15081808`) + MFDS Cosmetics Regulation (`15111773`) | From `$3.50`–`$5.00` / 1,000 records | [Open on Apify](https://apify.com/kr_b2b_data/korea-supplier-kyb-k-beauty-9-region-export-compliance) |
| 2 | **Korea Port Vessel Traffic & Busan/Incheon Live VTS API** | Ministry of Oceans & Fisheries Live VTS (`15006354`, 17 Korean trade ports) | From `$2.10`–`$3.00` / 1,000 records | [Open on Apify](https://apify.com/kr_b2b_data/korea-port-vessel-traffic-busan-incheon-live-vts-api) |
| 3 | **Incheon Airport (ICN) Live Air Cargo Flights API** | Incheon International Airport Live Cargo Flights (`15113461`, D-3 to D+6) | From `$2.10`–`$3.00` / 1,000 records | [Open on Apify](https://apify.com/kr_b2b_data/incheon-airport-icn-live-air-cargo-flights-api) |
| 4 | **Korea Factory & Manufacturer Registry API (KICOX FactoryOn)** | Korea Industrial Complex Corp FactoryOn (`15087611`) | From `$2.10`–`$3.00` / 1,000 records | [Open on Apify](https://apify.com/kr_b2b_data/korea-factory-manufacturer-registry-api-kicox-factoryon) |
| 5 | **Incheon Airport (ICN) Live Passenger Flights API** | Incheon International Airport Live Passenger Flights (`15112968`, D-3 to D+6) | From `$2.10`–`$3.00` / 1,000 records | [Open on Apify](https://apify.com/kr_b2b_data/incheon-airport-icn-live-passenger-flights-api) |

## Free n8n Workflow Templates (1-Click Import)

Import these ready-to-run JSON templates directly into **n8n** (`Workflows` → `Import from File` or `Import from URL`) and set your `APIFY_API_TOKEN` environment variable:

| Template | Use Case | File |
|---|---|---|
| **ICN Live Air Cargo Delay Alert** | Polls Incheon Airport (ICN) live air cargo flights every 2 hours and posts delay/cancellation alerts to Slack, Teams, or Discord | [`n8n-icn-air-cargo-delay-alert.json`](./n8n-icn-air-cargo-delay-alert.json) |
| **Korea Supplier KYB & K-Beauty Compliance** | Verifies South Korean supplier business registration (NTS) and screens cosmetic ingredients across 9 export regions (MFDS) | [`n8n-kbeauty-supplier-kyb-compliance.json`](./n8n-kbeauty-supplier-kyb-compliance.json) |

## Quick Connect via Apify MCP Server

Connect all 5 South Korea B2B data Actors to **Claude, ChatGPT, Cursor, VS Code, or any Streamable HTTP MCP client** via Apify's hosted MCP server (`https://mcp.apify.com`).

### 1. Remote Streamable HTTP (OAuth — Recommended, No API Token Required)

```json
{
  "mcpServers": {
    "kr-b2b-data": {
      "type": "http",
      "url": "https://mcp.apify.com?tools=kr_b2b_data/korea-supplier-kyb-k-beauty-9-region-export-compliance,kr_b2b_data/korea-port-vessel-traffic-busan-incheon-live-vts-api,kr_b2b_data/incheon-airport-icn-live-air-cargo-flights-api,kr_b2b_data/korea-factory-manufacturer-registry-api-kicox-factoryon,kr_b2b_data/incheon-airport-icn-live-passenger-flights-api"
    }
  }
}
```

### 2. Remote Streamable HTTP (With Apify API Token)

```json
{
  "mcpServers": {
    "kr-b2b-data": {
      "type": "http",
      "url": "https://mcp.apify.com?tools=kr_b2b_data/korea-supplier-kyb-k-beauty-9-region-export-compliance,kr_b2b_data/korea-port-vessel-traffic-busan-incheon-live-vts-api,kr_b2b_data/incheon-airport-icn-live-air-cargo-flights-api,kr_b2b_data/korea-factory-manufacturer-registry-api-kicox-factoryon,kr_b2b_data/incheon-airport-icn-live-passenger-flights-api",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### 3. Claude Code (1-Line CLI)

```bash
claude mcp add kr-b2b-data "https://mcp.apify.com?tools=kr_b2b_data/korea-supplier-kyb-k-beauty-9-region-export-compliance,kr_b2b_data/korea-port-vessel-traffic-busan-incheon-live-vts-api,kr_b2b_data/incheon-airport-icn-live-air-cargo-flights-api,kr_b2b_data/korea-factory-manufacturer-registry-api-kicox-factoryon,kr_b2b_data/incheon-airport-icn-live-passenger-flights-api" -t http
```

### 4. Local stdio (`npx`, Node.js 22+)

```json
{
  "mcpServers": {
    "kr-b2b-data": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--tools",
        "kr_b2b_data/korea-supplier-kyb-k-beauty-9-region-export-compliance,kr_b2b_data/korea-port-vessel-traffic-busan-incheon-live-vts-api,kr_b2b_data/incheon-airport-icn-live-air-cargo-flights-api,kr_b2b_data/korea-factory-manufacturer-registry-api-kicox-factoryon,kr_b2b_data/incheon-airport-icn-live-passenger-flights-api"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

## Real-World Automation & AI Agent Use Cases

- **Global Freight Forwarders & Supply Chain Ops:** Automate real-time Incheon Airport (ICN) cargo flight tracking and live vessel traffic (VTS) monitoring across Busan, Incheon, and 17 South Korean trade ports in n8n, Make, or scheduled workflows.
- **K-Beauty Importers & Regulatory Teams:** Verify South Korean supplier business registration status (NTS KYB) and screen cosmetic ingredients against 9 export-region compliance rules (MFDS).
- **OEM / ODM Sourcing & B2B Lead Generation:** Search verified South Korean manufacturing facilities and industrial complex factories through KICOX FactoryOn.
- **Travel & Aviation Systems:** Query live Incheon Airport (ICN) passenger arrivals and departures across a D-3 to D+6 rolling window.

## Commercial Licensing & Data Reliability

- Every Actor is backed by official South Korean government open data APIs (`data.go.kr`) verified for **unrestricted commercial use**.
- Hosted on Apify Cloud with structured JSON Input, Output, and Dataset schemas so AI agents and automation pipelines receive clean, typed records.
