[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Unsupervised%20Learning/Association/FP-Growth/Online_Retail_FP_Growth.ipynb)

# 🎁 Online Retail Product Rules using FP-Growth

## 📌 Project Overview
This project uses **FP-Growth** (Frequent Pattern Growth) to find which products customers of an online gift shop buy **together**, from real invoices.

FP-Growth finds the **same frequent itemsets as Apriori**, but works differently. It compresses all baskets into a tree (the **FP-tree**) in two passes over the data, then reads frequent patterns directly from the tree, without generating and counting candidate itemsets over and over.

---

## 🎯 Objective
- Understand how FP-Growth and the FP-tree work
- Mine association rules from real e-commerce invoices
- Show that FP-Growth and Apriori give identical results
- Compare their speed as the problem grows

---

## 📊 Dataset Information

**Source:** [Online Retail – UCI #352](https://archive.ics.uci.edu/dataset/352/online+retail): a UK online gift retailer, Dec 2010 – Dec 2011

Subset used: **orders from France** · 387 invoices · 87 customers · 1,562 products · cancelled invoices and the postage line removed

| Column | Description |
|---|---|
| InvoiceNo | Invoice number (one basket) |
| StockCode, Description | Product code and name |
| Quantity, UnitPrice | Units and price |
| InvoiceDate, CustomerID | When and who |

---

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- mlxtend (FP-Growth, Apriori, association rules)
- Google Colab

---

## 📈 Project Workflow

1. Load & Explore Invoices
2. Build the Basket Matrix (invoice × product)
3. FP-Growth: Frequent Itemsets with Support ≥ 5%
4. Compare with Apriori: Same Itemsets? How Fast?
5. Timing Across Minimum-Support Levels
6. Association Rules with Lift ≥ 1.5

---

## 📉 Results

| Metric | Value |
|---|---|
| Frequent itemsets (support ≥ 5%) | **113** |
| Rules (lift ≥ 1.5) | **86** (15 with confidence ≥ 80%) |
| FP-Growth and Apriori give the same itemsets | ✅ Yes |

**Top rules**

| If a customer buys… | …they also buy | Confidence | Lift |
|---|---|---|---|
| Pack of 6 skull paper plates | Pack of 6 skull paper cups | 91% | **14.1** |
| Children's cutlery Spaceboy | Children's cutlery Dolly Girl | 93% | 12.8 |
| Alarm clock Bakelike green + pink | Alarm clock Bakelike red | 86% | 9.0 |
| Red Retrospot napkins + red spotty cups | Red spotty paper plates | 97% | 7.5 |

**Speed (example run; exact times vary by machine)**

| Min. support | Itemsets | FP-Growth | Apriori |
|---|---|---|---|
| 10% | 29 | 0.018 s | 0.014 s |
| 3% | 487 | 0.054 s | 0.054 s |
| 1.5% | 4,014 | **0.164 s** | 0.280 s |

---

## 📷 Visualizations

### 🏆 Top Product Rules by Lift
<img src="Visuals/Top%20Rules.png" width="700">

### ⏱️ Run Time: FP-Growth vs Apriori
<img src="Visuals/Timing%20Comparison.png" width="550">

### 📦 Most Common Products
<img src="Visuals/Top%20Products.png" width="550">

---

## 💡 Key Insights
- Gift shoppers buy **matching sets** (plates with cups, one cutlery set per child, alarm clocks in several colours), so rules here are far stronger than in groceries (lift up to 14)
- FP-Growth and Apriori always find **exactly the same itemsets**; only the method and speed differ
- On a small dataset with few patterns, Apriori is actually slightly faster. FP-Growth pulls ahead as the number of patterns grows, which is why it is preferred for large retail data

---

## 📚 Key Concepts Learned
- FP-Growth & the FP-Tree
- FP-Growth vs Apriori
- Support, Confidence and Lift
- Basket Matrix from Transaction Data
- Algorithm Scaling & Benchmarking
