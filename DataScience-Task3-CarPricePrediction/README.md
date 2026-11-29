# Task 3: Car Price Prediction with Machine Learning
**Track:** Data Science | **Internship:** Oasis Infobyte (OIBSIP)

## Objective
Build and compare regression models to predict used car selling prices based on showroom price, vehicle age, mileage, fuel type, transmission, and brand.

## Workflow & Key Results
- **Feature Engineering:** Extracted `Car_Age` from manufacturing year and `Brand` from car names, followed by One-Hot Encoding for categorical features.
- **Models Compared:** Linear Regression vs. Random Forest Regressor evaluated using MAE, RMSE, and R² score.
- **Key Findings:** **Random Forest Regressor** outperformed Linear Regression across all metrics, with `Present_Price` (showroom price) and `Car_Age` serving as the strongest predictors of resale value.
