# CreditLens AI
### Explainable Credit Risk Prediction & Analytics

**Developed by Mansi Shimpi**  
MSc Data Science | University of Bristol

## Project Overview

CreditLens AI is an end-to-end machine learning project focused on predicting credit card defaults, analysing customer risk and explaining model predictions using SHAP.

The project demonstrates statistical analysis, feature engineering, predictive modelling, probability calibration and responsible AI practices relevant to banking and financial services.

## Dataset

- Source: UCI Default of Credit Card Clients Dataset
- Total customers: 30,000
- Original features: 23
- Training, validation and test split: 60:20:20

## Technology Stack

- Python
- Pandas and NumPy
- Scikit-learn
- XGBoost
- SHAP
- Matplotlib and Seaborn
- Google Colab
- GitHub

## Project Workflow

1. Data collection and cleaning
2. Exploratory data analysis
3. Financial feature engineering
4. Logistic Regression modelling
5. XGBoost modelling
6. Probability calibration
7. Model comparison and selection
8. Independent test evaluation
9. Explainable AI using SHAP
10. Customer risk segmentation
11. Exploratory fairness analysis

## Final Model Performance

Selected model: XGBoost

| Metric | Test Result |
|---|---:|
| Test customers | 6,000 |
| Accuracy | 82.17% |
| Precision | 68.70% |
| Recall | 35.57% |
| F1 Score | 46.87% |
| ROC-AUC | 0.7872 |
| Average Precision | 0.5727 |
| Brier Score | 0.1323 |

## Key Findings

SHAP analysis identified repayment delays, recent repayment status and credit utilisation as leading contributors to model predictions.

The project also explores customer risk segmentation and demographic differences in model performance.

## Limitations

The model has relatively low recall at the selected classification threshold. Further threshold optimisation and external validation would be required before any practical implementation.

The dataset represents historical Taiwanese credit card customers and may not generalise to other populations or modern UK lending environments.

Risk categories are illustrative and the fairness analysis is exploratory. This project is intended for educational and portfolio purposes, not production lending decisions.

## How to Run

Open the notebook in Google Colab and execute the cells sequentially.

Install the required dependencies:

`pip install ucimlrepo pandas numpy scikit-learn xgboost shap matplotlib seaborn joblib`

Dataset: https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients

## Author

**Mansi Shimpi**

MSc Data Science, University of Bristol

GitHub: https://github.com/Manasi-lang

LinkedIn: https://www.linkedin.com/in/mansi-shimpi87
