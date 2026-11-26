[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Supervised%20Learning/Classification/Naive%20Bayes/Naive_bayes_sentiment_analysis.ipynb)

# 🐦 Twitter Sentiment Analysis using Naive Bayes

A professional Natural Language Processing (NLP) project that performs Twitter sentiment classification using the Naive Bayes algorithm.

This project uses:
- Text preprocessing
- NLP feature extraction
- CountVectorizer
- Multinomial Naive Bayes
- Data visualization
- Model evaluation metrics

The goal is to classify tweets as:
- Positive
- Negative

---

# 📌 Project Overview

This project demonstrates how Machine Learning and Natural Language Processing (NLP) can be used to analyze sentiment from Twitter data.

The model was trained using:
- Twitter sentiment dataset
- Binary sentiment labels
- Multinomial Naive Bayes classifier

The project also includes professional visualizations to analyze:
- Sentiment distribution
- Model performance
- Word frequency
- Classification accuracy
- Tweet sentiment patterns

---

# 🚀 Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- WordCloud

---


# 🧠 Machine Learning Workflow

```text
Dataset Loading
      ↓
Data Cleaning
      ↓
Text Preprocessing
      ↓
Feature Extraction (CountVectorizer)
      ↓
Train/Test Split (grouped by tweet id)
      ↓
Multinomial Naive Bayes Training
      ↓
Prediction
      ↓
Model Evaluation
      ↓
Visualization & Insights
```

---

# 🤖 Model Used

## Multinomial Naive Bayes

The project uses the Multinomial Naive Bayes algorithm, which is commonly used for:
- Sentiment Analysis
- Spam Detection
- Text Classification
- NLP Applications

---

# 📈 Model Performance

| Metric | Score |
|---|---|
| Accuracy | 78.6% |
| Precision | 80.0% |
| Recall | 74.9% |
| F1 Score | 77.4% |

> **Honest evaluation:** the dataset contains ~6 slightly reworded copies of every tweet. A random split puts copies of the same tweet in both train and test, which inflated accuracy to 88.5%. The split is now grouped by tweet id, so the model is tested only on tweets it has never seen.

---
# 📸 Visualizations

## 📌 Sentiment Distribution
<img src = "Visuals/Sentiment%20Distribution.png" height = "350">

## 📌 Confusion Matrix
<img src = "Visuals/Confusion%20Matrix.png" height = "350">

## 📌 Model Performance Metrics
<img src = "Visuals/Model%20Performance%20Metrics.png" height = "350">

## 📌 Positive Word Cloud
<img src = "Visuals/Positive%20WordCloud.png" height = "350">

## 📌 Negative Word Cloud
<img src = "Visuals/Negative%20WordCloud.png" height = "350">


# 📊 Key Insights

- Positive and negative tweets are nearly balanced
- Multinomial Naive Bayes performs effectively for sentiment classification
- Frequently occurring words strongly influence sentiment prediction
- Splitting near-duplicate data correctly matters more than any model tweak: it changed accuracy by 10 points
- The model is slightly better at spotting negative tweets (recall 0.82) than positive ones (0.75)
