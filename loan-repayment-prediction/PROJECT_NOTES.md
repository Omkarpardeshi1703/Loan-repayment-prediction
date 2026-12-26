# Packaging and notebook improvements

This GitHub-ready package is based on the uploaded `loan_repayment_predictor.ipynb` and `loan_dataset_20000.csv`.

The notebook has been reorganized into a reproducible workflow. Key changes:
- Uses a relative path to load the CSV from `data/`.
- Uses all predictor columns except `loan_paid_back` in the revised baseline, rather than the original manually selected subset.
- Uses a stratified train/test split.
- Performs imputation, scaling, and one-hot encoding inside a scikit-learn pipeline fitted only on training data.
- Uses consistent preprocessing across models.
- Reports accuracy, precision, recall, F1-score, ROC-AUC, classification report, and confusion matrix.
- Avoids claiming a winning model or reporting metrics before the notebook is run.

The original uploaded notebook is not included as a second copy; the cleaned notebook is the main notebook in `notebooks/`.
