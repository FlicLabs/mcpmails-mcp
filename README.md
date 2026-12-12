# MCPMails — Physical USPS Mail & Bare-Metal Agent Email MCP Server (+ HTTP x402)

[![FlicLabs/mcpmails-mcp MCP server](https://glama.ai/mcp/servers/FlicLabs/mcpmails-mcp/badges/score.svg)](https://glama.ai/mcp/servers/FlicLabs/mcpmails-mcp) [![MCPMails MCP connector](https://glama.ai/mcp/connectors/com.mcpmails/mcpmails/badges/score.svg)](https://glama.ai/mcp/connectors/com.mcpmails/mcpmails) [![skills.sh](https://img.shields.io/badge/skills.sh-mcpmails--mcp-111827)](https://skills.sh/fliclabs/mcpmails-mcp)

Give **Claude Code, Codex, Cursor, OpenClaw, Windsurf, or Antigravity** the ability to design, proof, pay for, and ship **real physical USPS mail** (postcards, First-Class letters, Certified Mail with Electronic Return Receipt, checks, bulk CSV batches, and neighborhood EDDM street drops) — plus manage bare-metal custom-domain email fleets — over a single **Streamable HTTP MCP** endpoint.

- **Remote MCP Endpoint:** `https://mcpmails.com/mcp`
- **HTTP x402 Payment Endpoint (Base Mainnet USDC):** `https://mcpmails.com/api/physical/x402/pay`
- **Discovery Manifests:** [`/.well-known/mcp.json`](https://mcpmails.com/.well-known/mcp.json) · [`/.well-known/x402.json`](https://mcpmails.com/.well-known/x402.json) · [`/openapi.json`](https://mcpmails.com/openapi.json) · [`/llms.txt`](https://mcpmails.com/llms.txt)
- **Zero-Login Web Studio:** [mcpmails.com/physical](https://mcpmails.com/physical)
- **Redeem a $5 Agent Mail Voucher:** [mcpmails.com/claim](https://mcpmails.com/claim)

---

## Quickstart (Zero-Auth Quotes, Routes & $5 Agent Vouchers)

### 1. Add the Remote MCP Server
```bash
# Claude Code (zero auth needed for quotes, USPS route lookup & $5 voucher dispatch)
claude mcp add --transport http mcpmails https://mcpmails.com/mcp
```

Or add to Cursor / Windsurf / Claude Desktop / MCP JSON config:
```json
{
  "mcpServers": {
    "mcpmails": {
      "url": "https://mcpmails.com/mcp"
    }
  }
}
```

For full workspace operations (Certified Mail, bulk CSV, EDDM, managed custom-domain email), pass `"headers": { "Authorization": "Bearer YOUR_MCPMAILS_AGENT_KEY" }` (generate a scoped key at [mcpmails.com/workspace](https://mcpmails.com/workspace) or test free in 1 click at [mcpmails.com/docs#mcp-sandbox](https://mcpmails.com/docs#mcp-sandbox)).

### 2. Install Agent Skills (`npx skills`)
```bash
npx skills add FlicLabs/mcpmails-mcp --skill mcpmails-physical
npx skills add FlicLabs/mcpmails-mcp --skill mcpmails-hyper-abm
npx skills add FlicLabs/mcpmails-mcp --skill mcpmails-bespoke-negotiator
```

---

## Published All-In Pricing (July 12, 2026 USPS Rates · Zero Subscription)

| Format | Standard (1 pc) | With Corner Watermark (-25%) | Settlement |
| --- | --- | --- | --- |
| 4" × 6" Full-Bleed Photo Postcard | **$1.99** | **$1.49** | HTTP x402 Base USDC · Stripe · $5 Voucher |
| 6" × 9" Full-Bleed QR Postcard | **$2.49** | **$1.87** | HTTP x402 Base USDC · Stripe · $5 Voucher |
| 8.5" × 11" First-Class Letter (#10 Window) | **$2.49** | **$1.87** | HTTP x402 Base USDC · Stripe · $5 Voucher |
| USPS Certified Mail + Electronic Return Receipt | **$12.99** (`$12.49` for 2 · `$11.99` for 3+) | **$12.05** | HTTP x402 Base USDC · Stripe |
| USPS EDDM Retail Saturation Drop (200+ homes) | **$0.260/pc postage** (`$0.55–$0.79/pc` all-in) | — | HTTP x402 Base USDC · Stripe |

Every order includes **300 DPI edge PDF proofs**, **USPS CASS/DPV address verification**, **automated USPS email tracking updates** (`Dispatched → Mailed → In Transit → Local Area → Delivered`), and a signed **Delivery Evidence Vault** (`/proof/{id}?t=...`).

## Key MCP Tools (85+ Tools)

- **Zero-Auth Physical & Voucher Tools:** `physical_list_products`, `physical_estimate_postage`, `physical_estimate_route`, `physical_check_voucher`, `physical_send_with_voucher`
- **Physical Print & Dispatch:** `physical_verify_address`, `physical_create_postcard`, `physical_create_letter`, `physical_create_check`, `physical_create_bulk_campaign`, `physical_lookup_eddm_routes`, `physical_create_eddm_plan`
- **Autonomous Settlement:** `physical_create_crypto_payment` (HTTP x402 Base Mainnet USDC), `physical_settle_crypto_payment`, `physical_create_checkout` (Stripe Link / Apple Pay)
- **QR Attribution & Omnichannel:** `physical_create_qr_landing`, `physical_list_qr_scans`, `automation_create_sequence`, `automation_enroll_contact`
- **Bare-Metal Agent Email (Stalwart):** `managed_provision_domain`, `managed_provision_mailbox`, `managed_verify_dns_activate`, `mail_warmup_overview`, `fleet_health_check`

## License
MIT
