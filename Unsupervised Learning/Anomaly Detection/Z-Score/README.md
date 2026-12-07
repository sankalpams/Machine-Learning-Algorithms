[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Unsupervised%20Learning/Anomaly%20Detection/Z-Score/NYC_Taxi_Anomalies_Z_Score.ipynb)

# 🚕 NYC Taxi Demand Anomalies using the Z-Score Method

## 📌 Project Overview
This project uses the **z-score method** to find moments when New York taxi demand was **unusual**.

The z-score measures how many standard deviations a value is from the average: **z = (value − mean) / std**, and |z| > 3 is a common anomaly rule.

The project shows that the formula is the easy part. What matters is **which "normal" you compare against**. Taxi demand has a strong daily and weekly rhythm, and plain z-scores are blind to it.

---

## 🎯 Objective
- Understand the z-score anomaly rule
- Compare three versions: global, rolling and **seasonal** z-scores
- Check the results against 5 labelled real-world events
- Investigate every flagged day instead of trusting the labels blindly

---

## 📊 Dataset Information

**Source:** [NYC taxi passengers – Numenta Anomaly Benchmark (NAB)](https://github.com/numenta/NAB/blob/master/data/realKnownCause/nyc_taxi.csv): total passengers every **30 minutes**, July 2014 – January 2015 · 10,320 values

**Known events (NAB labels):** NYC Marathon (2 Nov), Thanksgiving (27 Nov), Christmas (25 Dec), New Year's Day (1 Jan), blizzard (26-27 Jan 2015)

---

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

---

## 📈 Project Workflow

1. Load & Explore the Time Series (daily and weekly rhythm)
2. Method 1: Global Z-Score
3. Method 2: Rolling 24-hour Z-Score
4. Method 3: Seasonal Z-Score (vs typical value for the same weekday and half-hour)
5. Check Against the 5 Known Events
6. Investigate Every Other Flagged Day

---

## 📉 Results

| Method | Points flagged | Real events detected |
|---|---|---|
| Global z-score | 1 | 0 / 5 (its one flag is the clock-change spike) |
| Rolling z-score (previous 24 h) | 1 | 1 / 5 (blizzard) |
| **Seasonal z-score** | **245** | **4 / 5** (Thanksgiving, Christmas, New Year's Day, blizzard) |

The 5th label, the NYC Marathon, is **not really detected**: the only flags that day are at 1 a.m., the hour that happened twice when daylight saving time ended.

**Largest anomalies:** New Year's Day 01:30 (z = **+9.3**, a post-midnight surge), the blizzard (z = −7.7, the deepest drop) and Christmas morning (z = −7.0).

The seasonal method also flags **15 other days**, all **on or right next to public holidays**: July 4th weekend, Labor Day, the Thanksgiving weekend, the Christmas – New Year week and Martin Luther King Jr. Day.

---

## 📷 Visualizations

### 🔴 Seasonal Z-Score Anomalies vs Known Events
<img src="Visuals/Seasonal%20Anomalies.png" width="800">

### 📊 Real Events Detected by Each Method
<img src="Visuals/Method%20Comparison.png" width="450">

### 🚖 Taxi Demand: Full Period and One Normal Week
<img src="Visuals/Taxi%20Demand.png" width="800">

---

## 💡 Key Insights
- **Plain z-scores fail on seasonal data:** the huge normal swing between night and rush hour inflates the standard deviation, so real anomalies never reach |z| > 3
- Comparing each value with **what is normal for that time slot** turns the same formula into a detector that finds 4 of the 5 labelled events
- Most holidays show demand far **below** normal (the blizzard is the deepest drop), while New Year's Day brings the biggest **surge**, just after midnight
- **Check why a point is flagged:** the "NYC Marathon" hit is really a 1 a.m. spike from the **end of daylight saving time** (that hour happened twice), not the race
- Caveat: the "typical" values and z-score scaling are computed from the whole 7-month period, including the anomalies themselves (the median limits the effect). A live detector should only use past data

---

## 📚 Key Concepts Learned
- Z-Score Anomaly Detection
- Seasonality in Time Series
- Global vs Rolling vs Seasonal Baselines
- Evaluating Unsupervised Detectors with Labelled Events
- Investigating Anomalies (holidays, clock changes)
