# Real-Time-India-Air-Quality-Live-Tracker-Predictor
project on Air quality prediction using Python for logic and Prediction &amp; Programming &amp; Automation, JSON for API Communication &amp; Data Ingestion to track and Predict the levels of AQI 
Project Summary- Real Time Air Quality Monitor & Forecaster
Objective This project addresses India’s air pollution crisis by providing a live, data-driven dashboard. It empowers citizens to monitor Air Quality Index (AQI) and PM2.5 levels across Indian cities from Delhi to Hubballi translating complex environmental data into actionable health advice.

Data & Technology used here-
* API Ingestion: It fetches real time data from the WAQI (World Air Quality Index) platform, which aggregates sensors from the Central Pollution Control Board (CPCB).
* Backend: Developed in Python, the script uses Requests for API calls and Pandas to clean and structure the data into time series tables.
* Frontend: The dashboard is built with Streamlit, creating a professional grade web interface.

Statistical Analysis -
* Normalization: Raw PM2.5 concentrations are converted into a standardized AQI using linear interpolation based on EPA/CPCB health thresholds.
* Uncertainty Modeling: The 5 day forecast uses historical averages and atmospheric models. The dashboard visualizes the Standard Deviation (the range between predicted min/max), helping users see the level of statistical uncertainty.

Trend Detection: By plotting the last 24 hours of data, the system identifies the "pollution slope," indicating whether the air is currently clearing or accumulating.
