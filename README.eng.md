# California Housing Price Prediction

Machine Learning – Regression and Tree-Based Models

## Overview

This project aims to predict the median house price in California based on socioeconomic and geographic characteristics of different regions.
It was developed as a practical study in supervised Machine Learning, focusing not only on predictive performance, but also on evaluation, interpretability, and model comparison.

The project follows a complete ML workflow, from building a simple baseline model to applying more robust non-linear approaches.

## Objectives

Build a baseline model using Linear Regression, evaluate its performance with appropriate metrics, and analyze the limitations of linear models

Apply a more expressive model (Random Forest Regressor) and compare its performance against the baseline

Interpret the results using different model explainability techniques

## Dataset

Name: California Housing Dataset

Source: scikit-learn (fetch_california_housing)

Description:
The dataset contains region-level aggregated information, including median income, housing characteristics, and geographic location.

Target variable: MedHouseVal – median house value (in hundreds of thousands of dollars)

## Methodology
### 1. Data Splitting

The data was split into training (80%) and test (20%) sets to properly evaluate the generalization ability of the models.
A fixed random_state was used to ensure reproducibility.

### 2. Baseline Model — Linear Regression

Linear Regression was used as the initial model due to its simplicity and interpretability.
The model was trained with feature scaling only to enable correct interpretation of the regression coefficients.

Evaluation metrics (Linear Regression):

- MAE: 0.533

- RMSE: 0.746

- R²: 0.576

Interpretation:
The model explains approximately 58% of the variance in house prices, capturing general trends but failing to model the full complexity of the problem.

### 3. Coefficient Interpretation

To enable proper interpretation of the coefficients, a Pipeline combining StandardScaler and Linear Regression was used.
This ensures that all features are on the same scale and that the coefficients are directly comparable.

The analysis showed that median income and geographic location are the variables most strongly associated with house prices.

### 4. Non-Linear Model — Random Forest Regressor

Since Linear Regression showed moderate performance, a Random Forest Regressor was applied.
This model is capable of capturing non-linear relationships and feature interactions.

Although Random Forest does not require feature scaling, the data was kept consistent within the pipeline.

Evaluation metrics (Random Forest):

- MAE: 0.327

- RMSE: 0.504

- R²: 0.806

Interpretation:
The Random Forest explains over 80% of the variance in house prices, representing a substantial improvement over the linear model.

### Random Forest Model Interpretability

### Feature Importance

Feature importance was analyzed based on the average reduction in error across the trees.
The model strongly highlighted:

- median income

- occupancy patterns

- geographic location

### Permutation Importance

To obtain a more robust interpretation, Permutation Importance was applied.
This method measures the drop in model performance when the values of each feature are randomly shuffled.

The analysis confirmed that:

- MedInc (median income) is the most critical factor

- latitude and longitude have a significant impact

- demographic variables such as population have low predictive relevance

## Key Takeaways

- Linear models are useful baselines but are limited for complex problems

- Non-linear relationships and feature interactions are important in this dataset

- Evaluating models using multiple metrics is essential

- Interpretability should go beyond simple coefficients

- Permutation importance provides more reliable insights than internal model importance measures

## Limitations

- The dataset is aggregated by region, not by individual properties

- Feature importance does not imply causality

## Technologies Used

- Python

- Pandas, NumPy

- scikit-learn

- Matplotlib

## Notebook

The complete notebook containing all code, experiments, and analyses is available in this repository.

## Final Notes

This project was developed with a strong focus on conceptual understanding, good practices, and critical interpretation, going beyond the mere application of machine learning models.

## Author
Ana Beatriz Regis de Souza

Undergraduate student in Artificial Intelligence – UFPE