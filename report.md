# Primetrade.ai Data Science Assignment Report

## Objective

Analyze the relationship between Bitcoin Fear & Greed sentiment and Hyperliquid trader performance using the provided datasets.

## Data Preparation

The analysis used:

- `data/fear_greed_index.csv`
- `data/historical_data.csv`

Cleaning steps applied:

- Standardized column names
- Converted date and timestamp columns to datetime
- Coerced numeric fields to numeric types
- Removed duplicates
- Merged the datasets on the daily trade date
- Dropped one unmatched trader date (`2024-10-26`) that did not exist in the sentiment file

## Dataset Limitations

**Dataset Limitation**

The provided historical trading dataset does not contain a `leverage` column. Therefore, leverage-based analysis (such as leverage vs. profit or leverage distribution) cannot be performed without making unsupported assumptions. To maintain analytical integrity, this analysis has been intentionally excluded instead of estimating or fabricating leverage values.

## Key Findings

### Sentiment vs Performance

Fear has the highest total closed PnL at **3.36M** because it also has the highest trade volume. Extreme Greed has the best average PnL per trade at **67.89** and the highest win rate at **46.49%**.

### Profit / Loss Behavior

Overall, **41.13%** of rows are profitable, **8.30%** are losing, and **50.57%** are breakeven. The large breakeven share suggests many rows are operational or zero-PnL events rather than simple realized closes.

### Long vs Short

Short trades slightly outperform Long trades in total PnL: **3.70M** for Short versus **3.62M** for Long. The historical file also includes a meaningful `Other` bucket because the direction field contains event-like states beyond plain long/short execution.

### Most Traded Symbols

The most traded symbols are:

- HYPE: 68,005 trades
- @107: 29,992 trades
- BTC: 26,064 trades
- ETH: 11,158 trades
- SOL: 10,691 trades

In total PnL terms, @107 leads with **2.78M**, followed by HYPE, SOL, ETH, and BTC.

### Top Traders

The best account in the dataset generates **2.14M** total PnL. Only three accounts finish negative overall, which indicates that profitability is concentrated in a small number of winners.

### Sentiment Strength vs Daily PnL

The correlation between daily Fear & Greed value and daily closed PnL is **-0.08**, which is weak and slightly negative. This means sentiment intensity alone is not a strong linear predictor of daily trader profit.

## Business Recommendations

1. Use sentiment as a contextual filter, not a standalone signal.
2. Favor symbol-level analysis over sentiment-only decisions, because symbol selection shows stronger variation in outcomes.
3. Study the few consistently profitable accounts for execution and sizing patterns.
4. Treat high-volatility sentiment regimes carefully, especially Greed and Extreme Fear, where loss rates are higher.
5. If additional risk fields become available later, merge them at the trade level and test whether risk-adjusted returns improve in specific sentiment regimes.

## Outputs

The notebook saves charts in `outputs/charts` and exports the cleaned merged dataset to `outputs/merged_cleaned_dataset.csv`.
