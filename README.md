# ISE291-Electricity-Prediction.
# Building Electricity Consumption Prediction
### ISE 291 — The Triple Phase

Predicting hourly building electricity consumption using OLS, Ridge and LASSO regression.

## Team
- Naser Alsalman
- Fahad Al-Duwairah
- Abdullah Alanazi

## Dataset
43,680 hourly observations from 20 buildings across five sites, based on the Building Data Genome Project 2.

## Files
- `ISE291_Final_Report.ipynb` — complete analysis and results
- `electricity.csv` — project dataset

## How to Run
Keep both files in the same folder.

Install the required packages:
```bash
pip install jupyter pandas numpy matplotlib seaborn scikit-learn joblib threadpoolctl
```

Open the notebook in Jupyter and select **Restart Kernel and Run All**.

## Results
- RMSE: 12.707 kWh
- WAPE: 4.073%
- MSE reduction versus last-hour persistence: 44.44%

Results describe exploratory rolling one-hour forecasts for the sampled buildings.
