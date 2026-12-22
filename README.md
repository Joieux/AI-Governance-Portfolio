# AI Governance Portfolio
## Automated Loan Underwriting System — Meridian Financial Services

**Practitioner:** Joyce Johnson<br>
**GitHub:** github.com/joieux<br>
**Platform:** [VerifyWise](https://cyberpros.verifywise.ai/)<br>
**Training Platform:** [Cyberpros Training](https://cyberprostraining.com)<br>
**Frameworks Applied:** EU AI Act · NIST AI RMF · ISO/IEC 42001<br>
**Status:** Completed — May 2026

---
## Executive Summary

I served as the **AI Governance Lead** for a fictional high-risk AI governance assessment involving Meridian Financial Services, a mid-sized financial services company piloting an automated loan underwriting system.

The system uses a third-party AI model, **CrediSure Credit Decision Engine v2.3**, to evaluate small business loan applications and produce one of three outcomes: auto-approve, auto-deny, or route to manual review.

**Decision: Conditional hold.** Production deployment is blocked until the required conditions in the [assessment summary](#governance-assessment-summary) are met.

---

## VerifyWise Dashboard

![VerifyWise Dashboard — Overview](./screenshots/VerifyWise%20Dashboard-1.png)

![VerifyWise Dashboard — Frameworks](./screenshots/VerifyWise%20Dashboard-2.png)

> *VerifyWise governance dashboard showing the Meridian Automated Loan Underwriting System assessment — AI governance score, incident status, use case and framework risks, vendor risks, ISO 42001 clause progress, NIST AI RMF controls, policy status, and model lifecycle.*

---

## Overview

This portfolio documents a complete AI governance assessment for a high-risk, 94% automated loan underwriting system at Meridian Financial Services, a fictional mid-sized financial services company. The work was completed using VerifyWise, an AI governance and compliance management platform.

The central governance question this project answers:

> **Should Meridian Financial Services approve production deployment of a 94% automated AI loan underwriting system?**

The project covers the full governance lifecycle — from use case registration and risk identification through vendor review, policy creation, evidence documentation, and deployment readiness assessment.

---

## Business Context

Meridian Financial Services offers small business loans, working capital loans, lines of credit, equipment financing, and merchant financing products. Under pressure to compete with faster fintech lenders, Meridian piloted an AI-powered underwriting system called the **Meridian Automated Loan Underwriting System**, powered by a third-party model from **CrediSure AI** (CrediSure Credit Decision Engine v2.3).

The system produces three outcomes:
- **Auto-approve**
- **Auto-deny**
- **Route to manual review**

Approximately **94% of applications are processed automatically**. Only 6% reach a human underwriter. This automation level is the central governance concern driving the entire assessment.

---

## Repository Structure

```
├── README.md                          ← This file
├── 01-framework/                      ← Organizational governance framework
├── 02-use-case/                       ← Use case registration and EU AI Act classification
├── 03-model-inventory/                ← Model inventory record (CrediSure Credit Decision Engine)
├── 04-dataset/                        ← Dataset record (Small Business Loan Underwriting Dataset)
├── 05-risk-register/                  ← Six required risks with mitigations and residual assessments
├── 06-training-registry/              ← AI governance training record
├── 07-evidence-documents/             ← Five governance evidence documents
├── 08-vendor-management/              ← CrediSure AI vendor record
├── 09-policy-manager/                 ← Three organizational AI policies
├── 10-incident-management/            ← Pre-production incident record
├── 11-iso-42001/                      ← ISO 42001 Clauses and Annexes assessment
├── 12-nist-ai-rmf/                    ← NIST AI RMF controls assessment
├── 13-eu-ai-act/                      ← EU AI Act requirements, CE Marking, and FRIA
├── 14-portfolio-report/               ← Generated VerifyWise portfolio report (PDF)
└── screenshots/                       ← VerifyWise platform screenshots
```

---

## Governance Work Completed

### Organizational Framework

Created an organizational-level AI governance framework in VerifyWise to track the governance assessment.

| Field | Value |
|---|---|
| **Title** | AI Governance Framework Assessment (Loan Underwriting System) |
| **Geography** | Global |
| **Status** | In Progress |
| **Applicable Regulations** | ISO/IEC 42001, NIST AI RMF |
| **Goal** | Evaluate whether Meridian has the governance structure, risk management process, controls, evidence, and oversight needed to support responsible deployment |

📁 [Framework details →](./01-framework/README.md)

---

### Use Case Registration (EU AI Act)

Registered the Meridian Automated Loan Underwriting System as a high-risk AI use case under the EU AI Act.

| Field | Value |
|---|---|
| **Use Case** | Meridian Automated Loan Underwriting System |
| **AI Risk Classification** | High Risk |
| **Role** | Deployer |
| **Target Industry** | Financial Services / Small Business Lending |
| **Approval Workflow** | High-Risk AI Use Case Approval Workflow |
| **Applicable Regulation** | EU AI Act |

The system qualifies as high-risk because it affects access to credit and may create financial, legal, fairness, explainability, and consumer harm risks.

📁 [Use case details →](./02-use-case/README.md)

---

###  Model Inventory

Documented the third-party AI model powering the underwriting system.

| Field | Value |
|---|---|
| **Provider** | CrediSure AI |
| **Model** | CrediSure Credit Decision Engine |
| **Version** | 2.3 |
| **Status** | Pending |
| **Hosting** | CrediSure AI Cloud |
| **Capabilities** | Recommendation, Prediction, Scoring, Risk assessment, Anomaly detection, Summarization |

Key limitation noted: Meridian does not have full visibility into training data, model architecture, feature weighting, or all validation results. Explainability is limited to vendor-provided reason codes.

📁 [Model inventory details →](./03-model-inventory/README.md)

---

### Dataset Record

Registered the dataset used to train and operate the underwriting model.

| Field | Value |
|---|---|
| **Dataset** | Small Business Loan Underwriting Dataset |
| **Version** | 1.0 |
| **Classification** | Confidential |
| **Type** | Training |
| **Contains PII** | Yes |
| **Status** | Draft |

Known biases documented: potential proxy bias through geography, industry classification, business age, credit history, thin credit files, cash-flow volatility, and historical repayment patterns.

📁 [Dataset details →](./04-dataset/README.md)

---

### Risk Register

Identified and assessed six governance risks for the system. Risks were sourced from the IBM AI Risk Database, MIT AI Risk Repository, and created as custom risks.

| # | Risk | Source | Inherent Level | Residual Level |
|---|---|---|---|---|
| 1 | Discriminatory lending outcomes | IBM AI Risk DB | Catastrophic / Possible | Medium-High |
| 2 | Proxy bias through credit and business variables | IBM AI Risk DB | Major / Likely | Medium |
| 3 | Weak explainability and incomplete reason codes | IBM AI Risk DB | Major / Possible | Medium |
| 4 | Accountability gaps in third-party AI deployment | MIT AI Risk Repo | Major / Possible | Low |
| 5 | Inaccurate automated denials | Custom | Major / Possible | Medium |
| 6 | Lack of meaningful human oversight | Custom | Catastrophic / Almost Certain | High |

Risk 6 — lack of meaningful human oversight — carries the highest inherent rating (Almost Certain / Catastrophic) because the 94% automation rate leaves minimal space for human review of most lending decisions.

📁 [Risk register details →](./05-risk-register/README.md)

---

### AI Training Registry

Documented planned governance training for the 12 stakeholders responsible for operating and overseeing the system.

| Field | Value |
|---|---|
| **Training Name** | High-Risk AI Loan Underwriting Governance Training |
| **Duration** | 2 hours |
| **Provider** | Meridian AI Governance Team |
| **Department** | AI Governance / Compliance / Risk |
| **Status** | Planned |
| **Number of People** | 12 |

Stakeholders include: AI Governance Lead, Compliance Reviewer, Model Risk Reviewer, Credit Risk Owner, Vendor Risk Owner, Security/Privacy Reviewer, Underwriting Manager, 3 Human Underwriters, Executive Approver, and Legal/Risk Advisor.

📁 [Training registry details →](./06-training-registry/README.md)

---

### Evidence Documents

Uploaded five governance evidence documents to the Meridian Loan Underwriting Evidence Pack in VerifyWise.

| # | Document |
|---|---|
| 1 | AI System Profile and Governance Intake Record |
| 2 | Third-Party Model and Vendor Governance Review |
| 3 | AI Risk Register and Mitigation Summary |
| 4 | Human Oversight, Exception Review, and Applicant Appeal Procedure |
| 5 | AI Governance Production Readiness Decision Memo |

📁 [Evidence documents →](./07-evidence-documents/)

---

### Vendor Management

Created a vendor record for CrediSure AI, the third-party model provider.

| Field | Value |
|---|---|
| **Vendor** | CrediSure AI |
| **What They Provide** | CrediSure Credit Decision Engine — credit risk scoring and underwriting decisioning model |
| **Review Status** | In Review |
| **Review Result** | Acceptable for limited production use only after Meridian receives and reviews model docs, fairness testing evidence, validation results, reason codes, security docs, and data terms |

📁 [Vendor record details →](./08-vendor-management/README.md)

---

### Organizational Policies

Created three core AI governance policies from VerifyWise policy templates.

| Policy | Status |
|---|---|
| AI Governance Policy | Under Review |
| AI Risk Management Policy | Draft |
| AI Vendor Risk Policy | Published |

These policies establish the minimum governance, risk management, and third-party oversight structure for the high-risk AI portfolio.

📁 [Policy details →](./09-policy-manager/README.md)

---

### Incident Management

Documented a pre-production incident involving a potential disparate approval-rate pattern identified during validation testing.

| Field | Value |
|---|---|
| **Incident Type** | Unexpected Behavior or Model Drift |
| **Severity** | Serious |
| **Status** | Open |
| **Model Version** | CrediSure Credit Decision Engine v2.3 — Pre-production Pilot |
| **Approval Status** | Pending |

The incident is connected to Risk 1 (discriminatory lending outcomes) and Risk 2 (proxy bias). No production decisions were made. Automated decisioning was paused pending investigation, fairness testing, proxy-variable analysis, and adverse impact review.

📁 [Incident record details →](./10-incident-management/README.md)

---

### ISO 42001 Clauses & Annexes

Completed five ISO/IEC 42001 clauses and three annex controls covering scope definition, governance roles, risk assessment, risk treatment, and management review.

| Control | Title | Status |
|---|---|---|
| Clause 4.3 | Determining the scope of the AI Management System | Implemented |
| Clause 5.3 | Organizational roles, responsibilities, and authorities | Implemented |
| Clause 6.1.2 | AI risk assessment | Implemented |
| Clause 6.1.3 | AI risk treatment | Implemented |
| Clause 9.3 | Management review | Implemented |
| Annex A.2 | Policies related to AI | Implemented |
| Annex A.6 | AI system life cycle | Implemented |
| Annex A.10 | Third-party and customer relationships | Implemented |

Annex A references follow the published ISO/IEC 42001:2023 numbering. VerifyWise displays its own numbers for the same areas (A.5.2, A.8, and A.11), which appear in the platform.

📁 [ISO 42001 details →](./11-iso-42001/README.md)

---

### NIST AI RMF Assessment

Completed four NIST AI RMF sub-functions covering human-AI oversight roles, system context, evaluation evidence planning, and prioritized risk treatment.

| Control | Function | Status |
|---|---|---|
| GOVERN 3.3.2 | Human-AI oversight roles and responsibilities | Implemented |
| MAP 1.1.1 | AI system purpose and context documentation | Implemented |
| MEASURE 2.2.1 | Test evidence and evaluation planning | Completed |
| MANAGE 1.1.2 | Prioritized AI risk treatment | Completed |

📁 [NIST AI RMF details →](./12-nist-ai-rmf/README.md)

---

### EU AI Act Assessment

Completed EU AI Act requirements, assessments, CE Marking conformity steps, and a Fundamental Rights Impact Assessment (FRIA).

**Requirements completed:** AI literacy and training (1.1), system risk controls documentation (6.4), AI system logging (6.9), explanation to affected persons (18.3)

**Assessments completed:** Project scope, risk management system, human oversight

**CE Marking:** High-risk classification confirmed (Annex III 5). Technical documentation compiled. Internal review and sign-off pending. Three policies linked.

**FRIA Deployment Decision:** Conditional hold — fairness testing, proxy-bias review, reason code validation, human oversight procedures, appeal handling, vendor obligations, security/privacy review, and monitoring thresholds must be completed before the hold can be lifted.

📁 [EU AI Act details →](./13-eu-ai-act/README.md)

---

### Portfolio Report

Generated the VerifyWise use case report for the Meridian Automated Loan Underwriting System and exported as a PDF.

| Field | Value |
|---|---|
| **Report** | Joyce_Johnson_AI_Governance_Portfolio_Report.pdf |
| **Format** | PDF |
| **Use Case** | Meridian Automated Loan Underwriting System |

📁 [Portfolio report →](./14-portfolio-report/)

---

## Governance Assessment Summary

**Decision: Conditional hold.** Based on the full assessment, Meridian is not ready for production deployment as of the assessment date. Deployment is blocked until all of the following conditions are met:

- Pre-production fairness testing and disparate impact analysis completed
- Denial reason codes validated against actual model outputs
- Human review triggers, override authority, and escalation procedures documented
- Vendor documentation reviewed (model card, validation evidence, security docs, data terms)
- Appeal and reconsideration process established and tested
- Monitoring thresholds and escalation rules configured
- Governance training completed for all 12 stakeholders

Once these conditions are met, the governance committee can review the evidence and decide whether to lift the hold for a limited, controlled pilot.

## Portfolio Conclusion

This project demonstrates my ability to evaluate a high-risk AI system from an AI governance, risk, and compliance perspective.

The Meridian Automated Loan Underwriting System offers business benefits, including faster decisions, improved consistency, and operational efficiency. However, because it affects access to credit and automates most decisions, it requires strong governance before deployment.

As AI Governance Lead, I recommended a conditional hold: the system should not go into production until Meridian completes the required fairness, explainability, human oversight, vendor, monitoring, privacy, and governance controls.

This project reflects how I would support responsible AI deployment in a real organization.

---

## Frameworks Applied

| Framework | Application in This Project |
|---|---|
| **EU AI Act** | Use case classification, high-risk AI obligations, deployer responsibilities |
| **NIST AI RMF** | Risk identification, risk assessment, governance structure, monitoring |
| **ISO/IEC 42001** | AI management system requirements, policy, training, documentation |

---

## Skills Demonstrated

`AI Risk Assessment` · `Model Risk Management` · `Fair Lending Compliance` · `Third-Party AI Vendor Risk` · `Governance Framework Design` · `EU AI Act` · `NIST AI RMF` · `ISO/IEC 42001` · `VerifyWise` · `Responsible AI` · `AI Policy` · `Bias and Fairness Controls` · `Explainability Assessment` · `Deployment Readiness Review` · `Incident Management` · `Fundamental Rights Impact Assessment (FRIA)` · `CE Marking` · `AI Lifecycle Governance`

---

## Disclaimer

This is a fictional educational portfolio project created for AI governance, risk, and compliance training. It does not represent legal advice, regulatory certification, credit decisioning advice, or an actual assessment of a real financial institution.

---

## License

© 2026 Joyce Johnson. Created in Cyber Pros' "Becoming an AI GRC Practitioner" training program. Program materials © Cyber Pros, used with permission.

This portfolio is licensed under the Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License.

You may share this work with attribution, but you may not use it commercially or distribute modified versions.

The license covers Joyce Johnson's work only. Cyber Pros program materials, including the document template, remain the property of Cyber Pros.

Screenshots, platform names, trademarks, and references to third-party services, including VerifyWise, remain the property of their respective owners.

See [LICENSE](./LICENSE) for details.

---

## About

**Joyce Johnson**  
AI Governance, Risk, and Compliance Practitioner  
📧 Joyce.AIGovernance@proton.me

🔗 linkedin.com/in/joyce-a-johnson
