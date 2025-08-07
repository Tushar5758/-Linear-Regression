# Housing Price Prediction – Linear Regression

## Objective
Implement and evaluate both Simple and Multiple Linear Regression techniques to predict housing prices based on various property features.

## Tools & Libraries
- Python
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn

## Dataset Description
The dataset `housing.csv` contains the following features:

| Feature             | Description                        |
|---------------------|------------------------------------|
| price               | Target variable (House price)      |
| area                | Area of the house (sq. ft)         |
| bedrooms            | Number of bedrooms                 |
| bathrooms           | Number of bathrooms                |
| stories             | Number of stories                  |
| mainroad            | Is it connected to the main road   |
| guestroom           | Is there a guest room              |
| basement            | Is there a basement                |
| hotwaterheating     | Has hot water heating              |
| airconditioning     | Has air conditioning               |
| parking             | Number of parking spots            |
| prefarea            | Is it a preferred area             |
| furnishingstatus    | Furnishing type                    |

Categorical variables are encoded using one-hot encoding.

## Workflow

1. Load and preprocess the dataset
2. Perform Simple Linear Regression (area vs price)
3. Evaluate SLR using MAE, MSE, R²
4. Plot regression line for SLR
5. Perform Multiple Linear Regression on all features
6. Evaluate MLR using MAE, MSE, R²
7. Analyze and visualize feature coefficients

## Evaluation Metrics

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R² Score

