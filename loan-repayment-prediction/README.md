# Loan Repayment Prediction

A beginner-level supervised machine learning classification project that explores whether a loan is paid back using borrower, income, credit-history, and loan-related attributes.

> **Project scope:** This repository packages the original notebook and its dataset for review and reproducibility. The original notebook and dataset have been included without modifying their contents.

## Project overview

- **Task:** Binary classification
- **Dataset:** `loan_dataset_20000.csv`
- **Records:** 20,000
- **Columns:** 22 (including the target)
- **Target:** `loan_paid_back` (`1` = loan paid back, `0` = loan not paid back)
- **Notebook:** `loan_repayment_predictor.ipynb`

The dataset contains borrower information such as age, education level, employment status, annual and monthly income, debt-to-income ratio, credit score, loan amount, interest rate, loan term, credit accounts, balances, and delinquency history.

## Workflow in the notebook

1. Load the dataset and inspect its structure and descriptive statistics.
2. Explore numerical and categorical variables.
3. Visualize repayment patterns and relationships in the data.
4. Run statistical tests (t-tests for numerical variables and chi-squared tests for categorical variables).
5. Select a set of features based on the exploratory analysis.
6. Encode selected categorical features and split the data into training and test sets.
7. Scale features for the relevant model training steps.
8. Train and compare four classification models.
9. Evaluate model performance using accuracy, F1-score, a classification report, ROC curves, and feature importance.
10. Examine repayment rates by employment status.

## Models and recorded test results

The notebook reports the following results on its 20% test split (4,000 rows):

| Model | Accuracy | F1-score |
|---|---:|---:|
| Logistic Regression | 0.8818 | 0.9285 |
| Decision Tree | 0.8965 | 0.9386 |
| Random Forest | 0.89575 | 0.93783 |
| XGBoost | 0.8988 | 0.9398 |

**XGBoost classification report recorded in the notebook:**

| Class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| 0 | 0.95 | 0.53 | 0.68 | 818 |
| 1 | 0.89 | 0.99 | 0.94 | 3,182 |

- Accuracy: 0.90
- Macro average F1-score: 0.81
- Weighted average F1-score: 0.89

The dataset target is imbalanced: 15,998 records (79.99%) have `loan_paid_back = 1`, and 4,002 records (20.01%) have `loan_paid_back = 0`. The class-wise metrics therefore provide important context beyond overall accuracy. In particular, the recorded XGBoost recall for class `0` is 0.53.

These are the results already present in the supplied notebook; they have not been independently re-run or altered for this repository.

## Repository structure

```text
loan-repayment-prediction/
├── data/
│   └── loan_dataset_20000.csv
├── loan_repayment_predictor.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Run the project

1. Clone or download this repository.
2. From the repository root, install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open the notebook:

   ```bash
   jupyter notebook loan_repayment_predictor.ipynb
   ```

4. Run the notebook cells in order.

The notebook reads `loan_dataset_20000.csv` from its current working directory. If you open it from the repository root as shown above, either place a copy of the CSV in the root or update the data path in the notebook. **The notebook has intentionally not been edited in this package**, so the included CSV is in `data/` and its existing relative path may need the dataset to be copied to the root before running.

## Dependencies

See [`requirements.txt`](requirements.txt) for the Python packages used by the notebook.

## Notes and limitations

- This is an educational machine learning project, not a production lending or credit-risk system.
- The dataset has an imbalanced target distribution; accuracy alone does not describe performance on both classes.
- The recorded XGBoost recall for class `0` is 0.53, so the model misses a portion of the class-0 examples in the reported test results.
- The notebook uses a single train/test split with `random_state=42`; the README does not claim cross-validation or external validation.
- The notebook's Random Forest section fits and predicts using the unscaled feature matrices, while Logistic Regression, Decision Tree, and XGBoost use the scaled matrices. This reflects the original notebook as supplied.
- Before any real-world use, the data source, label meaning, fairness, leakage, calibration, threshold selection, and out-of-sample performance would need careful assessment.

## Disclaimer

For learning and portfolio demonstration only. Predictions from this project should not be used as the sole basis for lending, credit approval, or other financial decisions.
