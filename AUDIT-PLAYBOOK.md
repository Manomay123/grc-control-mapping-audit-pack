# Audit Readiness Playbook & CAPA Remediation Log

## 1. Audit Evidence Collection & Sampling Standards
To ensure audit artifacts are defensible, repeatable, and ready for external assessors (ISO 27001 / SOC 2 / DPDP inquiries), all collected evidence must meet three quality criteria:
1. **Timestamped & Traceable:** Screenshots and system exports must display visible UTC/IST timestamps, system hostnames/account IDs, and the user who generated them.
2. **Population vs. Sample Basis:**
   * **Configuration Controls** (e.g., MFA, S3 Public Access Block, MDM encryption): Full population export or account-wide policy screenshot.
   * **Event-Driven Controls** (e.g., employee offboarding, patch SLAs, vendor onboarding): Random sample of **10% or minimum 5 records** across the audit period.
   * **Periodic Controls** (e.g., quarterly access reviews, backup restore drills): Signed sign-off records for every scheduled cycle in the review window.

---

## 2. Gap Assessment Summary
Out of **15 core controls** mapped across ISO/IEC 27001:2022, NIST CSF 2.0, SOC 2, and India's DPDP Act:
* **Implemented (10 controls / 66.7%):** Operating effectively with verifiable evidence.
* **Partially Implemented (3 controls / 20.0%):** Baseline exists, but formal cadence, documentation, or SLA tracking is incomplete.
* **Missing (2 controls / 13.3%):** Formal process or automated workflow not yet established.

---

## 3. Corrective and Preventive Action (CAPA) Log

| CAPA ID | Control Ref | Gap Finding | Root Cause | Corrective Action (Immediate Fix) | Preventive Action (Long-Term Guardrail) | Owner & Target Date | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CAPA-01** | `CTL-02` | Two legacy AWS IAM service accounts still retain `AdministratorAccess` policies; quarterly access reviews lack formal sign-off. | Rapid early-stage cloud provisioning without formal IAM permission templates. | Replace wildcard policies with scoped least-privilege IAM roles and complete a baseline user access audit. | Enforce IAM permission boundaries in Terraform/CI and schedule recurring calendar/Jira reminders for quarterly reviews. | Cloud Infra Lead (+14 Days) | In Progress |
| **CAPA-02** | `CTL-06` | Weekly vulnerability scans run on production hosts, but Critical CVEs lack tracked SLA remediation tickets. | Vulnerability scanner outputs were reviewed ad-hoc in Slack rather than routed into issue tracking. | Triage all open Critical/High CVEs and assign remediation tickets with 7-day and 30-day due dates. | Integrate scanner webhook directly with Jira to auto-create SLA-tagged tickets for Critical/High findings. | Security & Ops (+21 Days) | In Progress |
| **CAPA-03** | `CTL-08` | Draft Incident Response Plan exists, but breach notification steps (including DPDP reporting) have not been tested via tabletop exercise. | Engineering priorities delayed cross-functional incident simulation exercises. | Finalize escalation contact tree and conduct a 90-minute ransomware/data-leak tabletop drill with leadership. | Mandate semi-annual tabletop drills and update the IR runbook after every drill or real incident. | Security Lead (+30 Days) | Open |
| **CAPA-04** | `CTL-12` | SaaS tools are occasionally adopted by teams using corporate cards without prior security review or signed DPA. | No procurement gate linking software spend approvals to GRC vendor vetting. | Inventory all existing SaaS vendors, tier them by data sensitivity, and collect SOC 2 reports/DPAs for Tier 1 vendors. | Require GRC approval ticket in procurement workflow before any new SaaS contract or expense is approved. | GRC & Procurement (+45 Days) | Open |
| **CAPA-05** | `CTL-14` | Customer records remain in production/backup tables indefinitely after contract end; no automated deletion workflow exists. | Retention rules were never translated from legal terms into database lifecycle policies. | Publish a formal Data Retention Schedule and manually purge expired test/offboarded tenant records. | Build automated database TTL/deletion jobs and self-service erasure workflows logged for audit verification. | GRC & Data Eng (+60 Days) | Open |

---

## 4. Pre-Audit Readiness Checklist
* [x] Control crosswalk mapped across ISO 27001:2022, NIST CSF 2.0, SOC 2, and DPDP Act (`control-mapping.csv`).
* [x] Evidence artifacts and sampling standards defined per control domain.
* [ ] Close `CAPA-01` and `CAPA-02` (High-priority technical access and vulnerability gaps).
* [ ] Complete vendor inventory and SaaS tiering (`CAPA-04`).
* [ ] Execute leadership Incident Response tabletop drill and archive after-action report (`CAPA-03`).
