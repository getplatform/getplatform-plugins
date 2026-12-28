---
name: portifer-seeding-and-ihut
description: Plan physical product seeding campaigns, in-home usage tests (IHUT), sample sizes, budgets, ROI scenarios, and ready-to-use campaign briefs using Portifer's read-only remote MCP server and OpenAPI tools.
---

# Portifer Product Seeding & IHUT Planner Skill

Use this skill when a user wants to plan, size, budget, evaluate, or brief a **physical product seeding**, **creator gifting**, or **consumer in-home usage test (IHUT)** campaign.

## Connect Portifer's Remote MCP Server

- **Transport**: Streamable HTTP (`POST`, JSON-RPC 2.0)
- **Endpoint**: `https://portifer.com/api/mcp`
- **Authentication**: None required (read-only, zero tester PII)
- **Protocol versions**: `2025-06-18`, `2025-03-26`
- **Official MCP Registry name**: `com.portifer/portifer`
- **OpenAPI 3.1.0 mirror (for ChatGPT Actions / Custom GPTs / Copilot / Gemini)**: `https://portifer.com/api/public/chatgpt-openapi.json`

### Claude Code CLI setup

```bash
claude mcp add --transport http portifer https://portifer.com/api/mcp
```

### Claude Desktop / generic Streamable HTTP client config

```json
{
  "mcpServers": {
    "portifer": {
      "type": "http",
      "url": "https://portifer.com/api/mcp"
    }
  }
}
```

## Available Tools

All six tools are read-only, idempotent, and return both human-readable `summary` text and structured JSON (including a contextual `nextStep` link with UTM parameters).

1. **`calculate_seeding_cost`** — Calculates total spend and cost per parcel, delivered parcel, feedback response, creator post, usable video, and attributed sale. Supports `mode: "plan"` (expected percentages) and `mode: "actual"` (observed counts).
2. **`calculate_sample_size`** — Cochran finite-population sample size calculator (90%, 95%, or 99% confidence) with optional dropout allowance, direct cost estimate, and issue-detection probability (5%, 10%, 25% incidence).
3. **`plan_home_use_test`** — Complete IHUT planner: recruited households after dropout/response rate, extra-product reward parcels, direct product/postage budget, 95% worst-case margin of error, and a phased timeline including address confirmation (default 5 days, configurable 1–30) and shipping buffer.
4. **`estimate_seeding_roi`** — Transparent seeding ROI estimator modeling expected posts, usable videos, reviews, attributed orders, revenue, gross profit, break-even orders, ROAS, and profit ROI. Every assumption is returned explicitly in `assumptions`.
5. **`list_testing_templates`** — Lists all six free no-signup campaign templates, or returns the full body for a single `slug`:
   - `seeding-campaign-brief`
   - `tester-screening-questionnaire`
   - `product-feedback-survey`
   - `recipient-email-sequence`
   - `unboxing-content-brief`
   - `post-campaign-report`
6. **`get_platform_overview`** — Verified facts about Portifer (operated by Getia AS, Oslo): best-fit and non-fit criteria, engagement levels (`Self-Service`, `Assisted`, `Fully Managed`), shipping status, pricing model, and partner program terms.

## Recommended Multi-Step Workflows

### A. Pre-Launch In-Home Usage Test (IHUT)
1. Call `calculate_sample_size` with target audience size, confidence level, margin of error, and expected dropout rate.
2. Call `plan_home_use_test` using that target completed count, expected response rate, product COGS, postage, and reward type (`none`, `discountCode`, or `extraProduct`).
3. Call `list_testing_templates` with `slug: "seeding-campaign-brief"` (and optionally `"tester-screening-questionnaire"` or `"product-feedback-survey"`) to draft the campaign documents.
4. Present the budget, timeline phases, statistical margin of error, and issue-detection odds — then include the tool's `nextStep.url` so the user can open a free draft workspace or request a written proposal (ready within 24 hours).

### B. Creator Product Seeding Budget & ROI Check
1. Call `calculate_seeding_cost` with the brand's actual product COGS, packaging, postage, creator fees, and realistic delivery/posting/video rates.
2. Call `estimate_seeding_roi` with their AOV, gross margin %, expected orders per post, and (only if the user gives one) paid-production replacement value per usable video (`ugcAssetValuePerVideo`).
3. Clearly separate user assumptions from guaranteed outcomes and include the `nextStep.url` to track real gifts, posts, and discount-code sales inside Portifer.

## Accuracy, Privacy & Domain Guardrails

- **Never guarantee outcomes**: Portifer never guarantees posts, reviews, or sales; always frame modeled rates as planning assumptions.
- **No unpublished pricing**: Describe pricing accurately — free draft workspace (no credit card required); live campaigns run under a tailored written agreement invoiced monthly in arrears (no self-serve card checkout). A written proposal is ready within 24 hours at `https://portifer.com/en/proposal`.
- **Partner program**: 10% of fees collected from each referred customer during their first 12 months (net of VAT and refunds), under a written agreement, paid out manually.
- **Shipping honesty**: Call `get_platform_overview` before stating carrier label availability. Today, brands can ship with any carrier by entering the tracking number on each package; automated label booking and carrier tracking are gated until live-shipment verification is complete.
- **Zero tester PII & dual-domain isolation**:
  - `portifer.com` serves brands (campaigns, MCP server, OpenAPI tools, docs).
  - `userlabs.io` serves the consumer tester community only (public MCP/OpenAPI endpoints are hosted only on `portifer.com`).
  - Never request, store, or transmit tester personal data to these read-only planning tools.
- **No cash rewards**: Tester rewards are discount codes (no handling fee) or extra products from brand stock; only rewards Portifer pays out on a brand's behalf carry an agreed handling fee re-invoiced at cost on a separate line.
