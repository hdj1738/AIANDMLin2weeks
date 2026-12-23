# Regression Lab

A collection of Jupyter notebooks exploring regression workflows on four datasets.

## Projects

| Dataset | Notebook | Source |
| --- | --- | --- |
| California Housing | [`01_California_Housing/california_housing.ipynb`](01_California_Housing/california_housing.ipynb) | scikit-learn |
| Diabetes | [`02_Diabetes/diabetes.ipynb`](02_Diabetes/diabetes.ipynb) | scikit-learn |
| Medical Insurance | [`03_Medical_Insurance/insurance.ipynb`](03_Medical_Insurance/insurance.ipynb) | [`insurance.csv`](03_Medical_Insurance/insurance.csv) |
| Student Performance | [`04_Student_Performance/student_performance.ipynb`](04_Student_Performance/student_performance.ipynb) | UCI Machine Learning Repository |

## Work completed

- Loaded and inspected each dataset, including its shape, columns, data types, missing values, duplicates, and descriptive statistics.
- Explored target distributions, numeric feature correlations, and relationships between the strongest correlated features and the target.
- Built preprocessing pipelines with median imputation and scaling for numeric features, and most-frequent imputation and one-hot encoding for categorical features.
- Trained and evaluated regression models, including linear regression, regularized linear models, decision trees, random forests, gradient boosting, K-nearest neighbors, and support vector regression.
- Compared models using mean absolute error (MAE), root mean squared error (RMSE), and R-squared (R²); several notebooks also compare parameter-search results.

## Notes

- The California Housing notebook's Gradient Boosting and SVR parameter-search cells have saved `KeyboardInterrupt` outputs. Rerun those cells (and the KNN search if needed) before relying on its tuned-model comparison.
- Student Performance data is fetched from UCI when its notebook runs; that requires an internet connection and `ucimlrepo`.
- `models/` and `results/` are reserved for local model artifacts and experiment outputs; their contents are ignored by Git.
