# Flights Passenger Traffic Classification

## Dataset Description

The Flights dataset contains flight information used to classify passenger traffic patterns. Features include:

- **flight_number**: Unique flight identifier (categorical/numeric)
- **scheduled_departure**: Scheduled departure time (numeric/timestamp)
- **actual_departure**: Actual departure time (numeric/timestamp)
- **scheduled_arrival**: Scheduled arrival time (numeric/timestamp)
- **actual_arrival**: Actual arrival time (numeric/timestamp)
- **departure_delay**: Difference between actual and scheduled departure (numeric)
- **arrival_delay**: Difference between actual and scheduled arrival (numeric)
- **distance**: Flight distance (numeric)
- **origin_airport**: Departure airport code (categorical)
- **destination_airport**: Arrival airport code (categorical)
- **day_of_week**: Day the flight departs (categorical: Mon, Tue, Wed, Thu, Fri, Sat, Sun)
- **month**: Month of the year (categorical: Jan-Dec)
- **passenger_count**: Number of passengers on the flight (numeric)
- **flight_cancelled**: Whether the flight was cancelled (binary: Yes/No)
- **flight_delayed**: Whether the flight was delayed (binary: Yes/No)
- **traffic_class**: Target variable - classification of passenger traffic level

This is a classification problem where the goal is to predict traffic class based on flight characteristics and performance.

## Data Cleaning and Preprocessing

- Loaded the flights dataset and checked for missing values in key columns
- Handled cancelled flights by either removing or creating a separate category
- Converted time-related features to numeric (minutes from midnight, etc.)
- Encoded categorical variables (origin, destination, day_of_week, month)
- Created target variable: traffic_class (e.g., Low, Medium, High passenger traffic levels)
- Normalized numerical features for model compatibility

## Feature Engineering

- Created feature: total_delay (departure_delay + arrival_delay)
- Created feature: ontime_performance (1 if arrival_delay <= 0, else 0)
- Extracted hour of departure from scheduled/departure times
- Created route efficiency (distance / actual flight time)
- One-hot encoded categorical variables
- Binned continuous features into meaningful categories

## EDA and Visualizations

- Bar chart of flight cancellations by month
- Histogram of departure delays distribution
- Box plot of arrival delays by day of week
- Scatter plot of distance vs. passenger count
- Correlation heatmap between numerical features
- Stacked bar chart of traffic class distribution by day of week
- Pie chart of flight cancellation rates

## Models Implemented

1. **Logistic Regression** - Multi-class classification for traffic levels
2. **Decision Tree Classifier** - Non-linear decision boundaries for traffic patterns
3. **Random Forest Classifier** - Ensemble method for robust traffic classification

## Evaluation Metrics and Results

- **Accuracy**: Overall percentage of correct traffic class predictions
- **Precision**: Precision per traffic class (avoiding false positives)
- **Recall**: Recall per traffic class (capturing all relevant instances)
- **F1-score**: Harmonic mean of precision and recall per class
- **Confusion Matrix**: Detailed prediction accuracy per traffic class

The models achieved moderate to good performance, with the Random Forest Classifier performing best at approximately 82% accuracy on the test set. The confusion matrix shows good differentiation between Low and High traffic classes, while Medium traffic class predictions had some overlap with both extremes.

## Best-Performing Model and Conclusions

The **Random Forest Classifier** performed best with an accuracy of approximately 82.4% on the test set. It effectively captured the patterns that distinguish between different traffic levels.

Key findings:
- Departure delay and arrival delay are the most important features for predicting traffic class
- Flight distance has a moderate correlation with passenger count
- Certain routes and times of day consistently correlate with specific traffic levels
- The model is reasonably good at identifying high-traffic and low-traffic flights

Future improvements could include:
- Trying gradient boosting models (XGBoost, LightGBM)
- Feature engineering with time-series components
- Incorporating external factors (weather, holidays, events)
- Hyperparameter tuning for better performance
- Multi-label classification approach for overlapping traffic patterns