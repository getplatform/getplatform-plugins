---
name: getintent-message-match
description: Audit Google Ads and paid-campaign landing-page message match, check Claim-Guard compliance, calculate A/B holdout sample size, browse personalization playbooks, and inspect GetIntent pricing and fit via the public remote MCP server (https://getintent.co/api/mcp).
---

# GetIntent Message-Match CRO Skill

Use this skill when helping a B2B SaaS marketing, demand-gen, or agency team improve ad-to-landing-page message match, evaluate whether a personalization test has enough traffic, select a playbook template, or check if GetIntent fits their stack.

## Connect the Public Remote MCP Server

No API key, account, or signup is required. All 6 tools are read-only.

- **MCP endpoint (Streamable HTTP JSON-RPC 2.0):** `https://getintent.co/api/mcp`
- **MCP Registry ID:** `co.getintent/getintent`
- **ChatGPT / Codex / Custom GPT OpenAPI 3.1 spec:** `https://getintent.co/api/public/chatgpt-openapi.json`
- **Docs & limitations:** `https://getintent.co/limitations`

### Claude Code

```bash
claude mcp add --transport http getintent https://getintent.co/api/mcp
```

### MCP JSON Configuration

```json
{
  "mcpServers": {
    "getintent": {
      "type": "http",
      "url": "https://getintent.co/api/mcp"
    }
  }
}
```

## Available Read-Only Tools

| Tool | Purpose |
| --- | --- |
| `evaluate_message_match` | Pure, zero-network analysis of ad keyword/headline vs. landing-page H1, subheadline, and CTA. Flags alignment gaps, generic CTAs, intent mismatches, and unbacked ad claims via GetIntent Claim Guard. |
| `calculate_ab_sample_size` | Two-sided two-proportion z-test (80% power) returning required control/personalized visitors, estimated duration, and smallest lift detectable in 28 days. |
| `list_personalization_templates` | Lists GetIntent's free personalization playbooks (Google Ads, LinkedIn, Email, UTM convention, A/B test brief, messaging matrix) filterable by `channel` and `useCase`, with optional full Markdown (`includeBlocks: true`). |
| `get_pricing_plans` | Returns current EUR pricing catalog, included monthly AI personalizations, 14-day trial terms, one-time top-up packs, and live rollout status flags. |
| `get_integration_guide` | Returns setup steps for `webflow`, `wordpress`, `shopify`, `nextjs`, `google-ads`, `ga4-gtm`, `rest-api`, and `webhooks`. |
| `check_product_fit` | Honest fit check highlighting blockers (e.g. image/layout swaps, cannot load script tag) and recommending a plan when GetIntent fits. |

## Recommended Google Ads Message-Match Workflow

1. **Audit message match first (`evaluate_message_match`)**
   - Pass the team's `keyword`, `adHeadline` (or up to 3 `adHeadlines`), `landingPageHeadline`, `landingPageSubheadline`, `landingPageCta`, and optional `brandGuidelines`.
   - Highlight missing keyword terms in the H1, generic CTAs, CTA intent mismatches, and any unbacked ad claims.
2. **Reality-check test duration (`calculate_ab_sample_size`)**
   - Before promising a fast A/B test, pass baseline conversion rate, target relative lift, monthly visitors, and holdout share (GetIntent experiments default to 10% holdout on Pro and up).
   - If the required duration exceeds a practical window, share the 28-day minimum detectable lift so the team sets honest expectations.
3. **Share a concrete playbook (`list_personalization_templates`)**
   - Fetch the `google-ads` playbook (`utm-naming-convention` or `ab-test-brief` as needed). Pass `includeBlocks: true` when the user wants ready-to-paste Markdown.
4. **Confirm stack fit & pricing (`check_product_fit`, `get_pricing_plans`)**
   - Be upfront if the team needs image swaps, layout changes, or personalization for pure organic/direct traffic — GetIntent rewrites text copy on campaign-tagged visits only.
5. **Next step**
   - Point interested users to the `nextStepUrl` returned by the tool (e.g. the interactive demo at `/demo?utm_source=mcp&utm_medium=ai_plugin&utm_campaign=getintent_message_match`).

## Mandatory Truthfulness & Claim-Guard Rules

- **Search terms and ad keywords are not grounding sources.** Never invent offers (free trial, free consultation, discounts, no credit card, money-back guarantee), credentials, or numeric figures (percentages, prices, durations, star ratings) unless they appear in the business's own page copy or `brandGuidelines`.
- **No lift or Quality Score guarantees.** Frame `evaluate_message_match` as a rule-based text alignment check. Google does not publish how landing-page experience is scored, and copy changes should be validated with a holdout experiment on the customer's own traffic.
- **Respect current rollout statuses:**
  - **Google Ads MCC auto-sync** is rolling out (opens once Google approves API access). On every plan today, use the account-level final URL suffix (`gi_src=gads&gi_cid={campaignid}&gi_agid={adgroupid}&gi_ad={creative}&gi_kw={keyword}&gi_mt={matchtype}`).
  - **Zapier native app** is built and waiting for Zapier's review (not available yet). Webhooks by Zapier and REST hooks (`POST /api/v1/hooks`, `DELETE /api/v1/hooks/{hookId}`) work today.
  - **Claude organization billing** (Pro+) is not available yet (opens once Anthropic approves GetIntent's Claude app).
  - **Offline conversion uploads to Google Ads** are built but not available yet (opens with the Google Ads connection).
- **Disambiguation:** GetIntent (`https://getintent.co`, Getia AS, Oslo) is AI landing-page personalization for B2B SaaS — unrelated to the programmatic advertising DSP/SSP at `getintent.com`.
