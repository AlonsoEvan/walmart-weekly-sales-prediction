# Walmart Weekly Sales Prediction

This project aims to predict **weekly Walmart store sales** using a mix of operational and economic variables.

The objective is both to build a regression model and to better understand which factors are most closely associated with sales variation across stores.

## Project Overview

The workflow is organized into four main steps:

1. **Exploratory Data Analysis**
   - understand the dataset structure
   - check data quality
   - explore sales patterns and feature distributions

2. **Data Preprocessing**
   - handle missing values
   - create time-based features from the date
   - encode categorical variables
   - scale numerical variables
   - remove extreme outliers

3. **Modeling**
   - train a baseline **Linear Regression** model
   - compare regularized models (**Ridge** and **Lasso**)

4. **Interpretation**
   - evaluate model performance
   - compare coefficients
   - identify the main drivers of weekly sales

## Dataset

The dataset contains weekly sales information for Walmart stores, along with several explanatory variables such as:

- `Store`
- `Date`
- `Holiday_Flag`
- `Temperature`
- `Fuel_Price`
- `CPI`
- `Unemployment`

The target variable is:

- `Weekly_Sales`

## Main Findings

Some of the main insights from the analysis are:

- weekly sales vary strongly across stores
- store identity is one of the strongest predictors
- economic indicators have a more limited direct effect
- a simple linear model already performs well on this dataset
- Ridge and Lasso give similar results, with only small differences in performance

## Models Tested

The following regression models were used:

- Linear Regression
- Ridge Regression
- Lasso Regression

## Evaluation Metrics

Model performance was mainly assessed using:

- **RMSE**
- **R²**

## Tools Used

- Python
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## Project Structure

```bash
.
├── Walmart_Store_sales.csv
├── Walmart_project.ipynb
└── README.md