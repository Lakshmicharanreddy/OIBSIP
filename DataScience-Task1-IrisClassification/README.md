# Iris Flower Classification

## Project Overview

This machine learning project classifies Iris flowers into three species using their sepal and petal measurements.

## Objective

Develop and evaluate supervised machine learning models to accurately predict flower species.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Machine Learning Algorithms

- Logistic Regression
- Random Forest Classifier

## Dataset

The Iris dataset contains 150 observations, four input features, and three target classes.

### Features

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

### Target Classes

- Setosa
- Versicolor
- Virginica

## Project Workflow

1. Dataset loading and exploration
2. Exploratory Data Analysis
3. Data preprocessing
4. Train-test splitting
5. Model training
6. Model evaluation
7. Feature importance analysis
8. Sample prediction

## Model Performance

| Model | Accuracy |
|---|---:|
| Logistic Regression | 93.33% |
| Random Forest | 90.00% |

## Key Findings

- Logistic Regression achieved the highest accuracy on the selected test split.
- Petal length and petal width were the most important features in the Random Forest model.
- Both models successfully classified all Setosa observations in the test set.

## Conclusion

Logistic Regression performed better on the selected test split. Further validation using cross-validation could provide a more reliable comparison of model performance.