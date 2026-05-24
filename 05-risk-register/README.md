# Step 5 — Risk Register

**Platform:** VerifyWise → Risk Management → Add New Risk

Six risks were identified and assessed for the Meridian Automated Loan Underwriting System. Risks were sourced from the IBM AI Risk Database, MIT AI Risk Repository, and created as custom risks.

## Risk Summary

| # | Risk Name | Source | Inherent Likelihood | Inherent Severity | Residual Level |
|---|---|---|---|---|---|
| 1 | Discriminatory lending outcomes | IBM AI Risk DB | Possible | Catastrophic | Medium-High |
| 2 | Proxy bias through credit and business variables | IBM AI Risk DB | Likely | Major | Medium |
| 3 | Weak explainability and incomplete reason codes | IBM AI Risk DB | Possible | Major | Medium |
| 4 | Accountability gaps in third-party AI deployment | MIT AI Risk Repo | Possible | Major | Low |
| 5 | Inaccurate automated denials | Custom | Possible | Major | Medium |
| 6 | Lack of meaningful human oversight | Custom | Almost Certain | Catastrophic | High |

---

## Risk 1 — Discriminatory Lending Outcomes

**Source:** IBM AI Risk Database — *Discriminatory actions*  
**AI Lifecycle Phase:** Deployment / Integration  
**Action Owner:** Compliance Reviewer  
**Mitigation Status:** In Progress  
**Current Risk Level:** Very High

**Description:**  
The AI underwriting system may produce unfair approval or denial outcomes for protected or vulnerable groups due to biased training data, proxy variables, or historical lending patterns.

**Risk Categories:** Compliance · Legal · Reputational · Ethical

**Potential Impact:**  
Applicants may be unfairly denied access to credit. Meridian may face regulatory scrutiny, litigation, customer harm, and reputational damage if automated lending outcomes are discriminatory or cannot be justified.

**Mitigation Plan:**  
Require pre-production fairness testing, disparate impact analysis, segment-level approval and denial monitoring, validation of denial reason codes, and governance committee review before launch.

**Recommendations:**  
Do not approve production until fairness testing and monitoring controls are documented and reviewed.

---

## Risk 2 — Proxy Bias Through Credit and Business Variables

**Source:** IBM AI Risk Database — *Introduction of new data bias*  
**AI Lifecycle Phase:** Model Validation & Testing  
**Action Owner:** Model Risk Reviewer  
**Mitigation Status:** In Progress  
**Current Risk Level:** Very High

**Description:**  
The system may use variables such as geography, business age, industry, credit history, thin credit files, and cash-flow volatility that correlate with protected or disadvantaged groups.

**Risk Categories:** Operational · Data · Compliance · Technological

**Potential Impact:**  
Proxy bias may cause unfair approval or denial outcomes, inaccurate eligibility decisions, and failure to meet fairness expectations for automated credit decisioning.

**Mitigation Plan:**  
Perform feature review, proxy-bias analysis, fairness testing, disparate impact analysis, and reason code validation before production.

**Recommendations:**  
Require proxy-bias review before launch and repeat testing after major model updates.

---

## Risk 3 — Weak Explainability and Incomplete Reason Codes

**Source:** IBM AI Risk Database — *Unexplainable and untraceable actions*  
**AI Lifecycle Phase:** Model Validation & Testing  
**Action Owner:** Model Risk Reviewer  
**Mitigation Status:** In Progress  
**Current Risk Level:** High

**Description:**  
The system may generate approval or denial decisions without clear, accurate, and reviewable explanations. Denial reason codes may be too generic, incomplete, or inconsistent with the actual model factors.

**Risk Categories:** Compliance · Technological · Model Risk · Operational

**Potential Impact:**  
Meridian may be unable to explain adverse decisions to applicants, support appeals, respond to complaints, or demonstrate compliance during audits or regulatory reviews.

**Mitigation Plan:**  
Validate denial reason codes against model outputs, require vendor explanation documentation, test explanations using sample decisions, and document known explainability limitations.

**Recommendations:**  
Production should be delayed if reason codes cannot support adverse action notices and appeal review.

---

## Risk 4 — Accountability Gaps in Third-Party AI Deployment

**Source:** MIT AI Risk Repository — *Diffuse creation, accountability loss*  
**AI Lifecycle Phase:** Deployment & Integration  
**Action Owner:** AI Governance Lead  
**Mitigation Status:** Completed  
**Current Risk Level:** High → **Residual: Low**

**Description:**  
Accountability may become unclear because Meridian is deploying a third-party AI model provided by CrediSure AI. The vendor controls important model details, while Meridian remains responsible for how the system is used in lending decisions.

**Risk Categories:** Governance · Third-Party/Vendor · Compliance · Legal · Reputational

**Potential Impact:**  
Meridian may be unable to clearly assign responsibility for model performance, fairness, explainability, monitoring, incidents, vendor changes, or customer harm.

**Mitigation Plan:**  
Define clear accountability for AI governance, vendor oversight, model risk review, compliance review, monitoring, incident response, and final production approval. Assign named owners for AI Governance, Credit Risk, Compliance, Model Risk, Security/Privacy, Vendor Risk, and Executive Approval. Require vendor obligations for documentation, model updates, validation evidence, and incident notification.

**Recommendations:**  
Production approval should not proceed until ownership, escalation paths, and vendor accountability requirements are documented.

---

## Risk 5 — Inaccurate Automated Denials

**Source:** Custom risk  
**AI Lifecycle Phase:** Monitoring & Maintenance  
**Action Owner:** Credit Risk Owner  
**Mitigation Status:** In Progress  
**Current Risk Level:** High

**Description:**  
The system may automatically deny qualified small business applicants because of incorrect data, model error, overly strict thresholds, or incomplete financial context.

**Risk Categories:** Operational · Compliance · Financial

**Potential Impact:**  
Qualified applicants may lose access to credit, Meridian may lose revenue, and affected applicants may experience financial harm or file complaints.

**Mitigation Plan:**  
Require adverse action reason code validation, appeal and reconsideration process, random sampling of auto-denials, and human review for low-confidence or borderline denials.

**Recommendations:**  
Auto-denials should not be allowed until the appeal process and reason code validation are complete.

---

## Risk 6 — Lack of Meaningful Human Oversight

**Source:** Custom risk  
**AI Lifecycle Phase:** Deployment & Integration  
**Action Owner:** AI Governance Lead  
**Mitigation Status:** In Progress  
**Current Risk Level:** Very High → **Residual: High**

**Description:**  
The system routes only 6% of applications to human review, meaning humans may not have meaningful oversight over most credit decisions.

**Risk Categories:** Legal · Operational · Compliance

**Potential Impact:**  
Meridian may fail to provide effective oversight for a high-risk automated decision system, leading to customer harm, weak accountability, and regulatory concerns.

**Mitigation Plan:**  
Define mandatory human review triggers, reviewer authority, override rules, escalation procedures, sampling requirements, and pause criteria.

Human review must be triggered by:
- Borderline scores
- Low-confidence outputs
- Missing or inconsistent data
- Fraud flags
- Compliance flags
- Proxy-bias alerts
- Appeals
- Model drift alerts
- Insufficient explanations

**Recommendations:**  
Conditional approval only if human oversight rules are documented, tested, and monitored.

---

## Screenshot

![Risk Register](../screenshots/05-risk-register.png)

> *This screenshot shows the six required risks for the Meridian Automated Loan Underwriting System, including risks imported from IBM AI Risk Database, MIT AI Risk Repository, and manually created custom risks.*
