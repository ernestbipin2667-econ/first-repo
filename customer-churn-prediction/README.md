# Customer Churn Prediction — End-to-End Classification

A beginner end-to-end machine-learning project exploring customer churn in the IBM Telco Customer Churn dataset.

## Business problem
Telecom providers need to identify customer segments with a higher likelihood of leaving so retention teams can prioritise outreach and service improvements.

## Dataset
- Source: IBM Telco Customer Churn dataset, retrieved from OpenML (data_id=42178).
- Approximately 7,043 customer records.
- Target: `Churn` (Yes/No), encoded as a binary outcome.
- The dataset version used here does not contain a customerID field. Row numbers must not be treated as real customer identities.

## Workflow
1. Load and inspect the dataset.
2. Check data types, missing values and duplicates.
3. Clean text fields and convert `TotalCharges` to numeric.
4. Explore churn patterns by contract, tenure, charges, internet service, tech support and payment method.
5. Engineer tenure-group and service-count features.
6. Split data into stratified training and test sets.
7. Build preprocessing pipelines for numerical and categorical variables.
8. Compare a DummyClassifier baseline with class-weighted Logistic Regression.
9. Evaluate using confusion matrix, accuracy, precision, recall, F1-score and ROC-AUC.
10. Translate model findings into retention-oriented recommendations.

## Tools
Python, pandas, NumPy, Matplotlib and scikit-learn.

## Run
Open `customer_churn_prediction.ipynb` in Jupyter Notebook or Google Colab and run the cells from top to bottom. The notebook fetches the dataset from OpenML.

## Important limitations
- This is an educational modelling exercise, not a production churn system.
- Model performance should be interpreted using the evaluation metrics produced when the notebook is run; no unverified performance score is claimed here.
- The dataset has no customerID in the version used. It cannot produce an actionable list of real customer accounts.
- Observational patterns do not establish that a feature causes churn.
- Any real retention deployment would require validation on current, authorised customer data and ongoing monitoring.

