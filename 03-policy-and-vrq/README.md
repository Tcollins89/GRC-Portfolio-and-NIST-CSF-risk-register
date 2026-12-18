# Project 3: Information Security Policy & Vendor Risk Questionnaire (VRQ)

## Overview
This project delivers two core Governance, Risk, and Compliance (GRC) governance artifacts built for **CloudBridge Technologies**, a fictional 50-person cloud SaaS company:
1. **Access Control & Acceptable Use Policy (with AI Governance)** — Written in plain business language for all employees and contractors.
2. **Third-Party Vendor Risk Questionnaire (VRQ)** — A lightweight security vetting gate used by Procurement and IT Security before onboarding new SaaS vendors.

* **Framework Alignment:** NIST CSF 2.0 (`GV.PO`, `GV.SC`, `PR.AA`), SOC 2 (`CC6.1–6.3`, `CC9.2`), ISO/IEC 27001:2022 (`A.5.1`, `A.5.15`, `A.5.23`)
* **Skills Demonstrated:** Policy authoring, exception management, Third-Party Risk Management (TPRM), stakeholder communication

---

## Part 1: Access Control & Acceptable Use Policy

| Document Metadata | Details |
| :--- | :--- |
| **Policy ID** | `POL-SEC-001` |
| **Version** | 1.0 |
| **Owner** | IT Security & GRC Team |
| **Review Cycle** | Annual |
| **Audience** | All employees, contractors, and third-party users |

### 1. Purpose
To ensure company systems, cloud applications, and customer data are accessed only by authorized individuals using approved devices and secure practices.

### 2. Access Control Standards
* **Least Privilege:** Users are granted only the minimum access required to perform their job duties. Requests for elevated permissions must be submitted via **ServiceNow** and approved by the user's manager and system owner.
* **Multi-Factor Authentication (MFA):** MFA is mandatory for all corporate email, cloud identity, VPN, and administrative accounts. Password-only access is prohibited.
* **Onboarding & Offboarding (JML):** Access is provisioned upon verified HR start date and revoked **same-day** upon termination or role transfer.
* **Quarterly Access Reviews:** System owners must review and re-certify privileged and sensitive application access every 90 days.

### 3. Acceptable Use & Generative AI Rules
* **Approved Devices:** Company data may only be stored or processed on IT-managed endpoints enrolled in endpoint management (MDM/SCCM).
* **Public Generative AI Tools:** Employees **must not** paste customer Personally Identifiable Information (PII), credentials, API keys, proprietary source code, or confidential contracts into unapproved public AI tools. Only IT-approved enterprise AI workspaces may be used for internal work.
* **Reporting:** Suspected phishing emails, lost devices, or accidental data exposure must be reported to IT Security immediately.

### 4. Policy Exceptions & Compliance
Exceptions to this policy must be submitted in writing with a clear business justification, compensating control, and expiration date (maximum 90 days). Exceptions are tracked in the **Risk Register** and reviewed quarterly by leadership.

---

## Part 2: Third-Party Vendor Risk Questionnaire (VRQ)

**Instructions:** Required for any new SaaS tool, cloud provider, or contractor that stores, processes, or accesses company or customer data.

| # | Category | Security Question | Vendor Response (`Yes` / `No` / `Partial`) | Evidence Required / Notes | Risk Level if `No` |
| :--- | :--- | :--- | :---: | :--- | :---: |
| **1** | **Assurance** | Do you hold a current **SOC 2 Type II** report or **ISO/IEC 27001** certification? | | Attach latest report or certificate | 🔴 High |
| **2** | **Identity & Access** | Do you support **SSO (SAML/OIDC)** and enforce **MFA** for all user and admin logins? | | Link to admin security documentation | 🔴 High |
| **3** | **Encryption** | Is customer data encrypted both **in transit (TLS 1.2+)** and **at rest (AES-256)**? | | Describe encryption standards | 🔴 High |
| **4** | **Data Ownership** | Where is customer data hosted (country/region), and how is it deleted upon contract termination? | | Confirm data residency & deletion SLA | 🟠 Medium |
| **5** | **Incident Response** | Do you have a documented Incident Response Plan and notify customers within **72 hours** of a breach? | | Provide breach notification SLA | 🔴 High |
| **6** | **Vulnerability Mgmt** | Do you perform at least **annual third-party penetration testing** and regular vulnerability scanning? | | Share executive summary / attestation | 🟠 Medium |
| **7** | **Backups & DR** | Are automated backups maintained and **restore-tested** at least annually? | | State RPO / RTO targets | 🟠 Medium |
| **8** | **AI / Model Training** | Is customer data excluded from training your public or shared **AI/ML models** by default? | | Cite privacy addendum or opt-out terms | 🟠 Medium |
| **9** | **Subprocessors** | Do you maintain an up-to-date list of third-party subprocessors? | | Provide URL or attachment | 🟡 Low |

### Vendor Approval Decision Gate
* **Approved:** Zero `No` responses on High-risk items; current SOC 2 Type II or ISO 27001 verified.
* **Conditional Approval:** Minor gaps documented with compensating controls and tracked in the **Risk Register**.
* **Rejected / Escalate:** Unresolved `No` responses on MFA, Encryption, Breach Notification, or Data Privacy.
