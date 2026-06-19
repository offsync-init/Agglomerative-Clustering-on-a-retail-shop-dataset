# Retail Store Customer Segmentation Analysis

## Overview
This project performs unsupervised machine learning analysis on retail customer data using RFM (Recency, Frequency, Monetary) analysis and hierarchical clustering to segment customers into distinct groups.

## Dataset
- **Source**: Online Retail Dataset (`online_retail.xlsx`)
- **Location**: `../dataset/`

## Analysis Steps

### 1. Data Preprocessing
- Load retail transaction data
- Remove invalid records (negative quantities and unit prices)
- Handle missing values
- Create derived features (total spending per transaction)

### 2. RFM Analysis
Calculates three key metrics for each customer:
- **Recency**: Days since last purchase
- **Frequency**: Number of unique transactions
- **Monetary**: Total amount spent

### 3. Outlier Detection
Uses IQR (Interquartile Range) method to identify and segment:
- Heavy spenders
- Frequent buyers
- Recent customers
- Inactive/churn-risk customers
- VIP customers
- High-value active customers
- Revival candidates

### 4. Feature Scaling
Standardizes RFM features using `StandardScaler` for clustering

### 5. Hierarchical Clustering
- Compares linkage methods: single, complete, average, and ward
- Applies Agglomerative Clustering with 2 clusters
- Visualizes results in 2D and 3D scatter plots

## Key Findings
- Customer spending follows a right-skewed distribution with significant outliers
- Regional distribution shows customer concentration across multiple countries
- Multiple recent customers indicate increased sales activity

## Visualizations
- Distribution histograms and boxplots for RFM metrics
- Regional customer distribution pie chart
- Dendrograms for different clustering linkage methods
- 2D scatter plots (Frequency vs Total Spent, Recency vs Total Spent)
- 3D scatter plot of scaled features with cluster labels

## Dependencies
- pandas
- matplotlib
- seaborn
- plotly
- scikit-learn
- scipy
- openpyxl

## Files
- `main.ipynb`: Main analysis notebook
- `../dataset/online_retail.xlsx`: Source data
