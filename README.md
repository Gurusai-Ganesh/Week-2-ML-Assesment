# Week 2 Machine Learning Assessment

## Project Overview

This project focuses on implementing Machine Learning algorithms and evaluating their performance using a loan dataset.

The project covers data preprocessing, classification, regression, clustering, model evaluation, hyperparameter tuning and model saving.

## Dataset

- Dataset: Loan Default Prediction
- File: `loan_train.csv`
- Target variable: `loan_status`

## Project Structure

```text
Weekly_Assessment_ML/
│
├── data/
│   └── loan_train.csv
│
├── results/
│   ├── task3_classifier_results.csv
│   ├── task3_regression_coefficients.csv
│   ├── task3_kmeans_scores.csv
│   ├── task4_classification_metrics.csv
│   ├── task4_regression_metrics.csv
│   ├── loan_default_pipeline.pkl
│   └── final_best_classifier.joblib
│
├── plots/
│   ├── decision_tree_overfitting.png
│   ├── kmeans_elbow_method.png
│   ├── kmeans_silhouette_scores.png
│   ├── random_forest_feature_importance.png
│   └── task4_roc_curves.png
│
├── Week_2_ML_Assessment.ipynb
├── README.md
└── .gitignore
```

## Tasks Completed

### Task 1
- Data exploration and preparation
- Training, validation and testing split
- Decision tree model evaluation

### Task 2
- Missing value imputation
- SimpleImputer and KNNImputer
- One-hot encoding and ordinal encoding
- Feature engineering
- ColumnTransformer and Pipeline
- Model saving and prediction

### Task 3
- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost
- Feature importance analysis
- Linear Regression, Ridge and Lasso
- K-Means clustering
- Elbow method and silhouette analysis

### Task 4
- Classification performance metrics
- Confusion matrix
- ROC curve and AUC
- Classification threshold optimization
- GridSearchCV
- RandomizedSearchCV
- Regression evaluation
- Final model evaluation

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- Joblib
- Jupyter Notebook

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- MAE
- RMSE
- R² Score
- Silhouette Score

## Conclusion

This project demonstrates the implementation and evaluation of multiple Machine Learning techniques, including classification, regression and clustering, using Python.