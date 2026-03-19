🚀 Stock Market Movement Prediction (CatBoost + Time-Series)

Predicting stock market direction isn’t about luck — it’s about understanding patterns hidden inside data.

This project is part of my #50DaysMLChallenge (Day 22) where I built a complete end-to-end pipeline to predict stock price movement (Up/Down) using a realistic synthetic dataset and CatBoost.

📊 Project Overview

This project focuses on:

Creating a realistic time-series stock dataset

Performing Exploratory Data Analysis (EDA)

Engineering powerful features

Training a high-performance ML model (CatBoost)

Evaluating performance using robust metrics

📁 Dataset

Instead of using a prebuilt dataset, I created a synthetic stock market dataset with 100,000+ rows.

Features include:

⏱️ Timestamp (1-minute intervals)

💰 OHLC Prices (Open, High, Low, Close)

📊 Volume

📈 Technical Indicators:

Moving Averages (MA5, MA10)

RSI

MACD

🎯 Target:

1 → Price goes UP (next timestep)

0 → Price goes DOWN

🔍 Exploratory Data Analysis (EDA)

Performed multiple visualizations to understand patterns:

Histogram (price distribution)

Scatter Plot (relationships between features)

Box Plot (outliers & spread)

Bar Plot (target comparison)

Heatmap (feature correlations)

Pairplot (feature interactions 🔥)

⚙️ Feature Engineering

Created advanced features to improve model performance:

Returns

Volatility

Price Range

Momentum

Volume Change

Lag Features (1, 2, 3, 5, 10 steps)

🤖 Model Used
🚀 CatBoost Classifier

Why CatBoost?

Handles complex patterns well

Works great with structured data

Requires minimal preprocessing

🔧 Hyperparameter Tuning:

RandomizedSearchCV

Tuned parameters:

Depth

Learning Rate

Iterations

L2 Regularization

Bagging Temperature

Random Strength

📈 Results

✅ Accuracy: High (depends on split & randomness)

✅ ROC-AUC: Strong performance for classification

🛠️ Tech Stack

Python 🐍

Pandas & NumPy

Seaborn & Matplotlib

Scikit-learn

CatBoost

💡 Key Learnings

Data understanding > Model selection

Feature engineering drives performance

Time-series problems need careful validation

Synthetic data can still teach real-world patterns

📌 Future Improvements

Add TimeSeriesSplit for better validation

Try XGBoost / LightGBM comparison

Add LSTM / Deep Learning model

Deploy as a web app

🤝 Connect With Me

If you’re also building in public or learning ML, let’s connect!

⭐ Support

If you found this useful:

⭐ Star this repo

🍴 Fork it

🔗 Share it
