@'

\# Supervised Classification Modeling \& Hyperparameter Tuning



\## Project Overview



This project implements a supervised machine learning classification workflow using the UCI Bank Marketing dataset.



The objective is to predict whether a customer will subscribe to a term deposit based on available customer and campaign-related information.



\## Dataset



\- Dataset: Bank Marketing Dataset

\- Records: 45,211

\- Original Features: 16

\- Target Variable: `y`

\- Target Classes:

&#x20; - 0: No Subscription

&#x20; - 1: Subscription



The `duration` feature was excluded to prevent data leakage because it is only known after a customer interaction.



\## Machine Learning Models



Four classification algorithms were implemented:



1\. Logistic Regression

2\. Random Forest Classifier

3\. Extra Trees Classifier

4\. XGBoost Classifier



\## Preprocessing



\- Missing value imputation

\- Standard scaling for numerical features

\- One-hot encoding for categorical features

\- 80/20 stratified train-test split



\## Hyperparameter Optimization



GridSearchCV was used with 5-fold Stratified K-Fold Cross-Validation.



ROC-AUC was selected as the primary model selection metric.



\## Evaluation Metrics



\- Accuracy

\- Precision

\- Recall

\- F1-Score

\- ROC-AUC

\- Confusion Matrix

\- ROC Curve



\## Project Structure



```text

supervised-modeling-tuning/

│

├── data/

│   └── bank-full.csv

│

├── notebooks/

│   └── model\_comparison\_tuning.ipynb

│

├── models/

│   └── champion\_model.joblib

│

├── reports/

│   ├── model\_comparison.csv

│   ├── cross\_validation\_results.csv

│   ├── champion\_classification\_report.csv

│   ├── roc\_auc\_comparison.png

│   └── confusion\_matrices.png

│

├── .gitignore

├── requirements.txt

└── README.md

