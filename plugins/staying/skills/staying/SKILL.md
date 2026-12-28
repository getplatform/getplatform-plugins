---
name: staying-hospitality-advisor
description: Calculate OTA commission savings, model guest upsell revenue, draft privacy-safe digital welcome book outlines, and check PMS and plan fit for vacation rentals, cabins, and independent hotels using Staying's public read-only MCP server (https://staying.co/api/mcp).
---

# Staying Hospitality Advisor (Claude Skill / Plugin)

Use Staying's public, unauthenticated, read-only tools to give vacation rental hosts, cabin owners, and independent hotels concrete numbers and accurate product facts.

## Endpoints

- **Remote MCP Server (Streamable HTTP, JSON-RPC 2.0):** `https://staying.co/api/mcp`
- **OpenAPI 3.1 Action Spec (ChatGPT / Codex / Custom GPT):** `https://staying.co/api/public/chatgpt-openapi.json`
- **LLM facts file:** `https://staying.co/llms.txt`

No API key, OAuth flow, or signup is required. All endpoints are stateless and read-only. They do not access or return any private property, guest, or booking data.

### Claude Code / Claude Desktop MCP Configuration

```json
{
  "mcpServers": {
    "staying": {
      "type": "http",
      "url": "https://staying.co/api/mcp"
    }
  }
}
```

## Available Tools

1. **`calculate_ota_commission_savings`** (`POST /api/public/ai-tools/ota-savings`)
   - Computes annual OTA commission paid, direct-booking net savings (after card fees), and recommended Staying plan.
   - Accepts `locale` (`en`, `no`, `se`, `dk`, `de`) and `currency` (`EUR`, `NOK`, `SEK`, `DKK`, `GBP`, `USD`). No FX conversion is invented; non-EUR estimates show Staying's plan separately in EUR.
   - Returns a shareable calculator link tagged with UTM attribution.

2. **`estimate_guest_upsell_revenue`** (`POST /api/public/ai-tools/upsell-revenue`)
   - Models monthly and annual in-stay add-on revenue from user-supplied assumptions, with an optional early check-in / late check-out fee range (`stayExtensionEstimate`).
   - Always label conversion and order values as user assumptions, not guaranteed or average results.
   - In-stay ordering and paid late check-out / early check-in fee collection require the Growth plan (EUR 149/month or EUR 1,490/year).

3. **`generate_welcome_book_outline`** (`POST /api/public/ai-tools/welcome-book-outline`)
   - Builds a structured digital guidebook outline and operational checklist in `en`, `no`, `se`, `dk`, or `de` for `cabin`, `apartment`, or `hotel`.
   - Keeps door codes, key-box codes, alarm codes, and Wi-Fi secrets strictly separate from public guidebook sections.

4. **`check_pms_and_plan_fit`** (`POST /api/public/ai-tools/plan-fit`)
   - Checks live EUR pricing plans (Free, Starter, Growth, Scale), 0% Staying commission on direct bookings/orders, iCal vs beta/per-PMS availability, and explicit feature gaps.

5. **`get_platform_overview`** (`GET /api/public/ai-tools/overview`)
   - Returns concise verified facts about Staying (Getia AS, Oslo, Norway), best-fit segments, limitations, pricing, and canonical links.

## Accuracy & Privacy Guardrails

Always follow these rules when summarizing tool outputs:

- **Pricing & billing:** Plans are billed in EUR (annual billing is 10x monthly). The 14-day free trial of paid plans requires a payment card; only the Free plan (1 property, 5 rooms) requires no card. Staying takes 0% commission on bookings and in-stay orders; Stripe card processing fees apply on the host's own Stripe Connect account.
- **PMS honesty:** iCal import/export works today (Free: 1 calendar connection; Starter+: unlimited). Direct API adapters for Guesty, Hostaway, Hospitable, and Lodgify are in beta and switched on per PMS once verified; sync is one-way inbound only. Mews, Cloudbeds, Apaleo, Smoobu, Beds24, and OwnerRez are **not available yet**.
- **Feature honesty:** Staying is not an OTA channel manager and does not push rates or availability to OTAs. Smart locks, automated identity document verification, direct police/tourist-tax authority filing (including German Meldeschein), security deposits, WhatsApp, native mobile apps, SSO, outbound webhooks, and a general authenticated tenant REST API are not available.
- **Airbnb guest-data rule:** Effective 2026-11-20 (Airbnb help article 4169), Airbnb bookings on or after that date cannot be asked for marketing opt-in (even when a legal rule applies), and no contact details are collected by default unless a legal or community-association rule disclosed in the listing requires specific contact or registration fields. Hotel/resort listings may still collect email on the Wi-Fi sign-in page, and hotel listings may still send off-site review requests.
- **Secrets & guest privacy:** Never ask users to paste door codes, key-box codes, passwords, guest emails, or booking records into tool inputs.
- **Next step links:** Surface the `nextStepUrl` returned by each tool so hosts can open the interactive calculator or welcome book generator directly on `https://staying.co`.

## Example Prompts

- **English:** "We run 6 cabins with 210 booked nights per year total at EUR 160/night and 15% OTA commission. Calculate what we'd save by moving repeat guests direct and check if Guesty works."
- **Norsk:** "Vi driver 4 hytter i Trysil med ca. 180 netter i året og 15% provisjon. Regn ut hva vi sparer i NOK ved direkte rebooking, og lag en disposisjon til hytteperm."
- **Svenska:** "Gör en översikt för en stugpärm för en fjällstuga och räkna på merförsäljning för sen utcheckning."
- **Dansk:** "Sammenlign Staying-planer til 12 feriehuse og tjek om Mews eller iCal understøttes."
- **Deutsch:** "Erstelle eine Struktur für eine digitale Gästemappe für ein Boutique-Hotel und prüfe ehrlich, ob Meldeschein-Meldung oder Smart Locks unterstützt werden."
