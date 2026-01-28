# Mumbai-Rainfall-Forecasting-Time-Series-Analysis
# Overview
Mumbai’s water supply for millions of residents and industries relies heavily on the monsoon, but climate shifts have made historical averages unreliable. In this project, I analyzed 120 years of rainfall data (1901–2021) to build a forecasting engine that predicts monthly rainfall volume.

The goal was to move from "reactive" crisis management to "strategic" foresight, enabling better decisions for reservoir management, flood preparedness, and water allocation.

# Technologies Used
- Core Stack: Python, Pandas, NumPy
- Time-Series Modeling: Statsmodels (SARIMA, Seasonal Decompose), Scikit-Learn
- Machine Learning: XGBoost Regressor, Random Forest (for comparative benchmarking)
- Statistical Analysis: Augmented Dickey-Fuller Test (Stationarity), ACF/PACF Plots
- Visualization: Matplotlib, Seaborn (for trend lines and confidence intervals)

# Features
- Long-Term Trend Detection: Identified a significant climatic shift—the 10-year average rainfall has jumped from ~1900mm (early 1900s) to ~2600mm (today), invalidating older planning models.
- Hybrid Modeling Approach: Benchmarked traditional ML models (XGBoost) against statistical models (SARIMA).
- Risk Management: The final output includes 95% Confidence Intervals, giving stakeholders a "Safe Operating Window" rather than just a single point prediction.
- Feature Engineering for Time: Created "Lag Features" (Memory) and "Rolling Windows" (Trend) to teach the model how previous months influence future outcomes.

# The Process 
1. Exploratory Data Analysis (EDA):
- Discovery: "Flood Years" (>3000mm) are clustering in the last decade, indicating increased volatility.
- Discovery: July is the most volatile month, holding the highest risk for both floods and deficits.

2. Data Transformation:
- Checked for Stationarity (a requirement for time-series forecasting) and applied differencing where necessary.
- Used Cyclical Encoding (Sine/Cosine) for months to ensure the model understands that December (Month 12) and January (Month 1) are temporally connected.

3. Model Selection:
- We tested XGBoost, Random Forest, and SARIMA.
- The Verdict: While ML models were powerful, SARIMA (Seasonal AutoRegressive Integrated Moving Average) was chosen as the deployment model.
- Why? It provided the lowest Bias (-50.46 mm), making it the "safest" model for operations where false alarms are costly.

4. Forecasting:
- Generated a 24-month look-ahead forecast to guide reservoir planning cycles.

# What I Learned
- The "Black Box" vs. "White Box" Trade-off: While XGBoost is great for tabular data, statistical models like SARIMA often perform better on simple univariate time-series data because they explicitly model the seasonality and trend.
- Domain Context Matters: A model with the lowest error isn't always the best. I selected the model with the lowest risk (bias), because under-predicting rainfall (drought risk) is a critical failure mode in water management.
- Feature Engineering: Learning how to create "Lag" variables (e.g., Rainfall_Last_Month) effectively turned a time-series problem into a supervised learning problem for the ML models.

# Overall Growth
- This project expanded my toolkit from "Static Data" (Regression/Classification) to "Dynamic Data" (Time-Series).
- Technical: Mastered the workflow of ACF/PACF plots to determine model parameters (p, d, q).
- Strategic: I learned to present data not just as "Numbers" but as "Risk Assessments" for city planning.

# How can it be improved?
- Multivariate Analysis (VAR): Incorporating external climate drivers like El Niño / La Niña indices or Sea Surface Temperatures (SST) could significantly improve accuracy during "freak" weather years.

Deep Learning: Experimenting with LSTM (Long Short-Term Memory) networks, which are specifically designed to capture long-range dependencies in sequence data.

Granularity: Moving from "Monthly" to "Daily" forecasts to help with immediate flood warnings.
