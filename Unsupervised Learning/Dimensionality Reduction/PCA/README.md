[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Unsupervised%20Learning/Dimensionality%20Reduction/PCA/Wine_PCA.ipynb)

# 🍷 Wine Chemistry Explained with Principal Component Analysis (PCA)

## 📌 Project Overview
This project uses **Principal Component Analysis (PCA)** to compress **13 chemical measurements** of Italian wines into a few new axes (*principal components*) that capture most of the variation.

PCA is **unsupervised**: it never sees the grape cultivar. The labels are only used afterwards, to check whether the compressed view still separates the wines.

---

## 🎯 Objective
- Understand how PCA finds directions of maximum variance
- See why features must be standardised before PCA
- Decide how many components to keep (explained-variance / scree plot)
- Interpret components through their loadings
- Measure how much information is lost by compressing the data

---

## 📊 Dataset Information

**Source:** [Wine – UCI #109](https://archive.ics.uci.edu/dataset/109/wine) · 178 wines · 3 cultivars (59 / 71 / 48)

| Features (13) |
|---|
| alcohol, malic_acid, ash, alcalinity_of_ash, magnesium, total_phenols, flavanoids, nonflavanoid_phenols, proanthocyanins, color_intensity, hue, od280_od315, proline |

`cultivar` (1, 2, 3) is used only to colour the plots and for the final accuracy check.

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

1. Data Loading & Correlation Analysis
2. Standardisation (`StandardScaler`)
3. PCA & Explained-Variance (Scree) Plot
4. 2-D Projection of the Wines
5. Loadings Heatmap: What Each Component Means
6. Accuracy Check: Logistic Regression on 1, 2, 3 Components vs All 13

---

## 📉 Results

| Components kept | Variance explained | CV accuracy (logistic regression) |
|---|---|---|
| 1 | 36.2% | 84.8% |
| **2** | **55.4%** | **95.5%** |
| 3 | 66.5% | 96.6% |
| All 13 measurements | 100% | 98.3% |

90% of the variance needs 8 components.

---

## 📷 Visualizations

### 🍇 Wines on the First Two Principal Components
<img src="Visuals/PCA%20Scatter.png" width="550">

### 📊 Explained Variance (Scree Plot)
<img src="Visuals/Explained%20Variance.png" width="550">

### 🔥 Loadings Heatmap
<img src="Visuals/Loadings%20Heatmap.png" width="400">

---

## 💡 Key Insights
- **PC1 is a "phenols" axis** (flavanoids, total phenols, OD280/OD315, proanthocyanins), and **PC2 is an "intensity" axis** (colour intensity, alcohol, proline)
- Although PCA never saw the labels, the 2-D view shows the three cultivars as **three distinct groups** with only a little overlap
- Compressing 13 measurements into 2 components costs only about **3 points of accuracy** (98.3% → 95.5%)
- Without scaling, `proline` (values in the thousands) would dominate the first component purely because of its units

---

## 📚 Key Concepts Learned
- Principal Component Analysis
- Explained Variance & Scree Plots
- Loadings and Component Interpretation
- Feature Standardisation
- Dimensionality Reduction vs Information Loss
- Unsupervised Learning
