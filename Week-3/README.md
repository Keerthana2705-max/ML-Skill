# Week-3: Customer Segmentation Using K-Means Clustering

## Project Overview
This project implements K-Means Clustering, an unsupervised machine learning algorithm, to segment mall customers based on their annual income and spending behaviour.

The analysis helps identify different customer groups and understand their purchasing patterns for better business and marketing decisions.

## Objective
To implement K-Means Clustering using Python and group customers based on Annual Income and Spending Score.

## Dataset
- **Dataset Name:** Mall Customer Segmentation Data
- **Source:** Kaggle
- **File Name:** Mall_Customers.csv
- **Total Records:** 200
- **Total Features:** 5

**Dataset Link:**  
https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Features
- Dataset loading and exploration
- Exploratory Data Analysis (EDA)
- Missing value and duplicate checking
- Descriptive statistical analysis
- Histograms and box plot visualization
- Feature selection and scaling
- Optimal cluster identification using the Elbow Method
- Customer segmentation using K-Means
- Cluster visualization with centroids
- Clustering evaluation using Silhouette Score

## Selected Features
The following features are used for customer segmentation:

- **Annual Income (k$):** Customer's annual income in thousands of dollars.
- **Spending Score (1-100):** Score assigned based on customer spending behaviour.

## Algorithm
### K-Means Clustering

K-Means is an unsupervised machine learning algorithm that groups similar data points into clusters based on their distance from cluster centroids.

The Elbow Method is used to determine the suitable number of clusters, and StandardScaler is applied to scale the selected features before clustering.

## Implementation Steps
1. Import the required libraries.
2. Load the Mall Customers dataset.
3. Display the first five records.
4. Check dataset shape and information.
5. Analyze missing values and duplicate records.
6. Generate descriptive statistics.
7. Perform EDA using histograms and box plots.
8. Select Annual Income and Spending Score.
9. Apply feature scaling using StandardScaler.
10. Determine the optimal number of clusters using the Elbow Method.
11. Train the K-Means Clustering model.
12. Assign customers to clusters.
13. Visualize clusters and centroids.
14. Calculate the Silhouette Score.
15. Interpret customer segments.

## Outputs
<h2>HISTOGRAM:</h2>
<h3>Annual Income Distribution:</h3>

<img width="656" height="621" alt="image" src="https://github.com/user-attachments/assets/be04e56d-0b80-45c6-bd46-abf9168d5903" />
<h3>Spending Score Distribution</h3>
<img width="795" height="607" alt="image" src="https://github.com/user-attachments/assets/7ee879c9-70dd-4d2d-bb3f-04396208ceff" />
<h2>BOX PLOT:</h2>
<h3>Annual Income</h3>
<img width="696" height="587" alt="image" src="https://github.com/user-attachments/assets/44d47362-d5c0-4f75-9bf9-f468c9674805" />
<h3>Spending Score</h3>
<img width="857" height="632" alt="image" src="https://github.com/user-attachments/assets/50271d3c-a93a-4722-b84d-8e96e4737ff9" />
<h2>ELBOW METHOD:</h2>
<img width="896" height="587" alt="image" src="https://github.com/user-attachments/assets/b058abb6-b52f-4dd9-bb09-50bf2d623bb9" />
<h2>SCATTER PLOT:</h2>
<h3>Customer Segmentation using K-Means</h3>
<img width="1072" height="768" alt="Screenshot 2026-12-23 093936" src="https://github.com/user-attachments/assets/30559b33-229a-4f57-83a0-0eb652bd8564" />

## Results
The K-Means algorithm groups customers into five segments based on their income and spending behaviour.

The identified customer groups help distinguish high-value customers, low-spending customers, and other customer categories.

The Silhouette Score is used to evaluate the quality of the clustering results.

## Conclusion
This project demonstrates the use of unsupervised machine learning for customer segmentation. K-Means Clustering helps identify customer behaviour patterns and provides useful insights for targeted marketing and business decision-making.

## Project Structure

```text
Week-3-Customer-Segmentation/
│
├── Week3_Customer_Segmentation.ipynb
├── README.md
└── Mall_Customers.csv
```

