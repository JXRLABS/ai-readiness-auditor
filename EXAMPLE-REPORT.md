# ServiceNow AI Readiness Report

**Instance:** DEV12345 (Personal Developer Instance)  
**Date:** August 16, 2026  
**Auditor:** JXR Labs AI Readiness Auditor v1.0  

---

## Executive Summary

**Overall Score:** 59 / **Grade: F**

**AI Deployment Recommendation:** BLOCKED

This instance has critical data quality and AI-specific risk issues that must be resolved before any AI deployment. The most severe findings include hardcoded credentials in production scripts, wildcard ACLs granting unrestricted access, and significant data integrity problems.

| Category | Score | Grade | Status |
|----------|-------|-------|--------|
| Data Quality | 72 | C | Conditional |
| Workflow Documentation | 45 | D | Blocked |
| Governance & Security | 81 | B | Ready for Pilot |
| AI-Specific Risks | 38 | F | Blocked |

---

## Critical Findings (Fix Before Any AI Deployment)

| # | Finding | Category | Impact | Fix Effort |
|---|---------|----------|--------|------------|
| 1 | **Hardcoded API key in Script Include `IncidentUtils`** — Line 23 contains `var apiKey = "sk-live-abc123xyz789"` | AI-Specific Risks | AI context window could expose this credential in responses or logs. Immediate security breach risk. | 30 min |
| 2 | **Wildcard ACL on `sys_user` table** — ACL `sys_security_acl.1234567890` has `name="*"` with `operation=read`, granting read access to all tables | Governance & Security | AI tools querying user data would bypass all table-level restrictions. Complete data exposure. | 15 min |
| 3 | **PII fields without encryption** — `sys_user.email`, `sys_user.phone`, and `sys_user.home_phone` contain personal data with no encryption context or field-level ACLs | AI-Specific Risks | AI training or inference could surface personal data in responses. GDPR/privacy violation risk. | 2 hours |
| 4 | **Orphaned incident records** — 47 incident records reference non-existent `assignment_group` sys_ids | Data Quality | AI recommendations based on assignment patterns would be incorrect. Reporting unreliable. | 1 hour |

---

## High-Priority Fixes (Fix Before Pilot)

| # | Finding | Category | Impact | Fix Effort |
|---|---------|----------|--------|------------|
| 5 | **Undocumented Business Rules** — 23 of 89 active Business Rules have empty `description` fields | Workflow Documentation | AI cannot understand intent of undocumented rules. May suggest changes that break logic. | 4 hours |
| 6 | **Inactive users with active roles** — 12 users with `active=false` still hold `itil` and `asset` roles | Governance & Security | AI may reference these users in assignments or notifications. Security audit failure. | 30 min |
| 7 | **Missing table ACLs** — `u_custom_app_table` has zero explicit ACL records | Governance & Security | AI accessing this table would have unrestricted access. Data exposure risk. | 45 min |
| 8 | **eval() in Client Script** — `incident_onLoad` script uses `eval(g_form.getValue('custom_json'))` | AI-Specific Risks | Code injection vulnerability. AI-generated inputs could execute arbitrary code. | 1 hour |
| 9 | **Duplicate CI records** — 34 Configuration Items in `cmdb_ci` have identical name + serial_number combinations | Data Quality | AI asset recommendations would be ambiguous. CMDB integrity compromised. | 2 hours |
| 10 | **Undocumented Flows** — 8 of 15 active Flow Designer flows have empty `description` fields | Workflow Documentation | AI cannot understand flow purpose. May suggest incorrect modifications. | 2 hours |

---

## Medium-Priority Fixes (Fix Before Production)

| # | Finding | Category | Impact | Fix Effort |
|---|---------|----------|--------|------------|
| 11 | **Missing required fields** — `incident.short_description` has 8% empty values despite being mandatory | Data Quality | AI incident summaries would be incomplete. Data quality score degraded. | 1 hour |
| 12 | **Hardcoded sys_id in Business Rule** — `AutoAssignGroup` references `sys_id: abc123...` directly | Governance & Security | Rule breaks when promoted to other instances. Maintenance burden. | 30 min |
| 13 | **Unsafe logging** — 14 scripts use `gs.print()` instead of `gs.info()` | AI-Specific Risks | Debug output may leak sensitive data in logs. Not a direct breach but poor hygiene. | 1 hour |
| 14 | **Missing Data Policies** — `u_employee_data` table has no Data Policy rules | AI-Specific Risks | No enforcement of data validation. AI may work with inconsistent data. | 1 hour |
| 15 | **Stale Business Rules** — 11 rules not modified since 2022 | Workflow Documentation | May contain outdated logic. Should be reviewed for relevance. | 2 hours |

---

## Low-Priority Observations

| # | Finding | Category | Note |
|---|---------|----------|------|
| 16 | **Table bloat** — `sys_audit` has 2.3M rows with no archival strategy | Data Quality | Not blocking, but slows queries. Consider archival policy. |
| 17 | **Roles with no active users** — `legacy_contractor` role has zero assignments | Governance & Security | Safe to deactivate. Reduces role sprawl. |
| 18 | **Missing audit fields** — `u_custom_request` table lacks `sys_created_by` | AI-Specific Risks | Limits traceability. Add standard audit fields. |
| 19 | **Undocumented Script Includes** — 31 of 67 Script Includes lack header comments | Workflow Documentation | Makes maintenance harder. Add JSDoc-style headers. |

---

## Remediation Roadmap

### Week 1 — Critical Fixes (Must Complete)
- [ ] Remove hardcoded API key from `IncidentUtils` Script Include. Use GlideEncrypter or system properties.
- [ ] Delete or restrict wildcard ACL `sys_security_acl.1234567890` on `sys_user`.
- [ ] Add field-level ACLs to `sys_user.email`, `.phone`, `.home_phone`. Consider encryption for PII fields.
- [ ] Fix 47 orphaned incident records — reassign to valid groups or delete.

### Weeks 2-4 — High-Priority Fixes
- [ ] Add descriptions to 23 undocumented Business Rules.
- [ ] Remove roles from 12 inactive users.
- [ ] Create ACLs for `u_custom_app_table` (read for itil, write for admin).
- [ ] Replace `eval()` in `incident_onLoad` with `JSON.parse()` with validation.
- [ ] Deduplicate 34 CI records — merge or delete duplicates.
- [ ] Add descriptions to 8 undocumented Flows.

### Month 2 — Medium-Priority Fixes
- [ ] Populate missing `incident.short_description` values or adjust mandatory setting.
- [ ] Replace hardcoded sys_id in `AutoAssignGroup` with dynamic lookup.
- [ ] Replace `gs.print()` with `gs.info()` / `gs.warn()` / `gs.error()` in 14 scripts.
- [ ] Create Data Policy for `u_employee_data` table.
- [ ] Review and update 11 stale Business Rules from 2022.

### Month 3 — Low-Priority + Ongoing Monitoring
- [ ] Implement archival policy for `sys_audit` table.
- [ ] Deactivate `legacy_contractor` role.
- [ ] Add audit fields to `u_custom_request`.
- [ ] Add header comments to 31 Script Includes.
- [ ] Schedule quarterly re-audit to catch drift.

---

## Detailed Findings by Category

### Data Quality (Score: 72 / Grade: C)

**Strengths:**
- Core tables (incident, problem, change_request) have good referential integrity
- Most mandatory fields are populated (>92%)
- No significant stale data in active workflow tables

**Issues Found:**

**Orphaned Records (High):**
- `incident` table: 47 records with invalid `assignment_group` references
- `cmdb_ci` table: 12 records with invalid `location` references
- **Fix:** Run cleanup script to identify and reassign orphans. Query: `assignment_group=NULL^ORassignment_groupISEMPTY` combined with reference validation.

**Duplicate Records (Medium):**
- `cmdb_ci`: 34 duplicates (same `name` + `serial_number`)
- **Fix:** Use `GROUP BY name, serial_number HAVING COUNT(*) > 1` to identify. Merge or delete.

**Missing Required Fields (Medium):**
- `incident.short_description`: 8% empty (156 of 1,947 records)
- **Fix:** Populate missing values or adjust dictionary mandatory setting if not truly required.

### Workflow Documentation (Score: 45 / Grade: D)

**Strengths:**
- Recent Business Rules (2024-2025) generally have descriptions
- Flow Designer flows created via templates have basic documentation

**Issues Found:**

**Undocumented Business Rules (High):**
- 23 of 89 active rules have empty `description`
- Worst offenders: `AutoAssignGroup`, `SetPriority`, `PortalValidation`
- **Fix:** Add descriptions explaining: purpose, when it fires, what it modifies, and any dependencies.

**Undocumented Flows (High):**
- 8 of 15 active flows have empty `description`
- **Fix:** Add descriptions and consider attaching flow diagrams.

**Undocumented Script Includes (Medium):**
- 31 of 67 Script Includes lack header comments
- **Fix:** Add JSDoc headers: `@description`, `@param`, `@returns`, `@example`

### Governance & Security (Score: 81 / Grade: B)

**Strengths:**
- Most tables have explicit ACLs
- Role hierarchy is reasonably flat
- No obvious privilege escalation paths

**Issues Found:**

**Wildcard ACL (Critical):**
- `sys_security_acl.1234567890`: `name="*"`, `operation=read`, `active=true`
- **Fix:** Delete or restrict to specific table. Wildcard ACLs are never justified in production.

**Inactive Users with Roles (High):**
- 12 inactive users retain `itil`, `asset`, or `catalog` roles
- **Fix:** Deactivate `sys_user_has_role` records for inactive users.

**Missing Table ACLs (High):**
- `u_custom_app_table`: zero ACLs
- **Fix:** Create minimum ACL set: read for `itil`, write for `admin`.

### AI-Specific Risks (Score: 38 / Grade: F)

**Strengths:**
- No `eval()` in server-side scripts
- Most API calls use proper authentication patterns

**Issues Found:**

**Hardcoded Credentials (Critical):**
- `IncidentUtils` Script Include, line 23: `var apiKey = "sk-live-abc123xyz789"`
- **Fix:** Move to system property or credential store. Use `gs.getProperty('api.key')`.

**PII Exposure (High):**
- `sys_user.email`, `.phone`, `.home_phone`: no encryption, no field ACLs
- **Fix:** Add field-level ACLs. Consider platform encryption for PII fields.

**eval() in Client Script (High):**
- `incident_onLoad` Client Script: `eval(g_form.getValue('custom_json'))`
- **Fix:** Replace with `JSON.parse()` wrapped in try/catch with validation.

**Unsafe Logging (Medium):**
- 14 scripts use `gs.print()` — may leak data in logs
- **Fix:** Replace with `gs.info()` for general, `gs.warn()` for issues, `gs.error()` for failures.

**Missing Data Policies (Medium):**
- `u_employee_data`: no Data Policy rules
- **Fix:** Create policies for mandatory fields and data validation.

---

## Appendix: Re-audit Checklist

After completing fixes, re-export these tables and re-run the audit:

- [ ] `sys_script` (Business Rules)
- [ ] `sys_security_acl` (ACLs)
- [ ] `sys_user_has_role` (User-role assignments)
- [ ] `sys_script_include` (Script Includes)
- [ ] `sys_script_client` (Client Scripts)
- [ ] `sys_dictionary` (Fields)

Target score for production AI deployment: **80+ (Grade B)**

---

*Report generated by JXR Labs AI Readiness Auditor.*  
*For questions: support@jxrlabs.app*  
*Want live instance analysis? Check out PDI Bridge for Claude: https://jxrlabs.gumroad.com/l/servicenow-pdi-bridge-claude*
