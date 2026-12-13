# Risk Tiering Methodology

Models are assigned a risk tier based on three factors:

## 1. Financial Materiality
How much financial impact would a model failure cause?
- High: Directly affects capital, provisioning, or customer pricing
- Medium: Affects operational efficiency or reporting
- Low: Internal analytics or research

## 2. Model Complexity
How difficult is the model to understand and validate?
- High: AI/ML, ensemble methods, vendor black-box models
- Medium: Regression models with multiple features
- Low: Rules-based or simple statistical models

## 3. Usage Scale
How many decisions does the model affect?
- High: Customer-facing or enterprise-wide
- Medium: One business line or function
- Low: Limited or experimental use

## Tier Assignment
- **Tier 1 (High):** At least two factors rated High
- **Tier 2 (Medium-High):** One factor High, two Medium
- **Tier 3 (Medium):** All factors Medium or one High
- **Tier 4 (Low):** All factors Low or Medium

## AI/ML Adjustment
AI/ML models receive a higher complexity score by default due to opacity, explainability burden, and drift characteristics. This reflects OSFI E-23's expanded scope.
