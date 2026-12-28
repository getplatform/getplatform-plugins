---
name: faceshot-headshots
description: Help career coaches, job seekers, LinkedIn users, and HR/People Ops teams plan professional headshots, estimate costs vs a traditional photographer, pick FaceShot styles across 30 presets and 18 professions, and share free profile checklists using the public FaceShot MCP server.
---

# FaceShot Headshot Planning Skill

Use this skill when a user wants help with LinkedIn profile refreshes, resume/CV photo guidance, dating profile photo checks, profession-specific headshot direction, or coordinating consistent headshots for a team of up to 10 seats.

## Connect to the Public Remote MCP Server

No API key, account, or sign-in is required. Connect any MCP client that supports Streamable HTTP to:

- **MCP endpoint (Streamable HTTP):** `https://faceshot.ai/api/mcp`
- **ChatGPT / Custom GPT OpenAPI 3.1 spec:** `https://faceshot.ai/api/public/chatgpt-openapi.json`
- **LLM summary:** `https://faceshot.ai/llms.txt`

### Claude Code setup

```bash
claude mcp add --transport http faceshot https://faceshot.ai/api/mcp
```

## Available Read-Only Tools

All 5 tools are zero-auth, stateless, and access **no private user data or images**:

1. **`calculate_headshot_savings`** — Computes the cheapest real combination of FaceShot credit packs and monthly plans (matching `https://faceshot.ai/savings`), surfaces the 10-seat Team plan for groups, and optionally compares against a user-supplied photographer quote (`photographer_cost_per_person`) and session length (`session_hours_per_person`). Never invent a photographer quote if the user didn't give one.
2. **`explore_headshot_styles`** — Filters FaceShot's **30 preset styles** (**20 free**, **10 premium**) by use case (`corporate`, `linkedin`, `creative`, `casual`, `academic`, `medical`, `legal`, `dating`, `executive`, `founder`, `tech`, `real_estate`, `speaker`, etc.), category, tier, or keyword. Returns exact style slugs and signup links (`/signup?style=<slug>&utm_source=mcp`).
3. **`get_profession_headshot_guide`** — Returns tailored lighting, attire, background, expression, caveats, and recommended styles for all **18 professions** (`/ai-headshot-for/<slug>`). Omit `profession` to list all 18.
4. **`list_profile_templates_and_checklists`** — Returns FaceShot's **5 copyable profile templates** (LinkedIn headline formulas, LinkedIn About section, CV photo checklist, HR team headshot brief, dating profile photo checklist), **5 downloadable PDF guides**, and the browser-only **Profile Photo Checker** (`https://faceshot.ai/tools/profile-photo-checker`, runs locally in the browser with no upload or signup).
5. **`get_platform_overview`** — Returns verified product facts, pricing, privacy/biometrics policy, AI-marking details, platform availability (web, iOS, Android), and honest limitations.

## Recommended Workflows

### 1. Career Coach / LinkedIn Profile Refresh
1. Call `list_profile_templates_and_checklists` with `audience="linkedin"` to give the client ready-to-fill headline formulas and the four-part About section template.
2. Call `explore_headshot_styles` with `use_case="linkedin"` (or call `get_profession_headshot_guide` for their exact role) and recommend 2–3 fitting styles, noting which are included in the 4 free signup credits.
3. Offer the browser-only Profile Photo Checker (`https://faceshot.ai/tools/profile-photo-checker`) if they already have a photo and want to check LinkedIn resolution (400 x 400 px), 8 MB limit, sharpness, brightness, and crop locally without uploading anything.

### 2. HR / People Ops Team Headshots
1. Call `calculate_headshot_savings` with the team size (`people`), desired headshots per person, and currency (`USD` or `EUR`). Pass `photographer_cost_per_person` only if the user gave a quote.
2. Highlight the **Team plan** (`$129.99 / €129.99` per month for **200 shared credits** and **10 seats** — `$13 / €13` per person at full capacity, 20 headshots each), preselected matching team style, and one-click ZIP export of picked member headshots.
3. Call `list_profile_templates_and_checklists` with `audience="team"` to share the copyable **Team headshot brief for HR** (including the employee opt-out step and tracking list) and **The Team Headshot Consistency Guide** PDF.

### 3. Dating Profile Refresh
1. Call `list_profile_templates_and_checklists` with `audience="dating"` for the honest photo lineup checklist and PDF playbook.
2. Call `explore_headshot_styles` with `use_case="dating"` (`dating`, `natural`, `casual_confident`, `social_media`). Remind users to keep real everyday photos alongside a clear main portrait so matches recognise them in person.

## Verified Facts & Guardrails (Do Not Deviate)

- **Workflow & speed:** 1 selfie -> up to 4K print-ready headshot; typically under 60 seconds (median ~23 seconds). No 10+ photo upload and no model-training wait.
- **Free start:** `4` free credits on signup, no card required (4 standard headshots in the 20 free styles).
- **Pricing parity (USD & EUR):** One-time packs that never expire: 10 credits `$7 / €7`, 40 credits `$19 / €19`, 100 credits `$39 / €39`. Monthly plans: Starter `$9.99 / €9.99` (30 credits), Pro `$29.99 / €29.99` (100 credits), Business `$79.99 / €79.99` (250 credits), Team `$129.99 / €129.99` (200 shared credits, 10 seats). Yearly = 10x monthly (two months free). Credit costs: Standard 1, HD 1.5, Print-ready 4K 2, Touche +0.5 (batch totals round up).
- **Privacy & biometrics:** Uploaded selfies auto-delete within **30 days** (free-tier outputs after 30 days; paid-plan headshots kept until deleted; encrypted database backups up to 13 months). Users can delete earlier anytime in Settings → Privacy or without signing in at `https://faceshot.ai/privacy/delete`. Every deletion issues a **signed deletion receipt** with `trained_models: 0` (no email stored in the receipt). FaceShot trains no AI model on anyone's face and enforces explicit upload consent; optional separate biometric consent controls are available when enabled for specific deployments. Servers, database, storage (Cloudflare R2 EU), and image upscaling run in the EU (Amsterdam, Netherlands); photo checks run via Anthropic Claude (not used for training; may process in the US under SCCs), and generation runs via Higgsfield (default; US, independent controller with no DPA with FaceShot, training opt-out on, requests deleted within 1 hour, uploaded copy deleted within 7 days) or OpenAI (API data not used for training, retained up to 30 days for abuse monitoring, may process in the US). See `https://faceshot.ai/privacy` for current data-processing and transfer terms.
- **EU AI Act Art. 50(2) marking:** Generated headshots keep C2PA Content Credentials when signed by the generator; images without them and every upscaled, resized, or team-exported copy carry IPTC XMP `trainedAlgorithmicMedia` metadata. No visible watermark on headshots. Illustrated creative apps carry a visible "AI" mark.
- **Honest caveats:**
  - **Actors:** Never recommend AI headshots for agency or casting submissions; use a real photographer-taken headshot for casting.
  - **Regulated roles:** Lawyers, doctors, nurses, accountants, and financial advisors should check bar, hospital, employer, or compliance photo rules.
  - **CV norms:** Photos on CVs are common in continental Europe (DE/AT/CH etc.) and usually omitted in the US, UK, Canada, and Ireland.
  - **Limitations:** No SSO (SAML/OIDC), no SOC 2 / ISO 27001 certification, no authenticated headshot-generation API (public MCP/OpenAPI tools are read-only planning helpers), and not for passport, visa, or ID photos.
  - Never present AI-generated marketing images as real customer results.
