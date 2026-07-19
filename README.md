# 🚀 TSLA Stock Price Prediction using Machine Learning

A Machine Learning project that predicts **Tesla (TSLA) stock closing prices** using historical stock market data from Yahoo Finance. This project applies feature engineering and compares multiple regression models to evaluate prediction performance.

---

## 📌 Project Overview

This project uses historical Tesla stock data to build and compare machine learning models for stock price prediction. The dataset is downloaded directly from **Yahoo Finance** using the `yfinance` library.

The project includes:
- Data collection
- Data preprocessing
- Feature engineering
- Model training
- Model evaluation
- Feature importance visualization

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- yfinance

---

## 🤖 Machine Learning Models

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

---

## 📊 Features Used

The following features were created from historical stock prices:

- Previous Day Closing Price (`Close_Lag1`)
- Two-Day Previous Closing Price (`Close_Lag2`)
- 7-Day Moving Average (`MA7`)
- 21-Day Moving Average (`MA21`)

---

## 📈 Model Evaluation

The models are evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

---

## 📂 Project Structure

```
TSLA-Stock-Price-Prediction/
│
├── TSLA Stock Price Prediction.ipynb
├── README.md
├── requirements.txt
└──  .gitignore

```

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/KenilVegad/TSLA-Stock-Price-Prediction.git
```

Move to the project folder:

```bash
cd TSLA-Stock-Price-Prediction
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
TSLA Stock Price Prediction.ipynb
```

Run all cells.

---

## 📌 Future Improvements

- Predict future stock prices using LSTM
- Add technical indicators (RSI, MACD, Bollinger Bands)
- Deploy as a Streamlit web application
- Compare with XGBoost and LightGBM

---

## 👨‍💻 Author

**Kenil Vegad**

- GitHub: https://github.com/KenilVegad

