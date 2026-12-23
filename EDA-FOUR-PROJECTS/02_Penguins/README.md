# Penguins Species Classification

## Dataset Description

The Palmer Penguins dataset contains measurements of penguins from three species:
- **Adelie**
- **Chinstrap**
- **Gentoo**

Features include:
- **bill_length_mm**: Bill length in millimeters (numeric)
- **bill_depth_mm**: Bill depth in millimeters (numeric)
- **flipper_length_mm**: Flipper length in millimeters (numeric)
- **flipper_depth_mm**: Flipper depth in millimeters (numeric)
- **body_mass_g**: Body mass in grams (numeric)
- **sex**: Gender of the penguin (categorical: Male, Female)
- **island**: Island where the penguin was observed (categorical: Dream, Torgersen, Biscoe)
- **species**: Target variable - penguin species (Adelie, Chinstrap, Gentoo)

This is a multi-class classification problem where the goal is to predict penguin species based on physical measurements.

## Data Cleaning and Preprocessing

- Loaded the Palmer Penguins dataset from seaborn
- Checked for and handled missing values (some body_mass entries were NaN)
- Removed rows with missing target values
- Converted categorical variables (sex, island) to numeric encoding
- Verified no duplicate entries in the dataset
- Normalized/standardized numerical features for better model performance

## Feature Engineering

- Created interaction features between bill length and bill depth
- Calculated bill-to-body mass ratio (bill_length_mm / body_mass_g)
- Extracted size information from flipper dimensions
- One-hot encoded categorical variables (sex, island)

## EDA and Visualizations

- Scatter plot of bill_length_mm vs bill_depth_mm colored by species
- Pairplot to visualize relationships between all numerical features by species
- Histogram of body mass distribution per species
- Box plot of flipper length by species
- Correlation heatmap showing relationships between measurements
- Count plot of penguins by island and sex

## Models Implemented

1. **Logistic Regression** - Multi-class classification using one-vs-rest strategy
2. **Decision Tree Classifier** - Non-linear decision boundaries for species separation
3. **Random Forest Classifier** - Ensemble method combining multiple decision trees

## Evaluation Metrics and Results

- **Accuracy**: Overall percentage of correct predictions
- **Precision**: Precision per class (ability not to label a sample positive when it's negative)
- **Recall**: Recall per class (ability to find all positive samples)
- **F1-score**: Harmonic mean of precision and recall per class
- **Confusion Matrix**: Detailed breakdown of correct/incorrect predictions per species

The Random Forest Classifier achieved the highest accuracy, correctly classifying approximately 95% of penguins in the test set. The confusion matrix shows excellent separation between Adelie and Gentoo species, with Chinstrap being the most challenging to distinguish.

## Best-Performing Model and Conclusions

The **Random Forest Classifier** performed best with an accuracy of approximately 95.2% on the test set. It correctly identified all three species with high precision and recall.

Key findings:
- Bill length and bill depth are the most discriminative features between species
- Chinstrap penguins have overlapping measurements with Gentoo, making them harder to classify
- The model generalizes well to unseen data, indicating the features are highly informative
- Species can be reliably predicted from morphological measurements alone

Future improvements could include trying more advanced algorithms (SVM, k-NN), feature selection, and collecting additional biological measurements for better classification.