# Breast Cancer SVM Classification

**Author:** Manan Verma

**Project Type:** Machine Learning - Binary Classification

## Business Context

Breast cancer is one of the most common cancers worldwide, and early detection is critical to improving patient outcomes. This project applies Support Vector Machines (SVM) to classify breast tumors as malignant or benign based on features extracted from digitized images of fine needle aspirate (FNA) of breast masses. By building an accurate classification model, this analysis aims to support data-driven decision-making in medical diagnostics.

## Objective

- Classify breast tumors as Malignant or Benign using machine learning
- Understand how different SVM kernels affect classification performance
- Identify the most effective model through hyperparameter tuning
- Support diagnostic decisions using data-driven insights

## Dataset

**Breast Cancer Wisconsin (Diagnostic) Dataset**
Dataset Source: `sklearn.datasets.load_breast_cancer()`

## Business Questions Addressed

- Which features best distinguish malignant from benign tumors?
- How do different SVM kernels compare in classification accuracy?
- What is the optimal regularization strength for this dataset?
- How reliable is the model across different data splits?

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Approach

### 1. Data Loading and Inspection
- Loaded the built-in Breast Cancer Wisconsin dataset via scikit-learn
- Inspected structure, shape, feature names, and class distribution

### 2. Data Preprocessing
- Performed 80/20 stratified train-test split to preserve class balance
- Applied StandardScaler normalization — fitted on training data only to prevent data leakage

### 3. Exploratory Data Analysis
Analyzed:
- Class distribution (Malignant vs. Benign)
- Feature distributions and skewness
- Malignant vs. Benign comparison across key features
- Correlation among numerical features

### 4. Dimensionality Reduction (PCA)
- Applied PCA to visualize high-dimensional data in 2D
- First 2 components explain 63.36% of total variance
- 10 components required to retain 95% variance

### 5. Model Training and Comparison
- Established a Logistic Regression baseline
- Trained Linear, RBF, and Polynomial SVM kernels
- Analyzed the effect of C and Gamma hyperparameters

### 6. Hyperparameter Tuning
- Used GridSearchCV with 5-fold cross-validation
- Searched across C, Gamma, and Kernel combinations
- Selected best model based on cross-validation accuracy

## Key Insights

- RBF and Logistic Regression tied for best test accuracy at 98.25%
- Manhattan (malignant tumors) generally show larger radius, perimeter, and area
- A low C value of 0.1 with a linear kernel emerged as the optimal configuration
- Only 11.21% of training samples (51 points) act as support vectors in the final model
- Price distribution is right-skewed, with most predictions confident and well-separated

## Business Value

- Supports early and accurate detection of malignant tumors
- Reduces risk of false negatives in cancer diagnosis workflows
- Demonstrates how ML can assist medical professionals with data-driven decisions
- Provides a reusable classification pipeline adaptable to similar diagnostic datasets
