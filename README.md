# Enterprise Model Risk Management (MRM) Inventory & Governance Register
**Aligned with OSFI Guideline E-23 & Federal Reserve SR 11-7**

An end-to-end Model Risk Management (MRM) and Governance, Risk, and Compliance (GRC) portfolio project cataloging **15 models across Credit Risk, Fraud Detection, and AI/ML Scoring**. Each model is extracted and evaluated against a standardized **17-field OSFI E-23 Appendix A inventory schema** using strict empirical provenance tagging (`[OBSERVED]`, `[DERIVED]`, `[NOT IN SOURCE]`).

---

## Project Objectives
* **Enterprise Inventory Standardization:** Map heterogeneous ML/statistical scripts into an audit-ready OSFI E-23 Appendix A register enriched with portfolio risk drivers and data limitation disclosures.
* **Strict Empirical Traceability:** Separate facts directly observable in code/outputs (`[OBSERVED]`) from structural mappings (`[DERIVED]`) and unpopulated governance metadata (`[NOT IN SOURCE]`) to prevent compliance hallucinations.
* **Lifecycle & Effective Challenge Controls:** Document data leakage exclusions, probability calibration diagnostics, fairness/disparate impact screens, synthetic-target limitations, and formal model retirement criteria (PSI drift, bootstrap PR-AUC lift, and SHA-256 artifact archiving).

---

## Repository Architecture
```text
├── inventory/
│   ├── master_model_inventory.xlsx    # Formatted 15-model register + gap summary dashboard
│   ├── master_model_inventory.csv     # Flat CSV register
│   └── extraction_schema.md           # 17-field schema & provenance rules
├── notebooks/
│   ├── 01_credit_risk/                # PD scorecards, challengers, legacy PD, limit & behavioral models
│   ├── 02_fraud_detection/            # Card auth, velocity/anomaly, CNP/device, vendor proxy, prior-gen fraud
│   └── 03_ai_ml_scoring/              # SHAP/LIME triage, application anomaly, propensity & churn models
└── governance_artifacts/
    ├── model_cards/                   # HTML Model Cards (OSFI E-23 / CHRA aligned)
    ├── retirement_memos/              # Model retirement memos & SHA-256 audit logs
    └── gap_remediation_log.md         # Register-wide [NOT IN SOURCE] governance gap tracker
