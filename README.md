\# Trader Performance vs Market Sentiment



Analysis of the relationship between Bitcoin market sentiment (Fear \& Greed Index) and trader performance using historical trade data from Hyperliquid.



\## Objective

Explore whether trader performance (PnL, win rate, volume) shifts with market sentiment, and identify patterns that could inform trading strategy.



\## Data

\- Historical trade data from Hyperliquid (211k+ trades, account level)

\- Bitcoin Fear \& Greed Index (daily sentiment classification, 2018-2025)



\## Approach

1\. Cleaned and aggregated trade data to daily-per-account level

2\. Merged with sentiment data on date (2,340 matched trader-days)

3\. Compared PnL, win rate, and volume across sentiment categories with visual EDA

4\. Tested for statistical significance using Mann-Whitney U tests

5\. Checked correlation between sentiment score and performance using Spearman correlation



\## Key Finding

Extreme Greed is the only sentiment state that shows a statistically significant difference in trader behavior. Traders show higher win rates but lower volume and fewer trades during Extreme Greed, suggesting selectivity rather than overtrading. Fear, Extreme Fear, Neutral, and Greed are not statistically distinguishable from each other.



Full write-up with all findings and limitations is in `Task.ipynb`.



\## Tools

Python, pandas, numpy, matplotlib, seaborn, scipy



\## Files

\- `Task.ipynb` - full analysis notebook with code, plots, and findings

