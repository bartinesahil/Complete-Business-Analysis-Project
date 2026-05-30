# House Price Prediction Project

## Project Overview
This project predicts house prices using Machine Learning algorithms such as Linear Regression, Decision Tree Regressor, and Random Forest Regressor.

## Objectives
- Predict house prices using features like Area, Bedrooms, and Location
- Compare multiple regression algorithms
- Evaluate model performance using MAE, MSE, and R² Score

## Dataset Information
- Rows: 300
- Columns: 4

## Technologies Used
- Python
- scikit-learn
- pandas
- matplotlib

## Model Performance

| Metric | Value |
|---|---|
| MAE | 32928.87 |
| MSE | 1627267634.54 |
| R² Score | 0.95 |

## Algorithms Used
1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor

## Key Insights
- Area is the most influential feature.
- Urban locations generally have higher prices.
- Random Forest achieved the best accuracy.

## Setup Instructions

```bash
pip install -r requirements.txt
```

Run the notebook:

```bash
jupyter notebook house_price_prediction.ipynb
```

## Conclusion
The Random Forest Regressor performed best among all models and provided accurate house price predictions.
