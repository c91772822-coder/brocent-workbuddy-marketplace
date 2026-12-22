---
name: brocent-sales
description: Brocent Sales Copilot MCP skill for querying deals, sales inbox, customer profiles, vendor pricing, RFVCs, quotes, mail previews, SharePoint files, and signing workflows via the brocent-sales MCP server.
---

# Brocent Sales Copilot

Use the `brocent-sales` MCP server (`https://fin.centoffer.com/sales-mcp`) whenever the user asks about sales deals, P0 inbox items, customer onboarding, pricing evidence, RFVCs, quotes, email drafts/previews, SharePoint customer folders, or signing envelopes.

## Common Workflows
- Check actionable deals: call `sales_inbox`
- Inspect a specific deal or customer: call `deal_brief`
- Run FINOS queries or controlled writes (customers, deals, quotes, RFVC, projects, signing): call `finos_write`
- Check pricing benchmarks: call `deal_pricing_evidence`
- Preview customer email before sending: call `deal_stage_preview` (never send without explicit user approval and confirmation code)
- List all capabilities: call `sales_help`
