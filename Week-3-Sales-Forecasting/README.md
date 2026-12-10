# Week 3 – Sales Trend Forecasting and Visualization

## Project Overview
This project focuses on analyzing historical eCommerce sales data and forecasting future sales using time series analysis, statistical techniques, and forecasting models.

The project uses a simulated eCommerce sales dataset covering 60 months (January 2021 to December 2025) to predict sales for 2026.

## Objectives
- Analyze historical sales trends.
- Understand seasonality and sales patterns.
- Apply moving averages to identify trends.
- Perform time series decomposition.
- Build and compare different forecasting models.
- Evaluate model performance using error metrics.
- Forecast monthly and annual sales for 2026.
- Provide business recommendations based on forecasting results.

## Dataset Details
- Dataset: Simulated eCommerce monthly sales.
- Time period: January 2021 – December 2025.
- Total records: 60 months.
- Forecast period: January – December 2026.
- Target variable: Monthly Sales Revenue.

## Forecasting Techniques Used

1. **Moving Averages:** Smooth short-term fluctuations and identify long-term trends.
2. **Classical Time Series Decomposition:** Separate sales data into trend, seasonal, and irregular components.
3. **Log-Linear Regression:** Analyze sales growth over time and seasonal effects.
4. **Holt-Winters Exponential Smoothing:** Forecast sales using level, trend, and seasonality.
5. **Ensemble Forecasting:** Combine Holt-Winters and decomposition forecasts to improve prediction accuracy.

## Model Evaluation Metrics
- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- MAPE (Mean Absolute Percentage Error)
- Forecast Bias

## Key Findings

- Forecasted 2026 annual revenue: **$4,383,020**.
- Expected revenue growth: **10.2%** compared with 2025.
- November and December show the highest seasonal sales.
- Q4 contributes approximately **31.5%** of annual revenue.
- February is the weakest seasonal month.
- The ensemble model achieved approximately **2.57% rolling-origin MAPE**.

## Business Recommendations

- Maintain sufficient inventory before the holiday season.
- Increase marketing campaigns during September and October.
- Prepare warehouse and delivery capacity for November and December.
- Monitor monthly sales against forecast ranges.
- Use conservative forecasts for inventory and cash-flow planning.
- Update forecasting models regularly with new sales data.

## Tools and Technologies
- Python
- NumPy
- Pandas
- SciPy
- Matplotlib
- Time Series Analysis
- Statistical Forecasting

## Expected Business Impact

The forecasting analysis helps businesses:
- Improve inventory management.
- Plan marketing budgets.
- Prepare for seasonal demand.
- Reduce overstocking and stockouts.
- Improve revenue planning and business decisions.

## Project Deliverables
- Sales Trend Forecasting and Visualization Report (.docx)
- Simulated Monthly Sales Dataset (.csv)
- Python Forecasting Analysis Script (.py)
- Sales trend and forecasting visualizations.

## Important Note
This project uses simulated eCommerce sales data for educational purposes. Forecast results are illustrative and do not represent actual business revenue.

## Conclusion
This project demonstrates how Python and time series forecasting techniques can help analyze historical sales patterns, predict future revenue, and support data-driven business decisions.
