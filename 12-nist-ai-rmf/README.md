# Step 12 — NIST AI RMF Assessment

**Platform:** VerifyWise → NIST AI RMF → Requirements and Controls

## Overview

Four NIST AI RMF sub-functions were completed for the Meridian Automated Loan Underwriting System, covering human-AI oversight roles, system context documentation, evaluation evidence planning, and prioritized risk treatment.

---

## Controls Completed

| Control | Function | Title | Status | Owner |
|---|---|---|---|---|
| GOVERN 3.3.2 | GOVERN | Human-AI roles and responsibilities for oversight | Implemented | AI Governance Lead |
| MAP 1.1.1 | MAP | AI system purpose and context documentation | Implemented | AI Governance Lead |
| MEASURE 2.2.1 | MEASURE | Test evidence and evaluation planning | Completed | Model Risk Reviewer |
| MANAGE 1.1.2 | MANAGE | Prioritized risk treatment | Completed | AI Governance Lead |

---

## Control Summaries

### GOVERN 3.3.2 — Human-AI Oversight Roles

Meridian Financial Services has defined roles and responsibilities for human-AI oversight of the Meridian Automated Loan Underwriting System. The AI Governance Lead coordinates governance review and approval readiness. The Credit Risk Owner owns underwriting policy and decision thresholds. The Compliance Reviewer reviews fair lending, transparency, explainability, and applicant impact concerns. The Model Risk Reviewer reviews model limitations, validation evidence, reason code reliability, monitoring, and drift risk. The Vendor Risk Owner oversees CrediSure AI obligations. Human underwriters review routed cases, appeals, exceptions, and override decisions. The Executive Approver provides final approval, conditional approval, delay, or rejection decisions. These responsibilities are supported by the approval workflow, governance policies, human oversight procedure, and production readiness decision memo.

**Evidence attached:** Human Oversight, Exception Review, and Applicant Appeal Procedure; AI Governance Production Readiness Decision Memo

---

### MAP 1.1.1 — AI System Purpose and Context

Meridian has documented the intended purpose, use context, stakeholders, assumptions, limitations, and potential impacts of the Meridian Automated Loan Underwriting System. The system supports small business loan underwriting using the CrediSure Credit Decision Engine to produce auto-approve, auto-deny, or manual review outcomes. The documented context includes the business purpose, affected applicants, data categories, vendor model dependency, high-risk classification, automation level, out-of-scope uses, and known governance concerns. The system may process approximately 94% of applications automatically, with approximately 6% routed to human review.

---

### MEASURE 2.2.1 — Test Evidence and Evaluation Planning

Meridian has identified the test evidence, metrics, and evaluation areas needed to assess the loan underwriting system before production deployment. Required evaluation areas include fairness testing, disparate impact analysis, proxy-bias review, reason code validation, data quality checks, model confidence review, automated denial sampling, human override tracking, appeal outcome monitoring, drift monitoring, and security/privacy review. Testing is not fully complete, so the system is not ready for full production approval. Required evaluation evidence is documented as a condition in the risk register, vendor/model review, human oversight procedure, and production readiness decision memo.

---

### MANAGE 1.1.2 — Prioritized AI Risk Treatment

Meridian has prioritized treatment of documented AI risks based on likelihood, severity, applicant impact, regulatory exposure, and available mitigation methods. The highest-priority risks are discriminatory lending outcomes, proxy bias through credit and business variables, and lack of meaningful human oversight. Required treatments include fairness testing, proxy-bias review, reason code validation, human review triggers, appeal and reconsideration procedures, vendor due diligence, audit logging, monitoring thresholds, incident escalation, and governance committee approval. The final recommendation is conditional approval only after required treatments and evidence are completed.

---

## Screenshot

![NIST AI RMF Controls](../screenshots/12-nist-ai-rmf.png)

> *This screenshot shows the four must-have NIST AI RMF subfunctions completed for the Meridian Automated Loan Underwriting System, covering human-AI oversight roles, system context, evaluation evidence, and prioritized AI risk treatment.*
