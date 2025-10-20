# 🕒 Time Series Forecasting — ARIMA & SARIMA on AirPassengers ✈️

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━        

A polished, code-style README showcasing a clean pipeline for time series forecasting using ARIMA / SARIMA on the classic AirPassengers dataset (1949–1960). Perfect for a portfolio or Colab demo.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Badges
------
![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Statsmodels](https://img.shields.io/badge/statsmodels-0.12%2B-orange)
![Notebook](https://img.shields.io/badge/Notebook-Colab-brightgreen)

Project Snapshot
----------------
- Objective: Forecast monthly international airline passengers using ARIMA and SARIMA.
- Data: AirPassengers (Monthly, 1949–1960)
- Forecast horizon: 120 months (1961–1970)
- Environment: Google Colab (no setup required)

Why this approach?
------------------
- ARIMA: interpretable, models trend and short-term dependence.
- SARIMA: extends ARIMA with seasonality — essential for monthly airline data.
- Log transform + differencing for stationarity and stable variance.

Quick File List
---------------
- Project_Time_Series_ARIMA.ipynb  — Colab notebook (full code & visuals)
- AirPassengers.csv                — Dataset (month, passengers)
- requirements.txt                 — deps for local runs
- README.md                        — (this file)

How to run (Google Colab)
-------------------------
```bash
# In Colab notebook cell
!pip install pandas numpy matplotlib seaborn statsmodels pmdarima
# Upload AirPassengers.csv to Colab and run the notebook cells
# Open: Project_Time_Series_ARIMA.ipynb -> Runtime -> Run all
```

Workflow (clean, reproducible)
------------------------------
1. Data Import & EDA
   - Load CSV, parse dates, set monthly index
   - Plot series and seasonal cycle

2. Preprocessing
   - Log transform to stabilize variance
   - First differencing (and seasonal differencing if needed)
   - ADF test to confirm stationarity

3. Model ID
   - Use ACF & PACF plots to propose p, d, q
   - Try seasonal orders P, D, Q, s = 12

4. Model Fitting
   - Fit ARIMA(p,d,q) and SARIMA(p,d,q)(P,D,Q,12)
   - Compare AIC, BIC

5. Diagnostics
   - Residual summary, QQ-plot, Ljung-Box test
   - Ensure whiteness & normality of residuals

6. Forecast
   - Forecast 1961–1970 (monthly)
   - Convert forecasts back from log (exp)
   - Plot forecast vs historical, include confidence intervals

Key Code Snippets
-----------------
```python
# example: SARIMA fit (statsmodels)
from statsmodels.tsa.statespace.sarimax import SARIMAX
model = SARIMAX(log_passengers,
                order=(p,d,q),
                seasonal_order=(P,D,Q,12),
                enforce_stationarity=False,
                enforce_invertibility=False)
res = model.fit(disp=False)
print(res.summary())
```

EDA & Transformation (example)
```python
# Log transform + first difference
ts_log = np.log(df['Passengers'])
ts_log_diff = ts_log.diff().dropna()
```

Model Selection tip
-------------------
- Use pmdarima.auto_arima to get a fast baseline for (p,d,q)(P,D,Q,s).
- Validate candidate models by:
  - AIC comparison
  - Residual diagnostics
  - Backtesting on holdout data

Results Summary
---------------
- Stationarity: Achieved after first differencing.
- Model Fit: SARIMA produced lower AIC and cleaner residuals than non-seasonal ARIMA.
- Forecast: SARIMA captured yearly seasonality; ARIMA underpredicted seasonal peaks.
- Insight: ~53% of variance explained by yearly seasonality — seasonality matters!

Visualization
-------------
- The notebook contains:
  - Time series plot with seasonal markers
  - ACF/PACF plots
  - Residual diagnostics (residuals, QQ-plot)
  - Forecast plot (1961–1970) with 95% CI

Portfolio-ready Presentation
---------------------------
- Clean narrative cells in the Colab notebook
- Inline plots and brief text interpretations (suitable for recruiters)
- Code cells kept concise and reproducible

Recommendations & Next Steps
---------------------------
- Production: consider Prophet, ETS, or LSTM for longer horizons and robustness.
- Uncertainty: widen confidence assessment, run scenario analysis.
- Automation: script backtesting and hyperparameter search for production pipelines.

Requirements
------------
pandas, numpy, matplotlib, seaborn, statsmodels, pmdarima, scipy, jupyter

Contact / Author
----------------
Pallavi Mathane — Aspiring Data Scientist | AI & ML Enthusiast

License
-------
MIT

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Quick preview: open Project_Time_Series_ARIMA.ipynb in Colab and run all cells for full step-by-step analysis and beautiful plots.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


This project demonstrates time series modeling, forecasting logic, and interpretability.

Clearly explains model selection, diagnostics, and evaluation — important skills for data science roles.

The notebook is well-commented for easy walkthrough during interviews or portfolio review
