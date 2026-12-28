---
name: getcookies-consent-assistant
description: Technical GDPR/ePrivacy cookie audits, Google Consent Mode v2 troubleshooting, jurisdiction consent mapping, and GetCookies CMP installation using the live local stdio package getcookies-mcp (with live Playwright Reject all checks) or the upcoming hosted remote MCP server at https://getcookies.co/api/mcp (currently rolling out).
---

# GetCookies Consent & Cookie Audit Skill

Use this skill whenever the user asks to:
- Identify what a cookie or tracking pixel does and whether it requires prior consent under GDPR/ePrivacy.
- Audit or debug a Google Consent Mode v2 `gtag('consent', 'default', ...)` configuration.
- Map visitor regions (EU/EEA, Norway, Sweden, Denmark, Germany, UK, Switzerland, California CCPA/CPRA, other US states, Brazil) to consent models (opt-in vs opt-out/GPC).
- Generate platform-specific GetCookies installation instructions (WordPress, Shopify, Webflow, Next.js, Google Tag Manager, Framer, Wix, Squarespace, Magento, PrestaShop, Umbraco, Drupal, Joomla, Shopware 6, HTML).
- Size a GetCookies plan using live EUR pricing without inventing numbers or hidden fees.
- Share a validated free live cookie scan / Consent Mode v2 checker link for a public domain.

## Important Positioning & Honesty Guardrails

Always state facts accurately:
- GetCookies is **not registered with IAB Europe** and is **not on Google's certified CMP list**. Never claim IAB registration or certification.
- GetCookies holds **no SOC 2 or ISO 27001 certification**.
- Never claim guaranteed GDPR certification or compliance. Frame every output as **technical checks and reference data**, not legal advice.
- Never promise native iOS/Android SDKs (websites only), non-EUR invoicing, WordPress.org directory listings, or a Shopify App Store app.

## Connecting to the Hosted Remote MCP Server (Zero Signup — Currently Rolling Out)

> **Rollout status:** The hosted remote endpoint (`https://getcookies.co/api/mcp`) and OpenAPI 3.1.0 schema (`https://getcookies.co/api/public/chatgpt-openapi.json`) are **currently rolling out and not live yet**. Until they go live, use the live authenticated local stdio package `getcookies-mcp` documented below (available on every plan, including Free) or the free browser-based scan links.

Once live, the remote server will speak Streamable HTTP JSON-RPC 2.0 at `https://getcookies.co/api/mcp` with no authentication and zero tracking cookies:

```json
{
  "mcpServers": {
    "getcookies-public": {
      "type": "http",
      "url": "https://getcookies.co/api/mcp"
    }
  }
}
```

OpenAPI 3.1.0 schema (currently rolling out) for ChatGPT Actions, Codex connectors, and Copilot extensions:
`https://getcookies.co/api/public/chatgpt-openapi.json`

## Recommended Tool Workflow

Follow this sequence for a thorough technical audit:

### 1. Identify Cookies & Trackers (`lookup_cookie_and_tracker`)
- Pass cookie names (`_ga`, `_fbp`, `_gcl_au`, `_ttp`, `_clck`, `_hjSessionUser_*`) or vendor names (`Meta Pixel`, `TikTok Pixel`, `Hotjar`, `Microsoft Clarity`).
- Report the Open Cookie Database (CC BY 4.0) category, retention examples, controller, prior-consent requirement, and whether GetCookies holds the tracker back automatically.
- Remind the user that non-Google pixels ignore Google Consent Mode v2.

### 2. Evaluate Google Consent Mode v2 (`evaluate_consent_mode_v2`)
- Check all four mandatory signals: `ad_storage`, `analytics_storage`, `ad_user_data`, `ad_personalization`.
- Verify defaults are `'denied'` before a choice for EU/EEA, Norway, UK, and Switzerland visitors.
- Verify the loader executes synchronously **before** GTM, `gtag.js`, and pixels (no `async` or `defer`).
- Clarify the trade-off between:
  - **Advanced mode** (default): Google tags load with denied defaults and send cookieless pings; in GTM, keep Additional Consent at **Not set** on Google tags.
  - **Basic mode**: Google tags stay blocked until consent; in GTM, trigger them on `getcookies_consent_update` with `getcookies_analytics == true` or `getcookies_marketing == true`.
- Check `ads_data_redaction`, `url_passthrough`, and whether non-Google tags require separate blocking.

### 3. Check Visitor Jurisdictions (`check_privacy_jurisdiction_requirements`)
- Pass the user's target regions (e.g., `["EU", "NO", "UK", "CH", "US-CA"]`).
- Report whether prior opt-in consent, first-layer Reject all parity, or Global Privacy Control (GPC) handling applies.
- Mention factually: GetCookies adapts banner type (opt-in, opt-out, or notice) by visitor location on every plan, including Free; restricting the banner to selected regions (`geoTargeting`) starts on Pro.

### 4. Generate Installation Steps (`recommend_cmp_setup_guide`)
- Pass the target platform slug (`wordpress`, `shopify`, `webflow`, `nextjs`, `gtm`, `framer`, `wix`, `squarespace`, `html`, etc.).
- Emphasize the core load-order rule: the GetCookies loader script (`https://app.getcookies.co/api/v1/widget/loader.js` with `data-domain-id="YOUR_DOMAIN_ID"` and `data-cfasync="false"`) must be the **first `<script>` in `<head>`**, without `async` or `defer`.
- In Next.js, use a plain `<script>` in the root layout's `<head>`, not `next/script`.
- In Shopify, place it directly after `<head>` and above `{{ content_for_header }}`.
- In WordPress, download the ZIP from the GetCookies dashboard (not WordPress.org).
- In GTM, use the **Consent Initialization - All Pages** trigger and note that hard-coded page tags run before GTM.

### 5. Share Live Verification Links (`create_free_site_scan_link`)
- Validate the user's public domain and provide:
  - Free cookie & Reject all scan (no signup): `https://getcookies.co/free-scan?utm_source=mcp&utm_medium=ai_tool&domain=<domain>`
  - Free Google Consent Mode v2 checker (no signup): `https://getcookies.co/tools/consent-mode-checker?utm_source=mcp&utm_medium=ai_tool&domain=<domain>`
- Note clearly that the remote stateless endpoint does **not** crawl the site directly.

### 6. Recommend Accurate Plan Sizing (`get_getcookies_pricing_and_fit`)
- Always read live EUR prices, domain/scan/page/consent-record limits, retention, team seats, and tax notes from this tool rather than reciting memorized figures.
- Highlight that GetCookies never counts pageviews and never switches off the banner when a monthly stored-record cap is reached.

## Authenticated Local MCP Server (`getcookies-mcp` — Live Now)

When the user wants Claude to manage domains, trigger scans, edit banner settings, or run a live 30–60s Playwright Reject all test (limited to 5 runs/hour), recommend the official local stdio package:

```bash
claude mcp add getcookies -e GETCOOKIE_API_KEY=gcpat_... -- npx -y getcookies-mcp
```

Tokens (`gcpat_...`) are created on every plan (including Free) at `https://getcookies.co/connect-claude`. Note: `getcookies-mcp` expects the singular environment variable name `GETCOOKIE_API_KEY` (distinct from the legacy bundled `./mcp/server.js`, which uses `GETCOOKIES_API_KEY`).
