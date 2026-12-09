# Retail Inventory Demand Forecasting & Reorder Optimization

An end-to-end Python project that forecasts daily retail product demand using real historical sales data and translates those predictions into actionable warehouse **Safety Stock** and **Reorder Point (ROP)** rules.

## Business Problem
Retailers lose revenue when popular items sell out (**stockouts**) and tie up cash when they order too much (**overstock**). This project automates reorder decisions by combining time-series forecasting with inventory buffer math.

## How It Works
1. **Data:** Uses 5 years (1,826 days) of daily store-item sales from the Kaggle *Store Item Demand Forecasting* dataset.
2. **Forecasting & Validation:** Trains a Holt-Winters Exponential Smoothing model capturing weekly seasonality, backtested on a 30-day holdout window using **Mean Absolute Error (MAE)**.
3. **Inventory Policy:** Converts forecasted demand and recent sales volatility into a **95% service-level Safety Stock** cushion and **Reorder Point** assuming a 5-day supplier lead time.

## Sample Output (Store 1 | Item 1)
* **30-Day Holdout MAE:** 5.9 units/day
* **Forecasted Daily Demand:** 17.0 units/day
* **Recommended Safety Stock:** 22 units
* **Reorder Point (ROP):** 106 units

![30-Day Demand Forecast](forecast_chart.png)

## Tools Used
* **Python:** `pandas`, `numpy`, `statsmodels`, `scikit-learn`, `matplotlib`
* **Environment:** Google Colab & GitHub
