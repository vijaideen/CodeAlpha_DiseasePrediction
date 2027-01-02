# Task 4: Disease Prediction from Medical Data

This project was completed as part of the **CodeAlpha Machine Learning Internship**.

## Objective
Predict whether a breast lump is malignant or benign.

## Dataset
Breast Cancer Wisconsin (Diagnostic), UCI ML Repository, loaded through scikit-learn. 569 samples and 30 measurements of cell nuclei: 212 malignant, 357 benign.

## Method
- 80/20 stratified split
- Scaler fitted on training data only
- Compared Logistic Regression, SVM, Random Forest and XGBoost

## Thought process
- **The goal:** a missed cancer case is the worst error, so I focused on recall for malignant cases.
- **Avoiding leakage:** I split the data before fitting the scaler.
- **Models:** I compared four classifiers, from simple to more complex.
- **Choice:** the more complex models did not do better here, so I chose Logistic Regression.

## Results
Scores are for the malignant class.

| Model | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| **Logistic Regression** | 0.976 | 0.976 | 0.976 | 0.995 |
| SVM | 0.976 | 0.976 | 0.976 | 0.995 |
| Random Forest | 0.951 | 0.929 | 0.940 | 0.994 |
| XGBoost | 0.974 | 0.905 | 0.938 | 0.993 |

Logistic Regression and SVM performed best. I chose Logistic Regression for its simplicity.

## Limitations
Small test set (114 samples) and a single split. Not for real medical use.

## How to run
Open the notebook (`.ipynb`) in Google Colab and run the cells in order.
