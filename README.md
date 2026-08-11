# Credit Scoring Model

A machine learning-based credit scoring model for predicting loan approval using financial and credit-related applicant data.

## Project Overview

This project uses financial, credit, employment, and demographic information to predict whether a loan application will be approved.

## Dataset

The Financial Risk for Loan Approval dataset contains 20,000 records and 36 columns.

The target variable is `LoanApproved`:
- `0` — Not Approved
- `1` — Approved

## Machine Learning Models

The following classification algorithms were evaluated:

- Logistic Regression
- Decision Tree
- Random Forest

## Data Preprocessing

- Checked for missing values
- Removed `ApplicationDate` and `RiskScore`
- Applied one-hot encoding to categorical features
- Split data into 80% training and 20% testing
- Applied StandardScaler

## Results

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 96.75% | 93.57% | 92.78% | 93.17% |
| Decision Tree | 88.58% | 75.91% | 76.46% | 76.19% |
| Random Forest | 92.80% | 89.11% | 79.60% | 84.09% |

### Best Model

Logistic Regression achieved the best overall performance with:

- Accuracy: **96.75%**
- Precision: **93.57%**
- Recall: **92.78%**
- F1 Score: **93.17%**
- ROC-AUC: **99.49%**

## Project Files

- `CodeAlpha_Task1_Credit_Scoring_Model.ipynb` — Complete Jupyter/Colab notebook
- `credit_scoring_logistic_regression.pkl` — Trained Logistic Regression model
- `credit_scoring_scaler.pkl` — Feature scaler
- `cleaned_loan_data.csv` — Processed dataset
- `feature_importance.csv` — Feature coefficients
- `final_model_comparison.csv` — Model performance comparison

## Conclusion

The results demonstrate that Logistic Regression effectively predicts loan approval using the available financial and credit-related features.
