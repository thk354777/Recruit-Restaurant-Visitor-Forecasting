readme_content = """
# Recruit Restaurant Visitor Forecasting

This project aims to forecast restaurant visitor numbers using the Recruit Holdings data, which includes information from two reservation systems: AirREGI (air_system) and Hot Pepper Gourmet (hpg_system).

## 1. Data Loading and Initial Exploration

The following datasets were loaded and explored:
- `air_visit_data.csv`: AirREGI visitor data.
- `air_store_info.csv`: AirREGI store information.
- `hpg_store_info.csv`: Hot Pepper Gourmet store information.
- `air_reserve.csv`: AirREGI reservation data.
- `hpg_reserve.csv`: Hot Pepper Gourmet reservation data.
- `store_id_relation.csv`: Mapping between AirREGI and HPG store IDs.
- `sample_submission.csv`: Sample submission format.
- `date_info.csv`: Calendar date information, renamed to `hol`.

### Data Merging
To consolidate information, `hpg_reserve` and `hpg_store_info` were merged with `store_id_relation` to link them with `air_store_id`s.

## 2. Exploratory Data Analysis (EDA)

### HPG Reserve Data Analysis
- **Visitors by Hour**: An analysis of `hpg_reserve` data showed the distribution of reserved visitors across different hours of the day. The autocorrelation plot further investigated patterns in hourly reservations.
- **Visitors by Weekday**: The total reserved visitors were aggregated and plotted by weekday, revealing weekly patterns in reservations.

### AirREGI Actual vs. Reserved Visitors
- Daily total actual visitors (`air_visit_data`) and reserved visitors (`air_reserve`) for AirREGI were calculated and plotted over time to observe overall trends and relationships between actual visits and reservations. Specific periods were highlighted to show patterns.

## 3. Time Series Decomposition

The `reserve_visit_tol` from the AirREGI reservation data was subjected to seasonal decomposition using an additive model with a period of 7 (weekly seasonality). This helped to separate the data into trend, seasonal, and residual components, providing insights into the underlying patterns of reservations.

## 4. Forecasting Models

### SARIMAX Model
- A SARIMAX (Seasonal AutoRegressive Integrated Moving Average with eXogenous regressors) model was applied to forecast `act_visit_tol` (actual total visitors).
- The `auto_arima` function was used to automatically find the best ARIMA order.
- The model was trained on 80% of the data, and forecasts were made on the remaining 20%.
- **RMSE**: The Root Mean Squared Error for the SARIMAX model was calculated as approximately **3830.54**.

### Weighted Moving Average (WMA)
- A Weighted Moving Average (WMA) model with a window size of 7 was implemented.
- Weights were assigned to give more importance to recent days in the average calculation.
- The WMA was calculated for the entire dataset, and the forecast was evaluated on the test set.
- **RMSE**: The RMSE for the Weighted Moving Average forecast was approximately **3007.95**.

## 5. Conclusion

The initial analysis involved understanding the data structure, merging related datasets, and performing exploratory data analysis to identify patterns in visitor and reservation data. Both SARIMAX and Weighted Moving Average models were applied for forecasting actual visitor numbers, with the WMA model achieving a lower RMSE in this preliminary analysis.

Further steps could involve more detailed feature engineering, exploring other advanced forecasting models, and fine-tuning existing models for better performance.
"""
