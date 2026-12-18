# Project 1: Enterprise Cybersecurity Risk Register (NIST CSF 2.0)

## Overview
This project is a practical Governance, Risk, and Compliance (GRC) risk register built for **CloudBridge Technologies**, a fictional 50-person cloud SaaS company. It demonstrates how an IT/GRC Analyst identifies, scores, prioritizes, and tracks cybersecurity risks using a structured **Likelihood × Impact** methodology mapped directly to **NIST CSF 2.0**.

* **Scope:** Corporate endpoints, cloud identity & SaaS apps, backups, third-party vendors, and IT operations
* **Framework Alignment:** NIST Cybersecurity Framework (CSF) 2.0 (`GV`, `ID`, `PR`, `DE`, `RS`, `RC`)
* **Skills Demonstrated:** Risk assessment & scoring, control gap analysis, remediation planning, stakeholder ownership, executive-ready reporting

---

## Risk Scoring Matrix

Each risk is scored on a 1–5 scale for both **Likelihood** and **Impact** (`Inherent Risk Score = Likelihood × Impact`):

| Score | Likelihood | Impact |
| :--- | :--- | :--- |
| **1** | Rare | Negligible |
| **2** | Unlikely | Minor |
| **3** | Possible | Moderate |
| **4** | Likely | Major |
| **5** | Almost Certain | Critical |

| Score Range | Risk Rating | Action Priority |
| :--- | :--- | :--- |
| **15 – 25** | 🔴 Critical | Immediate remediation required |
| **10 – 14** | 🟠 High | Prioritize within 30–60 days |
| **5 – 9** | 🟡 Medium | Address within 90 days |
| **1 – 4** | 🟢 Low | Monitor / accept with documented sign-off |

---

## Risk Register

| Risk ID | NIST CSF 2.0 Function | Risk Title | Risk Description (Cause → Event → Business Impact) | Likelihood | Impact | Score & Rating | Existing Controls | Remediation / Mitigation Plan | Owner | Target Date | Status |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- |
| **R-001** | Protect (`PR.AA`) | **No MFA Enforced on Admin Accounts** | Privileged cloud and SaaS accounts rely on password-only auth → Credential compromise enables full tenant takeover → Customer data breach, regulatory fines, loss of trust | 4 | 5 | **20** 🔴 Critical | Complex password policy (12+ chars) | Enforce phishing-resistant MFA across all privileged accounts and enable Conditional Access | IT / IAM Lead | Q1 2027 | Open |
| **R-002** | Protect (`PR.AA`) | **Delayed Offboarding / Orphaned Accounts** | Manual offboarding tickets between HR and IT → Former employees retain access to email, cloud apps, and files → Unauthorized access or data exfiltration | 4 | 4 | **16** 🔴 Critical | Manual ServiceNow offboarding tickets | Implement same-day automated deprovisioning workflow triggered by HR status change + quarterly access reviews | IT Operations / HR | Q1 2027 | In Progress |
| **R-003** | Govern (`GV.SC`) | **No Third-Party Vendor Security Reviews** | New SaaS tools are purchased by departments without IT review → Unvetted vendor suffers a breach exposing company data → Supply chain compromise & contractual liability | 4 | 4 | **16** 🔴 Critical | Basic procurement budget approval | Require IT Security review & Vendor Risk Questionnaire (VRQ) before signing new SaaS contracts | GRC / Procurement | Q2 2027 | Open |
| **R-004** | Identify (`ID.AM`) | **Incomplete Endpoint Inventory & Patching** | Remote employee laptops aren't consistently enrolled in endpoint management → Unpatched OS/software vulnerabilities are exploited → Ransomware or malware spread | 3 | 4 | **12** 🟠 High | Ad-hoc manual patching on some devices | Enforce mandatory MDM/endpoint enrollment and automated monthly patch compliance reporting | Endpoint Engineering | Q2 2027 | Open |
| **R-005** | Recover (`RC.RP`) | **Untested Cloud & File Backups** | Backups run automatically but restore procedures are never tested → Corrupted or incomplete backups fail during a ransomware event → Extended downtime and permanent data loss | 3 | 4 | **12** 🟠 High | Automated daily cloud backups | Conduct semi-annual backup restore tabletop test and document Recovery Time Objective (RTO) results | Infrastructure Lead | Q2 2027 | Open |
| **R-006** | Detect (`DE.CM`) | **Lack of Centralized Security Logging** | Logs are scattered across individual SaaS apps with 7-day retention → Attackers move undetected across accounts → Delayed incident detection and poor forensic visibility | 3 | 3 | **9** 🟡 Medium | Default platform logs (7-day retention) | Forward critical auth/audit logs to centralized logging with minimum 90-day retention & basic alerting | Security Ops | Q3 2027 | Open |
| **R-007** | Govern (`GV.PO`) | **Outdated Acceptable Use & AI Policy** | No formal guidance on using public generative AI tools → Employees paste proprietary code or customer PII into external AI tools → Intellectual property leakage / privacy violation | 3 | 3 | **9** 🟡 Medium | Legacy 2022 Acceptable Use Policy | Draft updated Acceptable Use & AI Governance Policy; require annual employee acknowledgment | GRC Analyst / Legal | Q2 2027 | In Progress |
| **R-008** | Respond (`RS.MA`) | **Unrehearsed Incident Response Plan** | Written Incident Response Plan exists but hasn't been tested → Confusion over roles and escalation paths during an active breach → Slow containment and higher recovery costs | 2 | 3 | **6** 🟡 Medium | Documented IR Plan PDF stored in wiki | Run an annual 1-hour phishing/ransomware tabletop exercise and update contact trees | Security Lead | Q3 2027 | Open |

---

## Executive Summary
* **Total Risks Identified:** 8
* **By Severity:** 🔴 3 Critical | 🟠 2 High | 🟡 3 Medium | 🟢 0 Low
* **Top Immediate Priority:** Enforcing MFA (`R-001`), automating offboarding (`R-002`), and establishing a lightweight vendor review gate (`R-003`)—these three controls address the highest likelihood-to-impact exposure at minimal cost.
