[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Supervised%20Learning/Regression/Multivariate%20Regression/Building_Energy_Multivariate_Regression.ipynb)

# 🏢 Building Energy Prediction using Multivariate Regression

## 📌 Project Overview
This project uses **multivariate (multi-output) regression** to predict **two targets at once**, the **heating load** and the **cooling load** of a building, from 8 features describing its shape.

It compares a multi-output **Linear Regression** with a multi-output **Random Forest**. It also shows how a random train/test split can make a model look far better than it really is.

---

## 🎯 Objective
- Understand multi-output regression (one model, several targets)
- Show that multi-output linear regression gives the same coefficients as separate models
- Detect perfectly redundant features (collinearity)
- Compare linear and tree-based models
- Evaluate honestly on **building shapes the model has never seen**

---

## 📊 Dataset Information

**Source:** [Energy Efficiency – UCI #242](https://archive.ics.uci.edu/dataset/242/energy+efficiency) · 768 simulated buildings (12 shapes × 4 orientations × 16 glazing set-ups)

| Feature | Description |
|---|---|
| relative_compactness | How compact the shape is |
| surface_area, wall_area, roof_area | Areas in m² |
| overall_height | 3.5 m or 7 m |
| orientation | North / East / South / West |
| glazing_area | Window area as a share of floor area (0–40%) |
| glazing_area_distribution | Where the windows are placed |
| **heating_load** | Target 1: heating energy (kWh/m²) |
| **cooling_load** | Target 2: cooling energy (kWh/m²) |

> `surface_area` is exactly `wall_area + 2 × roof_area`, so it is dropped.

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
2. Collinearity Check (redundant `surface_area`)
3. Train-Test Split & Mean Baseline
4. Multi-Output Linear Regression vs Separate Models
5. Multi-Output Random Forest, 5-fold Cross-Validation
6. Per-Target Evaluation
7. Honest Test: GroupKFold on Unseen Building Shapes

---

## 📉 Model Performance

**Random train/test split**

| Model | Heating R² | Cooling R² | Heating MAE | Cooling MAE |
|---|---|---|---|---|
| Baseline (mean) | – | – | 9.27 | 8.74 |
| Linear Regression | 0.912 | 0.893 | 2.18 | 2.20 |
| Random Forest | **0.998** | **0.961** | 0.35 | 1.16 |

**Unseen building shapes (GroupKFold)**

| Model | Heating R² | Cooling R² |
|---|---|---|
| **Linear Regression** | **0.739** | **0.678** |
| Random Forest | 0.628 | 0.512 |

> The near-perfect random-split score comes from **near-twin buildings** (same shape, different orientation) appearing in both train and test sets. On genuinely new shapes, the simpler linear model generalises better.

---

## 📷 Visualizations

### ⚖️ Random Split vs Unseen Building Shapes
<img src="Visuals/Random%20vs%20Unseen%20Shapes.png" width="750">

### 🎯 Actual vs Predicted (both targets)
<img src="Visuals/Actual%20vs%20Predicted.png" width="750">

### ⭐ Feature Importance per Target
<img src="Visuals/Feature%20Importance.png" width="500">

### 🌡️ Heating vs Cooling Load
<img src="Visuals/Heating%20vs%20Cooling%20Load.png" width="450">

---

## 💡 Key Insights
- **Compactness, roof area and height** drive both loads. Orientation has almost no effect
- Heating and cooling loads are strongly correlated, which makes them a natural pair for one multi-output model
- A random split answers *"how well do we fill gaps between known designs?"*, not *"how well do we predict new designs?"*
- With only 12 distinct shapes, flexible models like Random Forests memorise the shapes instead of learning how shape drives energy use

---

## 📚 Key Concepts Learned
- Multivariate / Multi-Output Regression
- Collinearity & Redundant Features
- Linear Regression vs Random Forest Regression
- K-Fold vs Group K-Fold Cross-Validation
- Data Leakage through Near-Duplicate Samples
- R² and MAE
