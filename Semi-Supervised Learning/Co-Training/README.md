[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Semi-Supervised%20Learning/Co-Training/Handwritten_Digits_Co_Training.ipynb)

# ✍️ Handwritten Digit Recognition using Co-Training (Semi-Supervised Learning)

## 📌 Project Overview
**Co-training** is a semi-supervised method for data that can be described in **two different ways** (*views*). Two models are trained, one per view, and each round **each model labels the unlabelled examples it is most sure about for both of them**. The idea is that one view can teach the other what it couldn't learn alone.

This project implements co-training from scratch (scikit-learn has no built-in version) on handwritten digits with only a few labels. It tests what happens when one of the two views is weak.

---

## 🎯 Objective
- Understand multi-view learning and the co-training algorithm (Blum & Mitchell, 1998)
- Implement co-training with class-balanced pseudo-labelling
- Compare it with supervised baselines and with self-training
- Test co-training's key assumption: **each view must be good enough on its own**

---

## 📊 Dataset Information

**Source:** [Multiple Features – UCI #72](https://archive.ics.uci.edu/dataset/72/multiple+features) · 2,000 handwritten digits (200 per digit, 0-9) from Dutch utility maps

| View | Features | Describes |
|---|---|---|
| **View 1: Fourier** | 76 (`fou_*`) | Shape of the digit's outline |
| **View 2: Pixels** | 240 (`pix_*`) | Darkness of 2×3-pixel blocks of the image |
| digit | label | 0-9 |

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

1. Load the Two Views & Visualise Digits
2. Hold Out a Test Set; Keep 2%, 5% or 10% of Training Labels (5 random draws each)
3. Implement Co-Training (20 rounds, 1 pseudo-label per class per model per round)
4. Compare: Each View Alone, Both Views Combined, Self-Training, Co-Training
5. Track Accuracy Round by Round

---

## 📉 Results

Test accuracy, mean of 5 random label draws:

| Method | 2% labels (32) | 5% labels (80) | 10% labels (160) |
|---|---|---|---|
| View 1 only (Fourier) | 55.6% | 65.6% | 68.7% |
| View 2 only (pixels) | 80.9% | 88.4% | 92.6% |
| Both views combined | 84.8% | 91.4% | 93.6% |
| Co-training | 80.6% | 84.2% | 87.2% |
| **Self-training (both views)** | **91.9%** | **95.5%** | **96.0%** |

| After co-training | 2% | 5% | 10% |
|---|---|---|---|
| View 1 model (weak) | **55.6% → 68.6%** | 65.6% → 73.2% | 68.7% → 72.7% |
| View 2 model (strong) | 80.9% → 79.4% | 88.4% → 83.5% | 92.6% → 86.8% |
| Pseudo-label accuracy | 90.9% | 92.7% | 93.4% |

---

## 📷 Visualizations

### 📈 Co-Training Helps the Weak View, but Can Hurt the Strong One
<img src="Visuals/Per%20View%20Gains.png" width="750">

### 📊 All Methods Compared
<img src="Visuals/Method%20Comparison.png" width="650">

### 🔁 Accuracy Round by Round
<img src="Visuals/Accuracy%20per%20Round.png" width="550">

### 🔢 Sample Digits (pixel view)
<img src="Visuals/Digit%20Samples.png" width="700">

---

## 💡 Key Insights
- Co-training **lifts the weak view** substantially (+13 points at 2% labels): the pixel model teaches the outline model
- But the weak view's confident mistakes (~7% of pseudo-labels) **pull the strong view down**, so the combined result ends up *below* simply joining the two views
- Round by round, accuracy starts at 92.5% and **falls** as pseudo-labels pile up
- Co-training's assumption that **each view is good enough on its own** matters: here one view isn't
- When views can be joined into one table, **self-training is stronger and simpler**: 91.9% with only 32 labelled digits

---

## 📚 Key Concepts Learned
- Semi-Supervised Learning
- Multi-View Learning & Co-Training
- Pseudo-Labelling & Class-Balanced Selection
- Algorithm Assumptions and When They Break
- Self-Training vs Co-Training
- Implementing an Algorithm from Scratch
