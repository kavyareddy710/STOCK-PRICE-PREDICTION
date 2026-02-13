# 📈 Stock Price Prediction using Multi-Feature LSTM

---

## 💡 Project Goal

The primary goal of this project is to build a robust deep learning model to predict the next day's closing price of a stock.  

While simple models often rely on a single feature (e.g., historical closing prices), this project explores a more advanced approach by incorporating a wider range of market data to improve prediction accuracy.

---

## 📊 The Workflow: A Step-by-Step Breakdown

This project follows a standard machine learning workflow, with specific considerations for time-series data.  

The entire process is contained within the provided Google Colab Notebook.

---

## 🧩 Step 1: Data Acquisition & Initial Exploration

- **Tool Used:** `yfinance`
- **Dataset:** Tesla (TSLA)
- **Time Range:** January 1, 2010 – January 1, 2020
- **Purpose:** Collect 10 years of historical stock data.

---

## 🔍 Step 2: Data Preprocessing

- Handling missing values  
- Feature scaling using MinMaxScaler  
- Creating time-series sequences  
- Train/Test split  

---

## 🤖 Step 3: Model Building

- Multi-Feature LSTM Architecture
- Input: Open, High, Low, Close, Volume
- Optimizer: Adam
- Loss Function: Mean Squared Error

---

## 📈 Step 4: Model Evaluation

- RMSE (Root Mean Squared Error)
- Loss Curve Visualization
- Actual vs Predicted Graph

---

## 🖼 Results

### Closing Price Visualization
![Closing Price](Tesla_closing_Price.png)

### Prediction Results
![Prediction Results](Tesla_prediction_results.png)

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- TensorFlow / Keras
- yfinance

---

## 🚀 How to Run

```bash
pip install -r requirements.txt
