# 🚀 Machine Learning Algorithms Portfolio

A comprehensive collection of hands-on projects covering essential Machine Learning algorithms every data scientist should know.
This repository is designed to strengthen practical understanding, showcase projects, and build a strong GitHub portfolio.

Each project includes:

* Real world dataset
* Data preprocessing
* Model building
* Evaluation metrics
* Visualizations
* A written conclusion with results and next steps

---

## ✅ Completed Projects

| Project | Algorithm | Task | Key result | Notebook |
|---|---|---|---|---|
| [Salary Prediction](Supervised%20Learning/Regression/Linear%20Regression) | Linear Regression | Regression | R² **0.87**, MAE ≈ $12.5k | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Supervised%20Learning/Regression/Linear%20Regression/Salary_Data_Linear_Regression.ipynb) |
| [Building Energy Prediction](Supervised%20Learning/Regression/Multivariate%20Regression) | Multivariate Regression | Multi-output regression | R² 0.74 / 0.68 on **unseen building shapes** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Supervised%20Learning/Regression/Multivariate%20Regression/Building_Energy_Multivariate_Regression.ipynb) |
| [Student Grade Prediction](Supervised%20Learning/Regression/Lasso%20Regression) | Lasso Regression | Regression + feature selection | CV R² **0.82** with term grades; **0.10** from background only (Lasso keeps 3 of 43 features) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Supervised%20Learning/Regression/Lasso%20Regression/Student_Grades_Lasso_Regression.ipynb) |
| [Customer Churn Prediction](Supervised%20Learning/Classification/Logistic%20Regression) | Logistic Regression | Binary classification | Accuracy **80%**, ROC AUC **0.85** (baseline 73.5%) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Supervised%20Learning/Classification/Logistic%20Regression/Customer_Churn_Prediction_using_Logistic_Regression.ipynb) |
| [Iris Flower Classification](Supervised%20Learning/Classification/KNN) | K-Nearest Neighbors | Multi-class classification | CV accuracy **96%**, test 93% | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Supervised%20Learning/Classification/KNN/Iris_Flower_Classification_KNN.ipynb) |
| [Tweet Sentiment Analysis](Supervised%20Learning/Classification/Naive%20Bayes) | Multinomial Naive Bayes | Text classification (NLP) | Accuracy **79%**, F1 0.77 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Supervised%20Learning/Classification/Naive%20Bayes/Naive_bayes_sentiment_analysis.ipynb) |
| [Titanic Survival](Supervised%20Learning/Classification/Decision%20Tree) | Decision Tree | Binary classification | Accuracy **83.6%** (baseline 61.8%), readable rules | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Supervised%20Learning/Classification/Decision%20Tree/Titanic_Survival_Decision_Tree.ipynb) |
| [Adult Income Prediction](Supervised%20Learning/Classification/Random%20Forest) | Random Forest | Binary classification | ROC AUC **0.92** vs 0.78 for a single tree | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Supervised%20Learning/Classification/Random%20Forest/Adult_Income_Random_Forest.ipynb) |
| [Breast Cancer Diagnosis](Supervised%20Learning/Classification/SVM) | Support Vector Machine | Binary classification | Accuracy **97.4%**, malignant recall 92.9% | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Supervised%20Learning/Classification/SVM/Breast_Cancer_Diagnosis_SVM.ipynb) |
| [Mall Customer Segmentation](Unsupervised%20Learning/Clustering/K-Means%20Clustering) | K-Means | Clustering | 5 named customer segments | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Unsupervised%20Learning/Clustering/K-Means%20Clustering/Mall_Customer_Segmentation_K_Means_Clustering.ipynb) |
| [Earthquake Zone Detection](Unsupervised%20Learning/Clustering/DBSCAN%20Algorithm) | DBSCAN | Density-based clustering | **22** seismic zones + noise; follows the Ring of Fire | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Unsupervised%20Learning/Clustering/DBSCAN%20Algorithm/Earthquake_Zones_DBSCAN.ipynb) |
| [Wine Chemistry](Unsupervised%20Learning/Dimensionality%20Reduction/PCA) | PCA | Dimensionality reduction | 13 → 2 components keeps **95.5%** classification accuracy (vs 98.3%) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Unsupervised%20Learning/Dimensionality%20Reduction/PCA/Wine_PCA.ipynb) |
| [EEG Eye-Artifact Removal](Unsupervised%20Learning/Dimensionality%20Reduction/ICA) | ICA | Blind source separation | Eye artifact **2.74× → 0.93×**, 97% of distant brain signal kept | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Unsupervised%20Learning/Dimensionality%20Reduction/ICA/EEG_Artifact_Removal_ICA.ipynb) |
| [Grocery Basket Analysis](Unsupervised%20Learning/Association/Apriori) | Apriori | Association rules | 532 rules; curd → milk + yogurt (lift **3.4**) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Unsupervised%20Learning/Association/Apriori/Grocery_Basket_Apriori.ipynb) |
| [Online Retail Product Rules](Unsupervised%20Learning/Association/FP-Growth) | FP-Growth | Association rules | Same itemsets as Apriori; rules up to lift **14** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Unsupervised%20Learning/Association/FP-Growth/Online_Retail_FP_Growth.ipynb) |
| [NYC Taxi Demand Anomalies](Unsupervised%20Learning/Anomaly%20Detection/Z-Score) | Z-Score | Time-series anomaly detection | Seasonal z-score finds **4/5** real events (plain z-score: 0/5) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Unsupervised%20Learning/Anomaly%20Detection/Z-Score/NYC_Taxi_Anomalies_Z_Score.ipynb) |
| [Credit Card Fraud Detection](Unsupervised%20Learning/Anomaly%20Detection/Isolation%20Forest) | Isolation Forest | Unsupervised anomaly detection | PR-AUC **0.51** vs 0.011 random; top 1% catches 49% of fraud | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Unsupervised%20Learning/Anomaly%20Detection/Isolation%20Forest/Credit_Card_Fraud_Isolation_Forest.ipynb) |
| [SMS Spam with Few Labels](Semi-Supervised%20Learning/Self-Training) | Self-Training | Semi-supervised text classification | 5% labels: spam F1 **0.64 → 0.71** with balanced self-training (naive version collapses) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Semi-Supervised%20Learning/Self-Training/SMS_Spam_Self_Training.ipynb) |
| [Handwritten Digits, Two Views](Semi-Supervised%20Learning/Co-Training) | Co-Training | Semi-supervised multi-view learning | Lifts the weak view **+13 pts**, but self-training wins (91.9% with 32 labels) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Semi-Supervised%20Learning/Co-Training/Handwritten_Digits_Co_Training.ipynb) |
| [Taxi Agent](Reinforcement%20Learning/Model-Free/Q-Learning) | Q-Learning | Tabular reinforcement learning | **100%** of test trips delivered in 13.4 steps (random: 7%) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Reinforcement%20Learning/Model-Free/Q-Learning/Taxi_Q_Learning.ipynb) |
| [CartPole Agent](Reinforcement%20Learning/Model-Free/Policy%20Optimization) | REINFORCE (Policy Gradient) | Deep reinforcement learning | Solved in 515 episodes; balances **500/500** steps | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Reinforcement%20Learning/Model-Free/Policy%20Optimization/CartPole_REINFORCE.ipynb) |
| [FrozenLake Agent](Reinforcement%20Learning/Model-Based/Dyna-Q) | Dyna-Q | Model-based reinforcement learning | Reaches 50% success with roughly **2-3× fewer** real steps than Q-learning (single run) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Reinforcement%20Learning/Model-Based/Dyna-Q/FrozenLake_Dyna_Q.ipynb) |

The Iris project also has an interactive [HTML dashboard](Supervised%20Learning/Classification/KNN/iris_knn_dashboard.html) built with Chart.js.

---

## 📊 Highlights

<table>
<tr>
<td width="50%"><img src="Supervised%20Learning/Classification/Logistic%20Regression/Visuals/Feature%20Importance.png" alt="Churn feature importance"><br><sub><b>Churn drivers:</b> short tenure and month-to-month contracts raise churn risk, long contracts lower it.</sub></td>
<td width="50%"><img src="Unsupervised%20Learning/Clustering/K-Means%20Clustering/Visuals/Final%20Customer%20Segments.png" alt="Customer segments"><br><sub><b>Customer segments:</b> K-Means finds 5 groups by income and spending score.</sub></td>
</tr>
<tr>
<td width="50%"><img src="Supervised%20Learning/Regression/Linear%20Regression/Visuals/Actual%20vs%20Predicted%20Plot.png" alt="Actual vs predicted salary"><br><sub><b>Salary model:</b> predicted vs actual salary on the test set.</sub></td>
<td width="50%"><img src="Supervised%20Learning/Classification/Naive%20Bayes/Visuals/Confusion%20Matrix.png" alt="Sentiment confusion matrix"><br><sub><b>Sentiment model:</b> confusion matrix on unseen tweets.</sub></td>
</tr>
</table>

---

## 💡 What I Learned: Catching Data Leakage

Three of these projects first reported scores that were too good to be true. Finding out why was the most valuable part of the work:

- **Churn – 100% → 80%.** The dataset contains `Churn Label`, `Churn Score` and `Churn Reason`, which are the target in another form. Removing them (plus IDs and location codes) gives a realistic model.
- **Iris – 100% → 96%.** The CSV is sorted by species, so the row `Id` gave away the answer. `K` is now chosen with cross-validation on the training set only, not on the test set.
- **Sentiment – 88.5% → 79%.** Each tweet appears ~6 times with small rewordings. A random split put copies of the same tweet in both train and test, so the split is now grouped by tweet id.

Other fixes along the way: one-hot encoding instead of label-encoding unordered categories, stratified splits, scaling inside a `Pipeline`, removing duplicate rows and a data-entry outlier, and comparing every classifier against a simple baseline.

---

## 🧠 Algorithms Roadmap

✅ All 22 algorithms completed

### 🔷 Supervised Learning

#### 📍 Classification

* ✅ Logistic Regression
* ✅ K-Nearest Neighbors (KNN)
* ✅ Naive Bayes
* ✅ Decision Tree
* ✅ Random Forest
* ✅ Support Vector Machine (SVM)

#### 📍 Regression

* ✅ Linear Regression
* ✅ Multivariate Regression
* ✅ Lasso Regression

### 🔶 Unsupervised Learning

#### 📍 Clustering

* ✅ K-Means Clustering
* ✅ DBSCAN

#### 📍 Dimensionality Reduction

* ✅ Principal Component Analysis (PCA)
* ✅ Independent Component Analysis (ICA)

#### 📍 Association

* ✅ Apriori Algorithm
* ✅ FP-Growth

#### 📍 Anomaly Detection

* ✅ Z-Score Method
* ✅ Isolation Forest

### 🔷 Semi-Supervised Learning

* ✅ Self-Training
* ✅ Co-Training

### 🔷 Reinforcement Learning

#### 📍 Model-Free

* ✅ Q-Learning
* ✅ Policy Optimization (REINFORCE)

#### 📍 Model-Based

* ✅ Model Learning Approaches (Dyna-Q)

---

## ▶️ Run Locally

```bash
git clone https://github.com/sankalpams/Machine-Learning-Algorithms.git
cd Machine-Learning-Algorithms
pip install -r requirements.txt
jupyter notebook
```

Open any notebook and run all cells. Or click a notebook's **Open in Colab** badge: in Colab the data is downloaded automatically from this repository, so nothing needs to be uploaded.

---

## 📂 Datasets Used

| Dataset | Source |
|---|---|
| Salary Data | [Kaggle](https://www.kaggle.com/datasets/rkiattisak/salaly-prediction-for-beginer) |
| IBM Telco Customer Churn | [Kaggle](https://www.kaggle.com/datasets/yeanzc/telco-customer-churn-ibm-dataset) |
| Iris | [UCI / Kaggle](https://www.kaggle.com/datasets/uciml/iris) |
| Twitter Entity Sentiment Analysis | [Kaggle](https://www.kaggle.com/datasets/jp797498e/twitter-entity-sentiment-analysis) |
| Mall Customer Segmentation | [Kaggle](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python) |
| Titanic | [OpenML #40945](https://www.openml.org/d/40945) |
| Adult / Census Income | [UCI #2](https://archive.ics.uci.edu/dataset/2/adult) |
| Breast Cancer Wisconsin (Diagnostic) | [UCI #17](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic) |
| Energy Efficiency | [UCI #242](https://archive.ics.uci.edu/dataset/242/energy+efficiency) |
| Student Performance | [UCI #320](https://archive.ics.uci.edu/dataset/320/student+performance) |
| USGS Earthquake Catalog (M4.5+, 30 days) | [USGS](https://earthquake.usgs.gov/earthquakes/feed/v1.0/csv.php) |
| Wine | [UCI #109](https://archive.ics.uci.edu/dataset/109/wine) |
| EEG Eye State | [UCI #264](https://archive.ics.uci.edu/dataset/264/eeg+eye+state) |
| Groceries | [R arules (GitHub copy)](https://github.com/stedy/Machine-Learning-with-R-datasets) |
| Online Retail (France subset) | [UCI #352](https://archive.ics.uci.edu/dataset/352/online+retail) |
| NYC Taxi Passengers | [Numenta Anomaly Benchmark](https://github.com/numenta/NAB) |
| Credit Card Fraud (sample) | [OpenML #1597](https://www.openml.org/d/1597) |
| SMS Spam Collection | [UCI #228](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) |
| Multiple Features (handwritten digits) | [UCI #72](https://archive.ics.uci.edu/dataset/72/multiple+features) |
| Taxi, CartPole, FrozenLake (RL environments; episode logs generated by the notebooks) | [Gymnasium](https://gymnasium.farama.org/) |

---

## ⚙️ Technologies Used

* Python 🐍
* NumPy
* Pandas
* Scikit-learn
* mlxtend (Apriori, FP-Growth)
* PyTorch
* Gymnasium
* Matplotlib / Seaborn
* WordCloud
* Jupyter Notebook / Google Colab

---

## 🎯 Purpose

* Strengthen Machine Learning fundamentals
* Build a strong GitHub portfolio
* Prepare for internships and job interviews
* Practice real-world problem solving

---

## 🤝 Contributing

Contributions are welcome!
Feel free to fork this repo and submit a pull request.

---

## ⭐ Support

If you find this helpful, give it a ⭐ on GitHub!
