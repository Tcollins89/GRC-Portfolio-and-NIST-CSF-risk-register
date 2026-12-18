# Project 2: Cross-Framework Compliance Gap Analysis (NIST CSF 2.0, SOC 2 & ISO 27001:2022)

## Overview
This project demonstrates a core GRC skill: **Control Mapping & Evidence Reuse** ("test once, comply many"). Using **CloudBridge Technologies** (a fictional 50-person SaaS company), it maps 12 foundational IT and security controls across three major frameworks so one piece of audit evidence can satisfy multiple compliance requirements simultaneously.

* **Frameworks Mapped:**
  * **NIST CSF 2.0** (6 core functions: `GV`, `ID`, `PR`, `DE`, `RS`, `RC`)
  * **SOC 2** (AICPA Trust Services Criteria — Common Criteria `CC` series)
  * **ISO/IEC 27001:2022** (Annex A controls: `A.5` Organizational, `A.6` People, `A.7` Physical, `A.8` Technological)
* **Skills Demonstrated:** Cross-framework crosswalk mapping, gap identification, audit evidence collection, remediation prioritization

---

## Status Key
* 🟢 **Compliant** — Control is implemented, documented, and auditable
* 🟡 **Partial Gap** — Control exists informally or covers only part of the scope
* 🔴 **Non-Compliant** — Control is missing or undocumented; requires remediation

---

## Cross-Framework Gap Analysis Matrix

| ID | Control Area | Requirement Summary | NIST CSF 2.0 | SOC 2 (TSC) | ISO 27001:2022 | Current Status | Required Audit Evidence | Gap / Remediation Note |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| **C-01** | **Information Security Policies** | Written, approved, and annually reviewed security policies | `GV.PO-01` | `CC1.5`, `CC5.2` | `A.5.1` | 🟡 Partial Gap | Policy PDFs, version history, management sign-off | Legacy 2022 policies exist; need annual review and AI usage addendum |
| **C-02** | **Roles & Responsibilities** | Clearly assigned security and risk ownership across teams | `GV.RR-02` | `CC1.3`, `CC1.4` | `A.5.2` | 🟢 Compliant | Org chart, RACI matrix, job descriptions | Ownership documented in HR portal |
| **C-03** | **Third-Party / Vendor Risk** | Security vetting and ongoing review of SaaS and cloud vendors | `GV.SC` | `CC9.2` | `A.5.23` | 🔴 Non-Compliant | Vendor inventory, completed VRQs, vendor SOC 2 reports | Departments purchase SaaS tools without IT Security review gate |
| **C-04** | **Hardware & Software Asset Inventory** | Maintained inventory of all company laptops, servers, and SaaS apps | `ID.AM-01`, `ID.AM-02` | `CC6.1` | `A.5.9` | 🟡 Partial Gap | MDM/SCCM device export, SaaS license list | Office endpoints tracked; remote laptops inconsistently enrolled |
| **C-05** | **Multi-Factor Authentication (MFA)** | Strong MFA enforced for all email, cloud, and admin access | `PR.AA-01` | `CC6.1` | `A.5.17`, `A.8.5` | 🔴 Non-Compliant | IdP Conditional Access policy screenshot, MFA enrollment report | Password-only access still allowed on select admin accounts |
| **C-06** | **Access Provisioning & Offboarding** | Timely granting and same-day revocation of employee access | `PR.AA-01`, `PR.AA-05` | `CC6.2`, `CC6.3` | `A.5.15`, `A.5.18` | 🟡 Partial Gap | ServiceNow onboarding/offboarding tickets, HR termination logs | Manual ticket handoff causes 24–72 hr delays in account revocation |
| **C-07** | **Privileged Access Management** | Least privilege enforced; admin rights restricted and reviewed | `PR.AA-05` | `CC6.1`, `CC6.3` | `A.8.2` | 🟡 Partial Gap | Privileged user list, quarterly access review sign-off | Admin accounts documented, but no formal quarterly review cycle |
| **C-08** | **Security Awareness Training** | Mandatory annual phishing and security training for all staff | `PR.AT` | `CC1.4`, `CC2.2` | `A.6.3` | 🟢 Compliant | LMS completion report, training curriculum slides | 100% completion tracked for current full-time staff |
| **C-09** | **Anti-Malware & Patch Management** | Endpoint protection active and OS/app patches applied regularly | `PR.PS-05` | `CC7.1` | `A.8.7`, `A.8.8` | 🟡 Partial Gap | EDR dashboard export, monthly patch compliance report | Patch compliance reports missing for unenrolled remote devices |
| **C-10** | **Centralized Logging & Monitoring** | Security and authentication logs retained and monitored | `DE.AE-02`, `DE.CM` | `CC7.2` | `A.8.15`, `A.8.16` | 🔴 Non-Compliant | SIEM retention settings, sample alert tickets | Default 7-day SaaS logs only; no centralized 90+ day aggregation |
| **C-11** | **Incident Response Planning** | Documented IR plan with clear roles, escalation, and testing | `RS.MA-01` | `CC7.3`, `CC7.4` | `A.5.24` | 🟡 Partial Gap | Incident Response Plan PDF, tabletop exercise notes | Plan exists in wiki but has never been tested via tabletop |
| **C-12** | **Backup & Recovery Testing** | Automated backups with periodic restore testing | `RC.RP-01`, `RC.RP-05` | `A1.2` *(Availability)* | `A.5.29`, `A.5.30` | 🟡 Partial Gap | Backup job logs, documented restore test results | Daily backups run, but restore integrity is never tested |

---

## Summary Snapshot
* **Total Controls Assessed:** 12
* **Compliance Breakdown:**
  * 🟢 **Compliant:** 2 (17%)
  * 🟡 **Partial Gap:** 7 (58%)
  * 🔴 **Non-Compliant:** 3 (25%)
* **Key Takeaway:** Closing just the **3 🔴 Non-Compliant gaps** (`C-03` Vendor Risk, `C-05` MFA, `C-10` Centralized Logging) immediately addresses high-impact findings across **all three** frameworks at the same time—dramatically improving audit readiness for both U.S. (SOC 2 / NIST) and international (ISO 27001) customers.
