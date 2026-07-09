# crime-rate-prediction-arimax
Time series forecasting project that predicts crime rates using the ARIMAX model with Python, Statsmodels, and Jupyter Notebook.



## 📖 Project Overview

Crime prediction helps governments and law enforcement agencies allocate resources, identify crime trends, and make informed policy decisions. Traditional forecasting models rely only on historical crime data, while ARIMAX improves forecasting by incorporating external (exogenous) variables that may influence crime rates.

This project compares traditional ARIMA forecasting with ARIMAX to determine whether external variables improve prediction accuracy.

---

## 🎯 Objectives

- Predict future crime rates using historical data.
- Build an ARIMAX forecasting model.
- Compare ARIMA and ARIMAX performance.
- Perform time series preprocessing and stationarity testing.
- Evaluate forecasting accuracy using standard metrics.
- Visualize historical trends and future forecasts.

---

## 📂 Dataset

The project uses a historical crime dataset containing:

- Crime rate (Target Variable)
- Date/Time information
- External influencing variables (Exogenous Variables)

> **Note:** The dataset is used solely for educational purposes.

---

## 🛠 Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Scikit-learn

---

## 📊 Project Workflow

### 1. Data Loading

- Import required libraries
- Load dataset
- Inspect data types
- Check for missing values

### 2. Data Preprocessing

- Handle missing values
- Convert dates into datetime format
- Set the date as the index
- Prepare target and exogenous variables

### 3. Exploratory Data Analysis (EDA)

- Examine crime trends
- Visualize time series
- Understand dataset characteristics

### 4. Stationarity Testing

- Check stationarity
- Apply differencing where necessary

### 5. Model Development

Two forecasting models were developed:

- ARIMA
- ARIMAX

### 6. Hyperparameter Tuning

Model parameters were selected using the Akaike Information Criterion (AIC) to identify the best-performing model.

### 7. Model Evaluation

Models were evaluated using forecasting metrics and visual comparison between predicted and actual values.

### 8. Forecasting

Generate future crime predictions using the optimized ARIMAX model.

## 📈 Results

The ARIMAX model demonstrated improved forecasting performance by incorporating external variables into the prediction process. The project highlights the value of combining historical trends with additional explanatory variables for more accurate forecasting.

## 📌 Future Improvements

- Integrate weather data
- Include demographic information
- Compare with Prophet, XGBoost, and LSTM models
- Deploy as a Flask or Streamlit application
- Automate retraining using new crime data

---

## 📚 Key Skills Demonstrated

- Time Series Analysis
- Data Cleaning
- Exploratory Data Analysis
- Forecasting
- ARIMA & ARIMAX
- Model Evaluation
- Data Visualization
- Python Programming

---

## 👩🏽‍💻 Author

**Barbara Morara**
