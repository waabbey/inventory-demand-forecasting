# Multi-SKU Retail Inventory Forecasting & Reorder System

An end-to-end Python pipeline built in Google Colab that forecasts 30-day product demand across multiple retail SKUs and calculates automated **Safety Stock** and **Reorder Point (ROP)** purchasing decisions.

## Business Problem
Managing inventory manually across dozens of products leads to two costly mistakes: running out of fast-moving items (**stockouts**) or tying up cash in slow-moving stock (**overstock**). This project automates daily reorder decisions using time-series forecasting and statistical safety buffers.

## Methodology
1. **Dataset:** 5 years (1,826 days) of historical daily sales for Store 1 (Items 1–10) from the Kaggle *Store Item Demand Forecasting* dataset.
2. **Forecasting & Backtesting:** Fits a Holt-Winters Exponential Smoothing model with weekly seasonality (`seasonal_periods=7`) for each SKU and validates accuracy on a 30-day holdout test window using **Mean Absolute Error (MAE)**.
3. **Inventory Policy:** Computes a **95% service-level Safety Stock** ($Z = 1.65$) and **Reorder Point** assuming a 5-day supplier lead time.

## Store 1 Daily Reorder Summary (Sample Run)

| Item | Test Error (MAE) | Forecast / Day | Safety Stock | Reorder Point | Current Stock | Action |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Item 1** | 5.9 | 17.0 | 22 | 106 | 140 | STOCK OK |
| **Item 2** | 19.0 | 48.6 | 41 | 284 | 260 | **REORDER NOW** |
| **Item 3** | 8.8 | 26.4 | 30 | 162 | 175 | STOCK OK |
| **Item 4** | 7.8 | 16.3 | 21 | 102 | 130 | STOCK OK |
| **Item 5** | 5.7 | 14.1 | 20 | 91 | 75 | **REORDER NOW** |
| **Item 6** | 15.8 | 45.0 | 44 | 269 | 310 | STOCK OK |
| **Item 7** | 18.0 | 45.7 | 46 | 274 | 250 | **REORDER NOW** |
| **Item 8** | 18.8 | 57.1 | 58 | 344 | 410 | STOCK OK |
| **Item 9** | 17.6 | 37.3 | 41 | 227 | 215 | **REORDER NOW** |
| **Item 10** | 23.6 | 59.8 | 58 | 357 | 360 | STOCK OK |

**Key Insight:** 4 of 10 items require immediate purchase orders, while **Item 10** sits just 3 units above its Reorder Point and requires next-day monitoring.

![Store 1 Multi-Item Reorder Comparison](multi_item_reorder_chart.png)

## Tech Stack
* **Language & Libraries:** Python (`pandas`, `numpy`, `statsmodels`, `scikit-learn`, `matplotlib`)
* **Workflow:** Google Colab & GitHub
