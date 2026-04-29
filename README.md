# 🥇 Gold Price Prediction using Machine Learning

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.0%2B-orange?logo=scikit-learn)
![License](https://img.shields.io/badge/License-MIT-green.svg)

## 📖 Overview
This project aims to predict the price of Gold based on historical data and related financial indicators using Machine Learning Regression techniques. Gold prices are influenced by various factors such as stock market performance, oil prices, silver prices, and currency exchange rates. This model leverages these correlations to forecast future gold prices.

## 🚀 Features
- **Data Preprocessing:** Handling missing values and feature scaling.
- **Exploratory Data Analysis (EDA):** Visualizing correlations between gold prices and other financial assets.
- **Model Training:** Implementation of Linear Regression (and potentially Lasso/Ridge) algorithms.
- **Performance Evaluation:** Accuracy assessment using Mean Absolute Error (MAE), Mean Squared Error (MSE), and R2 Score.
- **Prediction:** Capability to predict gold prices based on new input data.

## 🛠️ Tech Stack
- **Language:** Python 3.x
- **Libraries:**
  - `pandas` (Data Manipulation)
  - `numpy` (Numerical Computing)
  - `matplotlib` & `seaborn` (Data Visualization)
  - `scikit-learn` (Machine Learning Models)
- **Environment:** Jupyter Notebook / Google Colab

## 📊 Dataset
The dataset contains historical financial data including:
- **SPX:** S&P 500 Index
- **USO:** Oil ETF
- **SLV:** Silver ETF
- **EUR/USD:** Euro to Dollar Exchange Rate
- **GLD:** Gold ETF (Target Variable)

*Dataset : https://www.kaggle.com/datasets/altruistdelhite04/gold-price-data*


## ⚙️ Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Vedhinee/Gold-Price-Prediction.git
   cd Gold-Price-Prediction
   ```
2. Create a virtual environment (Optional but recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
3. Install dependencies:
   ``` bash
   pip install -r requirements.txt
   ```
4. Run the Notebook: Open the Jupyter Notebook located in the notebooks/ folder and run the cells sequentially.
   ```bash
   jupyter notebook notebooks/Gold_Price_Prediction.ipynb
  

📈 Model Performance
```
  Metric	                Training Testing
  R² Score	                0.9985	  0.9889
  MAE (Mean Absolute Error)	0.4903	  1.3376
  MSE (Mean Squared Error)	0.8367	  5.8310
```

