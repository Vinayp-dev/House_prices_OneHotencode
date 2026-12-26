# House Price Prediction with One-Hot Encoding

A small machine-learning project demonstrating how categorical and numerical features can be prepared for a **Linear Regression** model.

The example uses a house-price dataset with the following columns:

| Feature | Type | Role |
|---|---|---|
| Town | Categorical | Input |
| Area | Numerical | Input |
| Price | Numerical | Prediction target |

## What This Project Covers

- Preparing tabular data with Pandas.
- Converting the categorical `Town` feature into numerical columns.
- Comparing dummy-variable encoding and one-hot encoding.
- Training Linear Regression models using the transformed features.
- Understanding the dummy variable trap and why one category may need to be dropped when using an intercept.

## Encoding Approaches

### Dummy variables

Each town is represented by a binary indicator column. A row has a value of 1 for its corresponding town and 0 for the others.

### One-hot encoding

One-hot encoding represents each category as a binary feature. When used with Linear Regression and an intercept, retaining every category column can introduce perfect multicollinearity. Dropping one category is a common way to avoid this dummy-variable trap.

## Model Workflow

1. Load and inspect the dataset.
2. Separate the input features (`Town` and `Area`) from the target (`Price`).
3. Encode the categorical town feature.
4. Fit Linear Regression models on the transformed data.
5. Use the fitted models to predict house prices.

## Technology

- Python
- Pandas
- Scikit-learn
- Linear Regression
- Categorical feature encoding

## Scope

This is an educational example focused on categorical-feature encoding and a basic regression workflow. The repository notes do not provide a reproducible train/test evaluation or numerical error metrics, so no predictive-performance claim is made here.