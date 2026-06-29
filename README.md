# California Housing Price Prediction with Regression Models

**Author:** Pei Zheng

## Project Summary
This project builds supervised regression models to estimate California housing prices from demographic and geographic features. It compares simple linear regression, feature-expanded regression, LASSO-style feature selection, and K-nearest neighbors regression to understand prediction performance and model tradeoffs.

## Business / Analytical Objective
Predict median house values and compare how different regression approaches balance interpretability, accuracy, and flexibility.

## Dataset
Scikit-learn California Housing dataset with block-level housing, income, population, and location features.

## Methods Used
- Train/test split evaluation
- Simple linear regression
- Multiple-feature model comparison
- Feature selection
- K-nearest neighbors regression
- MSE and R-squared evaluation

## Skills Demonstrated
- Regression modeling
- Model evaluation
- Feature engineering
- Train/test validation
- Scikit-learn pipelines
- Data visualization

## Key Conclusions
- Median income is a strong single predictor of housing price, producing an R-squared score around 0.4589 in the baseline model.
- Adding features such as house age improved predictive context and helped compare candidate predictors.
- KNN performance depended heavily on k, showing the practical bias-variance tradeoff between very local and smoother predictions.

## Repository Contents
- `housing_price_prediction_regression.ipynb`: cleaned portfolio notebook with the full analysis workflow.

## Tools and Libraries
Python, pandas, NumPy, matplotlib, scikit-learn, and Jupyter Notebook.

## How to Run
1. Clone the repository.
2. Open the notebook in Jupyter Notebook, JupyterLab, VS Code, or Google Colab.
3. Run the cells from top to bottom.

