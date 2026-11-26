[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Supervised%20Learning/Classification/KNN/Iris_Flower_Classification_KNN.ipynb)

# 🌸 Iris Flower Classification using K-Nearest Neighbors (KNN)

## 📌 Project Overview
This project implements the K-Nearest Neighbors (KNN) algorithm, a supervised machine learning technique used for classification problems.

The model analyzes the Iris flower dataset and classifies flowers into different species based on their sepal and petal measurements.

---

## 🎯 Objective
The main objective of this project is to:
- Understand supervised learning
- Implement the K-Nearest Neighbors algorithm
- Perform feature scaling
- Visualize data distributions
- Evaluate classification performance

---

## 📊 Dataset Information
Dataset used:

## 🌐 Iris Flower Dataset

### Dataset Features

| Feature | Description |
|---|---|
| SepalLengthCm | Sepal length in centimeters |
| SepalWidthCm | Sepal width in centimeters |
| PetalLengthCm | Petal length in centimeters |
| PetalWidthCm | Petal width in centimeters |
| Species | Iris flower species |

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

## 1️⃣ Data Loading
Loaded the dataset using Pandas.

## 2️⃣ Data Exploration
Analyzed dataset structure, statistics, and class distribution.

## 3️⃣ Data Visualization
Created visualizations to understand relationships between features.

## 4️⃣ Feature Scaling
Used `StandardScaler` to normalize feature values.

## 5️⃣ Model Training
Trained a K-Nearest Neighbors classifier using Scikit-learn.

## 6️⃣ Prediction
Predicted flower species using test data.

## 7️⃣ Model Evaluation
Evaluated model performance using:
- Accuracy Score
- Classification Report
- Confusion Matrix

---

## 📉 Model Performance

| Metric | Score |
|---|---|
| 5-fold cross-validated accuracy | **96.0% ± 2.5%** |
| Test accuracy (30 flowers) | 93.3% |
| Macro precision / recall / F1 | 0.94 / 0.93 / 0.93 |
| Best K (chosen by cross-validation on the training set) | 5 |

> **Data leakage fixed:** an earlier version reported 100% accuracy because the row `Id` column was used as a feature. The CSV is sorted by species (Id 1–50 = setosa, 51–100 = versicolor, 101–150 = virginica), so the Id gave away the answer. Dropping it gives the honest score above.

---

## 📷 Visualizations

### 🌺 Pairplot Visualization
<img src = "Visuals/Pairplot.png" height = "400" width = "550">

### 🔥 Confusion Matrix
<img src = "Visuals/Confusion%20Matrix.png" height = "400" width = "550">

### 📊 K Value vs Accuracy
<img src = "Visuals/K%20Value%20vs%20Accuracy.png" height = "400" width = "550">

---

## 🎯 Results
- Setosa is always classified correctly. Its small petals set it far apart from the other two species.
- Both test-set mistakes are *virginica* predicted as *versicolor*, the two species whose petal sizes overlap.
- Petal length and petal width carry most of the information: using petal width alone already reaches 96% accuracy.

An interactive dashboard of these results is in [`iris_knn_dashboard.html`](iris_knn_dashboard.html).

---

## 📚 Key Concepts Learned
- Supervised Learning
- Classification
- K-Nearest Neighbors Algorithm
- Feature Scaling
- Model Evaluation
- Cross-Validation & Data Leakage
- Data Visualization
