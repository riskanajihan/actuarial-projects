# Machine Learning for Customer Churn Prediction in Life Insurance

## Overview
This project analyzes the performance of multiple machine learning models to predict customer churn in the life insurance industry. Customer churn refers to policyholders who lapse, surrender, or terminate their policies, which poses long-term financial risks to insurers.

The study compares tree-based machine learning models and evaluates their predictive performance as well as interpretability to support data-driven retention strategies.

## Data Source
The dataset used in this project was obtained from Kaggle:
- Life Insurance Policy Data  
  https://www.kaggle.com/datasets/blackclover1/life-insurance-policy-data

Due to data licensing considerations, the raw dataset is not included in this repository.

## Methodology
- Exploratory data analysis and churn distribution analysis  
- Data cleaning, encoding, and feature scaling  
- Handling class imbalance and duplicated records  
- Model training using:
  - Decision Tree  
  - Random Forest  
  - XGBoost  
- Model evaluation using Accuracy, Precision, Recall, F1-score, and ROC-AUC  
- Model interpretability using Feature Importance, Partial Dependence Plot (PDP), and Individual Conditional Expectation (ICE)

## Key Findings
- XGBoost achieved the best overall performance in predicting customer churn  
- High recall was prioritized to minimize false negatives in churn detection  
- Policy characteristics, premium-related variables, and customer demographics were among the most influential features

## Notes
This project was completed as part of a group assignment for the Data Science course.  
My contributions focused on modeling strategy, evaluation metrics interpretation, and analytical discussion.
