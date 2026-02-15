# Task 16: Sales Forecasting (Time Series)

## 📌 Project Overview
This project focuses on predicting future sales using **Time Series Analysis** and the **ARIMA** model. By analyzing historical daily sales data, we generated a forecast for the next 30 days to assist in inventory and resource planning.

## 📊 Forecast Visualization
Below is the projection of sales for the next month compared to recent history.
<img width="1200" height="600" alt="forecast_chart" src="https://github.com/user-attachments/assets/e72bd48c-4726-4f43-bfd1-a06e524ad99b" />



## 📂 Repository Structure
| File Name | Description |
|:---|:---|
| **`task16_forecast.ipynb`** | Python notebook containing data loading, EDA, ARIMA modeling, and forecasting code. |
| **`sales_forecast.csv`** | The output file containing the predicted sales numbers for the next 30 days. |
| **`forecast_report.txt`** | A summary of trends, insights, and business recommendations based on the analysis. |
| **`train.csv`** | The input dataset containing historical daily sales figures. |

## 🛠️ Methodology
1.  **Data Aggregation:** Grouped sales data by date to ensure a valid time series.
2.  **Stationarity Check:** Performed the **Augmented Dickey-Fuller (ADF)** test to check for stationarity.
3.  **Modeling:** Implemented **Auto-ARIMA** to automatically select the optimal (p,d,q) parameters.
4.  **Forecasting:** Generated predictions for the next 30-day window.

## 📈 Key Insights
* **Trend:** The data exhibits a clear upward trend, indicating growing demand.
* **Seasonality:** Regular cyclic patterns were observed and incorporated into the model.
* **Action:** Inventory levels should be adjusted to align with the forecasted growth trajectory.

## 🚀 How to Run
1.  Clone this repository.
2.  Run the `task16_forecast.ipynb` notebook in Google Colab or Jupyter.
3.  The model will automatically generate the `sales_forecast.csv` file.

---
*Task completed for Data Analyst Internship*
