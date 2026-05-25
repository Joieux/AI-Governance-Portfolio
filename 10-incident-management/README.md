# Step 10 — Incident Management

**Platform:** VerifyWise → Incident Management → Add New Incident

## Incident Record

| Field | Value |
|---|---|
| **AI Use Case** | Meridian Automated Loan Underwriting System |
| **Incident Type** | Unexpected Behavior or Model Drift |
| **Severity** | Serious |
| **Status** | Open |
| **Occurred Date** | May 2026 |
| **Detected Date** | May 2026 |
| **Reporter** | AI Governance Lead |
| **Model / System Version** | CrediSure Credit Decision Engine v2.3 — Pre-production Pilot |

## Categories of Harm

| Category |
|---|
| Rights |
| Property |

## Affected Persons / Groups

Small business loan applicants in protected or underserved demographic segments, including applicants who may be indirectly affected by proxy variables such as business location, credit history depth, revenue volatility, or prior banking access.

## Description

During pre-production validation of the Meridian Automated Loan Underwriting System, testing identified a potential disparate approval-rate pattern affecting applicants from protected or underserved demographic groups.

The issue appears connected to credit history, business location, and other underwriting variables that may act as proxies for protected characteristics.

No production lending decisions have been made using this model version. However, the finding requires investigation, mitigation, and governance review before deployment because it may create unfair or discriminatory lending outcomes if released without correction.

## Relationship / Causality

The incident is related to the AI system because the model uses historical lending, credit, business, and repayment data to generate underwriting recommendations. Certain input variables may correlate with protected or underserved demographic characteristics, creating a risk of proxy bias and disparate impact. The current evidence suggests a potential causal relationship between model feature behavior, historical data patterns, and unequal approval-rate outcomes. Further root-cause analysis is required to confirm the specific drivers and determine whether model, data, policy, or threshold adjustments are needed.

## Response & Actions

**Immediate Mitigations Taken:**
The model remains in pre-production and has not been approved for production use. Automated decisioning has been paused pending investigation. The issue has been escalated to AI Governance, Compliance, and Model Risk teams for review. Initial validation results were preserved as evidence. The team will perform fairness testing, proxy-variable analysis, adverse impact review, and reason-code assessment before any production approval decision.

**Planned Corrective Actions:**
Planned corrective actions include completing a root-cause analysis, reviewing high-impact model features for proxy bias, performing segmented fairness and adverse impact testing, reassessing approval thresholds, validating reason codes, and documenting mitigation evidence. The model will not proceed to production until Model Risk and Compliance confirm that fairness risks are reduced to an acceptable level, human review controls are in place, and monitoring requirements are defined for post-deployment oversight.

## Approval & Reporting

| Field | Value |
|---|---|
| **Approval Status** | Pending |
| **Approved By** | Model Risk Reviewer |
| **Interim Report** | Yes — an interim governance report was created while the incident remains open |

**Approval Notes:**
Incident requires review before production approval. Approval should remain pending until fairness testing, proxy-bias review, adverse impact analysis, explainability review, and corrective actions are completed and documented. This incident should be reviewed by AI Governance, Compliance, and Model Risk before the system moves beyond pre-production.

## Governance Note

This incident reinforces why the current recommendation is **conditional approval only**. The disparate approval-rate pattern found during pre-production validation is directly connected to the six governance risks identified in the risk register — particularly Risk 1 (discriminatory lending outcomes) and Risk 2 (proxy bias through credit and business variables).

## Screenshot

![Incident Record](../screenshots/10-incident-management.png)

> *This screenshot shows the pre-production incident record for the Meridian Automated Loan Underwriting System in VerifyWise, documenting a potential disparate approval-rate pattern identified during validation testing.*
