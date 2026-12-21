# Customer Shopping Behavior Risk Prediction Using Ensemble Learning

## Project Overview

This project uses ensemble machine learning techniques to analyze customer shopping behavior, spending patterns, and purchasing habits. It classifies customers into Low, Moderate, and High shopping risk categories and compares multiple machine learning models to identify the best-performing model.

## Project Objectives

- Analyze customer shopping and spending patterns.
- Identify key factors influencing shopping behavior.
- Predict shopping risk levels using machine learning.
- Implement and compare ensemble learning algorithms.
- Evaluate model performance using classification metrics.

## Dataset Description

The project uses a synthetic customer shopping behavior dataset containing:

- **Total Records:** 10,000
- **Total Attributes:** 18
- **Target Variable:** Shopping_Risk
- **Problem Type:** Multiclass Classification
- **Risk Categories:** Low, Moderate, and High

### Key Dataset Features

- Customer Age
- Monthly Income
- Monthly Spending
- Purchase Frequency
- Shopping Hours
- Impulse Buying Score
- Emotional Shopping Score
- Discount Influence Score
- Credit Usage Percentage
- Purchase Regret Score
- Budget Exceeded
- Online Shopping Percentage
- Unplanned Purchase Score

## Technologies and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Machine Learning Models

### Baseline Model

- Decision Tree Classifier

### Ensemble Learning Models

- Random Forest Classifier
- Bagging Classifier
- AdaBoost Classifier
- Gradient Boosting Classifier
- Extra Trees Classifier
- Voting Classifier
- Stacking Classifier

## Project Methodology

### 1. Data Collection

Loaded the synthetic customer shopping behavior dataset containing 10,000 records.

### 2. Data Cleaning and Preprocessing

- Checked missing values and duplicate records.
- Implemented missing value imputation.
- Removed customer identifiers and target-leakage features.
- Applied standardization and categorical encoding.
- Split the dataset into 80% training and 20% testing data.

### 3. Exploratory Data Analysis (EDA)

- Shopping risk distribution
- Monthly spending analysis
- Purchase frequency analysis
- Shopping hours analysis
- Correlation matrix

### 4. Model Training

Trained multiple ensemble learning models to classify customer shopping risk based on behavioral and financial attributes.

### 5. Model Evaluation

Compared the models using the following evaluation metrics:

- Accuracy
- Macro Precision
- Macro Recall
- Macro F1-Score
- Confusion Matrix
- Classification Report

The best-performing model is selected based on its Macro F1-Score.

### 6. Feature Importance

Used Random Forest feature importance to identify the most influential factors contributing to shopping risk predictions.

### 7. Risk Prediction

Implemented a prediction mechanism that accepts new customer attributes and predicts the corresponding synthetic shopping risk category.

## Key Features

- Automated data preprocessing
- Exploratory data visualization
- Multiple ensemble learning algorithms
- Model performance comparison
- Feature importance analysis
- Multiclass risk prediction
- New customer risk classification

## Project Structure

```text
Customer-Shopping-Risk-Prediction/
│
├── Customer_Shopping_Risk_Ensemble_Learning.ipynb
├── customer_shopping_behavior_risk_synthetic.csv
└── README.md
```

## Installation and Execution

### Step 1: Install Required Libraries

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

### Step 2: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 3: Run the Project

Open `Customer_Shopping_Risk_Ensemble_Learning.ipynb` and execute all cells. Ensure that the dataset is available in the same directory as the notebook.

## Applications

- Customer behavior analytics
- Consumer spending pattern analysis
- Retail analytics research
- Financial behavior analysis
- Educational machine learning demonstrations

## Future Enhancements

- Hyperparameter tuning for improved model performance.
- Implementation of XGBoost, LightGBM, and CatBoost.
- Interactive dashboard using Streamlit.
- Validation using consented real-world customer data.
- Explainable AI using SHAP.

## Conclusion

This project demonstrates the effectiveness of ensemble learning techniques in analyzing synthetic customer shopping behavior and predicting behavioral risk categories. It provides practical experience in data preprocessing, exploratory data analysis, classification, model evaluation, and feature importance analysis.

## Disclaimer

This project uses synthetic data for educational and research purposes only. The predicted risk categories are simulated behavioral indicators, not clinical diagnoses, and should not be used to make decisions about real customers.

## Author

**Utukuri Himaja Sree Sharvani**

Data Analytics | Data Science | Machine Learning | Artificial Intelligence
