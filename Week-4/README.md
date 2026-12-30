# Week-4 Ridge Regression – Indian Electric Vehicle Price Prediction

## Project Overview

This project implements Ridge Regression to predict electric vehicle prices using the Indian Electric Vehicle dataset.

The main objective is to analyze vehicle attributes, preprocess the dataset, train a Ridge Regression model, evaluate its performance, and understand how different regularization parameters (alpha) affect prediction accuracy and model complexity.

## Objectives

- Load and explore the Indian Electric Vehicle dataset.
- Analyze vehicle attributes and price-related features.
- Check missing values and duplicate records.
- Encode categorical variables using One-Hot Encoding.
- Select relevant features influencing vehicle price.
- Split the dataset into training and testing sets.
- Standardize input features using StandardScaler.
- Train a Ridge Regression model.
- Predict vehicle prices using training and testing data.
- Evaluate model performance using MAE, RMSE, and R² score.
- Compare different alpha values to analyze regularization effects.
- Visualize model performance and predicted prices.

## Dataset Description

**Dataset Name:** Indian Electric Vehicle Dataset

**File Name:** `ev_car_India_dataset.csv`

The dataset contains information about electric vehicles available in India.

| Feature | Description |
|---|---|
| Brand | Electric vehicle manufacturer |
| Model | Vehicle model name |
| Price | Vehicle price (Target Variable) |
| Range | Driving range |
| Power | Motor power |
| Battery | Battery capacity |

**Dataset Size:** 26 records and 6 columns.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Loading

Load the Indian Electric Vehicle dataset using Pandas and inspect its structure, columns, and sample records.

### 2. Exploratory Data Analysis

Explore the dataset using:

- Dataset shape and information
- Descriptive statistics
- Column names
- Missing value analysis
- Duplicate record analysis

### 3. Data Preprocessing

Prepare the dataset for machine learning by:

- Encoding categorical variables using Pandas `get_dummies()`.
- Removing the target variable from the input features.
- Separating input features and target variable.
- Standardizing input features using StandardScaler.

### 4. Feature Selection

The input features include vehicle attributes such as brand, model, driving range, motor power, and battery capacity.

**Target Variable:**
- Price

Categorical features are converted into numerical values using One-Hot Encoding.

### 5. Train-Test Split

Split the dataset into training and testing sets.

- Training Data: 80%
- Testing Data: 20%
- Random State: 42

This allows the model to be trained on one portion of the dataset and evaluated on unseen data.

### 6. Feature Standardization

StandardScaler is used to standardize the input features.

Standardization transforms features to have approximately zero mean and unit variance.

The scaler is fitted on the training data and then applied to both training and testing data to prevent data leakage.

### 7. Ridge Regression Model

Train a Ridge Regression model using Scikit-learn.

Ridge Regression applies L2 regularization to control model complexity and reduce overfitting.

The objective function is:

\[
Loss = \sum (y-\hat{y})^2 + \alpha \sum w^2
\]

Where:

- y = Actual price
- ŷ = Predicted price
- w = Model coefficients
- α = Regularization parameter

The initial model uses:

`Ridge(alpha=1.0)`

### 8. Model Prediction

Use the trained model to predict vehicle prices on:

- Training dataset
- Testing dataset

Compare predicted prices with actual values to understand model performance.

### 9. Model Evaluation

Evaluate the model using the following metrics:

| Metric | Description |
|---|---|
| MAE | Measures the average absolute difference between actual and predicted prices |
| RMSE | Measures prediction error while giving greater importance to larger errors |
| R² Score | Measures how well the model explains variation in vehicle prices |

Training and testing performance can be compared to understand generalization and possible overfitting.

### 10. Alpha Parameter Comparison

Experiment with different regularization parameters:

```python
alphas = [0.01, 0.1, 1, 10, 100]
```

For each alpha value:

- Train a Ridge Regression model.
- Predict vehicle prices on the testing dataset.
- Calculate MAE.
- Calculate RMSE.
- Calculate R² score.
- Store the results in a comparison DataFrame.

## Alpha Value Comparison

Different alpha values were tested to analyze their impact on Ridge Regression prediction accuracy.

| Alpha (α) | MAE | RMSE | R² Score |
|-----------|----------:|----------:|----------:|
| 0.01 | 11.3233 | 14.9460 | 0.57445 |
| 0.1  | 11.3096 | 14.9457 | 0.57447 |
| 1    | 11.1864 | 14.9538 | 0.57401 |
| 10   | 11.2952 | 15.3464 | 0.55135 |
| 100  | 16.3202 | 18.8769 | 0.32117 |

### Observation

- Alpha values from 0.01 to 1 provide similar prediction accuracy.
- Alpha = 1 achieves the lowest MAE.
- Increasing alpha to 10 and 100 reduces the R² score and increases prediction errors.
- A very high alpha value causes stronger regularization and may lead to underfitting.

Alpha = 1 provides the best MAE among the tested values and offers a reasonable regularization level for this dataset.

### 11. Data Visualization

The project includes the following visualizations:

<h3>Alpha vs R² Score</h3>
  <Figure size 640x480 with 1 Axes><img width="576" height="457" alt="image" src="https://github.com/user-attachments/assets/c7819326-f590-4a21-9466-8ac9ed0fd8c1" />

<h3>Alpha vs RMSE</h3>
  <Figure size 640x480 with 1 Axes><img width="567" height="457" alt="image" src="https://github.com/user-attachments/assets/34e4993b-7d99-49a0-826d-354076530f3d" />

<h3>Alpha vs MAE</h3>
<Figure size 640x480 with 1 Axes><img width="563" height="457" alt="image" src="https://github.com/user-attachments/assets/ebf7c990-82f6-439a-b9d1-1e541a4c4436" />

<h3>Actual Price vs Predicted Price</h3>
<Figure size 640x480 with 1 Axes><img width="563" height="453" alt="image" src="https://github.com/user-attachments/assets/f62f6c94-988f-49ee-ae61-e854d64e9091" />


These plots help analyze the impact of regularization on model accuracy and prediction performance.

## Results and Analysis

Ridge Regression learns the relationship between electric vehicle specifications and vehicle prices.

The alpha comparison demonstrates how regularization influences the model.

- Smaller alpha values apply weaker regularization.
- Larger alpha values apply stronger regularization.
- Stronger regularization reduces coefficient magnitude.
- Excessive regularization may cause underfitting.
- Comparing training and testing scores helps identify overfitting and generalization issues.

The best alpha value should be selected based on testing or validation performance.

## Expected Output

- Dataset exploration and statistical summary
- Missing value and duplicate record analysis
- Encoded categorical features
- Standardized input features
- Training and testing data split
- Ridge Regression model training
- Predicted electric vehicle prices
- MAE, RMSE, and R² evaluation metrics
- Alpha comparison table
- Alpha vs R² visualization
- Alpha vs RMSE visualization
- Alpha vs MAE visualization
- Actual vs Predicted Price visualization
-Best Alpha,RMSE,MAE,R2 Score Value

## Conclusion

This project demonstrates the implementation of Ridge Regression for electric vehicle price prediction using Python and Scikit-learn.

It includes data exploration, categorical encoding, feature standardization, model training, prediction, and performance evaluation.

By comparing different alpha values, the project illustrates how L2 regularization influences model complexity, overfitting, and prediction accuracy.
