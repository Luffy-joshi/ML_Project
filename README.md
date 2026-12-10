# Breast Cancer Classification using Machine Learning

## Project Overview
This project uses Logistic Regression to classify breast cancer tumors as malignant or benign using the Breast Cancer Wisconsin Dataset.

## Dataset
- Dataset: Breast Cancer Wisconsin Dataset
- Features: 30 numerical features
- Target classes:
  - 0: Malignant
  - 1: Benign

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Joblib

## Machine Learning Concepts
- Data preprocessing
- Feature scaling
- Train-test split
- Logistic Regression
- Cross-validation
- Hyperparameter tuning
- Confusion Matrix
- Accuracy, Precision, Recall and F1-score
- Classification threshold adjustment
- Model saving and loading

## Model Performance
Final reported test results using a classification threshold of 0.20:

- Accuracy: 97%
- Malignant Precision: 95%
- Malignant Recall: 98%
- Malignant F1-score: 97%

Confusion Matrix:

    [[42, 1],
     [ 2, 69]]

## Project Structure

    Breast_Cancer_Classification/
    ├── Breast_cancer.ipynb
    ├── breast_cancer_model.pkl
    ├── requirements.txt
    ├── README.md
    └── .gitignore

## Installation

Install dependencies:

    pip install -r requirements.txt

## Model Loading

    import joblib
    model = joblib.load("breast_cancer_model.pkl")

## Disclaimer
This project is for educational purposes only. It is not intended for actual medical diagnosis.
