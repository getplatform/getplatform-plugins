# GetPlatform Plugins for Claude Code

Official Claude Code plugins for GetPlatform SaaS products.

## Installation

### Add the GetPlatform Marketplace
```
/plugin marketplace add getplatform/getplatform-plugins
```

### Install Product Plugins
```
/plugin install attorly@getplatform
/plugin install pengero@getplatform
/plugin install tenderen@getplatform
/plugin install getintent@getplatform
/plugin install portifer@getplatform
/plugin install bellkeep@getplatform
/plugin install faceshot@getplatform
/plugin install shotvista@getplatform
/plugin install staying@getplatform
/plugin install getcookies@getplatform
```

## Active Product Plugins (Skills + Remote MCP)

| Plugin | Product | Remote MCP | Auth | Install |
| --- | --- | --- | --- | --- |
| `attorly` | [Attorly](https://attorly.ai) — Contract review triage, notice-period deadlines, Nordic late-payment interest & legal templates ([Privacy](https://attorly.ai/en/privacy)) | `https://attorly.ai/api/mcp` | OAuth 2.1 | `/plugin install attorly@getplatform` |
| `pengero` | [Pengero](https://pengero.no) — Norwegian accounting, MVA/VAT, KID, org.nr. & EHF 3.0 / Peppol invoicing ([Privacy](https://pengero.no/personvern)) | `https://pengero.no/api/mcp` | OAuth 2.1 | `/plugin install pengero@getplatform` |
| `tenderen` | [Tenderen](https://tenderen.com) — European & Nordic public procurement, CPV 2008, buyers & thresholds ([Privacy](https://tenderen.com/en/privacy)) | `https://tenderen.com/api/mcp` | OAuth 2.1 | `/plugin install tenderen@getplatform` |
| `getintent` | [GetIntent](https://getintent.co) — Google Ads message-match audits, Claim Guard & A/B sample sizing ([Privacy](https://getintent.co/privacy)) | `https://getintent.co/api/mcp` | None (read-only) | `/plugin install getintent@getplatform` |
| `portifer` | [Portifer](https://portifer.com) — Physical product seeding, IHUT sizing, ROI modeling & templates ([Privacy](https://portifer.com/en/privacy)) | `https://portifer.com/api/mcp` | None (read-only) | `/plugin install portifer@getplatform` |
| `bellkeep` | [BellKeep](https://bellkeep.com) — Hybrid office capacity, room utilization & GDPR visitor checks ([Privacy](https://bellkeep.com/privacy)) | `https://bellkeep.com/api/mcp` | None (read-only) | `/plugin install bellkeep@getplatform` |
| `faceshot` | [FaceShot](https://faceshot.ai) — Headshot planning, style/profession guides & cost comparisons ([Privacy](https://faceshot.ai/privacy)) | `https://faceshot.ai/api/mcp` | None (read-only) | `/plugin install faceshot@getplatform` |
| `shotvista` | [ShotVista](https://shotvista.com) — Real estate shoot pricing/ROI & virtual staging disclosure checks ([Privacy](https://shotvista.com/privacy)) | `https://shotvista.com/api/mcp` | None (read-only) | `/plugin install shotvista@getplatform` |
| `staying` | [Staying](https://staying.co) — OTA commission savings, upsell modeling & welcome book outlines ([Privacy](https://staying.co/privacy)) | `https://staying.co/api/mcp` | None (read-only) | `/plugin install staying@getplatform` |
| `getcookies` | [GetCookies](https://getcookies.co) — Cookie audits, Consent Mode v2 & CMP setup skill + legacy stdio MCP ([Privacy](https://getcookies.co/privacy)) | Legacy stdio (`./mcp/server.js`) / `getcookies-mcp` | API key (for workspace tools) | `/plugin install getcookies@getplatform` |

> **Note:** Read-only planning and reference tools require no account or API key. Outputs from legal, tax, accounting, and compliance skills are informational only — not legal, tax, or accounting advice.

## Use in Cursor, Codex & VS Code

All 9 live remote MCP servers work directly in **Claude Code**, **Cursor**, **Codex CLI**, and **VS Code** (using standard HTTP/Streamable-HTTP MCP transport).

### Claude Code
```bash
/plugin marketplace add getplatform/getplatform-plugins
/plugin install attorly@getplatform
/plugin install pengero@getplatform
/plugin install tenderen@getplatform
/plugin install getintent@getplatform
/plugin install portifer@getplatform
/plugin install bellkeep@getplatform
/plugin install faceshot@getplatform
/plugin install shotvista@getplatform
/plugin install staying@getplatform
/plugin install getcookies@getplatform
```

### Cursor (1-Click Install)

Click any deeplink below (or paste the `cursor://` URL into your browser) to add the remote MCP server directly in Cursor:

| Product | 1-Click Install | Deeplink URL |
| --- | --- | --- |
| `attorly` | [Add Attorly to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=attorly&config=eyJ1cmwiOiJodHRwczovL2F0dG9ybHkuYWkvYXBpL21jcCJ9) | `cursor://anysphere.cursor-deeplink/mcp/install?name=attorly&config=eyJ1cmwiOiJodHRwczovL2F0dG9ybHkuYWkvYXBpL21jcCJ9` |
| `pengero` | [Add Pengero to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=pengero&config=eyJ1cmwiOiJodHRwczovL3Blbmdlcm8ubm8vYXBpL21jcCJ9) | `cursor://anysphere.cursor-deeplink/mcp/install?name=pengero&config=eyJ1cmwiOiJodHRwczovL3Blbmdlcm8ubm8vYXBpL21jcCJ9` |
| `tenderen` | [Add Tenderen to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=tenderen&config=eyJ1cmwiOiJodHRwczovL3RlbmRlcmVuLmNvbS9hcGkvbWNwIn0%3D) | `cursor://anysphere.cursor-deeplink/mcp/install?name=tenderen&config=eyJ1cmwiOiJodHRwczovL3RlbmRlcmVuLmNvbS9hcGkvbWNwIn0%3D` |
| `getintent` | [Add GetIntent to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=getintent&config=eyJ1cmwiOiJodHRwczovL2dldGludGVudC5jby9hcGkvbWNwIn0%3D) | `cursor://anysphere.cursor-deeplink/mcp/install?name=getintent&config=eyJ1cmwiOiJodHRwczovL2dldGludGVudC5jby9hcGkvbWNwIn0%3D` |
| `portifer` | [Add Portifer to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=portifer&config=eyJ1cmwiOiJodHRwczovL3BvcnRpZmVyLmNvbS9hcGkvbWNwIn0%3D) | `cursor://anysphere.cursor-deeplink/mcp/install?name=portifer&config=eyJ1cmwiOiJodHRwczovL3BvcnRpZmVyLmNvbS9hcGkvbWNwIn0%3D` |
| `bellkeep` | [Add BellKeep to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=bellkeep&config=eyJ1cmwiOiJodHRwczovL2JlbGxrZWVwLmNvbS9hcGkvbWNwIn0%3D) | `cursor://anysphere.cursor-deeplink/mcp/install?name=bellkeep&config=eyJ1cmwiOiJodHRwczovL2JlbGxrZWVwLmNvbS9hcGkvbWNwIn0%3D` |
| `faceshot` | [Add FaceShot to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=faceshot&config=eyJ1cmwiOiJodHRwczovL2ZhY2VzaG90LmFpL2FwaS9tY3AifQ%3D%3D) | `cursor://anysphere.cursor-deeplink/mcp/install?name=faceshot&config=eyJ1cmwiOiJodHRwczovL2ZhY2VzaG90LmFpL2FwaS9tY3AifQ%3D%3D` |
| `shotvista` | [Add ShotVista to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=shotvista&config=eyJ1cmwiOiJodHRwczovL3Nob3R2aXN0YS5jb20vYXBpL21jcCJ9) | `cursor://anysphere.cursor-deeplink/mcp/install?name=shotvista&config=eyJ1cmwiOiJodHRwczovL3Nob3R2aXN0YS5jb20vYXBpL21jcCJ9` |
| `staying` | [Add Staying to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=staying&config=eyJ1cmwiOiJodHRwczovL3N0YXlpbmcuY28vYXBpL21jcCJ9) | `cursor://anysphere.cursor-deeplink/mcp/install?name=staying&config=eyJ1cmwiOiJodHRwczovL3N0YXlpbmcuY28vYXBpL21jcCJ9` |

> **`getcookies`**: Hosted remote MCP is rolling out; today you can run the stdio MCP server via `npx -y getcookies-mcp` (with `GETCOOKIES_API_KEY`).

### Codex CLI

```bash
codex mcp add attorly --url https://attorly.ai/api/mcp
codex mcp add pengero --url https://pengero.no/api/mcp
codex mcp add tenderen --url https://tenderen.com/api/mcp
codex mcp add getintent --url https://getintent.co/api/mcp
codex mcp add portifer --url https://portifer.com/api/mcp
codex mcp add bellkeep --url https://bellkeep.com/api/mcp
codex mcp add faceshot --url https://faceshot.ai/api/mcp
codex mcp add shotvista --url https://shotvista.com/api/mcp
codex mcp add staying --url https://staying.co/api/mcp
```

> **`getcookies`**: Hosted remote MCP is rolling out; `npx -y getcookies-mcp` is live today (`codex mcp add getcookies -- npx -y getcookies-mcp`).

### VS Code

Click a deeplink or run `code --add-mcp` in your terminal:

| Product | 1-Click Install |
| --- | --- |
| `attorly` | [Add Attorly to VS Code](vscode:mcp/install?%7B%22name%22%3A%22attorly%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fattorly.ai%2Fapi%2Fmcp%22%7D) |
| `pengero` | [Add Pengero to VS Code](vscode:mcp/install?%7B%22name%22%3A%22pengero%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fpengero.no%2Fapi%2Fmcp%22%7D) |
| `tenderen` | [Add Tenderen to VS Code](vscode:mcp/install?%7B%22name%22%3A%22tenderen%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Ftenderen.com%2Fapi%2Fmcp%22%7D) |
| `getintent` | [Add GetIntent to VS Code](vscode:mcp/install?%7B%22name%22%3A%22getintent%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fgetintent.co%2Fapi%2Fmcp%22%7D) |
| `portifer` | [Add Portifer to VS Code](vscode:mcp/install?%7B%22name%22%3A%22portifer%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fportifer.com%2Fapi%2Fmcp%22%7D) |
| `bellkeep` | [Add BellKeep to VS Code](vscode:mcp/install?%7B%22name%22%3A%22bellkeep%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fbellkeep.com%2Fapi%2Fmcp%22%7D) |
| `faceshot` | [Add FaceShot to VS Code](vscode:mcp/install?%7B%22name%22%3A%22faceshot%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Ffaceshot.ai%2Fapi%2Fmcp%22%7D) |
| `shotvista` | [Add ShotVista to VS Code](vscode:mcp/install?%7B%22name%22%3A%22shotvista%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fshotvista.com%2Fapi%2Fmcp%22%7D) |
| `staying` | [Add Staying to VS Code](vscode:mcp/install?%7B%22name%22%3A%22staying%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fstaying.co%2Fapi%2Fmcp%22%7D) |

```bash
code --add-mcp '{"name":"attorly","type":"http","url":"https://attorly.ai/api/mcp"}'
code --add-mcp '{"name":"pengero","type":"http","url":"https://pengero.no/api/mcp"}'
code --add-mcp '{"name":"tenderen","type":"http","url":"https://tenderen.com/api/mcp"}'
code --add-mcp '{"name":"getintent","type":"http","url":"https://getintent.co/api/mcp"}'
code --add-mcp '{"name":"portifer","type":"http","url":"https://portifer.com/api/mcp"}'
code --add-mcp '{"name":"bellkeep","type":"http","url":"https://bellkeep.com/api/mcp"}'
code --add-mcp '{"name":"faceshot","type":"http","url":"https://faceshot.ai/api/mcp"}'
code --add-mcp '{"name":"shotvista","type":"http","url":"https://shotvista.com/api/mcp"}'
code --add-mcp '{"name":"staying","type":"http","url":"https://staying.co/api/mcp"}'
```

> **`getcookies`**: Hosted remote MCP is rolling out; `npx -y getcookies-mcp` is live today (`code --add-mcp '{"name":"getcookies","command":"npx","args":["-y","getcookies-mcp"]}'`).

## Additional Marketplace Plugins

### GetCookies
Cookie consent management platform integration:
- Skill: `skills/getcookies/SKILL.md` (cookie audits, Consent Mode v2, jurisdiction mapping, CMP setup)
- Legacy commands documented in `docs/`: `getcookies-scan`, `getcookies-widget`, `getcookies-compliance`, `getcookies-declare`

### GetMailer
Email marketing & deliverability platform:
- `/getmailer-send` - Send test emails
- `/getmailer-template` - Create/manage email templates
- `/getmailer-reputation` - Check sending reputation
- `/getmailer-domain` - Verify sending domains

### Other Existing Plugins
- `getchannel` — Multi-channel ad management
- `getpoas` — Profit on Ad Spend tracking
- `getfeeder` — Product feed management
- `getanswers` — AI knowledge base
- `calltracker` — Call tracking & analytics
- `leadyen` — B2B sales intelligence

### Ad Effectiveness
Evaluate and brief advertising creative with System1 Group science (no product API required):
- Fame / Feeling / Fluency framework and 1–5 Star rating calibration
- Creative-brief template and evaluation rubric for assessing agency work
- AI-render video ad briefs (Higgsfield / Veo / Runway / Sora) as self-contained paste docs
- Right-brain / left-brain render scorecard to score every generated shot before spend

## Configuration

Legacy stdio plugins (such as `getcookies`, `getmailer`, `getchannel`, `getpoas`, `getfeeder`, `getanswers`, `calltracker`, and `leadyen`) use API keys configured in your environment or `.claude/settings.json`:

```json
{
  "env": {
    "GETCOOKIES_API_KEY": "your-getcookies-api-key",
    "GETMAILER_API_KEY": "your-getmailer-api-key"
  }
}
```

## Links

- [GetPlatform](https://getplatform.co) - SaaS Venture Studio
- [GetCookies](https://getcookies.co) - Cookie Consent Management
- [GetMailer](https://getmailer.co) - Email Marketing Platform

## License

MIT
