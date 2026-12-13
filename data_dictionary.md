# Data Dictionary — Model Inventory Register

| Field | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| Model ID | String | Unique identifier | MDL-001 |
| Model Name | String | Descriptive name | Lending Club PD Model |
| Model Type | Enum | Statistical / AI/ML / Vendor / Rules | AI/ML |
| Owner | String | Business line accountable | Head of Credit Risk |
| Developer | String | Team that built the model | Data Science Team |
| Risk Tier | Enum | Tier 1 (High) to Tier 4 (Low) | Tier 1 |
| Inherent Risk | Enum | Risk before controls | High |
| Residual Risk | Enum | Risk after controls | Medium |
| Validation Status | Enum | Validated / In Progress / Not Started | Validated |
| Last Review Date | Date | Date of last validation | 2026-09-15 |
| Next Review Date | Date | Scheduled next review | 2027-09-15 |
| Monitoring Status | Enum | Active / Inactive | Active |
| Known Limitations | Text | Documented limitations | Data leakage identified; retrained |
| Decommission Status | Enum | In production / Retired / Under review | In production |
