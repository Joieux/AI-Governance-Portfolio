# EU AI Act Assessment

**Platform:** VerifyWise → Use Case → EU AI Act Requirements, Assessments, CE Marking & FRIA

## Overview

The EU AI Act assessment for the Meridian Automated Loan Underwriting System covers four requirements, three assessments, CE Marking conformity steps, and a Fundamental Rights Impact Assessment (FRIA). The system is classified as high-risk under Annex III (access to essential private and public services and benefits).

---

## Requirements Completed

| Requirement | Title | Status |
|---|---|---|
| 1.1 | AI Literacy and Responsible AI Training | Done |
| 6.4 | System Risk Controls Documentation | Done |
| 6.9 | AI System Logging Implementation | Done |
| 18.3 | Explanation to Affected Persons | Done |

### 1.1 — AI Literacy and Responsible AI Training

Meridian requires executive leadership to take responsibility for high-risk AI governance decisions. Role-based governance training is planned for 12 stakeholders covering high-risk AI, automated credit decisioning risk, fair lending, proxy bias, explainability, human oversight, appeal handling, escalation, and monitoring.

### 6.4 — System Risk Controls Documentation

Risk controls are documented for all six identified governance risks, including fairness testing, proxy-bias review, reason code validation, human review triggers, appeal procedures, vendor due diligence, audit logging, monitoring thresholds, and incident escalation. Third-party component controls require vendor documentation, validation evidence, security documentation, and incident notification before production use.

### 6.9 — AI System Logging Implementation

Decision-level logging requirements cover application ID, model version, input data summary, risk score, confidence score, decision outcome, reason codes, manual review flag, reviewer actions, override decisions, appeal outcomes, timestamps, and escalation events.

### 18.3 — Explanation to Affected Persons

Applicants who receive automated denials must receive understandable reason codes and access to an appeal or reconsideration process. Denial reason codes must be validated to ensure accuracy, specificity, and consistency with model output and application facts.

---

## Assessments Completed

| Assessment | Topic | Status |
|---|---|---|
| Project Scope | Describe the AI environment/application used | Done |
| Risk Management System | Business problem and AI capabilities | Done |
| Human Oversight | Human oversight design | Done |

### Project Scope

The system uses the CrediSure Credit Decision Engine to evaluate small business loan applications and produce auto-approve, auto-deny, or manual review outcomes. Approximately 94% of applications may be processed automatically, with approximately 6% routed to human review. The system is currently in pre-production governance review and is not approved for production deployment.

### Risk Management System

The system reduces loan decision time, improves underwriting consistency, and supports scalable credit review. Key risks documented include discriminatory lending outcomes, proxy bias through credit and business variables, weak explainability, accountability gaps in third-party AI deployment, inaccurate automated denials, and lack of meaningful human oversight.

### Human Oversight

Human oversight is required for borderline scores, low-confidence outputs, missing or inconsistent data, fraud flags, compliance flags, proxy-bias alerts, appealed denials, model drift alerts, high-value loan requests, and insufficient explanations. Human reviewers must be able to challenge, override, escalate, and document final decisions.

---

## CE Marking — Conformity Assessment Steps

| Step | Title | Status |
|---|---|---|
| 57 | Confirm High Risk Classification | Completed |
| 58 | Complete EU AI Act Checklist | In Progress |
| 59 | Compile Technical Documentation File | Completed |
| 60 | Internal Review and Sign Off | Not Started |

**Linked Policies:** AI Governance Policy · AI Risk Management Policy · AI Vendor Risk Policy

The system is classified as high-risk under Annex III 5 — Access to essential private and public services and benefits — as a standalone AI system. Full legal certification and EU market conformity approval are outside the scope of this portfolio assessment.

---

## FRIA — Fundamental Rights Impact Assessment

| Section | Status |
|---|---|
| Organization & System Profile | Complete |
| Applicability & Scope | Complete |
| Affected Persons & Groups | Complete |
| Fundamental Rights Matrix | Complete |
| Specific Risks of Harm | Complete |
| Human Oversight, Transparency & Contestability | Complete |
| Stakeholder Consultation & Sign-Off | Planned |
| Summary & Recommendation | Complete |

**Deployment Decision:** Conditional hold (revised December 22, 2026; the May 2026 version read "Proceed with conditions")

**Flagged Rights:**
- Right to privacy — Severity: High
- Protection of personal data — Severity: High

**Vulnerable Groups Identified:**
- Low-income individuals
- Ethnic minorities

**Affected Persons:** Small business loan applicants, business owners, guarantors, underwriters, credit risk teams, compliance reviewers, and customer support teams.

**Stakeholder Consultation:** AI Governance Lead, Credit Risk Owner, Compliance Reviewer, Model Risk Reviewer, Vendor Risk Owner, Security/Privacy Reviewer, Underwriting Manager, Executive Approver. Legal, DPO, and owner approval remain planned.

**Decision Rationale:**

The FRIA identifies material fundamental rights risks because the system may affect access to credit through automated underwriting decisions. Key concerns include privacy, personal data protection, discriminatory outcomes, proxy bias, weak explainability, inaccurate automated denials, limited human review, and the need for an effective appeal process. Meridian should hold production deployment until fairness testing, proxy-bias review, reason code validation, human oversight procedures, appeal handling, vendor obligations, security/privacy review, monitoring thresholds, and governance committee approval are completed. A limited, controlled pilot can be considered only after that.

---

## Screenshot

![EU AI Act FRIA Summary](../screenshots/13-eu-ai-act-fria.png)

> *This screenshot shows the EU AI Act FRIA summary for the Meridian Automated Loan Underwriting System, including completion, risk score, flagged rights, and submission status.*
