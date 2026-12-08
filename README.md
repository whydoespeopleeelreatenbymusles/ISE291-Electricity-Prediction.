Project Explanation

Buildings use different amounts of electricity depending on the time of day, weather conditions, and building characteristics. Predicting this consumption can help building managers plan energy use, identify unusual demand, and make better operating decisions.

This project aims to predict a building’s electricity consumption one hour ahead. It uses a dataset containing 43,680 hourly observations from 20 buildings across five sites, based on the Building Data Genome Project 2.

The analysis explores electricity consumption patterns and compares three regression methods:
- Ordinary Least Squares (OLS): provides a baseline linear model relating the input variables to electricity consumption.
- Ridge regression: penalizes large model coefficients, helping stabilize predictions when input variables are strongly related.
- LASSO regression: can reduce some coefficients to zero, producing a simpler model by excluding less useful inputs.
The models are evaluated using prediction errors. Root Mean Squared Error (RMSE) measures the typical error in kWh while giving more weight to large mistakes. Weighted Absolute Percentage Error (WAPE) expresses the total absolute prediction error relative to total actual consumption.

The reported results include an RMSE of 12.707 kWh and a WAPE of 4.073%. The forecasting approach also achieves a 44.44% reduction in Mean Squared Error compared with last-hour persistence, a simple baseline that predicts the next hour’s consumption will equal the previous hour’s consumption.

These findings show that the approach improves on that baseline for the sampled buildings. However, the results describe an exploratory study; performance on other buildings or time periods would require further evaluation.
