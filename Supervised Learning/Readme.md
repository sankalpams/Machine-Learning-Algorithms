# 🔷 Supervised Learning

This folder contains beginner-level supervised learning projects focused on understanding how models learn from labeled data to make predictions.

## 📊 Covers

* **Classification tasks** (e.g., spam detection, loan approval prediction)
* **Regression tasks** (e.g., house price estimation)

## ⚙️ Algorithms Used

* Logistic Regression
* K-Nearest Neighbors (KNN)
* Naive Bayes
* Decision Tree
* Random Forest
* Support Vector Machine (SVM)
* Linear Regression
* Multivariate Regression
* Lasso Regression

## 📂 Projects

| Project | Algorithm | Key result |
|---|---|---|
| [Salary Prediction](Regression/Linear%20Regression) | Linear Regression | R² **0.87**, MAE ≈ $12.5k |
| [Building Energy Prediction](Regression/Multivariate%20Regression) | Multivariate Regression | R² 0.74 / 0.68 on **unseen building shapes** |
| [Student Grade Prediction](Regression/Lasso%20Regression) | Lasso Regression | CV R² **0.82** with term grades; **0.10** from background only (Lasso keeps 3 of 43 features) |
| [Customer Churn Prediction](Classification/Logistic%20Regression) | Logistic Regression | Accuracy **80%**, ROC AUC **0.85** (baseline 73.5%) |
| [Iris Flower Classification](Classification/KNN) | K-Nearest Neighbors | CV accuracy **96%**, test 93% |
| [Tweet Sentiment Analysis](Classification/Naive%20Bayes) | Multinomial Naive Bayes | Accuracy **79%**, F1 0.77 |
| [Titanic Survival](Classification/Decision%20Tree) | Decision Tree | Accuracy **83.6%** (baseline 61.8%), readable rules |
| [Adult Income Prediction](Classification/Random%20Forest) | Random Forest | ROC AUC **0.92** vs 0.78 for a single tree |
| [Breast Cancer Diagnosis](Classification/SVM) | Support Vector Machine | Accuracy **97.4%**, malignant recall 92.9% |

## 🔄 Workflow

Each project follows a simple process:

* Data preprocessing
* Model training
* Model evaluation
* Visualization

## 🎯 Goal

Build a strong foundation in core supervised learning concepts through hands-on, beginner-friendly projects.
