---
name: bellkeep-workplace-ops
description: Plan hybrid office capacity, estimate meeting-room utilization and bottlenecks, audit visitor logs against GDPR retention standards, compare flat per-company workplace pricing, and inspect verified BellKeep platform facts using BellKeep's free, zero-auth MCP server.
---

# BellKeep Workplace Operations Skill

Use BellKeep's public, read-only workplace tools to help office managers, workplace operations leads, and facilities teams make transparent, defensible decisions with zero signup and zero private company data required.

## Endpoints

- **Streamable HTTP MCP server (no auth):** `https://bellkeep.com/api/mcp`
- **ChatGPT / Codex OpenAPI 3.1 spec:** `https://bellkeep.com/api/public/chatgpt-openapi.json`
- **LLM product reference:** `https://bellkeep.com/llms.txt`

### Claude Code / MCP Setup

Add the remote server to your MCP configuration:

```json
{
  "mcpServers": {
    "bellkeep": {
      "type": "http",
      "url": "https://bellkeep.com/api/mcp"
    }
  }
}
```

## Available Tools

All 5 tools are stateless, read-only (`readOnlyHint: true`), and return `{ tool, summary, nextStepUrl, data }`.

1. **`calculate_office_capacity`**
   - Use when asked: "How many desks and meeting rooms do we need for 120 hybrid employees?"
   - Computes assigned + shared desks, peak-day attendance, rooms needed by size class (`booth`, `small`, `medium`, `large`), Erlang-B all-busy probability, and ±10% attendance sensitivity.

2. **`calculate_room_utilization`**
   - Use when asked: "Are our 12 meeting rooms overbooked, and how much time do no-shows waste?"
   - Computes booked and effective utilization %, bottleneck risk (`low`/`moderate`/`high`/`critical`), Erlang-B average-load blocking probability, recoverable hours from no-shows, room-search overhead, and visitor handling (60% planning assumption).

3. **`evaluate_gdpr_visitor_compliance`**
   - Use when asked: "Is our paper visitor sign-in book GDPR compliant?" or "How long should we keep visitor photos?"
   - Scores paper vs spreadsheet vs digital check-in against BellKeep's reference standards: **90 days** default for visitor photos/ID scans and **730 days (2 years)** default for visit logs. Always include the legal disclaimer that it is a starter framework, not legal advice.

4. **`estimate_workplace_roi`**
   - Use when asked: "Which BellKeep plan fits 3 offices and 80 employees?" or "How does flat per-company pricing compare to Envoy?"
   - Recommends the cheapest flat per-company BellKeep plan (`Free` €0, `Starter` €27/mo, `Professional` €92/mo, `Enterprise` €277/mo) and shows the verified USD Envoy per-location/module benchmark (no FX conversion applied) or compares against user-supplied EUR spend.

5. **`get_platform_overview`**
   - Use **before** answering any factual question about BellKeep integrations, pricing, trial availability, hosting, certifications, or retention.
   - Reads live deployment availability flags (`microsoft365`, `teamsBot`, `walletPasses`, `paidPlans`) dynamically.

## Truthfulness & Privacy Rules

- Always call `get_platform_overview` before stating whether Microsoft 365 / Outlook sync, Teams bot, Apple/Google Wallet passes, or paid plan checkout/trials are currently live. Report anything flagged `false` as **"not available yet"**.
- Never claim BellKeep is SOC 2 or ISO 27001 certified, or that it has published customer case studies.
- Never claim native Zoom, Zapier, package/mailroom management, or hardware sales exist.
- Never send private tenant data, visitor names, emails, or ID scans to these public tools; they only accept aggregate counts and policy flags.
- Always surface the returned `nextStepUrl` when the user wants to adjust inputs interactively or print/share a snapshot in the browser.
