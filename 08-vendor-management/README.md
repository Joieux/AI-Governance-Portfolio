# Step 8 — Vendor Management

**Platform:** VerifyWise → Vendor Management → Add New Vendor

## Vendor Record

| Field | Value |
|---|---|
| **Vendor Name** | CrediSure AI |
| **Website** | https://cyberprostraining.com |
| **Vendor Contact** | Oyi Edu — Enterprise AI Risk Liaison |
| **Review Status** | In Review |
| **Review Date** | May 23, 2025 |

## What the Vendor Provides

CrediSure AI provides the CrediSure Credit Decision Engine, a third-party AI-enabled credit risk scoring and underwriting decisioning model used by Meridian Financial Services to evaluate small business loan applications.

## Connected Records

| Field | Value |
|---|---|
| **Use Cases** | Meridian Automated Loan Underwriting System |

## Review Result

Vendor review is pending completion. CrediSure AI may be acceptable for limited production use only after Meridian receives and reviews:

- Model documentation (model card, architecture overview)
- Fairness testing evidence
- Validation results
- Reason code documentation
- Security documentation
- Data terms and data processing agreements

## Vendor Risk Considerations

Because CrediSure AI owns and operates the core model, Meridian faces a third-party dependency risk across multiple governance dimensions:

- **Model transparency:** Meridian does not have full visibility into training data, architecture, or feature weighting
- **Fairness accountability:** Meridian depends on vendor-provided fairness testing results it cannot independently verify
- **Model updates:** Vendor updates to the model may affect performance, fairness, or reason codes without advance notice
- **Incident response:** Meridian must define how it will respond to vendor-side model failures or changes
- **Data handling:** Data processing agreements must clarify how applicant data is handled by the vendor's cloud environment

## Screenshot

![Vendor Record](../screenshots/08-vendor-management.png)

> *This screenshot shows the CrediSure AI vendor record in VerifyWise, documenting the third-party provider responsible for the credit decisioning model used by the Meridian Automated Loan Underwriting System.*
