# Diabetes Prediction: Hidden Missing Data and the Cost of Missed Cases

Logistic Regression on the Pima Indians Diabetes Database (Kaggle).

## What I did
- Treated unrealistic zeros as missing values
- Used median imputation, scaling and balanced Logistic Regression
- Compared decision thresholds

## Test results
| Metric | Threshold 0.5 | Threshold 0.3 |
|---|---|---|
| Recall | 0.704 | 0.889 |
| Precision | 0.603 | 0.545 |
| Accuracy | 0.734 | 0.701 |

ROC-AUC: 0.813

## How to run
Open the notebook in Google Colab and upload `diabetes.csv` from Kaggle.

This is a learning project, not for medical diagnosis.

**Author:** Jeffin Joji
