<div align="center">

# 📈 Stock Price Prediction Using Machine Learning

**A Streamlit web app that predicts prices for Amazon, Domino's, Bitcoin and Netflix with a Random Forest model and shows a 1 to 30 day forecast on an interactive chart.**

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?logo=streamlit&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-RandomForest-F7931E?logo=scikitlearn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-LSTM-FF6F00?logo=tensorflow&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-Charts-3F4F75?logo=plotly&logoColor=white)

🎓 *Final project for the University Artificial Intelligence (AI) Course Lab*

### 🚀 [Open the live demo](https://mdfarhadhossenimon.netlify.app/stock-prediction/)

Runs in your browser. The first load takes about 30 seconds.

</div>

---

## 📌 Overview

This project applies machine learning to historical market data to forecast asset prices. It uses a dataset of daily prices for **four assets** from **May 2013 to May 2019**:

| Ticker | Asset |
|---|---|
| `AMZN` | Amazon |
| `DPZ` | Domino's Pizza |
| `BTC` | Bitcoin |
| `NFLX` | Netflix |

You pick an asset, choose how many days ahead to forecast, and the app trains a model, reports its validation error, and plots the last three years of history next to the forecast.

## ✨ Features

- 🎯 **Choose the target asset**: AMZN, DPZ, BTC or NFLX
- 🗓️ **Forecast horizon slider**: 1 to 30 days, in the sidebar
- 🤖 **Random Forest regression** (100 trees) trained when the app starts
- 📏 **Validation score**: mean squared error on a 20% hold-out set
- 📈 **Interactive Plotly chart**: three years of history (solid line) plus forecast (dashed line)
- 🧪 **LSTM building blocks**: `model.py` contains Keras helpers for a deep learning version

## 🧠 How It Works

```text
stock_data.csv ──► features (DPZ, BTC, NFLX prices) ──► RandomForestRegressor ──► target price
                                                              │
                                                              ├─► validation MSE (80/20 split)
                                                              └─► N-day forecast ──► Plotly chart
```

1. **Load** `stock_data.csv` and index it by date.
2. **Features**: the prices of DPZ, BTC and NFLX are used to predict the chosen target column.
3. **Train / validate**: an 80/20 train-test split and a `RandomForestRegressor`.
4. **Forecast**: predictions for the next N days are plotted after the last known date.

`model.py` also provides an **LSTM pipeline** (60-day sliding window, two LSTM layers with dropout, RMSE metric) that you can use to experiment with deep learning.

> ⚠️ This is an educational project. Forecasts are not financial advice.

## 🛠️ Tech Stack

| Layer | Tools |
|---|---|
| Language | Python |
| Web UI | Streamlit |
| Data | Pandas, NumPy |
| Machine learning | scikit-learn (Random Forest) |
| Deep learning | TensorFlow / Keras (LSTM) |
| Visualization | Plotly, Matplotlib |

## 🚀 Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/MdFarhadHossenImon/Stock-Price-Prediction-Using-Machine-Learning.git
cd Stock-Price-Prediction-Using-Machine-Learning/Stock-Price-Prediction-Using-Machine-Learning-main

# 2. Create and activate a virtual environment
python -m venv env
source env/bin/activate        # Windows: env\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the app (from inside this folder, so stock_data.csv is found)
streamlit run main.py
```

The app opens at **http://localhost:8501**.

> 💡 Opening the repo in **GitHub Codespaces** sets everything up and starts the app for you through the included dev container.

## 📂 Project Structure

```text
Stock-Price-Prediction-Using-Machine-Learning/
├── .devcontainer/
│   └── devcontainer.json          # Codespaces / VS Code dev container setup
├── Stock-Price-Prediction-Using-Machine-Learning-main/
│   ├── main.py                    # Streamlit app: training, forecast and chart
│   ├── model.py                   # LSTM helpers: preprocess, build, train, predict, RMSE
│   ├── stock_data.csv             # Daily prices for AMZN, DPZ, BTC, NFLX (2013 to 2019)
│   └── requirements.txt           # Python dependencies
├── index.html                     # Runs the app in the browser with stlite
└── README.md
```

## 🔮 Future Scope

- 📡 Live data from a stock market API
- 🔁 Recursive, time-aware forecasting with lagged features
- 🤖 Wire the LSTM model into the web app and compare it with Random Forest

## 👨‍💻 Developers

| Name | Email | LinkedIn | GitHub |
|---|---|---|---|
| **Md Farhad Hossen Imon** | Farhadimon2@gmail.com | [LinkedIn](https://www.linkedin.com/in/md-farhad-hossen-imon-403a25259/) | [@MdFarhadHossenImon](https://github.com/MdFarhadHossenImon) |
| **Md. Iftaker Hossain** | mdhamim591@gmail.com | [LinkedIn](https://www.linkedin.com/in/ifhhamim/) | [@ifhhamim](https://github.com/ifhhamim) |

## 📜 License

This project is licensed under the MIT License.

<div align="center">

⭐ If you found this project useful, please give it a star!

</div>
