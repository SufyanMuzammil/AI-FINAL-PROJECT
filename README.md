Telco Customer Churn Prediction
This is a machine learning project that predicts whether a telecom customer will leave (churn) or stay, so the company can try to keep them.

Dataset: IBM Telco Customer Churn (Kaggle). It has 7,043 customers and 21 columns. The target column is Churn (Yes / No), and about 26.5% of customers left.

What we did:
1. Cleaning: removed customerID, fixed blank TotalCharges values, and changed Yes/No to 1/0.
2. Exploration: made graphs of churn by contract type and by tenure.
3. Preparation: one-hot encoding (get_dummies), an 80/20 train-test split, and StandardScaler.
4. Models: Logistic Regression, Decision Tree, Naive Bayes, and KNN.
5. Evaluation: Accuracy, Precision, Recall, F1, ROC-AUC, and confusion matrix.
6. Extras: feature importance, overfitting check (tree depth), fairness check, and a prediction for a sample customer.

Result: Logistic Regression was the best model overall.

How to run:
1. Open the notebook in Google Colab.
2. Upload the dataset CSV file.
3. Click Runtime → Run all.

Libraries used: pandas, numpy, matplotlib, seaborn, scikit-learn

Team Members:
1.   M.Sufyan Qazi – 70146372.
2.  M.Ali Farooq – 70146755.
3.  M.Husnain– 70145395.

