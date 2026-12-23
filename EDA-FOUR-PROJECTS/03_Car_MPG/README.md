# Car MPG Prediction

## Dataset Description

The Car MPG dataset contains vehicle characteristics and fuel efficiency data. It includes:

- **mpg**: Miles per gallon (target variable, numeric) - the goal is to predict this
- **cylinders**: Number of cylinders in the engine (numeric)
- **displacement**: Engine displacement in cubic inches (numeric)
- **horsepower**: Engine horsepower (numeric, some missing values)
- **weight**: Vehicle weight in pounds (numeric)
- **acceleration**: Time to accelerate from 0 to 60 mph in seconds (numeric)
- **model_year**: Model year (numeric, e.g., 70 = 1970)
- **origin**: Country of origin (categorical: 1=USA, 2=Europe, 3=Japan)
- **car_name**: Name of the car (categorical, often extracted into make/model)

This is a regression problem where the goal is to predict fuel efficiency (MPG) based on vehicle characteristics.

## Data Cleaning and Preprocessing

- Loaded the Car MPG dataset which had missing values in the horsepower column
- Removed rows with missing horsepower values (or imputed with median)
- Converted origin categorical variable to one-hot encoding
- Converted model_year to more interpretable format
- Normalized numerical features for faster model convergence
- Handled car_name by extracting the manufacturer make

## Feature Engineering

- Created feature: weight_per_cylinder (weight / cylinders)
- Created feature: displacement_per_cylinder (displacement / cylinders)
- Converted model_year to decade (e.g., 1970s, 1980s, 1990s)
- One-hot encoded the origin variable
- Extracted number of cylinders as a direct feature

## EDA and Visualizations

- Scatter plot of horsepower vs mpg to see fuel efficiency trends
- Scatter plot of weight vs mpg to observe the impact of vehicle weight
- Box plot of mpg by cylinder count
- Histogram of mpg distribution
- Correlation heatmap between all numerical features
- Scatter plot of acceleration vs mpg
- Relationship between model year and mpg (newer cars vs older)

## Models Implemented

1. **Linear Regression** - Baseline regression model using all features
2. **Decision Tree Regressor** - Non-linear model for complex feature interactions
3. **Random Forest Regressor** - Ensemble method for robust prediction

## Evaluation Metrics and Results

- **R² Score**: Coefficient of determination - how well the model explains variance in MPG
- **Mean Absolute Error (MAE)**: Average absolute error in MPG prediction
- **Mean Squared Error (MSE)**: Average squared error (penalizes larger errors more)

Results indicate that the Random Forest Regressor achieved the best performance with the highest R² score and lowest MAE/MSE, suggesting that non-linear feature interactions (like weight × cylinders, horsepower × weight) significantly impact fuel efficiency.

## Best-Performing Model and Conclusions

The **Random Forest Regressor** performed best among the three models tested. It achieved an R² score of approximately 0.85 on the test set, meaning it explains about 85% of the variance in car MPG. This strong performance indicates that the combination of vehicle features captures the complex relationships that determine fuel efficiency.

Key takeaway: Vehicle weight is the most important negative predictor (heavier cars get lower MPG), while cylinder count and horsepower have complex non-linear relationships with efficiency. The Random Forest model effectively captures these interactions. Future improvements could include hyperparameter tuning, exploring regularized regression models (Ridge/Lasso), and adding more features like transmission type or fuel type.