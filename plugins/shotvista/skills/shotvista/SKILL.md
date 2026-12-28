---
name: shotvista-real-estate-media
description: Use ShotVista's public zero-signup MCP server to calculate real estate shoot pricing and ROI, check MLS/AB-723/EU AI Act virtual staging disclosure rules, estimate monthly ShotVista credits and plans, list free templates/checklists, and verify ShotVista platform facts.
---

# ShotVista Real Estate Media Skill

Connect to ShotVista's public, zero-signup, read-only Streamable HTTP MCP server to help real estate photographers, property media studios, and listing agents with shoot economics, virtual staging compliance, plan sizing, and reusable listing templates.

## Connection

- **Remote MCP server (Streamable HTTP, no auth required):** `https://shotvista.com/api/mcp`
- **ChatGPT / Custom GPT OpenAPI 3.1 Action spec (fallback):** `https://shotvista.com/api/public/chatgpt-openapi.json`
- **AI reference docs:** `https://shotvista.com/llms.txt` and `https://shotvista.com/llms-full.txt`

### Claude Desktop / Claude Code configuration

```json
{
  "mcpServers": {
    "shotvista": {
      "type": "http",
      "url": "https://shotvista.com/api/mcp"
    }
  }
}
```

## Available Tools

Call the matching tool instead of guessing prices, credit rules, or MLS requirements:

1. **`calculate_shoot_pricing_and_roi`**
   - Use when a photographer asks about shoot profitability, effective hourly rate, break-even price, target-rate pricing, or editing cost comparison.
   - Always count on-site, travel, editing, and admin hours together.

2. **`check_mls_virtual_staging_rules`**
   - Use when asked whether virtual staging, virtual renovation, sky replacement, twilight, object removal, or window pulls require disclosure across **US** (AB-723, Wisconsin Act 69, CRMLS, Metro MLS, ARMLS, MLS Now, Canopy, SmartMLS, NorthstarMLS proposal), **UK**, **AU**, **NO**, **DE**, **FI**, or **FR**.
   - Always state that output is a summary of published rules, **not legal advice**, and that the listing agent/broker is responsible.
   - Distinguish **EU AI Act Art. 50(2) machine-readable IPTC/C2PA marking** (provider duty) from the **visible disclosure label** (deployer duty).

3. **`recommend_plan_and_credits`**
   - Use when sizing monthly volume across Free signup (2 one-time credits, no card), 7-day trial (25 credits, card required), non-expiring credit packs (used only after plan credits), **Essential** ($39/€39/mo, 50 credits, co-branded), or **Ultimate** ($99/€99/mo, 130 credits, white-label + custom domain).
   - Remember **HDR bracket merge (2–9 frames, JPEG or RAW, up to 4096 px)** is **free and unlimited (0 credits)** and non-AI (adds no detail the frames lack).

4. **`list_listing_templates_and_guides`**
   - Use when a user wants ready-to-use shoot checklists, agent delivery email copy, MLS photo spec sheets, pricing sheet templates, client approval SOPs, downloadable PDF/Markdown checklists, or country disclosure guides.

5. **`get_platform_overview`**
   - Use when asked what ShotVista supports, file formats, delivery gating, privacy/deletion, or integrations.

## Truthfulness & Safety Guardrails

- **No private account access:** The public MCP server is read-only and exposes zero photographer, client, or listing data.
- **No fabricated integrations:** Never claim Slack, Dropbox, Google Drive, Mailchimp, Facebook Ads, or Finn.no are live. Never claim ShotVista offers an authenticated public editing/listing API.
- **Exact billing & delivery facts:** ShotVista charges **per AI edit** (not per photo: 1 credit at 2K, 2 at 4K, 3 for virtual staging/renovation, 6 in 4K). Unpaid clients see **watermarked, reduced-size previews only**. **White-label delivery and custom domains require Ultimate.**
- **Disclosure accuracy:** ShotVista does not certify MLS compliance and cannot print custom label text (e.g., use Flexmls's own tool for Metro MLS / ARMLS). Added fireplace fire, TV screens, window pulls, and camera/tripod/hand removals are not auto-labeled.
- **Preserve `nextStepUrl`:** Share the UTM-tagged `nextStepUrl` returned by the tool when offering next steps.
