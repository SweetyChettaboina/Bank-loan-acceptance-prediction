# Bank Loan Acceptance Prediction

A machine learning-based web application that predicts whether a customer is likely to accept a personal bank loan offer using the Support Vector Machine (SVM) classification algorithm.

## 📌 Overview

The primary objective of this project is to predict the acceptance of personal loan offers by bank customers using historical customer and banking data.

Banks can use predictive models to identify customers who are more likely to accept personal loan offers, helping reduce manual effort and supporting data-driven decision-making.

The project implements a Support Vector Machine (SVM) model and provides a web-based interface through which users can interact with the prediction system and view machine learning analysis results.

## 🎯 Objectives

- Predict whether a customer will accept a personal loan offer.
- Apply Support Vector Machine (SVM) for binary classification.
- Preprocess and analyze the loan dataset.
- Identify relationships between relevant customer attributes.
- Evaluate the model using classification metrics.
- Display confusion matrix and correlation analysis.
- Provide a web interface for loan prediction.
- Assist banking systems in making data-driven decisions.

## ✨ Features

### 👤 User Module

- User registration
- User login
- User authentication
- Access to the loan prediction system
- View dataset
- View classification results
- View confusion matrix
- View correlation analysis
- Calculate precision, recall and F1-score
- Predict whether a customer is likely to accept a personal loan

### 🔐 Admin Module

- Admin login
- Admin dashboard
- View registered users
- Activate registered users
- Manage user access

### 📊 Data Preprocessing

The system loads the bank personal-loan dataset and prepares the data for machine learning.

The preprocessing workflow includes:

- Loading the CSV dataset
- Removing unnecessary attributes
- Preparing independent variables
- Preparing the target variable
- Splitting the dataset into training and testing sets
- Encoding categorical variables where required

The project documentation specifically shows the use of the `Bank_Personal_Loan_Modelling.csv` dataset and uses `Personal Loan` as the target variable.

## 🤖 Machine Learning

The primary machine learning algorithm used in this project is:

**Support Vector Machine (SVM)**

SVM is used as a classification algorithm to predict whether a customer will accept a personal loan offer.

The project explores different SVM kernels and uses model evaluation techniques to compare their performance.

### SVM Kernels

The project evaluates multiple kernel types, including:

- Linear
- Polynomial
- RBF
- Sigmoid

Grid search and cross-validation are discussed in the project methodology for improving model selection and reliability.

## 📈 Results

The project documentation reports the following key results:

| SVM Kernel | Result |
|------------|--------|
| Polynomial | **97.2% Accuracy** |
| Sigmoid | **83.3% Accuracy** |

The polynomial kernel achieved the best reported performance.

The dataset is highly imbalanced, with approximately 9 negative values for every 1 positive value. Because of this imbalance, some precision and recall values are considerably lower than expected.

## 📊 Model Evaluation

The application provides several methods for evaluating the machine learning model:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- Correlation Analysis

The confusion matrix is used to evaluate classification results, while the correlation analysis helps visualize relationships among the dataset attributes.

## 🏗️ System Modules

The project is divided into four major modules:

1. **User**
2. **Admin**
3. **Data Preprocessing**
4. **Machine Learning**

### User

The user can register and log into the application. After authentication, the user can access the dataset, classification results, analytical visualizations, and loan prediction functionality.

### Admin

The administrator can log in and activate registered users. Only activated users are allowed to access the application.

### Data Preprocessing

The dataset is loaded and processed before being passed to the machine learning model.

### Machine Learning

The processed data is used to train an SVM classifier and generate predictions regarding personal-loan acceptance.

## 🔄 System Workflow

```text
                 ┌──────────────────────┐
                 │        User          │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │      Registration    │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │       Admin          │
                 │   Activate User      │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │      User Login      │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │    Loan Dataset      │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Data Preprocessing   │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │   SVM Classification │
                 └──────────┬───────────┘
                            │
                ┌───────────┴───────────┐
                ▼                       ▼
       ┌─────────────────┐     ┌─────────────────┐
       │ Model Evaluation│     │ Loan Prediction │
       └────────┬────────┘     └────────┬────────┘
                │                       │
                ▼                       ▼
       ┌─────────────────┐     ┌─────────────────┐
       │ Confusion Matrix│     │ Accept / Reject │
       │ Correlation     │     │ Prediction      │
       │ Precision/Recall│     └─────────────────┘
       │ F1 Score        │
       └─────────────────┘
