# Step 3 — Model Inventory

**Platform:** VerifyWise → Inventory → Model Inventory → Add New Model

## Model Record

| Field | Value |
|---|---|
| **Provider** | CrediSure AI |
| **Model** | CrediSure Credit Decision Engine |
| **Version** | 2.3 |
| **Status** | Pending |
| **Hosting Provider** | CrediSure AI Cloud |

## Capabilities

- Recommendation
- Summarization
- Prediction
- Scoring
- Anomaly Detection
- Risk Assessment

## Connected Records

| Field | Value |
|---|---|
| **Used in Use Cases** | Meridian Automated Loan Underwriting System |
| **Used in Frameworks** | NIST AI RMF, ISO/IEC 42001 |

## Known Biases

Potential proxy bias through geography, industry classification, business age, credit history, thin credit files, cash-flow volatility, and historical lending patterns. The model may produce higher denial rates for certain applicant segments if training data reflects historical credit access disparities.

## Limitations

The model is provided by a third-party vendor, and Meridian does not have full visibility into training data, model architecture, feature weighting, or all validation results. Explainability is limited to reason codes and vendor-provided documentation.

Model performance may degrade over time due to:
- Economic changes
- Portfolio shifts
- Borrower behavior changes
- Vendor model updates

The system should not be used for production decisions without:
- Fairness testing
- Reason code validation
- Audit logging
- Appeal procedures
- Monitoring thresholds

## Security Assessment

Not yet completed. Security assessment was intentionally left incomplete to reflect the pre-production governance gap that must be resolved before deployment.

## Screenshot

![Model Inventory](../screenshots/03-model-inventory.png)

> *This screenshot shows the CrediSure Credit Decision Engine registered in the VerifyWise model inventory, including version, capabilities, known biases, limitations, and connection to the Meridian Automated Loan Underwriting System.*
