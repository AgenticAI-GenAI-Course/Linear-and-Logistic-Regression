# Linear and Logistic Regression: Notes and Projects

Complete notes, quick-revision sheets and two end-to-end, real-world projects for the two most important models in machine learning. Every notebook opens directly in Google Colab, so you need no setup: click a badge, then **File → Save a copy in Drive** to run and edit your own copy. The datasets load automatically.

## 📘 Notes

| Topic | Notebook | Full notes (PDF) | Compressed notes (PDF) |
|---|---|---|---|
| **Linear regression** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AgenticAI-GenAI-Course/Linear-and-Logistic-Regression/blob/main/notes/Linear_Regression_Notes.ipynb) | [Linear_Regression_Notes.pdf](notes/Linear_Regression_Notes.pdf) | [Linear_Regression_Quick_Revision.pdf](notes/Linear_Regression_Quick_Revision.pdf) |
| **Logistic regression** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AgenticAI-GenAI-Course/Linear-and-Logistic-Regression/blob/main/notes/Logistic_Regression_Notes.ipynb) | [Logistic_Regression_Notes.pdf](notes/Logistic_Regression_Notes.pdf) | [Logistic_Regression_Quick_Revision.pdf](notes/Logistic_Regression_Quick_Revision.pdf) |

**Linear regression notes cover:**
- the model, the MSE cost function, the closed-form (OLS) solution and gradient descent from scratch;
- multiple regression and scikit-learn;
- train/validation/test splits and cross-validation;
- R², adjusted R², RMSE, MAE and MAPE;
- the five assumptions with their tests (Durbin-Watson, Breusch-Pagan, Jarque-Bera, VIF);
- reading a statsmodels summary and bootstrapped confidence intervals;
- interpreting coefficients;
- polynomial features and the bias-variance trade-off;
- Ridge, Lasso and Elastic Net;
- data preparation (imputation, outliers, encoding, leakage);
- saving models;
- a cheat sheet and 10 interview questions.

**Logistic regression notes cover:**
- why linear regression fails for classification, the sigmoid, the decision boundary and the geometric view;
- odds, log-odds and odds ratios;
- maximum likelihood and log-loss, and why MSE doesn't work;
- gradient descent from scratch;
- scikit-learn and regularisation (C);
- the confusion matrix, precision, recall and F1;
- ROC-AUC and PR-AUC;
- choosing the threshold from business costs;
- class imbalance;
- multi-class (one-vs-rest and softmax);
- the statsmodels Logit summary;
- assumptions, outliers and calibration;
- a cheat sheet and 10 interview questions.

## 🏢 Projects

| Project | Model | Business question | Open |
|---|---|---|---|
| [**Summit Health Insurance: Premium Pricing**](projects/Project_1_Summit_Health_Insurance_Premium_Prediction.ipynb) | Linear regression | Predict each customer's annual medical cost to price policies fairly, and explain what drives cost | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AgenticAI-GenAI-Course/Linear-and-Logistic-Regression/blob/main/projects/Project_1_Summit_Health_Insurance_Premium_Prediction.ipynb) |
| [**NorthStar Wireless: Customer Churn**](projects/Project_2_NorthStar_Wireless_Customer_Churn.ipynb) | Logistic regression | Identify customers likely to cancel, explain why, and choose whom to target so that the retention campaign makes money | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AgenticAI-GenAI-Course/Linear-and-Logistic-Regression/blob/main/projects/Project_2_NorthStar_Wireless_Customer_Churn.ipynb) |

Both projects follow the steps of a real industry project:

1. Business problem, objectives and success metrics
2. Data understanding and a data dictionary
3. Data quality checks and cleaning
4. Exploratory data analysis with business insights
5. Statistical tests (t-test, ANOVA, chi-square, Mann-Whitney)
6. Feature engineering
7. Train/validation/test split and a baseline
8. Model building with statsmodels and scikit-learn
9. Assumption and diagnostic checks
10. Model improvement, regularisation and cross-validation
11. Final evaluation on held-out data
12. Business interpretation (dollar effects, odds ratios)
13. A decision tool (pricing simulator / profit-maximising threshold and retention list)
14. Recommendations, risks, limitations and next steps
15. Saving the model for deployment

## 📂 Repository structure

```
├── notes/       Notes notebooks, full notes PDFs, quick-revision PDFs
├── projects/    Two end-to-end case-study notebooks
└── data/        insurance.csv, telco_churn.csv
```

## Data sources

- `data/insurance.csv`: the public "Medical Cost Personal" dataset (originally from the book *Machine Learning with R*, also published on Kaggle).
- `data/telco_churn.csv`: IBM's public "Telco Customer Churn" sample dataset (also published on Kaggle).

> *Summit Health Insurance and NorthStar Wireless are fictional companies created for these case studies. The data does not come from any real insurer or telecom provider.*
