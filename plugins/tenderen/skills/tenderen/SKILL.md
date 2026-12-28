---
name: tenderen-procurement
description: Help European and Nordic suppliers discover public tenders, interpret CPV 2008 codes, evaluate contracting authorities, verify EU/Nordic procurement thresholds, and qualify bid/no-bid opportunities using Tenderen's MCP and OpenAPI tools.
---

# Tenderen Public Procurement Skill

Use this skill when a user asks to find public sector tenders, interpret CPV codes, evaluate a government or municipal buyer, check EU (2026–2027) or Nordic procurement thresholds/procedures/deadlines, or qualify a bid/no-bid opportunity in Norway, the Nordics, or Europe.

## Choosing the Right Endpoint

1. **No-signup public discovery** (zero auth, read-only — *currently rolling out; use `https://tenderen.com/api/mcp` with OAuth 2.1 for live access today*):
   - Remote MCP (Streamable HTTP, `POST`): `https://tenderen.com/api/mcp/public` *(rolling out)*
     - `search_public_tenders`
     - `lookup_cpv_codes`
     - `search_public_buyers`
     - `get_procurement_thresholds`
   - ChatGPT / Codex Actions OpenAPI 3.1.0: `https://tenderen.com/api/public/chatgpt-openapi.json` *(rolling out)*
     - `GET /api/public/tenders` (`searchPublicTenders`)
     - `GET /api/public/cpv/search` (`searchCpvCodes`)
     - `GET /api/public/cpv/{code}` (`getCpvCode`)
     - `GET /api/public/buyers` (`searchPublicBuyers`)
     - `GET /api/public/thresholds` (`getProcurementThresholds`)

2. **Full workspace connector** (OAuth 2.1, available on every Tenderen plan — Free, Alerts, Pro, Enterprise):
   - Remote MCP (Streamable HTTP, `POST`): `https://tenderen.com/api/mcp`
   - Start with `get_account_capabilities` to see active scopes and plan features.
   - Core tools: `search_tenders`, `get_tender`, `assess_tender_fit`, `list_pipeline`, `get_new_matches`, `search_market`, `get_buyer_profile`, `find_expiring_contracts`, `get_price_benchmark`, `track_tender`, `draft_bid`, `submit_bid`, `prepare_espd`, `chat_with_tender`, `search_company_library`, `manage_alerts`, `manage_collaborators`, `save_to_library`.
   - Respect read-only vs write vs irreversible actions (`submit_bid`, deletions, and member removals preview first and require confirmation).

## Recommended Workflow

### 1. Translate the supplier's offering into CPV 2008 codes

- Call `lookup_cpv_codes` (MCP) or `GET /api/public/cpv/search` (REST) with the supplier's plain-language services or goods in English or local language (23 official languages including DFØ Norwegian `locale: "no"`).
- Always check the parent/child hierarchy (`code` parameter in `lookup_cpv_codes` or `GET /api/public/cpv/{code}`) so you do not pick a code that is too narrow.
- CPV matching is prefix-based along significant digits (trailing zeros mark the level: `72000000` matches division `72`, `72200000` matches group `722`).

### 2. Find open tenders accurately

- Call `search_public_tenders` (or `search_tenders` when authenticated) with `cpv`, `country` (ISO alpha-2, e.g. `NO`, `SE`, `DK`, `FI`, `DE`, `FR`, `NL`, `GB`), and optional keywords `q`.
- **Prior notices rule**: Inspect `noticeKind` and `biddable` on every tender row.
  - When `noticeKind === "PLANNING"` and `biddable === false`: clearly state it is a **prior information notice** that cannot be bid on yet and does not bind the buyer (quote `expectedContractNotice` if present).
  - When `noticeKind === "PLANNING"` and `biddable === null`: advise the user to read the official notice for what the buyer asks for and by when (do not assume it can or cannot be bid on).
- Always quote `noticeUrl` (official portal) and `tenderenUrl` (for full details, requirements, and alerts).

### 3. Evaluate the contracting authority

- For Norway (`NO`), Sweden (`SE`), Denmark (`DK`), and Finland (`FI`), call `search_public_buyers` (or authenticated `get_buyer_profile`) to check `notices12m`, `openNow`, and `awards`.
- Outside those four countries, explain that the public buyer directory does not yet cover that market and search open tenders by `country` instead.
- If authenticated with `market:read`, use `search_market` and `find_expiring_contracts` to inspect past awards, bid counts, and incumbent frequency (treat counts as signals, not verdicts).

### 4. Verify procurement thresholds, procedures, and deadlines

- Call `get_procurement_thresholds` with `country` (`NO`, `SE`, `DK`, `FI`, or `EU`), `buyer` (`central`, `subcentral`, `utility`, or `defence`), `contract` (`supplies`, `services`, `works`, `social`, `healthSocial`, `special`, or `concession`), and `value` (total estimated value excl. VAT, including options, renewals, and all lots).
- Watch the service-category split:
  - EU, Sweden, and Denmark use `social`.
  - Norway and Finland split social/specific services into `healthSocial` (vedlegg 3 / liite E 1–4) and `special` (vedlegg 2 / liite E 5–15).
- Always cite the returned `sources` (`publisher`, `title`, `url`, `readOn`) and `caveat`. Never invent rules when `status` is `unavailable` or `expired`.
- For NO, SE, and DK standstill calculations, link the user to Tenderen's free client-side calculator (`standstillCalculatorUrl`).

### 5. Qualify bid/no-bid and next steps

- Walk through Tenderen's five knock-out themes (eligibility to participate, exclusion grounds, financial and organisational requirements, certifications and references, and ability to submit a complete, compliant bid before the deadline).
- For an interactive, no-account scorecard that keeps answers in the browser, share `https://tenderen.com/en/bid-no-bid-test` (Norwegian: `https://tenderen.com/no/bid-no-bid-test`).
- For personalized tender matching from a company website, share the `ctaUrl` returned by the tool (`https://tenderen.com/en/match` or `https://tenderen.com/no/match`).
- When authenticated, call `assess_tender_fit` to inspect requirement gaps and `track_tender` (with `dryRun: true` first) before modifying the pipeline.

## Honesty & Coverage Rules

- Tenderen syncs **Doffin** (Norway, every 15 minutes), **TED** (EU, every two hours), and **15 national portals** once daily (`BOAMP_FR`, `HILMA_FI`, `UDBUD_DK`, `TENDERNED_NL`, `PUBLICPROCUREMENT_BE`, `OEFFENTLICHEVERGABE_DE`, `FIND_A_TENDER_UK`, `CONTRACTS_FINDER_UK`, `PUBLIC_CONTRACTS_SCOTLAND`, `EZAMOWIENIA_PL`, `KOMMERSANNONS_SE`, `PLACSP_ES`, `SIMAP_CH`, `KIMDIS_GR`, `VVZ_CZ`).
- **Sweden caveat**: Tenderen reads KommersAnnons and TED, not Sweden's other advertising databases (e.g. e-Avrop, Mercell TendSign, or Pabliq).
- Direct invitations published only inside a buyer's e-tendering tool (KGV) are not covered.
- Do not fabricate tender counts, award counts, win probabilities, or legal claims.
- Do not claim Tenderen is ISO 27001 certified (it is ISO 27001-ready, controls mapped to Annex A at `https://tenderen.com/en/security/controls`).
