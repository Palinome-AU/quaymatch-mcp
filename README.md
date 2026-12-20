# QuayMatch MCP Server — 4-Way Customs, Packing List & Bill of Lading Auditor

Official remote **Model Context Protocol (MCP)** server for **[QuayMatch](https://quaymatch.com)** by Palinome Pty Ltd (Melbourne, Australia).

Give AI agents (**Google Antigravity**, **Claude**, **Cursor**, **Windsurf**, **n8n**, **Make**) deterministic customs brokerage verification for Commercial Invoices, Packing Lists, and Ocean Bills of Lading (B/L) / Air Waybills (AWB)—outputting formula-safe **CargoWise One Inv Lines CSV**, **Universal Shipment XML**, **US CBP ACE / Descartes CSV**, **Excel**, **Xero**, and **Shopify Weighted-Average Cost (WAC)**.

- **Remote MCP Endpoint (Streamable HTTP / JSON-RPC 2.0):** `https://quaymatch.com/api/mcp`
- **Discovery Manifest:** `https://quaymatch.com/.well-known/mcp.json`
- **LLM Reference Docs:** `https://quaymatch.com/llms.txt`
- **Privacy Guarantee:** Zero-Storage RAM Wipe (`Buffer.fill(0)` on every PDF buffer before response returns; zero LLM training on client trade documents).
- **Pricing:** Free built-in sandbox samples (`sampleId`) and `validate_hs_code` / `calculate_landed_wac`; live PDF metering at **US$0.35/page** with **$0 monthly minimum** (API keys at [quaymatch.com/dashboard](https://quaymatch.com/dashboard)).

---

## Quick Connect

Add QuayMatch to your MCP client configuration (`mcp_config.json`, Claude Desktop, Cursor, or Antigravity):

```json
{
  "mcpServers": {
    "quaymatch": {
      "url": "https://quaymatch.com/api/mcp",
      "headers": {
        "Authorization": "Bearer ls_live_YOUR_API_KEY"
      }
    }
  }
}
```

> **Try immediately without an API key:** Discovery (`initialize`, `tools/list`), `validate_hs_code`, `calculate_landed_wac`, and `audit_trade_packet` with built-in `sampleId` packets work with zero authentication.

---

## Available MCP Tools

| Tool | Description | Auth Required |
| :--- | :--- | :--- |
| `audit_trade_packet` | Runs a zero-retention 4-way deterministic customs & arithmetic audit on a Commercial Invoice + Packing List PDF (`pdfBase64` + optional `packingListBase64`, or free `sampleId`), returning reconciled SKU lines, discrepancies, and CargoWise Inv Lines CSV / Universal Shipment XML. | Free for `sampleId`; Bearer key (`$0.35/pg`) for live PDFs |
| `validate_hs_code` | Validates 6-to-10-digit HS / HTS / AHECC customs tariff classification structure. | No |
| `calculate_landed_wac` | Computes Weighted-Average Cost (WAC) and gross-margin breach alerts after absorbing freight, customs duty, and late-arriving broker true-up charges. | No |

---

## Live Smoke Test (`curl`)

```bash
curl -sS -X POST https://quaymatch.com/api/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "audit_trade_packet",
      "arguments": {
        "sampleId": "apparel-discrepancy-audit",
        "allocationMethod": "weight"
      }
    }
  }'
```

---

## Links & Support

- **Web App & Free 3-Page Auditor:** https://quaymatch.com
- **Developers & Inbound Email Auto-Pilot:** https://quaymatch.com/developers
- **Supported Formats (30 Trade Workflows):** https://quaymatch.com/formats
- **Support:** support@quaymatch.com
