# Breast Cancer Classification Using Supervised Learning

## 1. Project Overview

This project focuses on classifying breast cancer cases as Malignant or Benign using supervised machine learning classification algorithms. Five different classification models are implemented and compared to identify the best-performing algorithm.

## 2. Dataset

**Dataset Name:** Breast Cancer Wisconsin Dataset

**Source:** Scikit-learn

**Total Records:** 569

**Input Features:** 30

**Target Variable:** Diagnosis

**Target Classes:** Malignant and Benign.

## 3. Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## 4. Data Preprocessing

The following preprocessing steps were performed:

- Loaded the breast cancer dataset from Scikit-learn.
- Converted the dataset into a Pandas DataFrame.
- Checked for missing values.
- Handled missing values using mean imputation.
- Separated independent and dependent variables.
- Split the dataset into training (80%) and testing (20%) sets.
- Applied feature scaling using StandardScaler for Logistic Regression, SVM, and KNN.

## 5. Machine Learning Algorithms

The following five classification algorithms were implemented:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)

## 6. Model Evaluation Metrics

The models were evaluated using:

- **Accuracy:** Measures the percentage of correctly classified samples.
- **Precision:** Measures the proportion of correctly predicted positive cases.
- **Recall:** Measures the proportion of actual positive cases correctly identified.
- **F1-score:** Represents the balance between precision and recall.

## 7. Results and Comparison

The performance of all five classification models was compared using Accuracy, Precision, Recall, and F1-score.

The best- and worst-performing algorithms were identified based on the evaluation results.

## 8. Conclusion

This project demonstrates the implementation and comparison of five supervised learning classification algorithms for breast cancer diagnosis. The models were evaluated using multiple performance metrics to understand their classification effectiveness and identify the best-performing algorithm.
