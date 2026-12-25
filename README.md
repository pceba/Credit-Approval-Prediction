# Credit Approval Prediction

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Authors:** Pablo Ceballos Arenas & Nicolás Mangas Álvarez  
**Course:** Machine Learning — CUNEF Universidad (November 2025)

## Objective

Build, tune, and evaluate supervised machine learning models to predict whether a credit card application will be approved (`+`) or rejected (`-`) on the UCI Credit Approval dataset.

## Methodology

1. **Data Preprocessing:** Handling missing values, encoding categorical variables, and scaling numerical features.
2. **Model 1 — Logistic Regression (Keras):** Linear classifier implemented in TensorFlow/Keras with **L1 regularization (Lasso)** to prevent overfitting and induce automatic feature selection, tuned via Grid Search over regularization strength ($\lambda$).
3. **Model 2 — XGBoost:** Non-linear gradient-boosted decision trees tuned via Grid Search over number of estimators, tree depth, and learning rate.
4. **Evaluation:** Model comparison across **Accuracy**, **F1-Score**, **Confusion Matrices**, and **Precision-Recall Curves** to evaluate risk vs. approval trade-offs.

## Dataset

- **Data:** [`data/crx.data`](data/crx.data) — UCI Credit Approval Dataset
- **Schema:** [`data/crx.names`](data/crx.names) — attributes are anonymized (`A1`, `A2`, …) to protect applicant confidentiality.

## Repository Structure

```text
Credit-Approval-Prediction/
├── data/
│   ├── crx.data                  # UCI Credit Approval dataset
│   └── crx.names                 # Dataset metadata & attribute description
├── notebooks/
│   └── CreditApproval.ipynb      # End-to-end preprocessing, tuning & evaluation
├── presentation/
│   └── CreditApproval.pdf        # Project presentation slides
└── requirements.txt              # Python dependencies
```

## Getting Started

```bash
git clone https://github.com/pceba/Credit-Approval-Prediction.git
cd Credit-Approval-Prediction

python -m venv .venv
pip install -r requirements.txt

jupyter notebook notebooks/CreditApproval.ipynb
```

See the presentation deck in [presentation/CreditApproval.pdf](presentation/CreditApproval.pdf).

## License

[MIT](LICENSE)