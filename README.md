# Fashion E-commerce Product Return Prediction Using Machine Learning

## Project Overview

This project focuses on predicting product returns in fashion e-commerce using machine learning techniques. Product returns are a common challenge for online fashion retailers and can lead to additional costs and operational difficulties.

The project uses customer, product, and purchase event data to identify patterns associated with product returns and develop machine learning models that predict whether a purchased product will be returned.

## Objectives

- Analyze customer and product-related data.
- Identify patterns and factors associated with product returns.
- Develop machine learning models to predict product returns.
- Compare model performance using different evaluation metrics.
- Present return-related insights through a Power BI dashboard.

## Dataset Description

The project uses a public fashion e-commerce dataset containing three main types of information:

- **Customer Data:** Customer demographic and account-related information.
- **Product Data:** Product details, including product categories, brands, prices, and discounts.
- **Event Data:** Purchase-related records and return status.

The dataset was cleaned, processed, and integrated before exploratory data analysis and model development.

The original dataset files are not included in this repository.

## Tools and Technologies

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- SQL
- Microsoft Power BI

## Machine Learning Algorithms

The following algorithms were developed and compared:

1. Logistic Regression
2. Random Forest
3. XGBoost

## Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

XGBoost achieved the best overall performance among the three baseline models, with an accuracy of 61.41%, recall of 74.95%, F1-score of 68.28%, and ROC-AUC of 65.27% on the validation dataset.

Hyperparameter tuning and prediction threshold analysis were also performed to examine ways of improving model performance.

## Power BI Dashboard

A Power BI dashboard was developed to present:

- Overall product return statistics.
- Customer return analysis.
- Return patterns by product category, country, gender, and age group.

## Project Structure

```text
Fashion-Ecommerce-Return-Prediction/
│
├── data/
│   └── Dataset information
│
├── notebooks/
│   └── Copy_of_Fashion_Ecommerce_Return_Prediction.ipynb
│
├── outputs/
│   └── Analysis outputs and results
│
├── powerbi/
│   └── Power BI dashboard files
│
├── requirements.txt
├── .gitignore
└── README.md
```

## Project Status

The project includes data cleaning, exploratory data analysis, machine learning model development and evaluation, and Power BI dashboard development.
