# Project: Credit Approval Prediction

**Authors:** *Pablo Ceballos and Nicolás Mangas*

**Machine Learning - CUNEF Universidad**

*November 2025*

**Objective:** To build and evaluate machine learning models to predict whether a credit card application will be approved (`+`) or rejected (`-`).

**Methodology:**
1.  **Data Preprocessing:** Handling missing values, encoding categorical variables, and scaling numerical features.
2.  **Model 1: Logistic Regression (Keras):** We implement a linear model using Keras. We apply **L1 Regularization (Lasso)** to prevent overfitting and perform automatic feature selection. We use **Grid Search** to find the optimal regularization strength (`lambda`).
3.  **Model 2: XGBoost:** We implement a non-linear, tree-based Gradient Boosting model. We use **Grid Search** to optimize its hyperparameters (estimators, depth, learning rate).
4.  **Evaluation:** We compare models using Accuracy, F1-Score, Confusion Matrices, and **Precision-Recall Curves** to understand the business impact.

**Dataset:**
* **Data:** `crx.data` (UCI Credit Approval).
* **Schema:** `crx.names`. Attributes are anonymized (`A1`, `A2`...) to protect confidentiality.
