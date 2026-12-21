# EDA Four Projects

A collection of four beginner-level Machine Learning exploratory data analysis projects using Python, pandas, NumPy, Matplotlib, and Seaborn.

## Project Overview

This repository contains four standalone Jupyter notebooks that walk through the complete ML pipeline for different datasets:
- Restaurant Tips prediction
- Penguins species classification
- Car MPG prediction
- Flights passenger traffic classification

Each project follows a similar structure: data loading & cleaning → exploratory data analysis → feature engineering → model selection → evaluation.

## Objectives

- Apply EDA techniques to understand dataset characteristics
- Preprocess data and engineer meaningful features
- Train and compare multiple classification/regression models
- Evaluate model performance using appropriate metrics
- Document learnings and explore future improvement paths

## Technologies and Libraries

- **Python 3**
- **pandas** - data manipulation and analysis
- **NumPy** - numerical computing
- **Matplotlib** - static visualizations
- **Seaborn** - statistical data visualization
- **scikit-learn** - machine learning models and evaluation

## Projects

### 1. Restaurant Tips Prediction (`01_Restaurant_Tips/`)
- **Dataset**: Tips data (total bill, tip, gender, smoker, day, time, size)
- **Objective**: Predict the tip amount based on restaurant and order characteristics
- **ML Concept**: Regression problem
- **Models**: Linear Regression, Decision Tree Regressor, Random Forest Regressor

### 2. Penguins Species Classification (`02_Penguins/`)
- **Dataset**: Palmer Penguins dataset (bill dimensions, flipper dimensions, body mass, species)
- **Objective**: Classify penguin species based on physical measurements
- **ML Concept**: Multi-class classification problem
- **Models**: Logistic Regression, Decision Tree Classifier, Random Forest Classifier

### 3. Car MPG Prediction (`03_Car_MPG/`)
- **Dataset**: Car MPG dataset (vehicle characteristics and fuel efficiency)
- **Objective**: Predict miles per gallon based on car attributes
- **ML Concept**: Regression problem
- **Models**: Linear Regression, Decision Tree Regressor, Random Forest Regressor

### 4. Flights Passenger Traffic Classification (`04_Flights/`)
- **Dataset**: Flight data with scheduled and actual times
- **Objective**: Classify flight patterns/traffic based on flight characteristics
- **ML Concept**: Classification problem
- **Models**: Logistic Regression, Decision Tree Classifier, Random Forest Classifier

## Machine Learning Concepts Covered

- Data loading and inspection
- Missing value handling
- Categorical variable encoding (one-hot, label encoding)
- Feature scaling and normalization
- Train/test split
- Cross-validation
- Model training and prediction
- Performance metrics:
  - Regression: R² score, Mean Absolute Error, Mean Squared Error
  - Classification: Accuracy, Precision, Recall, F1-score, Confusion Matrix

## How to Install Dependencies and Run the Notebooks

```bash
# Clone or navigate to the project
cd EDA-FOUR-PROJECTS

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter notebook

# Or launch JupyterLab
jupyter lab

# Open any notebook from the project folders:
# - 01_Restaurant_Tips/tips.ipynb
# - 02_Penguins/penguins.ipynb
# - 03_Car_MPG/mpg.ipynb
# - 04_Flights/flights.ipynb
```

## Key Learnings

Each project provided hands-on experience with:
- Understanding domain-specific data characteristics
- The importance of data preprocessing and feature engineering
- Selecting appropriate models for regression vs. classification
- Interpreting evaluation metrics and diagnosing model performance
- The iterative nature of the ML workflow (feature → model → evaluation → improvement)

## Future Improvements

- Hyperparameter tuning using GridSearchCV or RandomizedSearchCV
- Feature selection and dimensionality reduction
- Exploring ensemble methods and stacking
- Deploying trained models as APIs
- Adding more sophisticated visualizations and statistical tests
```
