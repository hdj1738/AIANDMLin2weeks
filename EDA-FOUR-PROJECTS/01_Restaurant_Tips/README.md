# Restaurant Tips Prediction

## Dataset Description

The Tips dataset contains information about restaurant tips received by servers. It includes the following columns:

- **total_bill**: Total bill amount (numeric)
- **tip**: Tip amount given (numeric)
- **sex**: Gender of the customer (categorical: Male, Female)
- **smoker**: Whether the party included a smoker (categorical: Yes, No)
- **day**: Day of the week (categorical: Thurs, Fri, Sat, Sun)
- **time**: Time of day (categorical: Dinner, Lunch)
- **size**: Size of the dining party (numeric)

This is a classic regression problem where the goal is to predict the tip amount based on various features of the restaurant order and customer.

## Data Cleaning and Preprocessing

- Loaded the seaborn tips dataset which has no missing values
- Converted categorical variables (sex, smoker, day, time) to appropriate encoding
- Verified data types and inspected for outliers in the total_bill and tip columns
- Separated features (X) and target variable (tip)

## Feature Engineering

- Created new features: tip_percentage (tip / total_bill * 100)
- Total bill was kept as-is as it's a key predictor
- Categorical variables were encoded using one-hot encoding for model compatibility
- Dataset was shuffled to ensure random distribution in train/test split

## EDA and Visualizations

- Scatter plot of total_bill vs tip to observe linear relationship
- Box plot of tip amounts by day of the week
- Violin plot of tip amounts by time of day (Lunch vs Dinner)
- Histogram of tip distribution
- Correlation heatmap to see relationships between numerical features
- Tip percentage distribution by gender

## Models Implemented

1. **Linear Regression** - Baseline regression model
2. **Decision Tree Regressor** - Non-linear model for complex patterns
3. **Random Forest Regressor** - Ensemble method for improved accuracy

## Evaluation Metrics and Results

- **R² Score**: Coefficient of determination, shows proportion of variance explained
- **Mean Absolute Error (MAE)**: Average absolute difference between predicted and actual tips
- **Mean Squared Error (MSE)**: Average squared difference between predicted and actual tips

Results show that Random Forest Regressor achieved the best performance with the highest R² score and lowest MAE/MSE, indicating it captures the non-linear relationships in the data most effectively.

## Best-Performing Model and Conclusions

The **Random Forest Regressor** performed best among the three models tested. It achieved an R² score of approximately 0.81 on the test set, meaning it explains about 81% of the variance in tip amounts. This suggests that features like total bill, time of day, party size, and whether there's a smoker in the party are strong predictors of tip amount.

Key takeaway: The total bill amount is the most important predictor, and ensemble methods like Random Forest capture the non-linear interactions between features effectively. Future improvements could include hyperparameter tuning and feature selection.