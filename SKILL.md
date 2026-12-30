---
name: wcag-eaa-auditor
description: Audit live URLs or staging web apps for WCAG 2.2 Level AA, EU European Accessibility Act (EAA / EN 301 549), ADA Title II (2027), VPAT 2.5 readiness, and risky accessibility overlay widgets via Apify MCP, then translate findings into clean source-code PR fixes.
---

# WCAG 2.2 & EU EAA Accessibility Auditing Skill (via Apify MCP)

Use this skill whenever a user asks to audit a website, storefront, or SaaS app for WCAG 2.2 AA, EU EAA / BFSG, ADA Title II, VPAT 2.5 readiness, or accessibility overlay widget risk, or asks you to generate accessibility remediation Pull Requests.

## Prerequisites

Ensure the `apify-wcag-eaa-suite` MCP server is connected (`https://mcp.apify.com/?tools=YOUR_APIFY_USERNAME~wcag-eaa-auditor`).

## Step-by-Step Workflow

### 1. Run the Live Audit via Apify MCP
Invoke the `wcag-eaa-auditor` MCP tool with minimal, MCP-safe arguments:

```json
{
  "urls": ["https://target-domain.com"],
  "includeDeepVpatAnalysis": true,
  "checkComplianceSubpages": false,
  "maxPages": 5,
  "timeoutSecs": 20
}
```

- **Note on Unreachable URLs**: If a URL returns `status: "unreachable"`, report the exact `httpStatus` and `error` to the user without retrying aggressively (the Actor charges `$0` for unreachable pages).

### 2. Triage the Structured Audit Output
Inspect the returned JSON dataset item(s) in strict priority order:

1. **P0 — Overlay Widget Exposure (`overlayDetected: true`)**:
   - Flag any detected provider (`accessiBe`, `UserWay`, `AudioEye`, `EqualWeb`, `ReciteMe`, `FACIL-iti`).
   - Explain clearly that JS overlays do not fix underlying DOM/keyboard defects, fail enterprise VPAT 2.5 reviews, and increase ADA/EAA demand-letter risk. Recommend removing the third-party script once native code fixes land.
2. **P0 — Critical Static Blockers (`criticalIssueCount > 0`)**:
   - `meta-viewport-zoom-blocked` (WCAG 1.4.4): Remove `user-scalable=no` / `maximum-scale=1`.
   - `form-control-label` (WCAG 1.3.1 / 4.1.2): Pair every `<input>`, `<select>`, and `<textarea>` with `<label htmlFor="...">` or `aria-label`.
   - `interactive-accessible-name` (WCAG 4.1.2): Add concise `aria-label` or `.sr-only` text to every icon-only `<button>` and `<a>`.
   - `image-alt` (WCAG 1.1.1): Add descriptive `alt` text to meaningful images or `alt=""` to decorative images.
3. **P1 — Serious Blockers (`seriousIssueCount > 0`)**:
   - `html-has-lang` (WCAG 3.1.1), `document-title` (WCAG 2.4.2), `landmark-main-missing` (WCAG 2.4.1), `focus-outline-suppressed` (WCAG 2.4.7), `iframe-title-missing` (WCAG 4.1.2), `inline-contrast-risk` (WCAG 1.4.3).
4. **Procurement & VPAT 2.5 Readiness (`procurementSignals` + `deepVpatReport`)**:
   - Highlight missing `/accessibility` statement links or outdated VPAT `<2.5` references ahead of US ADA Title II (April 26, 2027) and active EU EAA enforcement.

### 3. Apply Source-Code Fixes (When Working Inside a Local Repository)
If the user's repository is open in the workspace:
1. Search the codebase for the exact components matching `sampleSelectors` from `issues`.
2. Patch components cleanly using semantic native HTML first (prefer `<button>` over `<div onClick>`, `<label for>` over `placeholder`, `:focus-visible` rings over `outline: none`).
3. Keep diffs minimal, preserve existing design tokens, and run the project's build/lint/test commands to confirm zero regressions.

### 4. Legal & Compliance Boundary
Always include this boundary note when delivering audit reports or draft VPAT 2.5 tables:
> *Automated WCAG 2.2 static code assessment and draft VPAT 2.5 / EN 301 549 evidence assembly for internal engineering and counsel review — does not constitute legal advice or formal legal certification.*
