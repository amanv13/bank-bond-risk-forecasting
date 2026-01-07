# Bank Bond Risk Forecasting using Machine Learning

## Overview
This project builds a risk-aware machine learning framework to forecast bank bond yields under normal, stress, and severe stress scenarios.

Bond yields are decomposed into:
- Government bond yield (macro-driven)
- Credit spread (risk-driven)

Quantile Gradient Boosting is used to capture tail-risk behavior in credit spreads.

---

## Project Structure

bank-bond-risk-forecasting/
├── data/
│ ├── X_govt.csv
│ ├── X_spread.csv
│ ├── y_govt.csv
│ └── y_spread.csv
│
├── notebooks/
│ ├── 01_data_collection.ipynb
│ ├── 02_mean_modeling.ipynb
│ └── 03_quantile_risk_modeling.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore


---

## Methodology
1. Macroeconomic and financial stress data is collected and processed
2. Government yields and credit spreads are modeled separately
3. Mean behavior is learned using Gradient Boosting
4. Stress scenarios are modeled using Quantile Gradient Boosting (90% and 95%)
5. Bank bond yields are reconstructed by combining macro and risk components
6. Risk envelopes and stress premiums are visualized

---

## Key Insights
- Credit spreads are macro-driven in normal conditions
- Financial stress dominates during extreme scenarios
- Bank borrowing costs increase sharply under stress
- Quantile models capture tail risk missed by average models

---

## Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib
- FRED API

---

## Use Case
This framework can be used by:
- Fintech risk platforms
- Credit analysts
- Fixed income investors
- Stress testing and scenario analysis
