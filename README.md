# WCAG 2.2 & EU EAA Accessibility Auditor — MCP Wrapper & AI Agent Skill

Give **Cursor**, **Claude Desktop**, and **Google Antigravity** one-command superpowers to audit live web pages for **WCAG 2.2 Level AA**, **EU European Accessibility Act (EAA / EN 301 549)**, **ADA Title II (April 26, 2027)**, **VPAT 2.5 readiness**, and **risky accessibility overlay widgets** (`accessiBe`, `UserWay`, `AudioEye`, `EqualWeb`) — then immediately generate verified source-code PR fixes.

Powered by ultra-lean (256MB–512MB) Pay-Per-Event Apify Actors via **Apify's hosted Model Context Protocol (MCP) server**.

---

## Included Tools

| Tool Slug | Purpose | Memory | Unreachable URLs |
| :--- | :--- | :--- | :--- |
| `YOUR_APIFY_USERNAME~wcag-eaa-auditor` | Live WCAG 2.2 AA, EU EAA, overlay risk & VPAT 2.5 auditor | 256MB–512MB | **$0 (graceful `status: "unreachable"`)** |
| `YOUR_APIFY_USERNAME~regional-b2b-tender-extractor` | Israel (HE) & EU/DACH (DE/EN) public tender & RFP extractor | 256MB | **$0 (graceful `status: "unreachable"`)** |

---

## 60-Second Setup

1. Get a free Apify API token at `https://console.apify.com/settings/integrations`.
2. Replace `YOUR_APIFY_USERNAME` and `YOUR_APIFY_API_TOKEN` in the config for your client:
   - **Cursor**: Copy [`configs/cursor-mcp.json`](./configs/cursor-mcp.json) to `.cursor/mcp.json`
   - **Claude Desktop**: Copy [`configs/claude-desktop-mcp.json`](./configs/claude-desktop-mcp.json) into your `claude_desktop_config.json`
   - **Google Antigravity**: Copy [`configs/antigravity-mcp.json`](./configs/antigravity-mcp.json) into your MCP config, and drop [`SKILL.md`](./SKILL.md) into `.agents/skills/wcag-eaa-auditor/SKILL.md`

---

## Example Prompts to Run in Your IDE / Agent

1. **Instant Production Audit + PR Fix:**
   > *"Use the `wcag-eaa-auditor` MCP tool on `https://staging.myapp.com/checkout` with `includeDeepVpatAnalysis: true`. List all P0 WCAG 2.2 AA blockers and patch our React/HTML components in this repo to resolve them."*
2. **Overlay Widget Lawsuit Risk Check:**
   > *"Audit `https://client-shop.com` with `wcag-eaa-auditor`. Check if accessiBe or UserWay is installed, identify all underlying unlabeled checkout inputs, and draft an overlay-removal migration plan."*
3. **Regional B2B Tender Discovery (IL / DACH):**
   > *"Use `regional-b2b-tender-extractor` on these Israeli and German procurement portal URLs filtering for `['תוכנה', 'נגישות', 'Barrierefreiheit', 'IT-Dienstleistungen']` and summarize deadlines and budgets in a table."*

---

## Repository Structure

```text
.
├── configs/
│   ├── antigravity-mcp.json      # Google Antigravity remote MCP server config
│   ├── claude-desktop-mcp.json   # Claude Desktop stdio bridge config (@apify/actors-mcp-server)
│   └── cursor-mcp.json           # Cursor IDE Streamable HTTP MCP config
├── SKILL.md                      # Drop-in Agent Skill for WCAG 2.2 / EAA auditing & PR fixes
├── LICENSE                       # MIT License
└── README.md
```

---

## Need a Done-For-You 7-Day WCAG 2.2 / EAA PR Remediation Sprint?

Running an automated audit is step one. If you have a blocked Higher-Ed / EU enterprise procurement deal or need an accessibility overlay safely replaced with native, screen-reader-verified code:

- **7-Day Procurement Unblocker Sprint ($2,500–$3,500 flat):** Production GitHub PRs fixing P0/P1 WCAG 2.2 AA defects + draft **VPAT 2.5 (Rev 508/EU) & HECVAT 4** evidence package for internal/counsel review.
- Open an Issue in this repository with your target domain to request a complimentary 1-page Shadow Remediation Scorecard.
