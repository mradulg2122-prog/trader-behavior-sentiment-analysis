# Bitcoin Market Sentiment & Trader Behavior Analysis

## Project Overview

This project analyzes how **Bitcoin market sentiment** (Fear vs. Greed Index) influences trader behavior and performance on the **Hyperliquid decentralized exchange**.

The goal is to discover patterns that can help create smarter, evidence-backed trading strategies.

---

## Datasets

| File | Description | Rows |
|---|---|---|
| `fear_greed_index.csv` | Daily Bitcoin Fear & Greed Index (0–100 score + label) | ~2,600 |
| `historical_data.csv` | Individual trade records from Hyperliquid DEX | ~211,000 |

Both files are inside `data.zip`. The notebook extracts them automatically.

---

## Setup Instructions

### 1. Prerequisites — Install required libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 2. Place files

Put the following in the **same folder**:
```
data.zip                            ← the uploaded ZIP file
bitcoin_sentiment_analysis.ipynb   ← this notebook
```

### 3. Run the notebook

```bash
jupyter notebook bitcoin_sentiment_analysis.ipynb
```

Then run all cells: **Kernel → Restart & Run All**

---

## Libraries Used

| Library | Purpose |
|---|---|
| `pandas` | Data loading, cleaning, merging, feature engineering |
| `numpy` | Numerical operations |
| `matplotlib` | Chart creation |
| `seaborn` | Statistical visualization |
| `scikit-learn` | Random Forest model, train/test split, evaluation |

---

## Notebook Structure

| Section | Description |
|---|---|
| 1. Introduction | Project overview, research questions |
| 2. Data Loading | Extract ZIP, load both CSVs, inspect shape/types |
| 3. Data Cleaning | Missing values, duplicates, timestamp conversion, merge |
| 4. Feature Engineering | Win flag, sentiment broad, direction, daily/trader aggregates |
| 5. EDA | Fear vs Greed performance, behavior comparison (6+ charts) |
| 6. Segment Analysis | Frequency, profitability, size-based trader segments |
| 7. Strategy Recommendations | 3 data-backed trading strategies |
| 8. Bonus Model | Random Forest classifier — predict trade profitability |
| 9. Final Conclusion | Summary, limitations, next steps |

---

## Expected Outputs

### Charts (saved as PNG)
- `chart1_performance_fear_vs_greed.png` — PnL & Win Rate comparison
- `chart2_boxplot_pnl_sentiment.png` — PnL distribution boxplots
- `chart3_behavior_fear_vs_greed.png` — Trade frequency, size, L/S ratio
- `chart4_long_short_ratio_time.png` — L/S ratio over time
- `chart5_segment_comparison.png` — Trader segment performance
- `chart6_win_rate_distribution.png` — Win rate histogram
- `chart7_cumulative_pnl_fear_greed.png` — Cumulative PnL comparison
- `chart8_model_results.png` — Confusion matrix + feature importance

### Key Insights
1. Greed days produce higher average PnL per trade than Fear days
2. Win rate is higher on Greed days (more profitable trades)
3. Traders go more long on Greed days (Long/Short ratio increases)
4. High-Frequency traders accumulate more total PnL than Low-Frequency traders

### Trading Strategies
1. **Greed-Momentum Long Bias** — increase longs when FGI ≥ 60
2. **Fear-Day Capital Preservation** — reduce size when FGI ≤ 30
3. **High-Frequency Compounding Edge** — compound small wins at high frequency

---

## Assignment Coverage

| Requirement | Status |
|---|---|
| Part A — Data Preparation (all 5 steps) | ✅ Complete |
| Part B — Analysis (all 4 questions) | ✅ Complete |
| Part C — Strategy Output (3 strategies) | ✅ Complete |
| Bonus — Predictive Model (RandomForest) | ✅ Complete |
| 6+ Professional Charts | ✅ 8 charts |
| README.md | ✅ This file |

---

*Project completed as part of a Data Science internship assignment.*
