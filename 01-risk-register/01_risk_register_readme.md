# Project 01: Enterprise Information Security Risk Register

**Document ID:** `GRC-RR-2026-01`  
**Entity:** AetherFlow Logistics Inc.  
**Frameworks & Standards:** NIST SP 800-30 Rev. 1, NIST CSF 2.0 (Function → Category → Subcategory), NIST SP 800-53 Rev. 5  
**Status:** Completed (Q4 2026 Baseline Review)

---

## 1. Overview & Purpose

This directory contains the anchor governance artifact for the **AetherFlow Logistics Inc.** GRC Capstone Portfolio. Modeled on **NIST SP 800-30 Rev. 1**, this Enterprise Information Security Risk Register evaluates 10 high-priority operational and technical risk scenarios (`RSK-001` through `RSK-010`) across AetherFlow’s hybrid cloud e-commerce, Enterprise Resource Planning (ERP), warehouse fulfillment, and third-party Managed Service Provider (MSP) environment.

Every downstream deliverable in this portfolio—including the **Core Security Policies** (`02-policies/`), **Incident Response Runbook** (`03-ir-runbook/`), and **Cloud Architecture Control Map** (`04-cloud-control-map/`)—cross-references the Risk IDs, control requirements, and residual risk targets established here.

---

## 2. Directory Contents

* **`README.md`** — Executive overview, scoring methodology, risk posture summary, and traceability guide.
* **`risk_register_aetherflow.pdf`** — Formatted executive and audit-ready report containing organizational context, scoring criteria, the 5 × 5 risk matrix, all 10 risk scenarios, governance rules, and normative references.
* **`risk_register_aetherflow.csv`** — Machine-readable tabular export of `RSK-001` through `RSK-010` for filtering, tracking remediation SLAs, and auditing control evidence.

---

## 3. Assessment Methodology

1. **Threat & Vulnerability Pairing:** Each scenario links a credible threat event to an architectural, procedural, or third-party vulnerability and defines its concrete business impact on order-to-cash fulfillment, customer PII, or regulatory standing.
2. **5 × 5 Qualitative-Quantitative Scoring:**  
   $$\text{Risk Score} = \text{Likelihood (1–5)} \times \text{Impact (1–5)}$$
   * **Critical (`20–25`):** Immediate executive escalation; remediate within 15–30 days.
   * **High (`12–16`):** Senior management action plan required; remediate within 60 days.
   * **Moderate (`6–10`):** Within organizational risk tolerance (`<= 9`) if monitored; remediate within 90–120 days.
   * **Low (`1–5`):** Accept or address during routine maintenance cycles.
3. **Full NIST CSF 2.0 Traceability:** Every scenario is mapped across all three tiers of the NIST CSF 2.0 Core (**Function → Category → Subcategory**) alongside corresponding **NIST SP 800-53 Rev. 5** controls.
4. **Evidence-Based Residual Risk Reduction:** Residual scores reflect remaining exposure *after* treatment and are only lowered once the GRC team verifies defined **Audit Verification Evidence** (e.g., IdP policy exports, firewall ACLs, or signed backup restore logs).

---

## 4. Summary of Prioritized Risk Scenarios

| Risk ID | Asset / Process | NIST CSF 2.0 Mapping (Func / Cat / Subcat) | Inherent Risk | Target Residual | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **RSK-001** | Cloud ERP & Remote Admin | `PR` / `PR.AA` / `PR.AA-03` | **25 (Critical)** | **10 (Moderate)** | IT Infrastructure Lead |
| **RSK-002** | MSP Privileged Access | `GV`, `PR` / `GV.SC`, `PR.AA` / `GV.SC-05`, `PR.AA-05` | **20 (Critical)** | **8 (Moderate)** | VP of IT & Legal Counsel |
| **RSK-003** | Backup Infrastructure | `PR`, `RC` / `PR.IR`, `RC.RP` / `PR.IR-03`, `RC.RP-03` | **20 (Critical)** | **5 (Low)** | Systems Engineering Lead |
| **RSK-004** | Corporate & Warehouse LAN | `PR`, `ID` / `PR.IR`, `ID.AM` / `PR.IR-01`, `ID.AM-01` | **16 (High)** | **6 (Moderate)** | Network Security Engineer |
| **RSK-005** | On-Premises File Server | `ID`, `PR` / `ID.RA`, `PR.PS` / `ID.RA-01`, `PR.PS-02` | **16 (High)** | **3 (Low)** | Systems Engineering Lead |
| **RSK-006** | Customer Order Reporting | `PR` / `PR.DS` / `PR.DS-01`, `PR.DS-02` | **12 (High)** | **6 (Moderate)** | Data Governance & Ops Mgr |
| **RSK-007** | Identity Lifecycle (Offboarding) | `PR` / `PR.AA` / `PR.AA-02` | **12 (High)** | **4 (Low)** | IAM Lead & HR Director |
| **RSK-008** | Security Telemetry & SIEM | `DE`, `RS` / `DE.CM`, `DE.AE` / `DE.CM-09`, `DE.AE-02` | **12 (High)** | **6 (Moderate)** | Security Operations Lead |
| **RSK-009** | ERP–WMS API Integration | `ID`, `RS`, `RC` / `ID.AM`, `RC.RP` / `ID.AM-08`, `RC.RP-01` | **9 (Moderate)** | **4 (Low)** | Director of Warehouse Ops |
| **RSK-010** | Workforce Phishing Resilience | `PR`, `GV` / `PR.AT` / `PR.AT-01`, `PR.AT-02` | **9 (Moderate)** | **4 (Low)** | GRC & Security Awareness Lead |

---

## 5. Governance & Exception Handling

* **Risk Tolerance Threshold:** Any risk scoring **High (`12–16`)** or **Critical (`20–25`)** exceeds AetherFlow’s tolerance baseline (`Moderate <= 9`) and requires active treatment or a time-bound (maximum 90-day) **Risk Exception** co-signed by the CISO and COO.
* **Review Cadence:** Bi-weekly remediation tracking in GRC governance reviews, with full register re-baselining semi-annually or immediately following a major system change or security incident.