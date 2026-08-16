# ServiceNow Export Guide for AI Readiness Audit

This guide shows you how to export the data needed for the AI Readiness Auditor.

## Quick Export (Minimum Viable)

If you're short on time, export these **5 tables** for a basic audit:

1. `sys_script` — Business Rules
2. `sys_security_acl` — ACLs
3. `sys_user_role` — Roles
4. `sys_user` — Users
5. `sys_db_object` — Tables

## Complete Export (Recommended)

For a full audit, export all tables below.

---

## Table-by-Table Export Instructions

### 1. Business Rules (`sys_script`)

**Navigation:** System Definition → Business Rules

**Filter:** `active = true` (or leave empty for all)

**Columns to include:**
- name
- table
- when
- action_insert
- action_update
- action_delete
- action_query
- filter_conditions
- script
- description
- sys_updated_on

**Export:** Right-click list header → Export → JSON

**Tip:** If you have >500 rules, use `sys_updated_on` filter to export in batches.

---

### 2. Flow Designer Flows (`sys_flow_cat`)

**Navigation:** Process Automation → Flow Designer → Flows

**Filter:** None (export all)

**Columns to include:**
- name
- description
- active
- sys_updated_on

**Note:** The actual flow logic is in `sys_hub_flow` and `sys_hub_action_instance`. Export these if possible:
- `sys_hub_flow` — Flow definitions
- `sys_hub_action_instance` — Flow actions

---

### 3. Script Includes (`sys_script_include`)

**Navigation:** System Definition → Script Includes

**Filter:** `active = true`

**Columns to include:**
- name
- api_name
- client_callable
- script
- description
- sys_updated_on

---

### 4. Client Scripts (`sys_script_client`)

**Navigation:** System Definition → Client Scripts

**Filter:** `active = true`

**Columns to include:**
- name
- table
- type
- script
- description
- sys_updated_on

---

### 5. ACLs (`sys_security_acl`)

**Navigation:** System Security → Access Control (ACL)

**Filter:** None (export all)

**Columns to include:**
- name
- operation
- type
- active
- description
- condition
- script
- sys_updated_on

**Important:** This is the most critical table for the audit. Include all records.

---

### 6. Roles (`sys_user_role`)

**Navigation:** User Administration → Roles

**Filter:** None

**Columns to include:**
- name
- description
- assignable_by
- sys_updated_on

---

### 7. User-Role Assignments (`sys_user_has_role`)

**Navigation:** System Definition → Tables → `sys_user_has_role` → List

**Filter:** None

**Columns to include:**
- user
- role
- inherited
- sys_updated_on

**Note:** This table can be large. If >10,000 records, filter by `user.active = true`.

---

### 8. Users (`sys_user`)

**Navigation:** User Administration → Users

**Filter:** None (include inactive users too)

**Columns to include:**
- user_name
- name
- email
- active
- locked_out
- sys_updated_on

**Privacy Note:** The audit does not analyze personal data. User records are checked for role assignments and active status only.

---

### 9. Tables (`sys_db_object`)

**Navigation:** System Definition → Tables

**Filter:** None

**Columns to include:**
- name
- label
- super_class
- sys_updated_on

---

### 10. Fields/Dictionary (`sys_dictionary`)

**Navigation:** System Definition → Dictionary

**Filter:** `internal_type != collection` (exclude table headers)

**Columns to include:**
- name
- element
- column_label
- internal_type
- mandatory
- max_length
- read_only
- sys_updated_on

---

### 11. Data Policies (`sys_data_policy`)

**Navigation:** System Policy → Data Policies

**Filter:** `active = true`

**Columns to include:**
- name
- description
- model_table
- active
- sys_updated_on

---

### 12. Attachments (`sys_attachment`)

**Navigation:** System Definition → Attachments

**Filter:** None

**Columns to include:**
- file_name
- table_name
- table_sys_id
- size_bytes
- sys_updated_on

**Note:** Export metadata only. Do not export file contents.

---

## Export Format

**Preferred:** JSON  
**Acceptable:** Excel (XLSX) or CSV

JSON preserves data types and nested structures better. Use JSON if possible.

---

## Handling Large Tables

If a table has >50,000 records:

1. Use `sys_updated_on` to export in date ranges:
   - `sys_updated_on >= 2024-01-01`
   - `sys_updated_on < 2024-01-01`

2. Or use `setLimit(50000)` in a Background Script and export via REST API.

3. For `sys_user_has_role`, filter by `user.active = true` to reduce size.

---

## After Export

1. Save all exports to a folder
2. Open Claude Desktop
3. Install the AI Readiness Auditor skill
4. Paste the exported data
5. Say: "Audit this instance for AI readiness"

---

## Need Help?

Contact: support@jxrlabs.app
