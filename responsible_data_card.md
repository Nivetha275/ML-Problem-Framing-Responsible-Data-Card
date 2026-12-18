
# Responsible Data Card
## Project: Customer Churn Prediction

### 1. Dataset Overview
- Dataset: Customer Churn Training Data
- Total records: 12
- Total columns: 7
- Churned customers: 5
- Non-churned customers: 7
- Missing values: 0
- Duplicate records: 0

### 2. Data Provenance
- Source: RabTech Academy starter dataset
- File: customer-churn-training.csv
- Original collection process: Not documented
- Data collection date: Not specified

### 3. Consent and Privacy
- Consent status: Not documented
- Whether records are real or synthetic: Not verified
- Personal identifiers: customer_id
- customer_id will be excluded from model training.

### 4. Sensitive Attributes
No explicit sensitive attributes are present in the provided columns.
However, this does not establish that the dataset is free from privacy risks.

### 5. Missingness
All seven columns contain zero missing values.

### 6. Data Limitations
- Only 12 customer records.
- Small sample size.
- Unknown data collection methodology.
- Unknown consent status.
- Unknown label-generation process.
- Unknown time period for churn prediction.

### 7. Leakage Risks
- Customer ID must not be used as a predictive feature.
- Features must be collected before the prediction decision.
- Future information must not be included in training data.

### 8. Intended Use
Educational baseline modeling and responsible ML assessment only.

### 9. Prohibited Use
- Automatic customer rejection.
- Automatic cancellation of services.
- High-impact decisions without human review.

### 10. Responsible AI Measures
- Human review of predictions.
- Monitor false positives and false negatives.
- Check data quality.
- Provide an abstention option.
- Monitor model performance.
- Roll back if serious errors occur.

### 11. Conclusion
This dataset is suitable for a small educational experiment.
It is not sufficient for reliable production customer churn prediction.
