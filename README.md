# Fashion-MNIST Classification: Ensemble Learning Comparison

## Project Overview

This project implements and compares various ensemble learning techniques to classify Fashion-MNIST images. The goal is to evaluate the performance of different machine learning algorithms and identify the best hyperparameters for accurate clothing item classification.

## Dataset

**Fashion-MNIST** is a dataset of 70,000 grayscale images (28x28 pixels) of 10 different clothing items:
- 0: T-shirt/Top
- 1: Trouser
- 2: Pullover
- 3: Dress
- 4: Coat
- 5: Sandals
- 6: Shirt
- 7: Sneakers
- 8: Bag
- 9: Ankle boots

The dataset is split into:
- **Training set**: 60,000 images
- **Test set**: 10,000 images

## Project Structure

```
project/
├── random-forest.ipynb          # Random Forest Classifier with GridSearchCV
├── ensemble-learning.ipynb      # Ensemble methods comparison (Bagging, KNN, Decision Tree, OneVsRest)
└── README.md
```

## Notebooks Description

### 1. **random-forest.ipynb**
Implements Random Forest classification with hyperparameter optimization:
- Trains a basic Random Forest Classifier
- Generates confusion matrix and classification reports
- Uses GridSearchCV to optimize `n_estimators` parameter
- Range tested: 10 to 100 estimators (step of 10)

**Key Metrics**: Accuracy, Precision, Recall, F1-Score

### 2. **ensemble-learning.ipynb**
Compares multiple ensemble learning techniques:
- **KNeighborsClassifier** with Bagging
- **DecisionTreeClassifier** with Bagging
- **OneVsRestClassifier** with LinearSVC
- GridSearchCV optimization for Bagging + Decision Tree

**Hyperparameters Tuned**:
- `n_estimators`: [2, 5, 10, 20]
- `estimator__max_depth`: [3, 5, 10, 20]

## Installation

### Requirements
```bash
pip install scikit-learn pandas seaborn matplotlib
```

### Versions
- scikit-learn >= 1.0
- pandas >= 1.0
- matplotlib >= 3.0
- seaborn >= 0.11

## Usage

### Running the Notebooks

1. **Random Forest Analysis**:
   ```bash
   jupyter notebook random-forest.ipynb
   ```

2. **Ensemble Learning Comparison**:
   ```bash
   jupyter notebook ensemble-learning.ipynb
   ```

## Key Features

### Data Exploration
- Summary statistics (head, describe)
- Null value detection
- Duplicate record identification

### Model Training
- Feature-target extraction
- Model training and prediction
- Hyperparameter tuning with GridSearchCV (5-fold cross-validation)

### Performance Evaluation
- Confusion matrices with labeled categories
- Classification reports (precision, recall, F1-score)
- Accuracy, macro average, and weighted average metrics

## Results

The notebooks generate comprehensive evaluation metrics including:
- **Confusion Matrix**: Visual representation of model predictions vs actual labels
- **Classification Report**: Per-class performance metrics
- **Summary Statistics**: Overall model performance

## Functions

### Utility Functions

| Function | Purpose |
|----------|---------|
| `summary()` | Display head and descriptive statistics |
| `null_checker()` | Identify null values in dataset |
| `duplicated_checker()` | Find duplicate records |
| `features_target_extraction()` | Separate features from target variable |
| `model_training()` | Train Random Forest model |
| `numeric_features_extraction()` | Extract numeric columns |
| `display_confusion_matrix()` | Generate and display evaluation metrics |

## Performance Comparison

The project enables comparison across:
- **Random Forest** vs **Bagging** approaches
- Different base estimators (KNN, Decision Trees, Linear SVC)
- Effect of hyperparameter variations on accuracy

## Future Improvements

- Add cross-validation visualization
- Implement feature importance analysis
- Test additional ensemble methods (Voting, Stacking, Boosting)
- Explore neural network approaches
- Add ROC-AUC curves and precision-recall curves
- Implement feature scaling/normalization
- Test with reduced dataset for faster experimentation

## Author

Data Science Project - November 2025

## License

This project uses the Fashion-MNIST dataset from Zalando Research.

---

**Note**: The data loading paths reference Kaggle dataset structure. Adjust paths according to your local data storage.