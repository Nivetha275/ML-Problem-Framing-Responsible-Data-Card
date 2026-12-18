# ML Problem Framing & Responsible Data Card

## Project Overview

This project focuses on evaluating whether Machine Learning is suitable for predicting customer churn and documenting the responsible use of customer data before model development.

The project uses a small customer churn dataset to perform data exploration, establish a non-ML baseline, identify potential risks, and define responsible AI practices.

## Problem Statement

Customer churn occurs when customers stop using a company's services.

The objective is to identify customers who may be at risk of leaving so that businesses can provide appropriate retention support.

Before developing a predictive model, this project evaluates data quality, prediction limitations, potential harms, and the need for human oversight.

## Objectives

- Define the ML problem and business decision.
- Identify the prediction target and input features.
- Analyze dataset quality and missing values.
- Establish a non-ML baseline model.
- Document data provenance and limitations.
- Identify false-positive and false-negative risks.
- Design human-review, abstention, monitoring, and rollback conditions.

## Dataset Description

**Dataset:** Customer Churn Training Data

| Feature | Description |
|---|---|
| customer_id | Customer identifier |
| tenure_months | Number of months as a customer |
| support_tickets | Number of support tickets |
| monthly_spend_inr | Monthly customer spending |
| last_login_days | Days since last login |
| plan_type | Customer subscription plan |
| churned | Target variable |

Target variable:
- `0` – Customer did not churn.
- `1` – Customer churned.

Dataset contains 12 records and 7 columns.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow

### 1. ML Problem Framing
Defined the business problem, prediction target, unit of observation, prediction window, and non-ML baseline.

### 2. Exploratory Data Analysis
- Inspected dataset structure.
- Checked missing values.
- Checked duplicate records.
- Generated statistical summaries.
- Visualized churn distribution.
- Compared numerical features with churn.

### 3. Data Preprocessing
- Separated features and target.
- Removed customer_id from model features.
- Applied one-hot encoding to plan_type.
- Split the dataset into training and testing sets.

### 4. Baseline Model

Implemented Scikit-learn's DummyClassifier using the most frequent class strategy.

The baseline predicts the majority class for every customer.

Evaluation metrics:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### 5. Responsible AI Assessment

Created documentation covering:

- Data provenance
- Consent and privacy
- Sensitive attributes
- Missing values
- Data leakage risks
- Intended and prohibited uses
- False-positive and false-negative costs

### 6. Risk Management

Identified risks such as:

- Small dataset size
- Privacy concerns
- Data leakage
- False predictions
- Potential bias
- Incorrect business decisions

Defined mitigation measures through human review, monitoring, abstention, and rollback procedures.

## Responsible AI Measures

- Human review before customer retention actions.
- No automatic customer rejection or service cancellation.
- Monitor false positives and false negatives.
- Avoid predictions when required information is missing.
- Return to manual review if serious model issues occur.

## Project Deliverables

1. ML Problem-Framing Memo
2. Responsible Data Card
3. Customer Churn Baseline Notebook
4. Risk Register
5. Responsible AI Rules

## Limitations

- The dataset contains only 12 customer records.
- Data provenance and consent are not documented.
- The prediction time window is unspecified.
- The dataset is too small for reliable model validation.
- The baseline is intended for educational assessment only.

This project is not intended for production customer decisions.

## Future Improvements

- Collect a larger and verified dataset.
- Validate the prediction target and observation window.
- Evaluate additional classification algorithms.
- Perform robust validation on larger datasets.
- Evaluate fairness across relevant customer groups.
- Establish evidence-based abstention thresholds.

## Conclusion

This project demonstrates the importance of responsible ML development by evaluating the problem, understanding the dataset, establishing a baseline, and documenting potential risks before building advanced predictive models.

**The key learning:** A successful ML project starts with understanding the problem and data, not simply training a model.
