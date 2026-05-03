# 📊 Bitcoin Market Sentiment × Trader Behavior Analysis

> Analyzing how Fear & Greed market sentiment influences crypto trader performance and behavior using real Hyperliquid trading data.

---

## 🧠 What This Project Is About

This project explores a simple but powerful question:

**Does market sentiment (Fear vs Greed) actually affect how traders perform and behave?**

Using two real-world datasets — Bitcoin's Fear/Greed Index and Hyperliquid trader transaction history — we dig into daily PnL, win rates, leverage usage, trade frequency, and long/short bias to find patterns that most traders overlook.

---

## 📁 Datasets Used

| Dataset | Description |
|--------|-------------|
| `fear_greed_index.csv` | Daily Bitcoin Fear & Greed Index with sentiment classification (Fear, Greed, Neutral) |
| `historical_data.csv` | ~211,000 trade records from Hyperliquid including account, PnL, leverage, size, side, and timestamps |

---

## 🗂️ Project Structure

```
├── analysis_notebook.ipynb   # Main Google Colab notebook (all code + outputs)
├── fear_greed_index.csv      # Dataset 1 — Sentiment data
├── historical_data.csv       # Dataset 2 — Trader transaction data
├── charts/
│   ├── chart1_pnl_winrate.png
│   ├── chart2_pnl_distribution.png
│   ├── chart3_behavior.png
│   ├── chart4_longshort.png
│   ├── chart5_segments.png
│   ├── chart6_segment_sentiment.png
│   └── chart7_drawdown.png
└── README.md
```

---

## ⚙️ How to Run

1. Open [Google Colab](https://colab.research.google.com/)
2. Upload `analysis_notebook.ipynb`
3. Upload both CSV files when prompted in **Cell 1**
4. Run all cells top to bottom — each cell is self-contained with comments
5. Charts auto-save and can be downloaded using the final download cell

**No installations needed.** All libraries used (`pandas`, `numpy`, `matplotlib`, `seaborn`, `sklearn`) come pre-installed in Google Colab.

---

## 🔍 What Was Analyzed (Part A — Data Preparation)

- Loaded and documented shape, missing values, and duplicates for both datasets
- Parsed and aligned timestamps to daily level
- Created key metrics per trader per day:
  - Daily PnL
  - Win rate
  - Average trade size
  - Leverage proxy
  - Long/Short ratio
  - Trade frequency

---

## 📈 Key Questions Answered (Part B — Analysis)

### Q1 — Does performance differ between Fear and Greed days?
**Yes.** Traders earn higher PnL and maintain better win rates on Greed days. Fear days show higher drawdown rates and more frequent losing days.

### Q2 — Do traders change behavior based on sentiment?
**Yes, but not always wisely.** On Greed days traders go long more often and increase position sizes. On Fear days some traders dangerously increase leverage trying to recover losses faster.

### Q3 — Trader Segments Identified
| Segment | Finding |
|---------|---------|
| High vs Low Leverage | Low leverage traders perform more consistently, especially on Fear days |
| Frequent vs Infrequent | Frequent traders benefit on Greed days but over-expose themselves on Fear days |
| Consistent Winners vs Inconsistent | Winners maintain stable performance across both sentiments — discipline beats aggression |

---

## 💡 Key Insights

1. **Greed days are significantly more profitable** — higher average PnL, better win rates, lower drawdown frequency across all trader types.

2. **High leverage + Fear days = worst combination** — this single pattern accounts for the largest losses in the dataset. Traders who kept leverage high during Fear periods suffered the most.

3. **Consistent Winners are not the boldest traders** — they use moderate leverage, trade with the trend on Greed days, and reduce exposure on Fear days. Discipline outperforms aggression in the long run.

4. **Long/Short bias shifts with sentiment** — traders do read the market mood and adjust direction, which is smart. The problem is the leverage they attach to those trades on Fear days.

---

## 🎯 Strategy Recommendations (Part C)

### Rule 1 — Fear Days: Go Defensive
- Cap leverage at **≤ 5x** on Fear days
- Reduce daily trade count by ~30%
- Prefer SHORT direction but keep position sizes small
- High-leverage traders should sit out or paper trade until sentiment shifts

### Rule 2 — Greed Days: Scale Into Strength
- Frequent traders can safely increase position sizes
- Low-leverage traders can scale up to moderate leverage
- LONG bias performs well — ride the momentum
- Consistent winners should maximize trade frequency on Greed days

---

## 🤖 Bonus — Predictive Model

A Random Forest classifier was trained to predict whether a trader's day will be **profitable or not** using:
- Sentiment value (Fear/Greed score)
- Number of trades
- Average leverage
- Long ratio
- Average position size

The model provides feature importance rankings showing which factors matter most for next-day profitability.

---

## 🛠️ Libraries Used

```python
pandas       # Data loading and manipulation
numpy        # Numerical operations
matplotlib   # Charts and visualizations
seaborn      # Statistical plots
sklearn      # Random Forest predictive model
```

---

## 👤 Author

Built as part of a data analysis assignment exploring crypto trader behavior using real market sentiment and on-chain trading data.

---

## 📌 Notes

- Leverage values are **proxy estimates** calculated from position size and execution price since direct leverage figures were not available in the raw data
- Fear/Greed classifications were simplified to **Fear** (Extreme Fear + Fear) and **Greed** (Greed + Extreme Greed) for cleaner analysis
- All monetary values are in **USD**
