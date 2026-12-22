# ISO 42001 Clauses & Annexes Assessment

**Platform:** VerifyWise → Framework → ISO 42001 → Clauses & Annexes

## Overview

Five ISO/IEC 42001 clauses and three Annex A control areas were assessed for the Meridian Automated Loan Underwriting System. These controls establish the AI management system requirements for scope, roles, risk assessment, risk treatment, and management review.

---

## Clauses Completed

| Clause | Title | Status | Owner |
|---|---|---|---|
| 4.3 | Determining the scope of the AI Management System | Implemented | AI Governance Lead |
| 5.3 | Organizational roles, responsibilities, and authorities | Implemented | AI Governance Lead |
| 6.1.2 | AI risk assessment | Implemented | AI Governance Lead |
| 6.1.3 | AI risk treatment | Implemented | AI Governance Lead |
| 9.3 | Management review | Implemented | Executive Approver |

---

## Clause Summaries

### 4.3 — Determining the Scope of the AI Management System

The scope covers the governance of the Meridian Automated Loan Underwriting System, including the small business lending use case, CrediSure AI vendor model, underwriting dataset, automated approval and denial workflows, human review process, risk register, evidence pack, policies, vendor governance, and production readiness decision. The scope excludes consumer mortgage lending, personal loans, insurance eligibility, employment screening, and any future use outside small business loan underwriting.

**Evidence attached:** AI System Profile and Governance Intake Record

---

### 5.3 — Organizational Roles, Responsibilities, and Authorities

Meridian has assigned core AI governance responsibilities for the loan underwriting system. The AI Governance Lead coordinates governance review, evidence collection, and approval readiness. The Credit Risk Owner owns underwriting policy and decision thresholds. The Compliance Reviewer reviews fair lending, explainability, and applicant impact concerns. The Model Risk Reviewer reviews model limitations, validation evidence, monitoring, and reason code reliability. The Vendor Risk Owner reviews third-party obligations for CrediSure AI. The Security / Privacy Reviewer reviews data protection and API security. The Executive Approver provides final production approval, conditional approval, delay, or rejection.

**Evidence attached:** AI Governance Production Readiness Decision Memo

---

### 6.1.2 — AI Risk Assessment

Meridian completed a focused AI risk assessment identifying six priority AI risks: discriminatory lending outcomes, proxy bias through credit and business variables, weak explainability and incomplete reason codes, accountability gaps in third-party AI deployment, inaccurate automated denials, and lack of meaningful human oversight. Each risk is documented with source, owner, lifecycle phase, likelihood, severity, current risk level, mitigation status, residual risk, and recommendation.

---

### 6.1.3 — AI Risk Treatment

Meridian documented risk treatment actions for all six priority risks. Required treatments include fairness testing, proxy-bias review, reason code validation, human review triggers, appeal and reconsideration procedures, vendor due diligence, audit logging, monitoring thresholds, incident escalation, and governance committee approval. Residual risk may be accepted only after required controls are completed, evidence is reviewed, and executive approval is obtained.

---

### 9.3 — Management Review

Management review is represented by the production readiness decision process. Leadership must review the AI system profile, vendor/model review, risk register, human oversight procedure, evidence gaps, residual risks, and final governance recommendation before production approval. Open items include fairness testing, proxy-bias analysis, reason code validation, security/privacy review, monitoring thresholds, vendor obligations, training completion, and governance committee sign-off.

**Evidence attached:** AI Governance Production Readiness Decision Memo

---

## Annexes Completed

| Annex | Title | Status | Owner |
|---|---|---|---|
| A.2 | Policies related to AI | Implemented | AI Governance Lead |
| A.6 | AI system life cycle | Implemented | AI Governance Lead |
| A.10 | Third-party and customer relationships | Implemented | Vendor Risk Owner |

Annex A references follow the published ISO/IEC 42001:2023 numbering. VerifyWise displays its own numbers for the same areas (A.5.2, A.8, and A.11), which appear in the platform.

---

## Annex Summaries

### A.2 — Policies Related to AI

Meridian has established an AI governance framework for the loan underwriting system that includes an approval workflow, defined governance roles, three core AI policies, risk register, evidence pack, human oversight procedure, vendor review, framework assessments, and production readiness decision memo. The framework supports review of high-risk AI systems before production deployment and requires executive approval before the system can be used in production.

**Evidence attached:** AI Governance Production Readiness Decision Memo

---

### A.6 — AI System Life Cycle

Meridian manages the AI system lifecycle through documented intake, use case registration, model inventory, dataset registration, vendor review, risk assessment, evidence collection, human oversight planning, framework assessment, and production readiness review. The system is currently in pre-production pilot status. Production deployment is on conditional hold pending fairness testing, proxy-bias review, reason code validation, security/privacy review, monitoring thresholds, vendor obligations, and governance committee sign-off.

**Evidence attached:** AI System Profile and Governance Intake Record

---

### A.10 — Third-Party and Customer Relationships

Meridian has identified CrediSure AI as the third-party vendor providing the CrediSure Credit Decision Engine. Third-party AI risks include limited model transparency, dependency on vendor reason codes, incomplete validation evidence, model update risk, accountability gaps, security/privacy risk, and vendor monitoring obligations. Meridian requires vendor documentation, validation evidence, fairness testing support, reason code methodology, security documentation, audit support, incident notification, and model change notification before production deployment.

---

## Screenshot

![ISO 42001 Clauses and Annexes](../screenshots/11-iso-42001.png)

> *This screenshot shows the three must-have ISO 42001 Annex control areas completed for the Meridian Automated Loan Underwriting System: policies related to AI, AI system life cycle, and third-party relationships. The numbers on screen are VerifyWise's own. The screenshot was taken in May 2026; the status tables above are current.*
