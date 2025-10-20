🕒 Time Series Forecasting — ARIMA Model on Airline Passenger Data ✈️




📌 Project Overview

This project demonstrates time series forecasting using the ARIMA and SARIMA models on the classic AirPassengers dataset.
It was implemented entirely on Google Colab — showcasing a clean and reproducible pipeline for time series analysis, model building, and forecasting future passenger trends.

The project highlights the full workflow — from data preprocessing and stationarity checks to model tuning and forecast visualization, aimed at demonstrating your applied data science skills to recruiters.

🎯 Objective

Forecast monthly airline passenger counts using ARIMA-based models.

Compare the performance of ARIMA vs SARIMA and understand the effect of seasonality.

Communicate findings clearly with insights and visual plots suitable for a professional portfolio.

📊 Dataset Description
Feature	Description
Month	Date (monthly from 1949 to 1960)
Passengers	Number of international airline passengers (in thousands)

Dataset Source: AirPassengers (available in many statistical libraries and public datasets)

Granularity: Monthly data

Total Period: 12 years (1949–1960)

🧠 Model Details — ARIMA / SARIMA
Model	Description
ARIMA (p,d,q)	Autoregressive Integrated Moving Average — captures trend and short-term dependencies
SARIMA (p,d,q)(P,D,Q,s)	Seasonal ARIMA — extends ARIMA with seasonality terms

Why ARIMA?
ARIMA models are ideal for univariate time series forecasting, especially when we want interpretability and statistical rigor without relying on large neural networks.

Key Modeling Steps

Stationarity check using ADF Test

Transformation with log and differencing

Model order selection using ACF/PACF plots

Seasonal decomposition and SARIMA fitting

Forecasting next 120 months (1961–1970)

⚙️ Workflow

Data Import & Exploration
Load dataset → visualize → identify seasonality & trend

Data Preprocessing

Log transformation to stabilize variance

Differencing to achieve stationarity

ADF test to confirm

Model Identification

Use ACF & PACF plots for parameter estimation

Model Building

Fit ARIMA and SARIMA models using statsmodels

Model Diagnostics

Check residual plots and AIC values

Forecasting

Predict next 10 years (1961–1970)

Visualize predicted vs. actual series

Interpretation & Insights

📈 Results
Aspect	Observation
Stationarity	Series became stationary after first differencing
Model Fit	SARIMA produced better AIC and residual diagnostics
Forecast Range	1961–1970 (monthly predictions)
Visualization	Forecast curve closely follows historical seasonal peaks and troughs
Performance	ARIMA underperformed slightly due to lack of explicit seasonal handling

The final SARIMA model captured yearly seasonality and produced more realistic long-term forecasts compared to ARIMA.

💡 Insights

📊 53% of the variation was due to yearly seasonal cycles — emphasizing the importance of SARIMA.

🔁 Differencing + log transformation improved model stationarity significantly.

📉 Forecast uncertainty increases for long-term predictions; confidence intervals widen over time.

💬 For production forecasting, consider modern alternatives such as Prophet, ETS, or LSTM for robustness.

🚀 Run the Project on Google Colab

You can run this project directly on Colab — no setup required!

🔗 Open in Google Colab

Steps:

Upload the dataset (AirPassengers.csv) to your Colab session.

Open the notebook Project_Time_Series_ARIMA.ipynb.

Run all cells sequentially.

View results and visualizations inline.

📚 Requirements
pandas
numpy
matplotlib
seaborn
statsmodels
pmdarima
scipy
jupyter


If you’re using Google Colab, simply run:

!pip install pandas numpy matplotlib seaborn statsmodels pmdarima

🧾 Files in this Repository
File	Description
Project_Time_Series_ARIMA.ipynb	Main Colab notebook with full code and analysis
README.md	Project documentation (this file)
requirements.txt	Dependency list
AirPassengers.csv	Dataset (if included)
👩‍💻 Author

Pallavi Mathane
💼 Aspiring Data Scientist | AI & ML Enthusiast
🧠 Skilled in Python, SQL, TensorFlow, PyTorch, Power BI, and Azure ML
📍 Project implemented and documented entirely in Google Colab


Notes for Recruiters

This project demonstrates time series modeling, forecasting logic, and interpretability.

Clearly explains model selection, diagnostics, and evaluation — important skills for data science roles.

The notebook is well-commented for easy walkthrough during interviews or portfolio review