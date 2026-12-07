[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Unsupervised%20Learning/Clustering/DBSCAN%20Algorithm/Earthquake_Zones_DBSCAN.ipynb)

# 🌍 Earthquake Zone Detection using DBSCAN

## 📌 Project Overview
This project uses **DBSCAN** (Density-Based Spatial Clustering of Applications with Noise) to find **earthquake zones** from one month of real seismic data.

Earthquakes cluster along plate boundaries in long, curved belts, with isolated quakes in between. DBSCAN is a natural fit, because it:
- finds clusters of **any shape**,
- picks the **number of clusters by itself**, and
- marks isolated points as **noise** instead of forcing them into a cluster.

---

## 🎯 Objective
- Understand density-based clustering (`eps`, `min_samples`, core / border / noise points)
- Cluster geographic coordinates with the **haversine** (great-circle) distance
- Choose `eps` with a k-distance plot
- Compare DBSCAN with K-Means
- Check how sensitive the result is to `eps`

---

## 📊 Dataset Information

**Source:** [USGS Earthquake Catalog](https://earthquake.usgs.gov/earthquakes/feed/v1.0/csv.php) (public domain): all **M4.5+ earthquakes worldwide**, 30-day snapshot saved on 2026-12-05 · 495 quakes

| Feature | Description |
|---|---|
| time | Date and time (UTC) |
| latitude, longitude | Location |
| depth | Depth in km |
| mag | Magnitude |
| place | Text description, e.g. "45 km SW of Ishigaki, Japan" |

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

1. Data Loading & World Map of Quakes
2. Convert Coordinates to Radians for Haversine Distance
3. k-Distance Plot to Choose `eps`
4. DBSCAN Clustering (`eps` = 300 km, `min_samples` = 5)
5. Name Each Zone from the USGS Place Descriptions
6. Comparison with K-Means
7. Sensitivity Analysis for `eps`

---

## 📉 Results

| Metric | Value |
|---|---|
| Earthquake zones found | **22** |
| Noise points | **167 (34%)** |
| Largest zones | Indonesia (44 quakes), Vanuatu (41), Tonga (37), Alaska (33) |

| eps | Clusters | Noise |
|---|---|---|
| 100 km | 17 | 72.7% |
| 200 km | 24 | 48.1% |
| **300 km** | **22** | **33.7%** |
| 500 km | 16 | 26.9% |
| 800 km | 12 | 16.0% |

---

## 📷 Visualizations

### 🗺️ DBSCAN Earthquake Zones
<img src="Visuals/DBSCAN%20Clusters.png" width="800">

### ⚖️ DBSCAN vs K-Means
<img src="Visuals/DBSCAN%20vs%20KMeans.png" width="800">

### 📈 k-Distance Plot for Choosing eps
<img src="Visuals/k-Distance%20Plot.png" width="500">

---

## 💡 Key Insights
- The zones trace the **Pacific "Ring of Fire"**: Indonesia, Vanuatu, Tonga, Alaska/Aleutians, Japan, Kamchatka and the Andes
- **Depth separates zone types:** Tonga quakes average ~270 km deep (a steeply sinking plate), while Alaska's average only ~11 km
- Haversine distance keeps zones that cross the **±180° date line** together; flat x/y distances would split them
- K-Means forces every isolated quake into a cluster and cuts long belts into round chunks. DBSCAN handles both
- The result depends strongly on `eps`, so it should be justified with a k-distance plot, not guessed

---

## 📚 Key Concepts Learned
- Density-Based Clustering (DBSCAN)
- Core, Border & Noise Points
- Haversine Distance for Geographic Data
- k-Distance Plot for Choosing eps
- DBSCAN vs K-Means
- Parameter Sensitivity
