# Telecom Customer Churn Prediction

End-to-end project to analyze telecom customer data and build a machine learning model to predict customer churn.

## 1. Project Overview

This project uses the [Telco Customer Churn dataset] from Kaggle to:

- Perform exploratory data analysis (EDA) on customer behaviour
- Clean and preprocess numerical and categorical features
- Handle missing values and inconsistent data (`TotalCharges`, etc.)
- Build and evaluate classification models to predict churn
- Visualize key drivers of churn (tenure, contract type, monthly charges, etc.)

This is a standalone, non-NDA project I use to demonstrate my workflow in Python and pandas.

## 2. Tech Stack

- Python 3.13
- pandas, numpy
- matplotlib, seaborn
- scikit-learn

## 3. Project Structure

```text
telecom-churn-prediction/
├─ data/
│   └─ WA_Fn-UseC_-Telco-Customer-Churn.csv
├─ src/
│   └─ telecom_churn_prediction.py
├─ notebooks/
├─ models/
├─ README.md
├─ requirements.txt
└─ .gitignore
