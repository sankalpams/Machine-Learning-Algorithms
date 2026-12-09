[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Unsupervised%20Learning/Dimensionality%20Reduction/ICA/EEG_Artifact_Removal_ICA.ipynb)

# 🧠 EEG Eye-Artifact Removal using Independent Component Analysis (ICA)

## 📌 Project Overview
This project uses **Independent Component Analysis (ICA)** to clean a real **EEG (brain-signal) recording**.

Every EEG electrode records a **mixture** of brain activity and electrical signals from the **eyes**, which are far stronger and swamp the electrodes near the forehead. ICA un-mixes the recording into **independent sources**, so the eye sources can be switched off and the EEG rebuilt without them. This is a standard step in neuroscience.

---

## 🎯 Objective
- Understand how ICA separates mixed signals into independent sources (the "cocktail-party problem")
- Identify which components are eye artifacts
- Remove them and rebuild a cleaner EEG
- Measure both **artifact removed** and **brain signal kept**
- Show why PCA is not the right tool for this job

---

## 📊 Dataset Information

**Source:** [EEG Eye State – UCI #264](https://archive.ics.uci.edu/dataset/264/eeg+eye+state) · one continuous 117-second recording · 128 samples per second

| Column | Description |
|---|---|
| AF3, F7, F3, FC5, T7, P7, O1, O2, P8, T8, FC6, F4, F8, AF4 | 14 EEG electrodes (µV). AF3/AF4/F7/F8 sit nearest the eyes; O1/O2 at the back of the head |
| eyeDetection | Eyes open (0) or closed (1), labelled from video |

> 4 hardware-glitch samples (values up to 700,000 µV) are removed before ICA.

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

1. Data Loading & Glitch Removal
2. Standardise the 14 Channels
3. Mark the 23 Moments the Eyes Open or Close (±0.5 s)
4. FastICA: 14 Independent Components
5. Find Eye Components (much louder around eye events)
6. Remove Them & Rebuild the EEG
7. Compare with PCA on the Same Task

---

## 📉 Results

| Method | Eye artifact at frontal electrodes (1.0 = none) | Back-of-head signal kept |
|---|---|---|
| Raw EEG | 2.74× | 100% |
| **ICA (remove 2 eye components)** | **0.93×** | **97.3%** |
| PCA (remove 2 components) | 1.49× | 85.8% |

Eye components found: **IC8** (3.5× louder at eye events) and **IC10** (2.9×).

> Note: the eye components were *picked* with the same measure (loudness around eye events) that scores the cleaning, so part of the drop to 0.93× is built in. A value below 1.0 also suggests a little brain activity was removed along with the artifact. The back-of-head check (97.3% kept) is the independent part of the evaluation.

---

## 📷 Visualizations

### 🧹 EEG Before and After ICA Cleaning
<img src="Visuals/Before%20After%20Cleaning.png" width="800">

### ⚖️ ICA vs PCA
<img src="Visuals/ICA%20vs%20PCA.png" width="700">

### 👁️ The Eye Component
<img src="Visuals/Eye%20Component.png" width="800">

### 📈 Raw EEG
<img src="Visuals/Raw%20EEG.png" width="800">

---

## 💡 Key Insights
- ICA isolates the eye artifact into **two components** (eye artifacts often split, e.g. blinks vs sideways movements)
- Removing them wipes out the frontal artifact while leaving the back-of-head signal **97% intact**
- **PCA can't do this cleanly**: its components capture the most variance, so they mix eye and brain activity. Removing them leaves more artifact *and* damages more brain signal
- The obvious test, correlating with the open/closed label, finds nothing (r = 0.03). The label is a slow *state*; the artifact comes from the eye *movements* when it changes

---

## 📚 Key Concepts Learned
- Independent Component Analysis (FastICA)
- Blind Source Separation / the Cocktail-Party Problem
- ICA vs PCA
- EEG Artifact Removal
- Event-Locked Analysis
- Designing the Right Evaluation Metric
