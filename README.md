# Forecasting U.S. Inflation with ARIMA and Prophet

## Objective

In this lab, I wanted to see how well ARIMA and Prophet could forecast U.S. inflation and whether they could beat a simple naive forecast.

## Methodology

- Pulled monthly U.S. CPI (CPIAUCSL) from FRED starting in January 1990.
- Filled the missing October 2025 observation and converted CPI to log values.
- Held out the last 24 months to test how well the models predicted new data.
- Used `auto_arima` to select an ARIMA model based on AIC.
- Checked residual autocorrelation using the Ljung-Box test.
- Trained Prophet on the same data and compared forecasting errors using MAE and MASE.
- Wrote `expanding_mae()` to refit ARIMA each month and make one-month-ahead forecasts.
- Applied ARIMA and Prophet to the U.S. unemployment rate as an additional challenge.

## Key Findings

**1. ARIMA still had some residual autocorrelation**

The Ljung-Box p-value was 0.5803 at lag 6 but dropped to 0.0034 at lag 12, showing that ARIMA missed some patterns. The p-values at lags 18 and 24 were 0.0013 and 0.0022.

**2. Forecast horizon made a big difference**

When I fitted ARIMA once and forecasted 24 months ahead, its MAE was 0.00341 and MASE was 1.2564. But when I refitted ARIMA before every month, its MAE dropped to 0.00140, compared to 0.00283 for the naive forecast.

**3. ARIMA worked better for unemployment**

For the unemployment rate, ARIMA selected an ARIMA(0,1,0) model without an intercept. It achieved a MASE of 0.6643, compared to 5.3815 for Prophet. This showed me that a simpler model can sometimes make much better predictions.

## Conclusion

This lab helped me understand how ARIMA and Prophet approach forecasting differently. I also learned that checking residuals matters because a model can still miss patterns even after fitting.

My biggest takeaway was that forecasting one month ahead and forecasting 24 months ahead are very different problems. ARIMA performed much better when I refitted it each month, showing why it's important to compare models using the same forecast horizon.
