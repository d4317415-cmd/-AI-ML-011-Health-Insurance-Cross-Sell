# -AI-ML-011-Health-Insurance-Cross-Sell
Machine Learning project for predicting health insurance cross-sell customer interest using Ridge and Lasso Logistic Regression.

Intelligent Health Insurance Cross-Sell Prediction System

Project Information

- Project ID: AI-ML-011
- Student ID: 25ECE018
- Student Name: Dhanush
- Organization: Data Alcott Systems

Project Overview

This project develops a Machine Learning system to predict whether an existing customer is interested in purchasing vehicle insurance.

The system analyzes customer information and uses classification models to predict cross-sell interest.

Objectives

- Analyze customer insurance data.
- Perform data preprocessing and feature engineering.
- Build Ridge and Lasso Logistic Regression models.
- Handle class imbalance using SMOTE.
- Evaluate model performance.
- Develop a Flask-based prediction application.

Dataset

Dataset: Health Insurance Cross-Sell Prediction

Source: "Kaggle Dataset" (https://www.kaggle.com/competitions/health-insurance-cross-sell-prediction)

Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Imbalanced-learn
- Matplotlib
- Seaborn
- Flask
- Joblib

Machine Learning Algorithms

1. Ridge Logistic Regression (L2 Regularization)
2. Lasso Logistic Regression (L1 Regularization)

Project Workflow

1. Dataset Collection
2. Data Preprocessing
3. Exploratory Data Analysis
4. Feature Engineering
5. Train-Test Split
6. SMOTE
7. Model Training
8. Model Evaluation
9. Flask Application

Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix
- 5-Fold Cross Validation

Project Structure

AI-ML-011-Health-Insurance-Cross-Sell/
│
├── Source_Code/
│   ├── app.py
│   ├── ridge_model.pkl
│   ├── lasso_model.pkl
│   └── feature_columns.pkl
│
├── requirements.txt
└── README.md

Installation

pip install -r requirements.txt

Run Application

python app.py

Expected Outcome

The system predicts customer cross-sell interest using machine learning models and displays the prediction probability through a Flask application.

Conclusion

This project demonstrates the application of machine learning in customer analytics and insurance cross-selling.

---

Developed by Dhanush | ECE | 2026https://drive.google.com/file/d/1j5tLDUMxZ15njA8Ru9xELanv0QTOEqro/view?usp=drivesdk