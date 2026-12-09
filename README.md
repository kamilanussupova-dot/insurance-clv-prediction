# Predicting Customer Lifetime Value in Auto Insurance Using Machine Learning

## Project Overview

This project explores how machine learning models can predict Customer Lifetime Value (CLV) based on customer characteristics, insurance policy details, and vehicle information.

The main objective is to compare the performance of three regression models, identify the most important predictors of CLV, and explore potential business applications in the insurance industry.

## Dataset

- Dataset: IBM Watson Marketing Customer Value Data
- Source: Kaggle
- Number of observations: 9,134
- Original attributes: 24
- Target variable: Customer Lifetime Value (CLV)
- Machine learning task: Regression

[Dataset Source](https://www.kaggle.com/datasets/pankajjsh06/ibm-watson-marketing-customer-value-data)

## Tools and Technologies

- Altair AI Studio (RapidMiner)
- Microsoft Excel
- Machine Learning
- Exploratory Data Analysis
- Data Cleaning
- Feature Selection
- Data Preprocessing
- Feature Importance Analysis
- Data Visualization

## Exploratory Data Analysis

The exploratory data analysis included:

- Distribution of Customer Lifetime Value
- Relationships between numerical features and CLV
- Comparison of CLV across categorical variables
- Correlation analysis

### Key Findings

- CLV has a right-skewed distribution.
- Monthly Premium Auto has the strongest linear correlation with CLV (0.396) among numerical features.
- Income has a weak linear correlation with CLV (0.024).
- Number of Policies demonstrates a potentially nonlinear relationship with CLV.
- Customers with premium insurance coverage, luxury cars, and luxury SUVs have relatively high median CLV values.

## Data Cleaning and Preprocessing

- Checked for duplicate customer records.
- Retained 2,317 observations with zero income.
- Retained high CLV values due to their business relevance.
- Removed four attributes: Customer, Effective To Date, Policy Type, and Response.
- Selected 19 input features and one target variable.
- Applied One-Hot Encoding to categorical variables.
- Increased the number of input features from 19 to 59 after encoding.

### Training and Testing

- Training set: 80% (7,307 observations)
- Testing set: 20% (1,827 observations)
- Sampling method: Shuffled Sampling
- Random seed: 42

Categorical encoding was fitted on the training dataset and applied to the testing dataset to reduce the risk of data leakage.

All models were evaluated using the same testing dataset.

## Machine Learning Models

### Linear Regression

Used as a baseline model to compare performance with more complex algorithms.

- M5 Prime Feature Selection
- Elimination of collinear features

### Decision Tree

Selected for its ability to capture nonlinear relationships and interactions between variables.

- Maximum depth: 10
- Minimum leaf size: 5

### Random Forest

Selected to evaluate whether combining multiple decision trees improves prediction performance.

- Number of trees: 100
- Maximum depth: 10

## Model Performance

| Metric | Linear Regression | Decision Tree | Random Forest |
|---|---:|---:|---:|
| MAE | 3,955.86 | **1,663.46** | 3,618.47 |
| MSE | 40,685,351.96 | **17,156,570.19** | 35,839,389.09 |
| RMSE | 6,378.51 | **4,142.05** | 5,986.60 |
| Squared Correlation | 0.145 | **0.641** | 0.487 |

Decision Tree achieved the best results across all four evaluation metrics.

Compared with Linear Regression, Decision Tree reduced:

- MAE by approximately 58%.
- RMSE by approximately 35%.

Random Forest performed better than Linear Regression but did not outperform Decision Tree under the selected experimental settings.

## Feature Importance

Feature Importance Analysis was performed using the best-performing model, Decision Tree.

| Feature | Importance Weight |
|---|---:|
| Monthly Premium Auto | 0.448 |
| Income | 0.099 |
| Employment Status (Employed) | 0.069 |
| Number of Open Complaints | 0.063 |
| Marital Status (Married) | 0.055 |
| Marital Status (Single) | 0.034 |
| Months Since Policy Inception | 0.033 |
| Total Claim Amount | 0.025 |
| Months Since Last Claim | 0.018 |
| Employment Status (Unemployed) | 0.017 |

Monthly Premium Auto was identified as the most important individual predictor.

Interestingly, Income received a relatively high importance weight despite having almost no linear correlation with CLV. This suggests that nonlinear relationships and interactions between variables may be useful for prediction.

Feature importance indicates predictive usefulness rather than causation.

## Business Applications

The results of this project could potentially support:

- Customer segmentation
- Identification of high-value customers
- Customer retention strategies
- Personalized marketing campaigns
- Marketing budget allocation
- Data-driven business decision-making

## Project Limitations

- Only one insurance dataset was used.
- A single 80/20 training and testing split was applied.
- Cross-validation was not performed.
- Hyperparameter tuning was not performed.
- Predictions were not validated against actual future customer value.
- Feature importance does not establish causation.

## Conclusion

Decision Tree demonstrated the best predictive performance among the three evaluated models, achieving an MAE of 1,663.46, an RMSE of 4,142.05, and a Squared Correlation of 0.641.
Monthly Premium Auto was identified as the most important individual predictor of Customer Lifetime Value.
The results demonstrate the potential of machine learning for estimating customer value and supporting marketing and customer retention decisions in the insurance industry. However, further validation is necessary before practical implementation.

## Project Files and Resources

- [Dataset](https://www.kaggle.com/datasets/pankajjsh06/ibm-watson-marketing-customer-value-data) - Original dataset from Kaggle.
- [Images](./Images/) - Exploratory data analysis, model performance comparison, workflows, and feature importance visualizations.
- [Models](./Models/) - Altair AI Studio processes, data preprocessing, and machine learning models.
- [Final Project Report](./Final_Project_Report.pdf) - Detailed project methodology, analysis, results, and conclusions.

## Author

Kamila Nussupova

Master's Student in Data Science
Bradley University | Fall 2026
