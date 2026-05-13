# YipitData AI Engineer Take-Home Exercise
## Memo

### Question

Can monthly U.S. retail sales data from FRED improve forecasts of Walmart quarterly revenue relative to a naive baseline?

### Approach

I compared two forecasting approaches:

1. Seasonal naive baseline:
   - Predict next quarter revenue growth using the same quarter from the previous year.

2. Retail-indicator model:
   - Linear regression using quarterly retail sales year-over-year growth and lagged retail growth as predictors.

Evaluation was performed using expanding-window out-of-sample forecasting to avoid look-ahead bias.

### Results

The retail-indicator model modestly outperformed the naive baseline across MAE, RMSE, and MAPE metrics.

This suggests that retail sales data contains useful predictive information for Walmart revenue forecasting.

However, improvements were moderate rather than dramatic.

### Key Risks And Caveats

- The dataset is relatively small for time-series forecasting.
- Structural breaks, especially during COVID-19, weaken model stability.
- Retail sales may correlate with Walmart revenue without directly causing it.
- Walmart-specific operational factors are not captured in the model.
- Timing alignment between data availability and earnings releases may still introduce practical forecasting limitations.

### Conclusion

Retail sales appears to be a useful supplementary leading indicator for Walmart revenue forecasting, particularly during stable economic periods. However, it should not be treated as a standalone forecasting signal.