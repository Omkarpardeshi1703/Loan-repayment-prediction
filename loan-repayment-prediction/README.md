# Loan Repayment Prediction

A beginner-friendly supervised machine-learning classification project that explores whether a loan was paid back using borrower and loan characteristics.

## Project objective

Predict the target column `loan_paid_back`:

- `1` — loan paid back
- `0` — loan not paid back

The repository includes a 20,000-row CSV dataset supplied with the project and a cleaned notebook that performs exploratory data analysis, preprocessing, model comparison, and evaluation.

## Dataset

- File: `data/loan_dataset_20000.csv`
- Rows and columns: 20,000 rows and 22 columns
- Target: `loan_paid_back`
- Missing values: the supplied file was checked during packaging and contains no missing values.

**Dataset note:** The dataset was supplied for this project. Its original source, collection method, and permission for redistribution were not established here. Verify the dataset licence/provenance before making the repository public. If redistribution is not permitted, remove the CSV from the repository and update the notebook's data-loading instructions.

## Workflow

1. Load and inspect the dataset.
2. Explore the target and selected feature relationships.
3. Separate predictors from the target.
4. Split the data into training and test sets using stratification.
5. Preprocess numerical and categorical columns inside scikit-learn pipelines.
6. Train and compare Logistic Regression, Decision Tree, Random Forest, and Extra Trees.
7. Evaluate using accuracy, precision, recall, F1-score, ROC-AUC, classification report, and confusion matrix.

The notebook uses a pipeline so preprocessing is fitted on the training data rather than the test data. Categorical variables are one-hot encoded instead of being assigned arbitrary integer order.

## Repository structure

```text
loan-repayment-prediction/
├── data/
│   └── loan_dataset_20000.csv
├── notebooks/
│   └── loan_repayment_predictor.ipynb
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

## Run locally

Recommended: Python 3.10 or newer.

```bash
git clone https://github.com/YOUR-USERNAME/loan-repayment-prediction.git
cd loan-repayment-prediction

python -m venv .venv
# macOS/Linux:
source .venv/bin/activate
# Windows PowerShell:
# .venv\Scripts\Activate.ps1

pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/loan_repayment_predictor.ipynb` and run the cells from top to bottom.

## Results

Run the notebook to generate the model comparison table and evaluation plots. Add your actual measured scores here after execution; do not copy example or estimated metrics.

## Limitations and responsible use

This is an educational portfolio project, not a production credit-risk model. Dataset provenance and representativeness have not been independently verified. Real lending models require much more extensive validation, calibration, explainability, privacy controls, and fairness assessment. Predictions should not be used as the sole basis for lending decisions.

## Author

Add your name and relevant profile links here.
