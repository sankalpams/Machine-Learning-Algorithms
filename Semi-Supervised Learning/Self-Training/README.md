[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Semi-Supervised%20Learning/Self-Training/SMS_Spam_Self_Training.ipynb)

# 📱 SMS Spam Detection using Self-Training (Semi-Supervised Learning)

## 📌 Project Overview
Labelling data is expensive, but **unlabelled** data is often free. This project uses **self-training**, a semi-supervised method, to detect SMS spam when only a small share of messages is labelled:

1. Train a model on the few labelled messages
2. Let it label the unlabelled messages it is **most confident** about (*pseudo-labels*)
3. Retrain on labelled + pseudo-labelled data, and repeat

The project measures when this helps, and shows a case where it quietly makes things worse.

---

## 🎯 Objective
- Understand semi-supervised learning and pseudo-labelling
- Simulate realistic label budgets (2%, 5%, 10%, 20% labelled)
- Compare self-training against a supervised-only baseline
- Diagnose **confirmation bias**, and fix it with class balancing

---

## 📊 Dataset Information

**Source:** [SMS Spam Collection – UCI #228](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) · 5,574 real SMS messages · 13% spam

| Column | Description |
|---|---|
| label | `ham` (normal) or `spam` |
| message | Text of the SMS |

> 403 duplicate messages are removed before splitting, so copies of the same text can't appear in both training and test data (5,171 messages remain).

---

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn (`SelfTrainingClassifier`, TF-IDF, logistic regression)
- Google Colab

---

## 📈 Project Workflow

1. Load Messages & Remove Duplicates
2. Stratified Train-Test Split, TF-IDF Features
3. Hide Labels to Simulate 2-20% Labelled Data (5 random draws each)
4. Compare: Supervised Only vs Naive Self-Training vs Balanced Self-Training
5. Look Inside the Pseudo-Labels to Explain the Results

---

## 📉 Results

Spam F1 on the test set (mean of 5 random label draws):

| Labelled | Messages | Supervised only | Self-training (naive) | **Self-training (balanced)** | Spam recall (balanced) |
|---|---|---|---|---|---|
| 2% | 82 | **0.222** | 0.000 | 0.146 | 0.081 |
| 5% | 206 | 0.641 | 0.015 | **0.713** | 0.577 |
| 10% | 413 | 0.790 | 0.211 | **0.846** | 0.794 |
| 20% | 827 | 0.861 | 0.714 | 0.865 | 0.840 |
| 100% | 4,136 | 0.919 | 0.902 | 0.919 | 0.908 |

At 5% labels the balanced model still **misses about 42% of spam** (recall 0.577): better than without self-training, but far from production quality. At 20% the two are within noise.

> The balanced set-up (class weights, `C=10`, confidence threshold 0.9) was chosen after seeing the naive version collapse on this test set. A stricter study would tune these on a separate validation split, so the exact gains are optimistic.

**Inside one 5% run:**

| Version | Pseudo-labels added | Marked spam | Actually spam | Pseudo-label accuracy |
|---|---|---|---|---|
| Naive | 3,892 | **3** | 458 | 88.3% |
| Balanced | 3,620 | 116 | 225 | **97.0%** |

---

## 📷 Visualizations

### 📈 Does Self-Training Help?
<img src="Visuals/F1%20vs%20Labels.png" width="550">

### 🔥 Confusion Matrix (balanced self-training, 5% labels)
<img src="Visuals/Confusion%20Matrix.png" width="350">

### ✉️ Message Length by Class
<img src="Visuals/Message%20Length.png" width="550">

---

## 💡 Key Insights
- With balanced classes, self-training turns **unlabelled messages into real gains**: +0.07 F1 at 5% labels and +0.06 at 10%
- **Naive self-training collapses** into confirmation bias: it labels almost everything "ham", including real spam, then learns from its own mistakes
- With **too few labels** (2%) the starting model is too weak, and self-training does worse than ignoring the unlabelled data
- Self-training is not a free win: always compare against the supervised-only baseline

---

## 📚 Key Concepts Learned
- Semi-Supervised Learning
- Self-Training & Pseudo-Labels
- Confirmation Bias
- Class Imbalance & `class_weight='balanced'`
- TF-IDF Text Features
- Evaluating with Repeated Random Draws
