
# Home Credit Default Risk Prediction

A machine learning project developed as part of the **GCI World 2026 Data Science & AI Program**, organised by the Matsuo-Iwasawa Lab at The University of Tokyo.

The project focuses on predicting credit default risk using the Home Credit dataset. It explores financial and credit-related data to build predictive models that can help assess a borrower's likelihood of repayment.

## Project Overview

The objective of the Home Credit competition was to develop machine learning models capable of predicting the probability that a loan applicant would experience payment difficulties.

The project involved data analysis, feature engineering, model development, cross-validation, and hyperparameter optimisation to improve predictive performance.

## Methodology

The following techniques and approaches were used:

- **Data Analysis:** Explored the available credit-related datasets to understand patterns and relationships.
- **Feature Engineering:** Created and transformed features to improve model performance.
- **Model Development:** Implemented and evaluated multiple gradient boosting algorithms.
- **Ensemble Learning:** Combined LightGBM, XGBoost, and CatBoost to develop an ensemble prediction model.
- **Cross-Validation:** Used cross-validation to evaluate model performance and support model selection.
- **Hyperparameter Optimisation:** Applied Optuna for systematic hyperparameter tuning.

## Models and Technologies

| Category | Tools / Techniques |
|---|---|
| Programming Language | Python |
| Machine Learning | LightGBM, XGBoost, CatBoost |
| Ensemble Learning | Model Ensembling |
| Hyperparameter Tuning | Optuna |
| Model Evaluation | ROC-AUC |
| Validation | Cross-Validation |
| Data Analysis | Pandas, NumPy |

## Results

**ROC-AUC Score: 76.64**

The final approach used an ensemble of LightGBM, XGBoost, and CatBoost models to predict credit default risk.

## Repository Structure

```text
Home-Credit-Default-Risk/
│
├── data/
│   └── Dataset files (if permitted)
│
├── notebooks/
│   ├── tutorial.ipynb
│   └── project notebooks
│
├── reports/
│   └── Project findings and analysis
│
├── requirements.txt
└── README.md
```

*The structure above is a suggested organisation and may be updated to reflect the actual repository contents.*

## Programme

**GCI World 2026 Data Science & AI Program**  
Matsuo-Iwasawa Lab, The University of Tokyo  
September 2026 – Present

This project was completed as part of the programme's credit risk competition.

---

*This repository documents the analytical workflow, modelling techniques, and learnings from the Home Credit Default Risk competition.*
