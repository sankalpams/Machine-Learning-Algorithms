[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Unsupervised%20Learning/Anomaly%20Detection/Isolation%20Forest/Credit_Card_Fraud_Isolation_Forest.ipynb)

# 💳 Credit Card Fraud Detection using Isolation Forest

## 📌 Project Overview
This project uses **Isolation Forest** to detect credit card fraud **without using any fraud labels** during training. That matters in practice, because labels are often missing, late or incomplete.

Isolation Forest is built on a simple idea: anomalies are *few and different*, so they are **easy to isolate**. Random trees split the data at random points. Normal transactions need many splits to be separated from their many look-alikes, while unusual ones are isolated after just a few. A short path length means a high anomaly score.

---

## 🎯 Objective
- Understand how Isolation Forest scores anomalies
- Detect fraud with an **unsupervised** model
- Evaluate properly on highly imbalanced data (PR-AUC, recall at a review budget)
- Compare against a random baseline
- Understand how sampling affects precision

---

## 📊 Dataset Information

**Source:** [Credit Card Fraud – OpenML #1597](https://www.openml.org/d/1597): European cardholders, September 2013 · full dataset 284,807 transactions, 492 fraud (0.17%)

**Sample used** (to keep the repository small): **all 492 frauds + 50,000 random normal transactions** · fraud rate 0.97% · values rounded to 4 decimals

| Feature | Description |
|---|---|
| V1 – V28 | Anonymised PCA components (original fields are confidential) |
| Amount | Transaction amount |
| Time | Seconds since the first transaction (dropped, not informative) |
| Class | 1 = fraud, 0 = normal (**used only for evaluation**) |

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

1. Load & Explore (class imbalance, feature differences)
2. Set Labels Aside: Train Isolation Forest on Features Only
3. Anomaly Scores for Every Transaction
4. Evaluate Against the True Labels: PR-AUC, ROC AUC, Random Baseline
5. Recall at Different Review Budgets
6. Default Threshold vs Choosing a Budget

---

## 📉 Results

| Metric | Score |
|---|---|
| **PR-AUC** | **0.511** (random guessing: 0.011) |
| ROC AUC | 0.949 |
| Recall when reviewing the top 1% | **49.0%** (241 of 492 frauds) |

| Review the top… | Transactions | Fraud caught | Recall | Precision* |
|---|---|---|---|---|
| 0.5% | 253 | 171 | 34.8% | 67.6% |
| 1% | 505 | 241 | 49.0% | 47.7% |
| 2% | 1,010 | 329 | 66.9% | 32.6% |
| 5% | 2,525 | 411 | 83.5% | 16.3% |
| 10% | 5,050 | 436 | 88.6% | 8.6% |

\* Precision is **optimistic** because the sample contains 5.7× fewer normal transactions than reality. On the full data, top-1% precision would be about **14%**. Recall is unaffected.

---

## 📷 Visualizations

### 📈 Precision-Recall Curve
<img src="Visuals/Precision%20Recall%20Curve.png" width="500">

### 🎯 Fraud Caught vs Review Budget
<img src="Visuals/Review%20Budget.png" width="500">

### 📊 Anomaly Scores: Normal vs Fraud
<img src="Visuals/Anomaly%20Score%20Distribution.png" width="600">

### 🔍 How Fraud Differs
<img src="Visuals/Class%20Distributions.png" width="800">

---

## 💡 Key Insights
- Without any labels, Isolation Forest ranks fraud **~46× better than random** (PR-AUC 0.51 vs 0.011)
- Reviewing just the **1% most anomalous** transactions catches **half of all fraud**
- With ~1% fraud, **accuracy is meaningless** (flagging nothing is 99% accurate); PR-AUC and recall at a review budget are the right measures
- The default threshold flags 3.9% of transactions (80.5% recall, 20.3% precision). The threshold should match the team's review capacity
- Fraud sits 5-9 standard deviations from normal on a few features (V17, V14, V12, V10), which is exactly what isolation-based detection exploits

---

## 📚 Key Concepts Learned
- Isolation Forest & Path Length
- Unsupervised Anomaly Detection
- Imbalanced Data Evaluation (PR-AUC, ROC AUC)
- Review Budgets & Threshold Choice
- Effects of Sampling on Precision
