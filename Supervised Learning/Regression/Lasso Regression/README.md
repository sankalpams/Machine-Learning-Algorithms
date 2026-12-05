[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Supervised%20Learning/Regression/Lasso%20Regression/Student_Grades_Lasso_Regression.ipynb)

# 🎓 Student Grade Prediction using Lasso Regression

## 📌 Project Overview
This project uses **Lasso Regression** to predict students' **final maths grade** (0–20) from their background, study habits, social life and earlier grades.

Lasso adds a penalty that shrinks unhelpful coefficients **exactly to zero**, so it performs **automatic feature selection**. That's useful here, with ~40 candidate features and fewer than 400 students.

---

## 🎯 Objective
- Understand L1 regularisation and how Lasso selects features
- Choose the penalty strength (`alpha`) with cross-validation
- Compare Lasso with ordinary linear regression
- Show how a "too good" feature (earlier-term grades) changes the question being answered
- Find which background factors really matter

---

## 📊 Dataset Information

**Source:** [Student Performance – UCI #320](https://archive.ics.uci.edu/dataset/320/student+performance) · 395 students · maths course · two Portuguese secondary schools

| Feature group | Examples |
|---|---|
| Demographics | age, sex, address (urban / rural), family size |
| Family | parents' education (`Medu`, `Fedu`) and jobs, family relationship quality |
| School | study time, past class failures, extra school / family support, absences |
| Social | going out, free time, romantic relationship, alcohol use |
| Grades | `G1` (term 1), `G2` (term 2), **`G3` (final grade, target)** |

> 38 students have a final grade of 0, and 13 of them also scored 0 in term 2 (most likely dropped out or missed the final exam). They are kept, and discussed in the notebook.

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
2. One-Hot Encoding & Standard Scaling (inside a pipeline)
3. Train-Test Split & Mean Baseline
4. `LassoCV`: alpha chosen by 5-fold cross-validation
5. Two versions: **with** and **without** earlier-term grades G1/G2
6. Comparison with Linear Regression (test set + cross-validation)
7. Selected Features & Lasso Coefficient Path

---

## 📉 Model Performance

| Features | Model | Test R² | Test MAE | 5-fold CV R² |
|---|---|---|---|---|
| Baseline (mean) | – | – | 3.65 | – |
| With G1/G2 | Linear Regression | 0.724 | 1.65 | 0.792 |
| With G1/G2 | **Lasso** | **0.768** | **1.40** | **0.817** |
| Background only | Linear Regression | 0.141 | 3.40 | 0.026 ± 0.151 |
| Background only | **Lasso** | 0.100 | 3.44 | **0.103 ± 0.047** |

**Features kept by Lasso (background only): 3 of 43**: past class failures (−1.22), mother's education (+0.26), study time (+0.04).

---

## 📷 Visualizations

### 📉 Lasso Coefficient Path
<img src="Visuals/Lasso%20Path.png" width="600">

### ⭐ Features Kept by Lasso
<img src="Visuals/Lasso%20Coefficients.png" width="500">

### 📊 Grade Relationships
<img src="Visuals/Grade%20Relationships.png" width="750">

### 📈 Final Grade Distribution
<img src="Visuals/Final%20Grade%20Distribution.png" width="500">

---

## 💡 Key Insights
- **Earlier grades nearly give the answer away** (G2 vs G3: r = 0.90). That model is accurate, but only useful once term grades exist
- From background alone, final grades are **hard to predict** (R² ≈ 0.10). Most of the variation comes from things the dataset doesn't record
- **Past class failures** is by far the strongest warning sign. Alcohol use, going out and absences add nothing reliable once it is known
- Plain linear regression **overfits** the 43 background features (CV R² swings ±0.15 between folds). Lasso's penalty keeps the model stable (on the small 79-student test split the two are too close to separate)

---

## 📚 Key Concepts Learned
- Lasso (L1) Regularisation & Feature Selection
- Choosing alpha with Cross-Validation (`LassoCV`)
- Bias-Variance Trade-off & Overfitting
- Feature Scaling before Regularisation
- Features Available at Prediction Time (leakage-style traps)
- Coefficient Paths
