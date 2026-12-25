# California Housing Price Prediction

## Datheon Academy - Machine Learning & Data Science Internship
### Task 2: Regression Analysis

## Project Overview
This project predicts median house values using the California Housing dataset.
Three regression models are implemented and compared: Ordinary Least Squares (OLS),
Ridge Regression (L2), and Lasso Regression (L1).

## Dataset
- Dataset: California Housing Dataset
- Records: 20,640
- Features: Numerical and categorical
- Target: median_house_value
- Missing values: 207 in total_bedrooms

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Statsmodels
- Jupyter Notebook

## Project Workflow
1. Data loading and exploratory data analysis
2. Missing value analysis
3. Correlation heatmap and multicollinearity analysis using VIF
4. Feature engineering and interaction features
5. Median imputation and feature scaling
6. One-hot encoding of categorical variables
7. OLS, Ridge and Lasso regression
8. Hyperparameter tuning using GridSearchCV
9. Model evaluation using RMSE, MAE and R2
10. Actual vs predicted and residual analysis

## Model Performance

| Model | RMSE | MAE | R2 Score |
|---|---:|---:|---:|
| OLS | 68917.32 | 49709.54 | 0.63755 |
| Ridge | 68925.96 | 49715.84 | 0.63746 |
| Lasso | 68918.68 | 49710.27 | 0.63753 |

## Best Model
OLS Linear Regression achieved the lowest RMSE of 68,917.32
and an R2 score of 0.63755.

## Visualizations

### Correlation Heatmap
![Correlation Heatmap](correlation_heatmap.png)

### Model Comparison
![Model Comparison](model_comparison.png)

### Actual vs Predicted
![Actual vs Predicted](actual_vs_predicted.png)

### Residual Distribution
![Residual Distribution](residual_distribution.png)

## How to Run
1. Clone this repository.
2. Install dependencies:
   pip install -r requirements.txt
3. Open the notebook:
   jupyter notebook california_housing_regression.ipynb

## Conclusion
OLS, Ridge and Lasso achieved very similar results.
OLS performed marginally better on the test set based on RMSE.
The project demonstrates regression modelling, feature engineering,
preprocessing, multicollinearity analysis and model evaluation.

---
Developed as part of the Datheon Academy Machine Learning & Data Science Internship.
