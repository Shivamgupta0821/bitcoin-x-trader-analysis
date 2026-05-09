# Bitcoin Sentiment × Trader Performance Analysis

A data science analysis exploring the relationship between Bitcoin market sentiment (Fear/Greed Index) and trader performance on Hyperliquid — uncovering hidden patterns to drive smarter trading strategies.

## Overview

This project merges two datasets to reveal how market sentiment influences trader behavior, win rates, position sizing, and profitability across 211,218 trades by 32 unique traders over a 2-year period (May 2023 – May 2025).

## Datasets

| Dataset | Source | Records |
|---|---|---|
| Bitcoin Fear/Greed Index | Alternative.me | 2,644 daily readings |
| Historical Trader Data | Hyperliquid | 211,218 trades · 32 traders |

## Key Findings

- **Fear = Highest Win Rate** — 88.6% close-trade win rate during Fear periods, with traders deploying their largest average position sizes ($7,816) — classic contrarian professional behavior
- **Extreme Greed = Highest PnL/Trade** — $67.9 average PnL per trade, but with the smallest position sizes ($3,112), suggesting market saturation
- **Sentiment Transitions are the Real Alpha** — Fear→Greed transitions yield $165.5 avg PnL/trade, nearly 3× the within-regime average
- **Greed is the Euphoria Trap** — lowest win rate of all sentiments (76.1%) despite positive market sentiment
- **@107 Contract** — deeply sentiment-sensitive: loses during Fear, generated $1.99M in a single Extreme Greed month (Dec 2024)
- **December 2024 Outlier** — one month alone accounted for ~30% of total 2-year profits ($3M of $10.25M)

## Sentiment Performance Summary

| Sentiment | Trades | Avg PnL/Trade | Win Rate | Avg Trade Size |
|---|---|---|---|---|
| Extreme Fear | 21,400 | $34.5 | 80.0% | $5,350 |
| Fear | 61,837 | $54.3 | 88.6% | $7,816 |
| Neutral | 37,686 | $34.3 | 83.0% | $4,783 |
| Greed | 50,303 | $42.7 | 76.1% | $5,737 |
| Extreme Greed | 39,992 | $67.9 | 87.4% | $3,112 |

## Top Sentiment Transitions by Avg PnL

| Transition | Avg PnL/Trade |
|---|---|
| Fear → Greed | $165.5 |
| Greed → Fear | $144.5 |
| Greed → Extreme Greed | $142.7 |
| Extreme Greed → Greed | $94.4 |
| Neutral → Greed | -$15.7 ⚠️ |

## Project Structure
