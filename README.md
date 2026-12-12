# Commercial Pharma Portfolio & Seasonal Demand Forecasting

## 1. Business Problem
Pharmaceutical manufacturers and pharmacy chains manage multi-category drug portfolios where demand fluctuates sharply across seasons. Uniform inventory stocking and static promotional budgets lead to two costly commercial failures: **stockouts during peak infection seasons** and **capital tie-up or expiry write-offs during off-peak months**.

**Core Business Questions:**
1. **Portfolio Concentration:** Which therapeutic drug classes (ATC categories) drive core pharmacy volume and require priority supply-chain protection?
2. **Seasonality & Timing:** How do seasonal demand peaks differ across therapeutic classes, and how should inventory and commercial field-force efforts be timed ahead of those surges?
3. **Demand Forecasting:** Can historical monthly sales patterns reliably forecast 12-month category demand to support proactive procurement planning?

---

## 2. Dataset Overview
* **Source:** Historical retail pharmacy sales dataset covering **6 years** of daily/monthly dispensing records across **8 major Anatomical Therapeutic Chemical (ATC) drug classes**:
  * `N02BE` (Antipyretics & Analgesics), `N05B` (Anxiolytics), `R03` (Obstructive Airway Drugs), `M01AB` & `M01AE` (Anti-inflammatory/Antirheumatic products), `N02BA` (Salicylic acid derivatives), `N05C` (Hypnotics & Sedatives), and `R06` (Antihistamines).
* **Analytical Grain:** Aggregated to monthly category-level volume series to capture multi-year trend and seasonal cycles while smoothing daily noise.

---

## 3. Analytical Approach
1. **SQL Data Aggregation & Portfolio Pareto Analysis:**
   * Wrote structured SQL queries (`GROUP BY`, conditional aggregations, window functions, and multi-period summaries) to clean missing records, standardize category mappings, and calculate cumulative revenue/volume share across all 8 ATC classes.
2. **Seasonality Decomposition & Index Construction (Python):**
   * Calculated monthly seasonality indices (ratio-to-moving-average) in Python (`pandas`, `numpy`) to isolate recurring seasonal spikes from baseline multi-year trends.
3. **12-Month Demand Forecasting (Python):**
   * Trained seasonal time-series forecasting models (`statsmodels` Holt-Winters Exponential Smoothing / Seasonal decomposition) on historical training windows and validated out-of-sample projections on a holdout test period to generate a 12-month forward demand outlook.

---

## 4. Key Findings
* **High Portfolio Concentration (73.2% in Top 3 Classes):** Out of 8 drug categories, just three classes generate **73.2%** of total dispensed volume—led by **N02BE antipyretics (49.4%)** and **N05B anxiolytics (14.5%)**, followed by respiratory therapies (`R03`).
* **Counter-Cyclical Seasonal Demand Peaks:**
  * **Winter Surge (Q4–Q1):** Antipyretics (`N02BE`) and respiratory drugs (`R03`) exhibit sharp winter demand spikes aligned with seasonal fever and respiratory infections.
  * **Spring/Summer Spike (Q2):** Antihistamines (`R06`) show an opposite seasonal peak driven by spring allergen exposure, creating natural portfolio balancing opportunities.
* **Stable Baseline Demand in Chronic/CNS Categories:** Anxiolytics (`N05B`) and sedatives (`N05C`) maintain low-variance, year-round baseline demand compared to acute respiratory and allergy categories.

---

## 5. Commercial & Supply-Chain Recommendations
1. **Tiered Inventory Buffer Strategy:** Maintain higher safety-stock buffers for the top 3 volume drivers (`N02BE`, `N05B`, `R03`), which account for nearly three-quarters of total unit throughput.
2. **Pre-Season Procurement & Distributor Ramp-Up:** Increase `N02BE` and `R03` distributor inventory by **6–8 weeks ahead of Q4 winter onset**, while shifting warehouse capacity and promotional focus toward `R06` antihistamines ahead of **Q2 spring peaks**.
3. **Lean Just-in-Time Replenishment for Stable Categories:** Use steady automated reorder points for low-seasonality CNS categories (`N05B`, `N05C`) to free up working capital for seasonal surges.

---

## 6. Tools & Technical Stack
* **SQL:** Data cleaning, multi-year aggregation, category share & Pareto ranking
* **Python (`pandas`, `numpy`, `statsmodels`, `matplotlib`):** Time-series decomposition, seasonality indexing, Holt-Winters forecasting, and visual reporting
