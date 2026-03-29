# Real Estate Price Prediction: Advanced Data Wrangling & Modeling

This repository contains the code and dataset for a complete data science workflow applied to real estate pricing prediction. 

## The Challenge
The original dataset was highly inconsistent, featuring massive missing values, mixed data types, and extreme outliers. Running a basic machine learning model on this raw data would yield useless insights.

## The Solution
Instead of discarding columns with missing data, I applied rigorous quantitative analysis to engineer the features and salvage the information. 
* **Data Cleaning & Imputation:** Handled missing values through logical deduction of feature relationships rather than lazy algorithmic imputation.
* **Feature Engineering:** Applied One-Hot Encoding, Ordinal Encoding, and standardization to prepare the dataset for predictive modeling.
* **Model Evaluation:** Tested multiple supervised learning algorithms (Linear Regression, Decision Trees, Random Forest, SVR, KNN).
* **Result:** The **Random Forest Regressor** proved to be the most robust model for capturing the non-linear relationships of the structural variables.

## Files in this Repository
* `Practica_2_Chavez_Cuenca_Leon_Joaquin.ipynb`: The complete Jupyter Notebook containing the Python code, exploratory data analysis, and model training.
* `dataset_house_prices_practica.csv`: The original raw data.

*(Note: A full formal report of this project is available in my Upwork portfolio).*
