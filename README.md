# Commercial Pharma Portfolio Analysis & Seasonal Demand Forecasting

## Business & Commercial Objective
Pharmaceutical supply chains and commercial field teams face significant stockout and overstock risks driven by seasonal disease patterns. Analyzing **6 years of monthly dispensing data (2014–2019)** across **8 Anatomical Therapeutic Chemical (ATC) therapeutic classes**, this project evaluates:
1. Which therapeutic categories drive core portfolio volume (Pareto concentration).
2. How seasonal demand cycles differ between acute winter respiratory/antipyretic therapies (`N02BE`, `R03`) and spring allergy therapies (`R06`).
3. How accurately a Holt-Winters seasonal time-series model forecasts 12-month forward demand for the flagship category (`N02BE`).

## Tools & Methodology
* **SQL (`sqlite3`):** Reshaped wide dispensing records into a relational schema and executed aggregation queries (`SUM`, `AVG`, window/subquery share calculations) to benchmark portfolio contribution by ATC class.
* **Python (`pandas`, `statsmodels`, `matplotlib`, `seaborn`):** Engineered seasonality indices (normalized to annual baseline = 100) and trained an additive **Holt-Winters Exponential Smoothing** model (`seasonal_periods=12`) evaluated on a 12-month holdout test set using **MAPE** (Mean Absolute Percentage Error).

## Key Analytical Findings
* **High Portfolio Concentration:** The top 3 ATC classes account for **73.2%** of total dispensed volume—led by **N02BE (Pyrazolones/Paracetamol) at 49.4%** (`62,477.9` units; `892.5`/mo), followed by **N05B (Anxiolytics) at 14.5%**, and **R03 (Respiratory/Asthma) at 9.3%**.
* **Counter-Cyclical Therapeutic Seasonality:** Seasonality indexing revealed opposing demand peaks—**N02BE** and **R03** surge during winter months (Q1/Q4), whereas **R06 (Systemic Antihistamines)** peaks sharply in spring/early summer (Q2), enabling counter-cyclical inventory allocation.
* **12-Month Demand Forecasting:** Holt-Winters seasonal smoothing achieved a holdout **MAPE of [XX.X%]**, capturing recurring annual peaks and troughs to support proactive safety-stock planning.

## Commercial Action Recommendations
1. **Tiered Inventory Buffer Strategy:** Concentrate safety-stock buffers ahead of Q4/Q1 for `N02BE` and `R03` (which represent **58.7%** of combined volume), while shifting warehouse capacity toward `R06` ahead of Q2 allergy season.
2. **Data Hygiene in Pharmacy Reporting:** Implement automated zero-fill validation in pharmacy POS feeds to prevent missing-month artifacts from distorting volatility ratios.

## Visualizations
![Portfolio Share by ATC Class](pharma_chart1_portfolio_share.png)
![Seasonal Demand Index](pharma_chart2_seasonality_index.png)
![12-Month Holt-Winters Forecast](pharma_chart3_demand_forecast.png)
