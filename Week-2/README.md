# Week-2:Customer Churn Prediction Using Logistic Regression

## Project Overview

Customer Churn Prediction is a Machine Learning project that predicts whether a customer will leave a company or continue using its services.

This project uses Logistic Regression, a supervised Machine Learning classification algorithm, to identify customers who are likely to discontinue their subscriptions.

The model is trained using customer information such as tenure, monthly charges, total charges, contract type, and internet service type.

## Objective

To implement a Logistic Regression model using Python and predict customer churn based on historical customer data.

## Dataset Details

- **Dataset Name:** Telco Customer Churn
- **Source:** Kaggle
- **Dataset Link:** https://www.kaggle.com/datasets/blastchar/telco-customer-churn
- **File Name:** WA_Fn-UseC_-Telco-Customer-Churn.csv
- **Target Variable:** Churn

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook
- Google Colab

## Input Features

The following features are used to train the model:

- Tenure
- Monthly Charges
- Total Charges
- Contract
- Internet Service

## Machine Learning Algorithm

**Logistic Regression**

Logistic Regression is a supervised Machine Learning algorithm used for binary classification. It predicts whether a customer will churn or stay based on the selected input features.

## Project Workflow

1. Load the Telco Customer Churn dataset.
2. Explore the dataset and display the first five records.
3. Select input features and the target variable.
4. Handle missing values in the dataset.
5. Convert categorical features into numerical values using One-Hot Encoding.
6. Split the dataset into 80% training data and 20% testing data.
7. Apply Standard Scaling to numerical features.
8. Train the Logistic Regression model.
9. Predict customer churn.
10. Evaluate model performance using accuracy, classification report, and confusion matrix.

## Expected Output

- First five records of the dataset
- Preprocessed dataset
- Training and testing dataset shapes
- Predicted customer churn values (Yes / No)
- Model accuracy
- Classification report
- Confusion matrix

## Model Evaluation

The model performance is evaluated using Accuracy Score.

Accuracy measures the proportion of correct predictions made by the model on the testing dataset.

## Conclusion

This project demonstrates how Logistic Regression can be applied to customer churn prediction using real-world telecom customer data.

The model helps identify customers who may leave a company and provides insights that can support customer retention strategies.

## Project Structure

Week-2-Customer-Churn-Prediction/

├── Week2_Customer_Churn_Prediction.ipynb

├── README.md

└── WA_Fn-UseC_-Telco-Customer-Churn.csv 
