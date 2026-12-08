Project Explanation



This ISE291 project predicts hourly building electricity consumption using OLS, Ridge, and LASSO regression. The goal is to understand electricity usage patterns and compare the forecasting performance of these models.

The dataset contains 43,680 hourly observations from 20 buildings across five sites, based on the Building Data Genome Project 2.

The reported forecasting results include:
- RMSE: 12.707 kWh
- WAPE: 4.073%
- MSE reduction: 44.44% compared with using the previous hour’s consumption as the prediction.
These results describe exploratory one-hour-ahead forecasts for the sampled buildings.
How to Run
1. Download this repository: click Code → Download ZIP, then extract it.
2. Keep the notebook (.ipynb) and electricity.csv in the same folder.
3. Install Python if it is not already installed. Open Terminal and run:
python3 -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn joblib threadpoolctl

4. Start Jupyter:
python3 -m jupyter notebook

5. In the browser window that opens, navigate to the extracted folder and open the notebook.
6. Select Kernel → Restart Kernel and Run All Cells.
Results describe exploratory rolling one-hour forecasts for the sampled buildings.
