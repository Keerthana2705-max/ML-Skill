# 📊 Sales Prediction Using Linear Regression

### Turning Retail Data into Sales Predictions

## 📌 About the Project

This project focuses on predicting retail sales using **Linear Regression**, a supervised machine learning algorithm.

Using the Superstore dataset, the model learns the relationship between product quantity, discount and sales to generate sales predictions.

## 🎯 Project Objectives

- Explore and understand real-world retail data.
- Identify relevant numerical features for prediction.
- Build and train a Linear Regression model.
- Predict sales using test data.
- Evaluate model performance using regression metrics.

## 📂 Dataset

| Details | Description |
|---|---|
| Dataset | Superstore Dataset – Final |
| File | Sample - Superstore.csv |
| Records | 9,994 |
| Columns | 21 |
| Source | [Kaggle Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) |

## ⚙️ Features Used

**Input Features**
- Quantity
- Discount

**Target Variable**
- Sales

## 🛠️ Tech Stack

- Python
- Pandas – Data manipulation
- NumPy – Numerical operations
- Scikit-learn – Machine Learning
- Google Colab – Development environment

## 🔄 Project Workflow

1. Dataset Loading
2. Data Exploration
3. Feature Selection
4. Target Variable Selection
5. Train-Test Splitting (80:20)
6. Linear Regression Model Creation
7. Model Training
8. Sales Prediction
9. Model Evaluation

## 📈 Model Performance

**Algorithm:** Linear Regression

| Evaluation Metric | Result |
|---|---:|
| Mean Squared Error (MSE) | 569282.5683 |
| R² Score | 0.0363 |

### Performance Insight

The model achieved an R² score of approximately 0.0363, indicating that the selected input features explain around 3.63% of the variation in sales.

This highlights the limitations of using only Quantity and Discount for retail sales prediction.

## 🎓 Key Learnings

- Working with real-world datasets using Pandas.
- Understanding independent and dependent variables.
- Splitting datasets into training and testing sets.
- Implementing Linear Regression with Scikit-learn.
- Making predictions and evaluating model performance.
- Managing project files using GitHub.

## 🏁 Conclusion

This project provided practical experience in implementing a machine learning regression model using real-world retail data. It demonstrates the complete process of building a basic sales prediction system, from dataset exploration to model evaluation.

---
