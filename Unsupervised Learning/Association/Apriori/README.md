[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Unsupervised%20Learning/Association/Apriori/Grocery_Basket_Apriori.ipynb)

# 🛒 Grocery Basket Analysis using the Apriori Algorithm

## 📌 Project Overview
This project uses the **Apriori algorithm** to discover which grocery products are bought **together**, a technique called **market basket analysis**. It powers shelf layouts, bundle offers and "customers also bought" suggestions.

Apriori is efficient because of one simple rule: *if an itemset is rare, every larger set containing it is rare too*, so most combinations never need to be counted.

---

## 🎯 Objective
- Understand frequent itemsets and association rules
- Learn the three key measures: **support, confidence and lift**
- Mine rules from 9,835 real shopping baskets with Apriori
- Understand why confidence alone is misleading for popular items

---

## 📊 Dataset Information

**Source:** [Groceries](https://github.com/stedy/Machine-Learning-with-R-datasets) (originally from the R package `arules`): **9,835 baskets** from one month at a grocery outlet · 169 product categories · 4.4 items per basket on average

Each line of `groceries.csv` is one basket, e.g. `citrus fruit, semi-finished bread, margarine, ready soups`.

---

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- mlxtend (Apriori, association rules)
- Google Colab

---

## 📈 Project Workflow

1. Load Baskets (variable length, read line by line)
2. Explore the Most Common Products
3. One-Hot Encode Baskets (`TransactionEncoder`)
4. Apriori: Frequent Itemsets with Support ≥ 1%
5. Association Rules with Lift ≥ 1.2
6. Visualise Rules & Inspect the "Whole Milk" Effect

---

## 📉 Results

| Metric | Value |
|---|---|
| Frequent itemsets (support ≥ 1%) | **333** (88 singles, 213 pairs, 32 triples) |
| Association rules (lift ≥ 1.2) | **532** |

**Top rules by lift**

| If a basket contains… | …it is more likely to contain | Confidence | Lift |
|---|---|---|---|
| curd | whole milk + yogurt | 18.9% | **3.37** |
| citrus fruit + other vegetables | root vegetables | 35.9% | 3.30 |
| other vegetables + yogurt | whipped/sour cream | 23.4% | 3.27 |
| other vegetables + tropical fruit | root vegetables | 34.3% | 3.15 |
| beef | root vegetables | 33.1% | 3.04 |

---

## 📷 Visualizations

### 🏆 Top 10 Rules by Lift
<img src="Visuals/Top%20Rules.png" width="650">

### 🎯 Support vs Confidence (colour = lift)
<img src="Visuals/Rules%20Scatter.png" width="550">

### 🥛 Most Common Products
<img src="Visuals/Top%20Products.png" width="500">

---

## 💡 Key Insights
- Strong rules form **shopping missions**: a **dairy** mission (curd, milk, yogurt, cream) and a **fresh-produce / cooking** mission (fruit, vegetables, beef)
- **Lift matters more than confidence**: whole milk is in 25.6% of baskets, so rules predicting it look confident (43% on average) but have a modest lift (1.68)
- Most rules cover only 1-2% of baskets: useful for targeted offers rather than store-wide layout

---

## 📚 Key Concepts Learned
- Market Basket Analysis
- Frequent Itemsets & the Apriori Principle
- Support, Confidence and Lift
- Association Rules
- One-Hot Encoding of Transactions
