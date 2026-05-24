# Step 2 — Use Case Registration

**Platform:** VerifyWise → Inventory → Use Cases → Create New Use Case

## Use Case Record

| Field | Value |
|---|---|
| **Title** | Meridian Automated Loan Underwriting System |
| **Geography** | Global |
| **Status** | In Progress |
| **Applicable Regulation** | EU AI Act |
| **Approval Workflow** | High-Risk AI Use Case Approval Workflow |
| **AI Risk Classification** | High Risk |
| **Type of High-Risk Role** | Deployer |
| **Target Industry** | Financial Services / Small Business Lending |

## Goal

Meridian Financial Services wants to determine whether its 94% automated AI loan underwriting system is ready for production deployment.

## Description

The Meridian Automated Loan Underwriting System evaluates small business loan applications using a third-party AI model provided by CrediSure AI. The system produces auto-approve, auto-deny, or manual review outcomes. Approximately 94% of applications are processed automatically and 6% are routed to human underwriters.

The system uses:
- Business application data
- Cash-flow history
- Credit bureau data
- Business and guarantor credit information
- Requested loan amount, industry, geography, and business age
- Fraud indicators
- Historical repayment and default data

Because the system affects access to credit and may create financial, legal, fairness, explainability, and consumer harm risks, it is treated as a **high-risk AI use case** requiring governance review before production deployment.

## Why High Risk

Under the EU AI Act, AI systems used in credit scoring and creditworthiness assessments for natural persons are classified as high risk. As a **deployer**, Meridian bears significant compliance obligations — including conducting fundamental rights impact assessments, ensuring human oversight, maintaining logs, and providing transparency to affected applicants.

## Screenshot

![Use Case Registration](../screenshots/02-use-case.png)

> *This screenshot shows the Meridian Automated Loan Underwriting System registered as a high-risk AI use case in VerifyWise, with applicable frameworks, approval workflow, and pre-production governance status.*
