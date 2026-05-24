# Step 4 — Dataset Record

**Platform:** VerifyWise → Inventory → Datasets → Add New Dataset

## Dataset Record

| Field | Value |
|---|---|
| **Dataset Name** | Small Business Loan Underwriting Dataset |
| **Version** | 1.0 |
| **Classification** | Confidential |
| **Type** | Training |
| **Status** | Draft |
| **Owner** | Data Science Team |
| **Format** | CSV |
| **License** | Internal use only |
| **Contains PII** | Yes |

## Description

This dataset represents the application, financial, credit, banking, business, and repayment data used to evaluate small business loan applications for the Meridian Automated Loan Underwriting System.

## Source

Internal loan application systems, credit bureau data, bank transaction data, fraud screening data, and historical repayment records.

## Function

Supports credit risk scoring, underwriting recommendations, automated approve/deny routing, manual review flagging, denial reason code generation, fairness testing, proxy-bias review, and model monitoring.

## PII Types

The dataset may include business owner or guarantor information, personal credit scores of guarantors, credit bureau data, bank transaction data, and other financial information.

## Known Biases

Potential proxy bias may exist through geography, industry classification, business age, credit history, thin credit files, cash-flow volatility, and historical repayment patterns. Historical lending data may reflect prior disparities in access to credit, which could influence automated approval or denial outcomes.

## Bias Mitigation

- Proxy-bias review
- Fairness testing
- Disparate impact analysis
- Reason code validation
- Data quality checks
- Segment-level monitoring of approval and denial outcomes
- Human review routing for low-confidence, borderline, missing-data, compliance-flagged, fraud-flagged, or proxy-bias-flagged applications

## Collection Method

Loan application forms, API integrations, credit bureau data, bank transaction feeds, fraud screening tools, and internal repayment history.

## Preprocessing Steps

Data validation, missing value review, duplicate removal, normalization of financial fields, outlier review, feature quality checks, prohibited variable exclusion, proxy-variable review, and mapping of model outputs to decision outcomes and reason codes.

## Connected Records

| Field | Value |
|---|---|
| **Used in Models** | CrediSure Credit Decision Engine |
| **Used in Use Cases** | Meridian Automated Loan Underwriting System |

## Screenshot

![Dataset Record](../screenshots/04-dataset.png)

> *This screenshot shows the Small Business Loan Underwriting Dataset registered in VerifyWise, including data purpose, source, format, PII status, known bias concerns, mitigation approach, and connection to the CrediSure Credit Decision Engine and Meridian Automated Loan Underwriting System.*
