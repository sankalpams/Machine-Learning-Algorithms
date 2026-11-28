[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Supervised%20Learning/Classification/Decision%20Tree/Titanic_Survival_Decision_Tree.ipynb)

# 🚢 Titanic Survival Prediction using a Decision Tree

## 📌 Project Overview
This project uses a **Decision Tree**, a supervised learning algorithm that splits data with simple if-then questions, to predict which Titanic passengers survived.

Decision trees are easy to explain: the final model can be drawn as a flowchart and read as rules, which makes it a good fit for a question like *"who survived, and why?"*

---

## 🎯 Objective
- Understand how a decision tree makes its splits
- Build a preprocessing pipeline (missing values, categorical encoding)
- Tune tree depth with cross-validation to avoid overfitting
- Compare the model against a simple baseline
- Turn the trained tree into readable survival rules

---

## 📊 Dataset Information

**Source:** [Titanic – OpenML #40945](https://www.openml.org/d/40945) · 1,309 passengers · 38.2% survived

| Feature | Description |
|---|---|
| pclass | Passenger class (1 = first, 2 = second, 3 = third) |
| sex | Male / female |
| age | Age in years (263 missing) |
| sibsp | Number of siblings / spouses aboard |
| parch | Number of parents / children aboard |
| fare | Ticket price |
| embarked | Port of embarkation (C, Q, S) |
| survived | Target: 1 = survived, 0 = died |

> Columns recorded *after* the sinking (lifeboat and body number) were removed, because they would give away the answer.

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
2. Preprocessing Pipeline (median / most-frequent imputation, one-hot encoding)
3. Stratified Train-Test Split
4. Baseline Model (always predict "died")
5. Tree Depth Tuning with 5-fold Cross-Validation
6. Evaluation, Tree Visualisation & Feature Importance

---

## 📉 Model Performance

| Metric | Score |
|---|---|
| Baseline accuracy (always "died") | 61.8% |
| Best tree depth (cross-validation) | 3 |
| Cross-validated accuracy | 80.7% |
| **Test accuracy** | **83.6%** |
| Survived: precision / recall | 0.81 / 0.74 |

---

## 📷 Visualizations

### 🌳 Decision Tree (top 3 levels)
<img src="Visuals/Decision%20Tree.png" width="800">

### 📊 Survival Rate by Sex and Class
<img src="Visuals/Survival%20by%20Sex%20and%20Class.png" width="500">

### 📈 Tree Depth vs Accuracy
<img src="Visuals/Depth%20vs%20Accuracy.png" width="500">

### 🔥 Confusion Matrix
<img src="Visuals/Confusion%20Matrix.png" width="400">

### ⭐ Feature Importance
<img src="Visuals/Feature%20Importance.png" width="500">

---

## 💡 Key Insights
- **Sex is the first and strongest split** (importance 0.63), followed by passenger class
- Women in 1st and 2nd class survived about **92%** of the time
- Adult men had a survival rate of only about **17%**, but **boys under 12.5** with few siblings mostly survived: "women and children first"
- Trees deeper than 3 levels score higher on training data but worse in cross-validation, a clear example of **overfitting**

---

## 📚 Key Concepts Learned
- Decision Trees & Gini Splits
- Overfitting and Tree Depth
- Cross-Validation & Hyperparameter Tuning
- Preprocessing Pipelines
- Baseline Comparison
- Model Interpretability
