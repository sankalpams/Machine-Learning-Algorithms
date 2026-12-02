[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Supervised%20Learning/Classification/SVM/Breast_Cancer_Diagnosis_SVM.ipynb)

# 🩺 Breast Cancer Diagnosis using a Support Vector Machine (SVM)

## 📌 Project Overview
This project uses a **Support Vector Machine (SVM)** to classify breast tumours as **malignant** (cancerous) or **benign** from measurements of cell nuclei in a biopsy image.

An SVM finds the boundary that separates two classes with the **widest possible margin**. With the RBF *kernel*, that boundary can bend to fit more complex patterns.

---

## 🎯 Objective
- Understand margins, support vectors and kernels
- Show why feature scaling is essential for SVMs
- Compare linear and RBF kernels and tune `C` and `gamma` with cross-validation
- Focus on **malignant recall**: in medicine, missing a cancer is the costliest mistake
- Visualise the decision boundary

---

## 📊 Dataset Information

**Source:** [Breast Cancer Wisconsin (Diagnostic) – UCI #17](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic) · 569 tumours · 212 malignant, 357 benign

Each tumour has **30 features**: the *mean*, *standard error* and *worst* value of 10 cell-nucleus properties.

| Property | Description |
|---|---|
| radius, perimeter, area | Size of the nucleus |
| texture | Variation in grey levels |
| smoothness | Local variation in radius length |
| compactness, concavity, concave_points | Shape irregularity |
| symmetry, fractal_dimension | Shape complexity |
| diagnosis | Target: M = malignant, B = benign |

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
2. Stratified Train-Test Split & Baseline
3. Scaling Experiment (with vs without `StandardScaler`)
4. Grid Search over Kernel, C and gamma (5-fold CV, F1 score)
5. Evaluation: Recall, Precision, ROC AUC, Confusion Matrix
6. Decision Boundary Visualisation (2-D PCA view)

---

## 📉 Model Performance

| Metric | Score |
|---|---|
| Baseline accuracy (always benign) | 63.2% |
| Best model | RBF kernel, C = 10, gamma = scale |
| **Test accuracy** | **97.4%** |
| **Malignant recall** | **92.9%** (39 of 42 cancers caught) |
| Malignant precision | 100% (no false alarms) |
| ROC AUC | 0.993 |

| Scaling experiment | CV accuracy |
|---|---|
| RBF SVM without scaling | 91.6% |
| RBF SVM with scaling | 97.4% |

---

## 📷 Visualizations

### 🗺️ Decision Boundary and Margins (2-D PCA view)
<img src="Visuals/Decision%20Boundary.png" width="550">

### 🔥 Confusion Matrix
<img src="Visuals/Confusion%20Matrix.png" width="400">

### 📈 ROC Curve
<img src="Visuals/ROC%20Curve.png" width="400">

### 📦 Key Measurements by Diagnosis
<img src="Visuals/Feature%20Distributions.png" width="800">

### 🔍 Hyperparameter Search
<img src="Visuals/Hyperparameter%20Search.png" width="550">

---

## 💡 Key Insights
- **Scaling is essential** for SVMs: it lifts cross-validated accuracy from 91.6% to 97.4%
- Malignant tumours are larger and more irregular: `concave_points_worst` and `area_worst` separate the classes clearly
- The test score matches cross-validation, so the result is stable rather than a lucky split
- 3 of 42 cancers were still missed. A real screening tool would lower the decision threshold to catch more, accepting some false alarms

---

## 📚 Key Concepts Learned
- Support Vector Machines, Margins & Support Vectors
- Linear vs RBF Kernels
- Hyperparameters C and gamma
- Feature Scaling
- Recall vs Precision in Medical Diagnosis
- Grid Search with Cross-Validation
