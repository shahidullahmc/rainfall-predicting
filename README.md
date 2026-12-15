# Rainfall Prediction Using Machine Learning

### Python | Scikit-learn | Predictive Analytics

## Project Overview

Rainfall prediction is an interesting machine learning problem because weather conditions rarely follow simple patterns. Temperature, humidity, atmospheric pressure, wind, and seasonal changes can all influence whether rain occurs.

In this project, I worked with historical Australian weather observations to develop and evaluate machine learning models for rainfall classification.

Rather than focusing only on achieving a high accuracy score, I also examined how effectively the models identified rainy days, which proved to be an important distinction.

## Project Objectives

- Explore historical weather observations and identify useful predictive features.
- Prepare numerical and categorical variables for machine learning.
- Develop classification models using Random Forest and Logistic Regression.
- Optimize model parameters through cross-validation.
- Evaluate prediction quality using multiple performance metrics.
- Compare model strengths and limitations.

## Dataset

The project uses the Australian Weather Dataset, originally sourced from the Australian Bureau of Meteorology and made available through Kaggle.

The dataset contains historical weather observations from 2008 to 2017.

For this analysis, I focused on three locations:

- Melbourne
- Melbourne Airport
- Watsonia

After cleaning and filtering, the modeling dataset contained **7,557 observations**.

Features included temperature, humidity, atmospheric pressure, wind conditions, rainfall, sunshine, cloud cover, and seasonality.

## Tools and Technologies

**Programming:** Python

**Data Processing:** Pandas, NumPy

**Machine Learning:** Scikit-learn

**Visualization:** Matplotlib, Seaborn

**Development Environment:** Jupyter Notebook

## Methodology

### 1. Data Preparation

I began by examining the dataset for missing values and inconsistencies.

After removing incomplete observations, I narrowed the analysis to the Melbourne region to focus on geographically related weather patterns.

### 2. Feature Engineering

I created a seasonal feature from observation dates to capture seasonal differences in weather conditions.

Numerical features were standardized, while categorical variables were transformed using one-hot encoding.

### 3. Model Development

I developed two classification approaches:

**Random Forest Classifier**

An ensemble learning model capable of capturing complex relationships between weather variables.

**Logistic Regression**

A simpler classification model used to provide an alternative approach for comparison.

Both models were implemented using Scikit-learn pipelines.

### 4. Model Optimization

I used GridSearchCV with stratified five-fold cross-validation to explore different model configurations.

This provided a structured approach to hyperparameter tuning while preserving class proportions during validation.

### 5. Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrices

I also examined feature importance to better understand which weather variables contributed most strongly to the Random Forest predictions.

## Results

The models produced the following results on the test dataset:

| Metric | Random Forest | Logistic Regression |
|---|---|---|
| Accuracy | 84% | 83% |
| Rainfall precision | 75% | 69% |
| Rainfall recall | 51% | 51% |
| Rainfall F1-score | 0.61 | 0.59 |

Random Forest performed slightly better overall.

However, both models correctly identified only about half of the actual rainy days.

This highlighted why accuracy alone is not sufficient when evaluating classification models on imbalanced datasets.

## Key Findings

**1. Class imbalance matters**

Approximately 76% of the selected observations represented days without rain.

A model predicting dry weather every day could therefore achieve relatively high accuracy without learning useful rainfall patterns.

**2. Humidity was particularly informative**

Afternoon humidity emerged as the most important feature in the Random Forest feature importance analysis.

**3. Model selection depends on the objective**

Random Forest achieved better overall accuracy and rainfall precision.

Logistic Regression identified a marginally higher number of rainy days, although the difference was small.

**4. Performance needs context**

The project demonstrated that a model can perform reasonably well overall while still missing a substantial proportion of the events it is intended to detect.

## Limitations and Future Improvements

The analysis provides a useful foundation for rainfall classification, but several areas deserve further investigation:

- Experiment with alternative strategies for handling missing values.
- Explore class weighting and resampling techniques.
- Evaluate additional classification algorithms.
- Improve feature engineering and selection.
- Investigate time-based validation for historical weather observations.
- Improve recall without introducing excessive false positives.

## Conclusion

This project gave me practical experience in building and evaluating machine learning classification pipelines using real-world weather data.

The most valuable takeaway was not simply achieving approximately 84% accuracy. It was understanding what that accuracy represented, where the model struggled, and how evaluation choices influence the usefulness of predictions.

The work demonstrates my experience with data preparation, feature engineering, predictive modeling, hyperparameter optimization, and evidence-based model evaluation.

## Project Context

Completed as a hands-on machine learning project based on IBM Skills Network coursework.

**Author:** Mohammad Shahidullah Chowdhury

**Focus:** Data Science | Machine Learning | Predictive Analytics
