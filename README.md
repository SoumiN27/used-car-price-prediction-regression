# 🚗 Used Car Price Prediction using Regression

## 📌 Project Overview

This project develops a machine learning regression pipeline to predict
**used-car resale prices** from vehicle characteristics.

The analysis uses **301 used-car records**, prepares **7 modeling
features**, encodes **3 categorical variables**, and compares **Linear
Regression** with **Lasso Regression**.

The best-performing model achieved a **test R² of 0.871**.

------------------------------------------------------------------------

## 🎯 Problem Statement

Used-car resale prices depend on multiple vehicle characteristics. The
objective of this project is to build and evaluate regression models
that can estimate selling prices from the available features.

The project focuses on:

-   Preparing vehicle data for regression modeling
-   Encoding categorical variables
-   Selecting and validating modeling features
-   Training multiple regression models
-   Comparing model performance on unseen test data
-   Analyzing actual versus predicted prices

------------------------------------------------------------------------

## 📊 Dataset

The project uses a used-car dataset containing **301 records**.

### Modeling Summary

-   **Total Records:** 301
-   **Modeling Features:** 7
-   **Categorical Variables Encoded:** 3
-   **Target:** Used-car resale / selling price

The dataset is prepared before model training so that categorical
information can be used by the regression algorithms.

------------------------------------------------------------------------

## 🔄 Project Workflow

Data Loading\
↓\
Data Exploration\
↓\
Data Preprocessing\
↓\
Categorical Encoding\
↓\
Feature Preparation\
↓\
Train-Test Split\
↓\
Linear Regression\
↓\
Lasso Regression\
↓\
Model Evaluation\
↓\
Actual vs Predicted Analysis

------------------------------------------------------------------------

## 🧹 Data Preprocessing

The dataset was prepared for machine learning by:

-   Inspecting the available vehicle attributes
-   Encoding **3 categorical variables**
-   Preparing **7 features** for regression analysis
-   Separating predictor variables from the target variable
-   Splitting the data into training and testing sets

This preprocessing produced model-ready numerical data for regression.

------------------------------------------------------------------------

## 🤖 Regression Models

Two regression approaches were trained and compared:

### 1. Linear Regression

Linear Regression was used as the baseline model for predicting used-car
prices.

### 2. Lasso Regression

Lasso Regression was evaluated as an alternative regression approach and
produced stronger performance on the test data.

------------------------------------------------------------------------

## 📈 Model Performance

  Model                   Test R²
  ------------------- -----------
  Linear Regression         0.837
  Lasso Regression      **0.871**

### 🏆 Best Performance

**Lasso Regression achieved a test R² of 0.871**, improving test
performance from **0.837 to 0.871** compared with Linear Regression.

------------------------------------------------------------------------

## 📉 Actual vs Predicted Prices

Model predictions were compared with actual used-car prices to visually
assess predictive performance.

The actual-versus-predicted analysis helps show how closely the
regression model estimates resale prices on unseen test data.

------------------------------------------------------------------------

## 💡 Key Findings

-   Analyzed **301 used-car records**
-   Prepared **7 features** for regression modeling
-   Encoded **3 categorical variables**
-   Compared **Linear Regression and Lasso Regression**
-   Improved test R² from **0.837 to 0.871**
-   Identified **Lasso Regression** as the stronger model based on test
    R²
-   Evaluated model behavior through actual-versus-predicted price
    analysis

------------------------------------------------------------------------

## 🛠️ Tech Stack

-   **Programming:** Python
-   **Data Processing:** Pandas, NumPy
-   **Machine Learning:** Scikit-learn
-   **Models:** Linear Regression, Lasso Regression
-   **Visualization:** Matplotlib
-   **Environment:** Jupyter Notebook

------------------------------------------------------------------------

## 📁 Project Structure

    used-car-price-prediction-regression/
    │
    ├── Used_Car_Price_Prediction.ipynb
    ├── car_data.csv
    ├── README.md
    └── requirements.txt

------------------------------------------------------------------------

## ⚙️ Installation & Usage

Clone the repository:

    git clone https://github.com/Aditya01110/used-car-price-prediction-regression.git

Move into the project directory:

    cd used-car-price-prediction-regression

Install the required libraries:

    pip install -r requirements.txt

Open:

    Used_Car_Price_Prediction.ipynb

Run the notebook cells sequentially to reproduce the preprocessing,
model training, evaluation, and prediction analysis.

------------------------------------------------------------------------

## 📦 Requirements

    pandas
    numpy
    scikit-learn
    matplotlib

------------------------------------------------------------------------

## 🚀 Future Improvements

-   Evaluate additional regression algorithms
-   Add MAE and RMSE as evaluation metrics
-   Apply cross-validation for more robust model evaluation
-   Perform hyperparameter tuning
-   Analyze feature importance and model coefficients
-   Test the models on a larger used-car dataset
-   Build an interactive interface for price prediction

------------------------------------------------------------------------

## 👤 Author

**Aditya Kumar Rawani**\
B.Tech, Indian Institute of Technology Guwahati
