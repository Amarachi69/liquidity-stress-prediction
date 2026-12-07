# Liquidity Stress Prediction

## Project Overview
This project applies machine learning techniques to predict whether a customer is likely to experience liquidity stress within the next 30 days.

The objective is to identify patterns in customer transaction behaviour and develop a classification model that can help identify customers who may be at risk of liquidity stress.

## Project Objectives
- Understand and explore the dataset.
- Perform data preprocessing and exploratory data analysis.
- Identify patterns associated with liquidity stress.
- Develop and compare machine learning classification models.
- Evaluate model performance, particularly its ability to identify customers experiencing liquidity stress.
- Identify important predictive features.

## Dataset Description
The dataset contains 40,000 records and 184 columns, including customer demographic information and six months of financial transaction behaviour.

The target variable is `liquidity_stress_next_30d`:
- `0` – No liquidity stress
- `1` – Liquidity stress

## Methodology
1. Data inspection and cleaning
2. Exploratory data analysis
3. Data preprocessing
4. Feature preparation
5. Model development
6. Model comparison and evaluation
7. Feature importance analysis

## Models Evaluated
- Logistic Regression
- Random Forest
- Gradient Boosting

## Final Model and Performance
Gradient Boosting was selected as the leading model based on validation performance.

Test-set results:
- Accuracy: 81%
- Class 1 Precision: 41%
- Class 1 Recall: 59%
- Class 1 F1-score: 49%
- ROC-AUC: 80.98%

A probability threshold of 0.20 was used to improve the model's ability to identify customers at risk of liquidity stress.

## Key Findings
Daily average balance features were among the most influential predictors. Deposit values, received transactions and withdrawal-related features also contributed to model predictions.

## Limitations
- The target variable is imbalanced, with 15% positive cases.
- Some false positive and false negative predictions remain.
- The chronological relationship between the six months of predictors and the target period requires verification.
- The test set was examined during earlier model comparisons, limiting its use as a completely independent final evaluation.

## Tools and Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Files
The Jupyter Notebook contains the data exploration, preprocessing, model development, evaluation and conclusions.
