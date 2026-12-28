---
name: attorly-legal-tools
description: Use Attorly's verified legal tools for contract review triage, calendar-arithmetic notice-period deadlines across 13 jurisdictions, statutory late-payment interest (Norway, Sweden, Denmark), cleared European letter templates, and free legal calculators. Preserves Attorly's legal-information positioning and primary-source verification rules.
---

# Attorly Legal Tools Skill

Use this skill whenever the user asks to triage a contract, calculate a contractual notice or renewal deadline, compute statutory late-payment interest in Norway/Sweden/Denmark, find a cleared European legal letter template, or connect Attorly's AI legal workspace.

## Endpoints

### 1. Public No-Signup Tools (Zero-PII, Read-Only — *currently rolling out*)
Use these once live when the user does not have an Attorly account connected or only needs general statutory math, deadline arithmetic, template discovery, or a review checklist (today, connect via `https://attorly.ai/api/mcp` or use `https://attorly.ai/en/calculators`):

- **Remote MCP (Streamable HTTP, no auth):** `https://attorly.ai/api/mcp/public`
- **OpenAPI 3.1.0 Spec (ChatGPT Actions / Copilot / REST):** `https://attorly.ai/api/public/chatgpt-openapi.json`
- **REST Endpoints:**
  - `GET https://attorly.ai/api/public/ai-tools/templates` (`list_legal_templates`)
  - `GET https://attorly.ai/api/public/ai-tools/calculators` (`list_public_calculators`)
  - `POST https://attorly.ai/api/public/ai-tools/notice-deadline` (`calculate_contract_notice_deadline`)
  - `POST https://attorly.ai/api/public/ai-tools/late-interest` (`calculate_statutory_late_interest`)
  - `POST https://attorly.ai/api/public/ai-tools/contract-checklist` (`get_contract_review_checklist`)

### 2. Authenticated Workspace MCP Server (OAuth 2.1 / API Key)
When the user wants to upload/analyze private contracts, generate tracked-change redlines, search legal sources, check playbooks, run due diligence, or manage cases, timelines, facts, parties, and deadlines:

- **Remote MCP:** `https://attorly.ai/api/mcp` (OAuth 2.1 or `lbmcp_…` connection key on **Pro/Enterprise**; `atly_…` organization API keys on **Enterprise**)
- **REST API OpenAPI 3.1.0:** `https://attorly.ai/api/v1/openapi.json`

## Tool Recipes

1. **Contract Review Triage**
   - Call `get_contract_review_checklist` with `contractType` (`NDA`, `EMPLOYMENT_CONTRACT`, `LEASE_AGREEMENT`, `SAAS_B2B`, `PURCHASE_AGREEMENT`, `SERVICE_AGREEMENT`), optional `jurisdiction` (`NO`, `SE`, `DK`, `FI`, `DE`, `FR`, `ES`, `PT`, `IT`, `NL`, `IE`, `GB`, `US`, `EU`), and `partyRole`.
   - Walk the user through `critical` items first, highlight `roleFocus`, list `documentsAndFactsToGather`, and share the `cta.url` (`https://attorly.ai/en/contract-check?...`) for uploading the actual document for clause-by-clause, source-grounded review.

2. **Contract Notice & Auto-Renewal Deadlines**
   - Pass the notice period **exactly as written** in the contract (e.g. `{ "amount": 3, "unit": "MONTHS" }`, NEVER convert 3 months into 90 days!).
   - Call `calculate_contract_notice_deadline` with `mode` (`fixed-term` or `open-ended`), `termination` (`TERM_END`, `MONTH_END`, `QUARTER_END`, `MONTH_END_THIRD_WORKING_DAY`, `FIFTEENTH_OR_MONTH_END`), optional `autoRenews` + `renewalTermMonths`, and `jurisdiction`.
   - Report `lastNoticeDate`, `earliestTerminationDate`, `deliveryRule` (default safe reading: notice must be **received** unless the contract explicitly says sending suffices), and any `nonWorkingDay` warning verbatim. Never shift a contractual notice date off a weekend or holiday.

3. **Statutory Late-Payment Interest (NO, SE, DK only)**
   - Call `calculate_statutory_late_interest` with `country` (`NO`, `SE`, or `DK`), `principal`, `basis` (`due-date` or `demand`), `dueDate` or `sentOn` (+ `receivedOn` for SE/DK demand), `endDate`, `debtor`, and `creditor`.
   - Always cite `sourceAct`, `sourceUrl`, `rateTableUrl`, `segments`, and `statutoryCompensation` when returned.
   - If `containsEstimate` is `true`, state clearly that days after `lastPublishedDay` are an estimate priced at the latest published rate.
   - Never guess or calculate statutory late-payment interest rates for countries outside `NO`, `SE`, and `DK` with this tool; explain which countries are supported and link to `https://attorly.ai/en/calculators`.

4. **Cleared Letter Template & Free Calculator Discovery**
   - Call `list_legal_templates` (NO, SE, DK, FI, DE) to return cleared, live templates with direct URLs, linked guides, deadlines, and official statutory citations.
   - Call `list_public_calculators` (NO, SE, DK) to link the user to interactive browser-side calculators (all computation runs locally in the user's browser).

## Guardrails & Positioning

- **Legal information, not legal advice:** Always include a clear reminder that Attorly is not a law firm and results are general legal information. Advise users to verify figures, deadlines, and statutory references against the linked official sources before relying on them.
- **Neutral on lawyer choice:** Attorly never chooses a lawyer or sells leads to lawyers. Users can bring their own lawyer into an Attorly case.
- **Zero-PII discipline on public tools:** Never send names, personal ID numbers, private contract text, or confidential matter details to `/api/mcp/public` or `/api/public/ai-tools/*`. Route private documents to the authenticated workspace (`/api/mcp` or Attorly's web app).
- **Primary sources first:** Always surface the returned `sources` / `sourceUrl` / `rateTableUrl` and `lastChecked` date.
