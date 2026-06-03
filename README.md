# Task-2-Predict-Future-Stock-Prices-Short-Term
Tesla Stock Price Prediction

# Tesla (TSLA) Stock Price Prediction

## 🎯 Task Objective
The goal of this project is to predict the **next-day closing price** of Tesla (TSLA) stock using historical market data. This is a short-term forecasting task designed to demonstrate time-series data handling and regression modeling techniques.

## 📊 Dataset
- **Source**: Yahoo Finance via the `yfinance` API.
- **Timeline**: January 2020 to Present.
- **Features**: Open, High, Low, and Volume.
- **Target Variable**: The next day's 'Close' price (created via feature engineering/shifting).

## 🛠️ Models Applied
- **Algorithm**: Linear Regression (Scikit-Learn).
- **Approach**: Supervised Learning (Regression).
- **Data Split**: 80% Training data, 20% Testing data (Sequential/Time-series split).

## 📈 Key Results and Findings
- **Evaluation Metrics**:
  - **Mean Absolute Error (MAE)**: Approximately 10.97 (indicates the average dollar amount the prediction deviates from the actual price).
  - **Mean Squared Error (MSE)**: Approximately 200.00.
- **Insights**:
  - The model serves as an effective **baseline**, successfully capturing the general momentum and long-term trends of the stock.
  - **Limitations**: Since Linear Regression assumes a linear relationship, it is limited in predicting extreme market volatility and sudden price shifts caused by external 'noise' like news, sentiment, or macroeconomic events.

## 🚀 How to Run
1. Install dependencies: `pip install yfinance pandas matplotlib scikit-learn`.
2. Run the Jupyter Notebook to fetch live data and train the model.
