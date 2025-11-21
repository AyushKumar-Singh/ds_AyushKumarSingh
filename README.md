# 📊 Data Science Assignment – Web3 Trading Team

**Candidate:** Ayush Kumar Singh  
**Position:** Data Science – Web3 Trading Team  
**Date:** 2025  
**Drive:** https://drive.google.com/drive/folders/1noykQrj_dW64xzBS2tZEppscom0aNEPL?usp=sharing

---

## 📌 Project Overview

This project analyzes 211,218 Hyperliquid trades (2023–2025) combined with the Bitcoin Fear & Greed Index to understand sentiment-driven trading behavior, risk patterns, whale activity, and profitability dynamics.

The goal is to extract actionable trading insights that align or diverge from market sentiment.

---

## 🎯 Objectives

- Compare profitability across Fear vs Greed markets  
- Analyze risk behavior (fees, position size)  
- Study whale vs regular trader performance  
- Detect contrarian trading patterns  
- Perform statistical validation (t-tests)  
- Provide sentiment-aware strategy insights  

---

## 📂 Repository Structure

```

ds_AyushKumarSingh/
├── notebook_1.ipynb
├── notebook_2.ipynb
├── csv_files/
│   ├── historical_data.csv
│   ├── fear_greed_index.csv
│   ├── merged_cleaned_data.csv
│   ├── summary_statistics.csv
│   └── key_insights.csv
├── outputs/
│   ├── pnl_distribution.png
│   ├── profitability_analysis.png
│   ├── direction_by_sentiment.png
│   ├── direction_profitability.png
│   ├── volume_patterns.png
│   ├── whale_trader_analysis.png
│   ├── risk_behavior_analysis.png
│   ├── correlation_heatmap.png
│   ├── contrarian_behavior.png
│   ├── daily_pnl_trend.png
│   ├── top_traded_coins.png
│   └── avg_trade_size.png
├── ds_report.pdf
└── README.md

```

---

## 📊 Dataset Summary

### **Hyperliquid Trader Data**
- Records: **211,224**
- Cleaned Rows: **211,218**
- Unique Traders: **32**
- Date Range: **2023-05-01 → 2025-05-01**

### **Fear & Greed Index**
- Records: **2,644**
- Date Range: **2018-02-01 → 2025-05-02**
- Sentiments: Fear, Greed, Extreme Fear, Extreme Greed, Neutral

---

## 🔗 Google Colab Notebooks

| Notebook | Description | Link |
|---------|-------------|------|
| notebook_1.ipynb | Cleaning, preprocessing, EDA | [Add Your Link] |
| notebook_2.ipynb | Deep analysis & insights | [Add Your Link] |

---

## 🚀 How to Run

### **In Google Colab**
1. Open the Colab links  
2. Set runtime  
3. Run all cells  

### **Locally**
```bash
git clone https://github.com/AyushKumar-Singh/ds_AyushKumarSingh.git
cd ds_AyushKumarSingh
pip install -r requirements.txt
```

---

## 📈 Key Insights

### ⭐ Profitability (Fear vs Greed)

* Win Rate: **42.08% (Fear)** vs **38.48% (Greed)**
* Avg PnL: **$54.29 (Fear)** vs **$42.74 (Greed)**
* Total PnL: **$3.35M (Fear)** vs **$2.15M (Greed)**

### ⭐ Position Size

* Fear Avg Size: **$7,816**
* Greed Avg Size: **$5,736**
* **Statistically significant** (p < 0.00001)

### ⭐ Whale Trading

* Whale Threshold: **$73.5M volume**
* Whale Accounts: **4**
* Whales trade 2–3× larger but **do NOT outperform**

### ⭐ Contrarian Behavior

* 29/32 traders profitable (90.6%)
* Profitable traders:

  * **Long during Fear**
  * **Short during Greed**

### ⭐ Stats Tests

* PnL difference → **NOT significant (p=0.0594)**
* Position size → **Significant**

---

## 🛠️ Technologies Used

* Python, Pandas, NumPy
* Matplotlib, Seaborn
* SciPy
* Google Colab
* GitHub

---

## 📄 Deliverables

* notebook_1.ipynb
* notebook_2.ipynb
* ds_report.pdf
* csv_files/
* outputs/ (12 charts)
* README.md

---

## 👤 Author

**Ayush Kumar Singh**
LinkedIn: [Ayush Kumar Singh](https://www.linkedin.com/in/ayush-kumar-singh-3bbb82293/)
GitHub: [AyushKumar-Singh](https://github.com/AyushKumar-Singh)

---

