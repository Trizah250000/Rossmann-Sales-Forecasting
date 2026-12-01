# Rossmann Retail Sales Time-Series Forecasting

## Project Overview

This project explores historical retail sales patterns and applies time-series forecasting techniques to model and predict daily sales for Rossmann, a German retail drugstore chain.

Using the Rossmann Store Sales dataset, the analysis focuses on identifying temporal patterns, examining weekly seasonality, and developing a SARIMA forecasting model to estimate future sales.

The project demonstrates the application of Python-based time-series analysis to retail demand forecasting, with potential relevance to inventory planning and operational decision-making.

## Business Problem

Accurate sales forecasts help retailers anticipate demand, plan inventory levels, and allocate operational resources more effectively.

This project investigates how historical sales patterns can be used to forecast future daily sales and assess the usefulness of statistical time-series modelling in a retail setting.

## Dataset

**Source:** [Rossmann Store Sales – Kaggle](https://www.kaggle.com/competitions/rossmann-store-sales)

The dataset contains historical daily sales information from 1,115 Rossmann stores in Germany, covering January 2013 to July 2015.

The original dataset includes sales, customer counts, store operating status, promotions, and holiday information.

For this analysis, sales were aggregated across the stores to create a single daily sales time series. The modelling therefore focuses on overall daily sales patterns rather than individual store-level forecasts.

## Tools and Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Statsmodels
- pmdarima
- Plotly

## Methodology

The project followed these main stages:

1. **Data Preparation:** Loaded and inspected the historical sales data, handled relevant data-quality issues, and prepared the daily sales series.
2. **Exploratory Data Analysis:** Examined sales trends, daily patterns, and the relationship between sales and promotional activity.
3. **Time-Series Analysis:** Applied time-series decomposition, Autocorrelation Function (ACF), Partial Autocorrelation Function (PACF), and the Augmented Dickey-Fuller (ADF) test to investigate seasonality and stationarity.
4. **Model Development:** Used automated ARIMA model selection to identify a suitable seasonal ARIMA specification.
5. **Model Evaluation:** Evaluated the model using a chronological six-week holdout period to assess its forecasting performance on unseen observations.
6. **Future Forecasting:** Generated a 30-day sales forecast with 95% confidence intervals and visualised the projected values.

## Forecasting Model and Evaluation

The selected model was:

**SARIMA(0,0,0)(1,1,2)[7]**

The model incorporates a weekly seasonal component with a period of seven days.

Performance was evaluated using:

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 932,836 |
| Root Mean Squared Error (RMSE) | Approximately 1.2 million |
| Mean Absolute Percentage Error (MAPE) | 12.59% |

The evaluation results provide an indication of the model's forecasting accuracy over the selected holdout period.

## Key Findings

- Daily sales exhibited recurring weekly patterns, highlighting the importance of seasonality in retail demand.
- Time-series decomposition helped distinguish underlying trends from recurring seasonal movements.
- The SARIMA model captured weekly seasonal behaviour in the aggregated sales series.
- The holdout evaluation produced a MAPE of 12.59%, with an MAE of approximately 932,836 sales units of currency and an RMSE of approximately 1.2 million.
- Promotional activity and holidays may influence sales fluctuations beyond the patterns captured by the seasonal model.

## Business Relevance

The analysis demonstrates how historical sales data can support demand forecasting and retail planning.

Potential applications include:

- Supporting inventory and replenishment planning.
- Anticipating recurring periods of higher or lower demand.
- Informing staffing and operational resource allocation.
- Providing a baseline for evaluating more advanced forecasting approaches.

## Limitations and Future Improvements

The analysis uses an aggregated sales series across all stores, meaning differences in individual store performance are not captured.

The SARIMA model primarily relies on historical sales patterns and weekly seasonality. External factors such as promotions and holidays are not fully incorporated into the forecasting model.

Future improvements could include:

- Developing SARIMAX models incorporating promotional and holiday variables.
- Comparing SARIMA with alternative forecasting approaches.
- Developing separate forecasts for individual stores or store groups.
- Exploring additional calendar and external factors that influence retail demand.

## Repository Structure

```text
rossmann-sales-forecasting/
│
├── notebooks/
│   └── rossmann_sales_forecasting.ipynb
│
└── README.md
```

## Author

**Trizah Nzioka**

[GitHub Profile](https://github.com/Trizah250000)
