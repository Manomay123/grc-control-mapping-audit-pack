# Multi-Framework Control Mapping & Audit Readiness Pack

A compliance crosswalk, gap assessment, and audit readiness package designed for **CloudPulse Analytics** (a fictional 45-person remote B2B SaaS organization), demonstrating how unified internal controls satisfy **ISO/IEC 27001:2022**, **NIST CSF 2.0**, **SOC 2**, and **India's Digital Personal Data Protection (DPDP) Act**.

## Project Objectives
* Apply a **"Test Once, Comply Many"** methodology by mapping **15 core technical and administrative controls** across multiple regulatory and security frameworks.
* Define concrete, verifiable **audit evidence artifacts** and population/sample testing standards for each control domain.
* Conduct an internal **Gap Assessment** and track remediation through a structured **Corrective and Preventive Action (CAPA) Log**.

---

## Compliance Readiness Snapshot

| Implementation Status | Control Count | Share | Remediation Priority |
| :--- | :---: | :---: | :--- |
| **Implemented** | 10 | 66.7% | Maintain evidence collection & periodic reviews |
| **Partially Implemented** | 3 | 20.0% | Formalize SLAs, quarterly sign-offs & tabletop drills (`CAPA-01` to `CAPA-03`) |
| **Missing** | 2 | 13.3% | Establish vendor onboarding gates & automated data erasure (`CAPA-04` to `CAPA-05`) |
| **Total Controls Mapped** | **15** | **100%** | — |

### Key Remediation Priorities (CAPA Highlights)
* **`CAPA-01` (IAM Least Privilege — `CTL-02`):** Replace legacy wildcard AWS IAM permissions with scoped RBAC roles and enforce signed quarterly access reviews.
* **`CAPA-02` (Vulnerability SLA Tracking — `CTL-06`):** Automate Jira ticket creation from weekly vulnerability scans to enforce a 7-day patch SLA for Critical CVEs.
* **`CAPA-04` (Third-Party Risk Gate — `CTL-12`):** Introduce a mandatory GRC security review and DPA check into SaaS procurement workflows.

---

## Repository Structure
* [`control-mapping.csv`](./control-mapping.csv) — 15-control crosswalk mapping internal safeguards to ISO 27001:2022, NIST CSF 2.0, SOC 2, and DPDP Act clauses, along with implementation status and required evidence.
* [`AUDIT-PLAYBOOK.md`](./AUDIT-PLAYBOOK.md) — Audit evidence quality criteria, sampling rules, gap summary, CAPA remediation tracker, and pre-audit readiness checklist.
