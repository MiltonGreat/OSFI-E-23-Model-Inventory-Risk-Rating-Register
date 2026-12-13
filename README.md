# OSFI E-23 Model Inventory & Risk Rating Register

**A sample model inventory register aligned with OSFI Guideline E-23 (Model Risk Management, effective May 2027).**

## What This Is

This repository contains a model inventory and risk rating register for a fictional Canadian financial institution. It demonstrates the operational backbone of a model risk management function: a complete, tiered inventory of models with ownership, risk ratings, validation status, and monitoring cadence.

The register is populated with 15 sample models drawn from real-world datasets (Lending Club, Fannie Mae, Home Credit, IEEE-CIS, bank marketing, bank churn, and credit card fraud). It is not a validation report and does not itself authorize or reject any model. It is the register that a validation function would use to know what exists, who owns it, and when it was last reviewed.

## Why E-23 Matters

OSFI E-23 expands the definition of "model" to include AI/ML and vendor models, and requires federally regulated financial institutions to maintain a complete inventory with risk ratings, ownership, and ongoing monitoring. This register demonstrates that requirement in practice.

## What the Register Contains

| Field | Description |
| :--- | :--- |
| Model ID | Unique identifier (e.g., MDL-001) |
| Model Name | Descriptive name |
| Model Type | Statistical, AI/ML, vendor, rules-based |
| Owner | Business line accountable for the model |
| Developer | Team that built the model |
| Risk Tier | Tier 1 (High) to Tier 4 (Low) |
| Inherent Risk | Risk before controls |
| Residual Risk | Risk after controls |
| Validation Status | Validated / In Progress / Not Started |
| Last Review Date | Date of last validation or review |
| Next Review Date | Scheduled next review |
| Monitoring Status | Active / Inactive |
| Known Limitations | Documented limitations (e.g., data gaps, fairness concerns) |
| Decommission Status | In production / Retired / Under review |

## Methodology

The risk tiering methodology is documented in `tiering_methodology.md`. It uses three factors: financial materiality, model complexity, and usage scale. AI/ML models receive a higher complexity score due to opacity, explainability burden, and drift characteristics.

## What This Demonstrates

- Model inventory design aligned with OSFI E-23 Appendix 1
- Risk tiering methodology for AI/ML and traditional models
- Data governance discipline (ownership, review cadence, limitation disclosure)
- Documentation that supports audit and regulatory examination

## Limitations

This is a portfolio artifact. The models are drawn from public datasets and are not production models at a regulated institution. The register is a demonstration of methodology, not a regulatory filing.
