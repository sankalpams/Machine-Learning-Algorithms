[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Supervised%20Learning/Classification/Random%20Forest/Adult_Income_Random_Forest.ipynb)

# 💰 Adult Income Prediction using a Random Forest

## 📌 Project Overview
This project uses a **Random Forest**, an ensemble of hundreds of decision trees that vote together, to predict whether a person earns **more than $50k a year** from US census information.

It also compares the forest with a single decision tree, to show why averaging many trees works better than relying on one.

---

## 🎯 Objective
- Understand how a Random Forest combines many decision trees
- Build a preprocessing pipeline for mixed numeric and categorical data
- Tune the forest with cross-validation
- Compare a single tree vs a forest using ROC AUC and F1
- Find the most important features with permutation importance

---

## 📊 Dataset Information

**Source:** [Adult / Census Income – UCI #2](https://archive.ics.uci.edu/dataset/2/adult) · 48,842 people · 23.9% earn >50K

| Feature | Description |
|---|---|
| age | Age in years |
| workclass | Employer type (private, government, self-employed, …) |
| education_num | Education level as a number (1–16) |
| marital_status | Marital status |
| occupation | Type of job |
| relationship | Role in the household (husband, wife, own child, …) |
| race, sex, native_country | Demographics |
| capital_gain, capital_loss | Investment income / losses |
| hours_per_week | Working hours per week |
| income | Target: `<=50K` or `>50K` |

> `fnlwgt` (a census sampling weight) and `education` (a text copy of `education_num`) are dropped.

---

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

---

## 📈 Project Workflow

1. Data Loading & Exploration
2. Preprocessing Pipeline (imputation, one-hot encoding)
3. Stratified Train-Test Split
4. Baseline Model (always predict `<=50K`)
5. Single Decision Tree vs Random Forest
6. Tuning `min_samples_leaf` with Cross-Validation
7. ROC Curves, Confusion Matrix & Permutation Importance

---

## 📉 Model Performance

| Model | Accuracy | ROC AUC | F1 (>50K) |
|---|---|---|---|
| Baseline (always `<=50K`) | 76.1% | – | 0.00 |
| Single Decision Tree | 82.5% | 0.776 | 0.63 |
| **Random Forest (300 trees)** | **86.9%** | **0.920** | **0.69** |

The single tree reaches **97% accuracy on its training data** but far less on new people, which is classic overfitting. The forest closes most of that gap.

---

## 📷 Visualizations

### 📈 ROC Curve: Single Tree vs Random Forest
<img src="Visuals/ROC%20Curve.png" width="450">

### ⭐ Permutation Feature Importance
<img src="Visuals/Feature%20Importance.png" width="550">

### 🔥 Confusion Matrix
<img src="Visuals/Confusion%20Matrix.png" width="400">

### 🎓 Share Earning >50K by Education
<img src="Visuals/Income%20by%20Education.png" width="550">

---

## 💡 Key Insights
- **Capital gains, marital status, education and age** are the strongest predictors of high income
- Race and native country add almost nothing to the predictions once other features are known
- Because only ~24% earn >50K, **accuracy alone is misleading**: the baseline already gets 76%. ROC AUC and F1 tell the real story
- The model reflects 1994 census patterns, including the inequalities of the time. It describes data and should not be used to judge individuals

---

## 📚 Key Concepts Learned
- Ensemble Learning & Bagging
- Random Forests vs Single Decision Trees
- Overfitting
- ROC AUC and F1 for Imbalanced Classes
- Permutation Feature Importance
- Preprocessing Pipelines
