# 📘 Sentiment-Aligned Trader Behavior Analysis

## 📌 Project Overview

This project analyzes how **cryptocurrency trader behavior** changes under different **market sentiment regimes (Fear vs Greed)**.By combining **account-level trading data** with the **Bitcoin Fear & Greed Index**, the study evaluates how sentiment influences:

- Trade size
- Profitability
- Win rates
- Risk exposure
- Smart trader behavior

All experiments were executed using **Python in Google Colab**.

---

## 🎯 Objective

To understand whether trader actions **align or diverge** from overall market sentiment and to derive insights that can help in:

- Risk management
- Strategy design
- Position sizing decisions

---

## 📂 Datasets Used

### 1️⃣ Hyperliquid Trader Dataset

Account-level historical trade execution data containing:

- `account`
- `coin`
- `side`
- `execution_price`
- `size_tokens`
- `size_usd`
- `closed_pnl`
- `timestamp_ist`

### 2️⃣ Bitcoin Fear & Greed Index

Daily market sentiment data:

- `date`
- `classification` (Fear / Greed)
- `sentiment_binary` (0 = Fear, 1 = Greed)

---

## 🔄 Data Merging Logic

- Converted `timestamp_ist` to daily dates (IST)
- Normalized sentiment data to daily format
- Merged datasets using date-level alignment
- Only overlapping dates were retained

---

## 🛠 Methodology

### 🔹 Data Preprocessing

- Timestamp conversion to IST
- Column standardization
- Data cleaning & type casting
- Removal of inconsistent records

### 🔹 Feature Engineering

- `notional_usd`
- `trade_value_tokens`
- Profitability buckets:
  - ≤ -100
  - -100 to -10
  - -10 to 0
  - 0 to 10
  - 10 to 100
  - > 100
    >

### 🔹 KPIs Computed

For each sentiment regime (Fear & Greed):

- Total number of trades
- Unique accounts
- Average trade size (USD & tokens)
- Average execution price
- Win rate (%)
- Mean & median PnL
- 95th percentile gains & losses
- Total USD traded

---

## 📊 Key Insights

### 📉 Trade Size Behavior

- Larger USD trade sizes observed during **Greed**
- Smaller, conservative trades during **Fear**

### 💰 Profitability Patterns

- Win rates vary significantly between Fear and Greed periods
- Greed periods show higher volatility in PnL
- Fear periods reflect cautious or panic-driven behavior

### 📈 PnL vs Trade Size

- Large trades exhibit **high PnL volatility**
- Small trades cluster near zero PnL (low-risk behavior)

### 🪙 Coin-Level Analysis

- Top traded coins show:
  - Variation in trade sizes
  - Different win rates across sentiment regimes
  - Risk-on behavior during Greed

### 🧠 Smart Trader Analysis

- Smart traders defined as:
  > **Win rate ≥ 55%**
  >
- Findings:
  - Consistent PnL across both Fear & Greed
  - Reduced drawdowns during Fear compared to other traders

---

## 📌 Summary

- Market sentiment has a **strong influence** on trading behavior
- Fear → reduced exposure and lower risk
- Greed → higher notional size and volatility
- Smart traders outperform consistently across regimes

---

## ✅ Recommendations

- Scale position sizes using sentiment indicators
- Reduce USD exposure during Fear
- Apply risk throttles to prevent oversized Greed trades
- Use sentiment-aware automated trading strategies

---

## 📁 Project Outputs

### 📊 Visualizations

- `trade_size_tokens_by_sentiment.png`
- `avg_usd_size_by_sentiment.png`
- `winrate_by_sentiment.png`
- `pnl_vs_size_usd.png`

### 📄 Data Files

- `kpis_by_sentiment.csv`
- `account_stats.csv`
- `summary_kpis.json`

---

## 🧰 Tech Stack

- Python
- Pandas, NumPy
- Matplotlib / Seaborn
- Google Colab

---

## 👩‍💻 Author

**Himasri Pithani**
B.Tech (CSE – AI & Data Science)
Aspiring Data Analyst / Data Scientist

---

⭐ *If you find this project insightful, feel free to star the repository!*
