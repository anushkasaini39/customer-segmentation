# Customer Segmentation 

<p align="center">

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?style=for-the-badge&logo=scikitlearn)
![XGBoost](https://img.shields.io/badge/XGBoost-Optimized-success?style=for-the-badge)
![Optuna](https://img.shields.io/badge/Optuna-Hyperparameter%20Tuning-purple?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</p>

A machine learning framework for **customer segmentation** on e-commerce transaction data using **RFM analysis, K-Means clustering, PCA visualization, and XGBoost with Optuna hyperparameter optimization**.
This notebook aims at analyzing the content of an E-commerce database that lists purchases made by  ∼4000 customers over a period of one year (from 2010/12/01 to 2011/12/09). Based on this analysis, The goal of this project is to segment customers based on purchasing behaviour using RFM analysis and developing a model that allows to anticipate the purchases that will be made by a new customer, during the following year and this, from its first purchase.
by using Random Forest, Gradient Boosting, and k-Nearest Neighbors. Additionally, an Optuna optimized XGBoost classifier to predict a customer's segment from their early purchase behaviour.

---

## Features

- RFM Feature Engineering
- K-Means Customer Segmentation
- PCA-based Cluster Visualization
- Customer Segment Prediction using Machine Learning
- XGBoost + Optuna Hyperparameter Optimization
- Model Comparison (KNN, Random Forest, Gradient Boosting, Voting Classifier, XGBoost)
- Feature Importance Analysis

---

## 📂 Dataset

**E-Commerce Data (Kaggle)**

https://www.kaggle.com/datasets/carrie1/ecommerce-data?resource=download

---

## 📒 Google Colab

Run the complete notebook here:

https://colab.research.google.com/drive/1s6_n-2uhZDvJMxz_f5fsgt_36FaNduQe?usp=sharing

---

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Optuna
- Matplotlib
- Seaborn

---

## 📊 Models Evaluated

- K-Nearest Neighbors (KNN)
- Random Forest
- Gradient Boosting
- Voting Classifier
- XGBoost + Optuna

---

## 🏆 Best Model

> 🟨 **Best Performing Model:** XGBoost + Optuna (Accuracy: 97.92%, Precision: 97.94%)

| Rank | Model | Accuracy | Precision | Recall | F1 Score |
|:---:|----------------------|:--------:|:---------:|:------:|:--------:|
| **1** | **XGBoost + Optuna** | **97.92%** | **97.94%** | **97.92%** | **97.90%** |
| 2 | KNN | 97.92% | 97.93% | 97.92% | 97.90% |
| 3 | Gradient Boosting | 97.69% | 97.70% | 97.69% | 97.69% |
| 4 | Voting Classifier | 97.58% | 97.59% | 97.58% | 97.56% |
| 5 | Random Forest | 97.12% | 97.13% | 97.12% | 97.08% |
---

## 📌 Project Workflow

```
Data Cleaning
      ↓
Feature Transformation
      ↓
K-Means Clustering
      ↓
Cluster Profiling
      ↓
PCA Visualization
      ↓
Model Training
      ↓
Hyperparameter Optimization (Optuna)
      ↓
Performance Evaluation
```
