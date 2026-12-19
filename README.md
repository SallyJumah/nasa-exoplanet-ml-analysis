# NASA Exoplanet Data Analysis & Machine Learning

A data science and machine learning project using real-world data from the **NASA Exoplanet Archive**. The project explores exoplanet characteristics through data cleaning, exploratory data analysis, visualization, and predictive modeling.

Two machine learning tasks were developed: predicting exoplanet discovery methods and estimating planetary equilibrium temperatures.

## Project Objectives

The project focuses on two predictive tasks:

**1. Classification – Discovery Method Prediction**

Predict whether an exoplanet was discovered using:

- Transit
- Radial Velocity

**2. Regression – Planetary Temperature Prediction**

Predict the equilibrium temperature (`pl_eqt`) of exoplanets using planetary and stellar characteristics.

## Technologies & Libraries

- **Language:** Python
- **Environment:** Jupyter Notebook
- **Data Processing:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn

## Project Workflow

### 1. Data Cleaning & Preprocessing

- Dataset exploration and statistical analysis.
- Duplicate detection and removal.
- Missing value treatment using median and mode imputation.
- Outlier detection using the IQR method.
- Comparison of Z-score deletion and Winsorization.
- Feature engineering and categorical encoding.
- Feature selection and Min-Max scaling.

### 2. Exploratory Data Analysis (EDA)

- Analysis of exoplanet discovery methods.
- Comparison of planetary characteristics.
- Planetary temperature distribution analysis.
- Correlation analysis and heatmap visualization.
- Distribution analysis using histograms, boxplots, violin plots, and other visualizations.

### 3. Classification Models

Five classification algorithms were implemented and compared:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- Gradient Boosting

**Best Model: Gradient Boosting**

- Accuracy: **97.1%**

### 4. Regression Models

Five regression algorithms were implemented and compared:

- Linear Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- Gradient Boosting

**Best Model: Random Forest**

- R² Score after hyperparameter tuning: **0.927**

### 5. Model Evaluation & Hyperparameter Tuning

Classification models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Regression models were evaluated using:

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- R² Score
- Explained Variance

GridSearchCV was used to optimize selected models and compare their performance before and after tuning.

## Key Results

- Achieved **97.1% classification accuracy** using Gradient Boosting.
- Achieved an **R² score of 0.927** using the tuned Random Forest regression model.
- Compared five classification and five regression algorithms.
- Applied data preprocessing, feature engineering, and hyperparameter optimization.
- Completed an end-to-end machine learning workflow using astronomical data.

## How to Run

1. Download or clone this repository.
2. Open JupyterLite.
3. Upload both project files to JupyterLite:
   - `nasa_exoplanet_machine_learning.ipynb`
   - `nasa_exoplanets.csv`
4. Open `nasa_exoplanet_machine_learning.ipynb`.
5. Make sure the CSV file is in the same working directory as the notebook.
6. Run the notebook cells sequentially..

Make sure the required Python libraries are installed before running the notebook.

## Repository Contents

- `nasa_exoplanet_machine_learning.ipynb` – Data cleaning, visualization, model development, evaluation, and tuning.
- `nasa_exoplanets.csv` – Exoplanet dataset used in the analysis.

## Dataset Source

Data obtained from the **NASA Exoplanet Archive – Planetary Systems Composite Parameters**.

https://exoplanetarchive.ipac.caltech.edu/

## Project Information

**Academic Data Science & Machine Learning Project – DSAI 2201, Fall 2026**

**Developed by Sally Jumah**
