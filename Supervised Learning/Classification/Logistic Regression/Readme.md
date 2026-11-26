[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Supervised%20Learning/Classification/Logistic%20Regression/Customer_Churn_Prediction_using_Logistic_Regression.ipynb)

# 📊 Telco Customer Churn Prediction using Logistic Regression

## 📌 Overview

This project predicts whether a customer will churn (leave the service) using **Logistic Regression**, a supervised machine learning algorithm.
It helps telecom companies identify high-risk customers and improve retention strategies.

---

## 🎯 Objectives

* Analyze customer data to understand churn behavior
* Build a classification model using Logistic Regression
* Evaluate performance using metrics and visualizations

---

## 📂 Dataset

* **Telco Customer Churn Dataset**
* Includes:

  * Customer demographics
  * Account information
  * Services used
  * Churn status (Target Variable)

---

## ⚙️ Technologies Used

* Python 🐍
* Pandas, NumPy
* Scikit-learn
* Matplotlib, Seaborn
* Google Colab

---

## 🧠 Model Used

* **Logistic Regression**
* Type: Classification (Supervised Learning)

---

## 🔄 Workflow

1. Load Data (`Telco_customer_churn.xlsx`)
2. Remove Leaking & ID Columns
3. Handling Missing Values
4. Encoding Categorical Variables
5. Feature Scaling
6. Train-Test Split
7. Model Training
8. Evaluation & Visualization

---

## 📊 Model Performance

### ✅ Confusion Matrix
![image alt](Visuals/Confusion%20Matrix.png)

| Metric | Score |
|---|---|
| Accuracy | **80.0%** (baseline "always no churn": 73.5%) |
| ROC AUC | **0.85** |
| Churn recall | 57% |
| Churn precision | 64% |

> **Data leakage fixed:** an earlier version showed a perfect 100% / AUC 1.00. That was because `Churn Label`, `Churn Score` and `Churn Reason` (which are the answer in another form) were used as features. They are now dropped, along with IDs and location columns, and categories are one-hot encoded.

---

### 📈 ROC Curve
![image alt](Visuals/ROC%20Curve.png)

* AUC Score: **0.85**: the model ranks a random churner above a random non-churner 85% of the time

---

### 📉 Feature Importance
![image alt](Visuals/Feature%20Importance.png)

* Raise churn risk: fiber-optic internet, electronic-check payment, paperless billing, streaming services
* Lower churn risk: long tenure, one- and two-year contracts, having dependents, online security / tech support

---

## 💡 Key Insights

* New customers on month-to-month contracts are the most likely to leave
* Contract type plays a significant role in retention
* The model catches about 57% of churners. Tuning the decision threshold or using `class_weight='balanced'` would catch more
* A "perfect" score is a warning sign: always check that no feature gives away the target


## 👤 Author

**Malith Shehan**

---

## ⭐ Support

If you found this project useful, give it a ⭐ on GitHub!

