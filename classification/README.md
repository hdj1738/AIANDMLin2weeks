# Classification Lab

A hands-on project for exploring datasets, practicing exploratory data analysis (EDA), and comparing classification algorithms.

## Work so far

The notebooks cover four classification problems:

- **Breast cancer:** Load the scikit-learn dataset and explore its features and target.
- **Titanic:** Explore passenger data and predict survival using the Seaborn dataset.
- **Heart disease:** Load the UCI Heart Disease dataset and prepare its target for binary classification.
- **Bank marketing:** Load the UCI Bank Marketing dataset and examine its imbalanced response classes.

Across the notebooks, the current workflow includes data inspection, target-distribution plots, train/test splits, preprocessing for numeric and categorical features, and model evaluation. Experiments compare classifiers such as logistic regression, K-nearest neighbors, decision trees, random forests, support vector machines, Naive Bayes, and gradient boosting using classification metrics.

## Project structure

```text
CLASSIFICATION-LAB/
├── 01_Breast_Cancer/
│   └── breast_cancer.ipynb
├── 02_Titanic/
│   └── titanic.ipynb
├── 03_Heart_Disease/
│   └── heart_disease.ipynb
├── 04_Bank_Marketing/
│   └── bank_marketing.ipynb
├── results/   # Generated experiment results
├── models/    # Saved model files
├── .gitignore
└── README.md
```

The work is ongoing; results and models can be added as experiments develop.
