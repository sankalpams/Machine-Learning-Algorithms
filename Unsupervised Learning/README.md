# 🔶 Unsupervised Learning

Projects where the model learns **without labels**: it finds groups, compressed representations, co-occurring items or unusual cases on its own. Labels, where they exist, are only used afterwards to check the results.

## 📂 Projects

| Project | Algorithm | Key result |
|---|---|---|
| [Mall Customer Segmentation](Clustering/K-Means%20Clustering) | K-Means | 5 named customer segments |
| [Earthquake Zone Detection](Clustering/DBSCAN%20Algorithm) | DBSCAN | **22** seismic zones + noise; follows the Ring of Fire |
| [Wine Chemistry](Dimensionality%20Reduction/PCA) | PCA | 13 → 2 components keeps **95.5%** classification accuracy (vs 98.3%) |
| [EEG Eye-Artifact Removal](Dimensionality%20Reduction/ICA) | ICA | Eye artifact **2.74× → 0.93×**, 97% of distant brain signal kept |
| [Grocery Basket Analysis](Association/Apriori) | Apriori | 532 rules; curd → milk + yogurt (lift **3.4**) |
| [Online Retail Product Rules](Association/FP-Growth) | FP-Growth | Same itemsets as Apriori; rules up to lift **14** |
| [NYC Taxi Demand Anomalies](Anomaly%20Detection/Z-Score) | Z-Score | Seasonal z-score finds **4/5** real events (plain z-score: 0/5) |
| [Credit Card Fraud Detection](Anomaly%20Detection/Isolation%20Forest) | Isolation Forest | PR-AUC **0.51** vs 0.011 random; top 1% catches 49% of fraud |
