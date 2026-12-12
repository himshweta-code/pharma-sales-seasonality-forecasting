# Pharmaceutical Sales Portfolio Analytics & Demand Forecasting (2014–2019)

An end-to-end exploratory data analysis, SQL portfolio benchmarking, and time-series forecasting project evaluating six years of retail pharmacy dispensing volume across eight Anatomical Therapeutic Chemical (ATC) therapeutic classes.

---

## Business Problem & Objective
Retail and pharmaceutical supply chains face high inventory holding costs and stockout risks driven by sharp therapeutic seasonality. This project analyzes historical dispensing records (`2014–2019`) to:
1. **Benchmark Portfolio Concentration:** Quantify volume share and baseline demand across eight core drug categories using relational SQL queries.
2. **Quantify Therapeutic Seasonality:** Build a normalized Seasonality Index (`100 = Annual Baseline`) to isolate winter respiratory/analgesic surges from summer allergy peaks.
3. **Forecast High-Volume Demand:** Train and validate a 12-month Holt-Winters Exponential Smoothing model on the portfolio's flagship category (`N02BE`) to support procurement planning.

---

## Dataset & Tech Stack
* **Source:** [Pharmaceutical Sales Data (`milanzdravkovic/pharma-sales-data`)](https://www.kaggle.com/datasets/milanzdravkovic/pharma-sales-data) via `kagglehub`
* **Granularity & Scope:** 70 monthly records (`salesmonthly.csv`) and 2,106 daily records (`salesdaily.csv`) spanning January 2014 to October 2019 across 8 ATC therapeutic classes.
* **Tools & Libraries:** Python (`pandas`, `numpy`, `matplotlib`, `seaborn`, `statsmodels`), SQLite (`sqlite3`), Jupyter Notebook.

---

## Methodology
1. **Data Ingestion & Transformation:** Automated dataset retrieval via `kagglehub`, parsed `datum` timestamps into calendar features (`Year`, `Month`, `Month_Name`), mapped ATC codes to clinical drug classes, and reshaped wide monthly records into a normalized long format (`df_long`) for relational querying.
2. **SQL Portfolio Benchmarking:** Loaded the transformed dataset into an in-memory SQLite database and executed aggregate queries (`SUM`, `AVG`, `ROUND`) to rank therapeutic classes by total volume and percentage share.
3. **Seasonality Indexing:** Normalized monthly sales against each drug class's annual average (`100 = Baseline`) to compare seasonal amplitude across categories with vastly different unit volumes.
4. **Time-Series Forecasting:** Excluded the incomplete final month (`Oct 2019`), split `N02BE` into a training set and a 12-month holdout test set, and fitted an additive-trend, additive-seasonality Holt-Winters Exponential Smoothing model (`seasonal_periods=12`).

---

## Key Analytical Findings

### 1. Portfolio Concentration (SQL Summary)
**`N02BE` (Pyrazolones & Paracetamol)** drives nearly half (**49.4%**) of total pharmacy dispensing volume, making it the primary revenue and inventory anchor:

| ATC Code | Therapeutic Class | Total Volume | Portfolio Share (%) | Avg Monthly Sales |
| :--- | :--- | :---: | :---: | :---: |
| **N02BE** | Pyrazolones / Paracetamol (Analgesics) | 62,477.9 | **49.4%** | 892.5 |
| **N05B** | Anxiolytics | 18,348.3 | **14.5%** | 262.1 |
| **R03** | Drugs for Obstructive Airway Diseases (Asthma) | 11,737.3 | **9.3%** | 167.7 |
| **M01AB** | Anti-inflammatory & Antirheumatic (Acetic Acid) | 10,499.4 | **8.3%** | 150.0 |
| **M01AE** | Anti-inflammatory & Antirheumatic (Propionic Acid) | 8,156.0 | **6.4%** | 116.5 |
| **N02BA** | Salicylic Acid & Derivatives | 8,051.5 | **6.4%** | 115.0 |
| **R06** | Antihistamines for Systemic Use | 6,066.4 | **4.8%** | 86.7 |
| **N05C** | Hypnotics & Sedatives | 1,249.0 | **1.0%** | 17.8 |

### 2. Inverse Seasonal Cycles
* **Winter Respiratory & Fever Surge (`Oct–Mar`):** `N02BE` (Analgesics/Antipyretics) and `R03` (Respiratory/Asthma) peak sharply during Q4 and Q1 cold/flu months, dropping well below baseline (`< 80` index) during summer.
* **Spring/Summer Allergy Surge (`Apr–Aug`):** `R06` (Systemic Antihistamines) exhibits an inverse demand curve, surging above baseline from April through August.
* **Year-Round Baseline Stability:** Chronic/CNS categories (`N05B` Anxiolytics) show substantially lower seasonal variance, requiring steady-state safety stock rather than seasonal ramp-ups.

### 3. 12-Month Demand Forecast (`N02BE`)
* **Model Performance:** Achieved a **19.03% MAPE** (**80.97% forecast accuracy**) across the 12-month unseen test window.
* **Business Takeaway:** The model accurately captures turning points for Q4 procurement ramp-up and Q2 drawdown, though slight under-prediction during late-year peak months indicates an opportunity to test multiplicative seasonality or exogenous flu-incidence features.

---

## Visualizations
![Portfolio Share by ATC Class](pharma_chart1_portfolio_share.png)
![Seasonal Demand Index](pharma_chart2_seasonality_index.png)
![12-Month Holt-Winters Forecast](pharma_chart3_demand_forecast.png)

---

## Repository Structure
```text
├── pharma_sales_analysis.ipynb            # Main analysis, SQL queries, and forecasting notebook
├── pharma_chart1_portfolio_share.png      # Horizontal bar chart of ATC volume & portfolio share
├── pharma_chart2_seasonality_index.png    # Multi-line normalized monthly seasonality curves
├── pharma_chart3_demand_forecast.png      # Train/Test/Forecast Holt-Winters validation plot
└── README.md                              # Project documentation and business summary
