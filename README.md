🏠 House Price Prediction using Machine Learning
📌 Project Overview

This project implements an end-to-end regression-based machine learning pipeline to predict house prices using structured real-world data.
The focus is on proper data preprocessing, leakage-free training, and interpretable evaluation, following industry-standard practices.

🧠 Problem Statement

Predict the sale price of houses based on various numerical and categorical features such as property characteristics and location-related attributes.

This is formulated as a regression problem since the target variable is a continuous numerical value.

🛠️ Tech Stack

Python

Pandas, NumPy

Scikit-learn

🔄 Machine Learning Workflow

Data Inspection

Checked dataset structure, data types, and missing values

Data Preprocessing

Handled missing values using:

Median imputation for numerical features

Most-frequent imputation for categorical features

Encoded categorical variables using One-Hot Encoding

Scaled numerical features using StandardScaler

All preprocessing implemented inside a Pipeline to prevent data leakage

Model Training

Trained a Linear Regression model as a baseline

Improved model stability using Ridge Regression (L2 regularization)

Model Evaluation

Evaluated model performance using:

MAE (Mean Absolute Error)

RMSE (Root Mean Squared Error)

📊 Results

Linear Regression achieved reasonable baseline performance

Ridge Regression reduced overfitting and improved stability

RMSE > MAE, indicating presence of some large prediction errors (expected in real-world data)

📌 Key Learnings

Importance of preprocessing before model training

Why preprocessing must be applied after train-test split

How MAE and RMSE reflect different aspects of model error

Benefits of regularization in regression models
