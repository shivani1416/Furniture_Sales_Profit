Project Overview

This project focuses on predictive analytics and classification using an online retail furniture sales dataset from the United States. The notebook walks through the complete analytics workflow, starting from data loading and cleaning, followed by exploratory data analysis, feature engineering, regression modeling, classification modeling, dimensionality reduction, and model interpretation.

The goal of this project is to understand sales behavior, explore profitability patterns, and apply machine learning techniques to support business decision-making in a retail and supply chain context.

Project Workflow
1. Importing Libraries

The project begins by importing the required Python libraries for data analysis, visualization, preprocessing, machine learning, and model evaluation. Libraries used include Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, SciPy, and Statsmodels.

These libraries support data manipulation, statistical analysis, visualization, model building, and performance evaluation throughout the project.

2. Loading the Dataset

The dataset is loaded into a Pandas DataFrame using read_csv. Since the file contains special characters, Latin-1 encoding is used to avoid decoding errors.

After loading the data, the notebook checks the shape of the dataset and displays the first few records to understand the structure of the data.

3. Initial Data Inspection and Cleaning

The notebook performs an initial review of the dataset by checking:

Data types of all columns
Summary statistics for numerical variables
Missing values in each column
Duplicate records, including duplicate combinations of Order ID and Product ID

This step helps confirm whether the dataset is suitable for analysis and whether any cleaning actions are required before modeling.

4. Exploratory Data Analysis

The notebook performs detailed exploratory data analysis to understand patterns in furniture sales.

First, the date columns such as Order Date and Ship Date are converted into proper datetime format. From Order Date, additional time-based fields are created, including order year, order month, and order day of week.

The Sales variable is then explored as the main target variable. A histogram and boxplot are used to understand the distribution of sales, identify skewness, and observe outliers.

The notebook also analyzes sales trends over time by creating daily and monthly sales visualizations. This helps identify seasonal patterns and fluctuations in sales activity. Sales are also examined by day of the week to understand weekly purchasing behavior.

A correlation heatmap is then created for numeric variables to study relationships between features and understand which variables are more closely associated with Sales.

5. Feature Engineering

Several new features are created to make the dataset more meaningful for machine learning and business analysis.

The notebook creates time-based features from Order Date, including order year, order month, and order day of week. It also calculates days to ship by finding the difference between Ship Date and Order Date, which represents shipping duration and operational efficiency.

Financial features are also created, including discount amount and profit margin. Discount amount estimates the dollar value of discounts applied to orders, while profit margin measures profit relative to sales.

A binary profitability flag is created to classify whether an order is profitable or not. This becomes the target variable for the classification section of the project.

6. Preparing Data for Regression

For the regression task, Sales is selected as the target variable. The notebook removes non-predictive and high-cardinality identifier fields such as Row ID, Order ID, Customer Name, Product ID, Product Name, City, State, and Postal Code.

The remaining variables are used as predictors for forecasting sales.

7. Building the Preprocessing Pipeline

A reusable preprocessing function is created to handle both numeric and categorical variables.

For numeric variables, the pipeline imputes missing values using the mean and applies standard scaling. For categorical variables, missing values are imputed using the most frequent value, and one-hot encoding is applied.

This preprocessing pipeline ensures that the data is transformed consistently and safely inside the machine learning workflow.

8. Regression Modeling

The notebook splits the regression dataset into training and testing sets using an 80/20 split.

Multiple regression models are then built to predict Sales, including:

Multiple Linear Regression
Ridge Regression
Lasso Regression
PCA-based Linear Regression

Each model is trained using a pipeline that combines preprocessing and modeling. The notebook also creates actual vs. predicted sales scatter plots to visually compare model predictions against true sales values.

9. Dimensionality Reduction Using PCA

Principal Component Analysis is applied to the numeric features to reduce dimensionality while retaining most of the variance in the data.

The notebook uses PCA with Linear Regression to test whether dimensionality reduction improves or simplifies the regression modeling process.

10. Preparing Data for Classification

For the classification task, the notebook uses the engineered profitability flag as the target variable.

To avoid data leakage, direct outcome-related fields such as Sales and Profit are removed from the classification feature set. Identifier columns are also removed.

The final classification dataset is then split into training and testing sets.

11. Classification Modeling

The notebook builds multiple classification models to predict whether an order is profitable.

The models include:

Logistic Regression
Logistic Regression with PCA
Pre-pruned Decision Tree
Post-pruned Decision Tree
Random Forest Classifier

Each model follows a structured machine learning process that includes preprocessing, training, prediction, and evaluation.

12. Model Evaluation

The notebook evaluates classification models using metrics such as accuracy, confusion matrix, classification report, ROC curve, and AUC.

For regression models, the notebook uses MAE, MSE, and R² to assess prediction quality.

These evaluation steps help compare how different machine learning techniques perform on the same dataset.

13. Feature Importance Analysis

The project concludes with Random Forest feature importance analysis. This step identifies which variables contribute most to predicting profitability.

The feature importance values are organized into a DataFrame, sorted, and visualized using a bar chart. This makes the model more interpretable and connects the machine learning results back to business understanding.

Summary

Overall, this project demonstrates a complete end-to-end machine learning workflow for retail furniture sales analytics. It includes data loading, cleaning, exploratory analysis, feature engineering, regression modeling, classification modeling, dimensionality reduction, evaluation, and feature interpretation.

The project highlights how Python and machine learning can be used to analyze retail sales data, understand business patterns, predict sales, classify profitable orders, and support better data-driven decision-making.
