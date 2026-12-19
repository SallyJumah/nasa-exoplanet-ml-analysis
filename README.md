# NASA Exoplanet Data Analysis & Machine Learning

## Overview

This project explores NASA's exoplanet dataset using Data Science and Machine Learning techniques. The goal is to analyze planetary characteristics, discover patterns in the data, and build predictive models for exoplanet discovery methods and planetary temperatures.

The project covers the complete machine learning workflow, from raw data preprocessing to model training, evaluation, and hyperparameter optimization.

## Project Objectives

Two Machine Learning problems were developed:

**1. Classification – Exoplanet Discovery Method**

Predict whether an exoplanet was discovered using:
- Transit
- Radial Velocity

Five classification algorithms were implemented and compared.

**2. Regression – Planetary Temperature Prediction**

Predict the equilibrium temperature (`pl_eqt`) of exoplanets using planetary and stellar characteristics.

Five regression algorithms were implemented and evaluated.

## Technologies & Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

### 1. Data Cleaning & Preprocessing
- Dataset exploration and statistical analysis
- Duplicate detection and removal
- Missing value treatment
- Outlier detection and handling
- Winsorization
- Feature engineering
- Categorical encoding
- Irrelevant feature removal
- Min-Max scaling

### 2. Exploratory Data Analysis (EDA)
- Discovery method distribution
- Categorical feature comparisons
- Planet temperature distribution analysis
- Planet radius comparisons
- Correlation heatmap

### 3. Classification Models

Five algorithms were trained and compared:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- Gradient Boosting

**Best Performing Model:** Gradient Boosting

Reported accuracy: **97.1%**

### 4. Regression Models

Five algorithms were trained and compared:

- Linear Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- Gradient Boosting

**Best Performing Model:** Random Forest

Reported R² after hyperparameter tuning: **0.927**

### 5. Model Evaluation & Optimization

- Accuracy, Precision, Recall and F1-score
- Confusion Matrix
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- R² Score
- Explained Variance
- GridSearchCV for hyperparameter tuning

## Key Outcomes

- Developed classification and regression models using real-world astronomical data.
- Identified patterns between planetary characteristics and discovery methods.
- Compared multiple machine learning algorithms.
- Applied hyperparameter tuning to improve model performance.
- Practiced the end-to-end data science workflow.

## Project Type

Academic Data Science & Machine Learning Project – DSAI 2201, Fall 2026.
