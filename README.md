# ServiceNow AI Readiness Auditor

A Claude Skill that analyzes your exported ServiceNow instance data and tells you whether it's ready for AI deployment.

## Why This Matters

ServiceNow bundled AI (Otto, Now Assist) into every tier. But turning it on with messy data, undocumented workflows, and security gaps is a recipe for unreliable AI output and compliance risk.

This tool does in 20 minutes what ServiceNow partners charge $50K+ to assess.

## What It Checks

| Category | Weight | What It Finds |
|----------|--------|---------------|
| **Data Quality** | 25% | Orphaned records, missing required fields, broken references, duplicates |
| **Workflow Documentation** | 25% | Undocumented Business Rules, Flows, Script Includes, Client Scripts |
| **Governance & Security** | 25% | Wildcard ACLs, over-privileged roles, missing table ACLs, inactive users with roles |
| **AI-Specific Risks** | 25% | Hardcoded credentials, PII exposure, eval()/new Function(), unsafe logging |

## Output

A scored maturity report (0-100, A-F grading) with:
- Executive summary and overall AI deployment recommendation
- Critical / High / Medium / Low findings with specific remediation steps
- Prioritized roadmap: Week 1 → Month 3
- Record counts and table names for every finding

## How to Use

1. **Export** your ServiceNow data (Business Rules, ACLs, Roles, Users, Tables, etc.)
2. **Paste** the exported data into Claude
3. **Ask:** "Audit this instance for AI readiness"
4. **Receive** a complete scored report

See `EXPORT-GUIDE.md` for step-by-step export instructions.

## Installation

### Claude Desktop / Claude Code

1. Download this repo as a ZIP
2. Extract the `ai-readiness-auditor/` folder
3. Go to **Settings → Capabilities → Skills**
4. Click **Upload skill** and select the folder

### ChatGPT Desktop

1. Download the ZIP
2. Extract the skill folder
3. Go to **Settings → Custom Instructions**
4. Paste the contents of `SKILL.md`

## Example Report

See `EXAMPLE-REPORT.md` for a complete sample audit using fictional data.

## Pricing

- **Standalone:** $15 on Gumroad
- **Bundle:** Included in the [ServiceNow AI Readiness Toolkit](https://jxrlabs.gumroad.com) ($49) — includes Story Forge, Script Forge, Access Forge, and AI Readiness Auditor

## Also From JXR Labs

- **PDI Bridge for Claude** — Connect Claude Desktop directly to your ServiceNow PDI for live record queries and script inspection
- **Story Forge** — Analyze user stories for completeness and platform fit
- **Script Forge** — Review scripts for bugs, performance, and security risks
- **Access Forge** — Audit ACLs and security configuration

## Support

- Product support: [support@jxrlabs.app](mailto:support@jxrlabs.app)
- Licensing: [sales@jxrlabs.app](mailto:sales@jxrlabs.app)

## Disclaimer

ServiceNow® is a trademark of ServiceNow, Inc. Claude™ is a trademark of Anthropic, PBC. This is an independent product not affiliated with either company.

---

© 2026 JXR Labs LLC.
