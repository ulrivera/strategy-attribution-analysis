# Capital Allocation Simulator: RSIReversion Strategy

## Business Context
I tried to simulate a real-world Investment Committee decision: Should we allocate $5M to a mean-reversion strategy on AAPL?

## KPIs
Non-negotiable criteria:
1. Profit Factor per Direction (> 1.3 required for Longs AND Shorts)
2. Alpha Statistical Significance (p-value of intercept < 0.05 vs SPY)
3. Regime Stability (Positive returns in ≥ 3 out of 4 market regimes)

## Why This Matters
Which strategy generates value. If 90% of PnL comes from Longs, the strategy is just a leveraged bull bet.

## DataVis
- Distribution of PnL → Shorts have fat tails on the negative side.
- Alpha Scatter Plot → The intercept is not statistically significant (p=0.23).
- Regime Bar Chart → Only 2 out of 4 regimes are profitable.

## Recommendation
Reject capital allocation and take actions:
1. Pause Short signals (PF < 1).
2. Backtest on 10 more assets.
3. Re-evaluate in 90 days.

## Stack
Python, Pandas, Statsmodels, Matplotlib, Seaborn.

*This is my learning journy, I'm a self-taught quant enthusiast. This is my attempt to apply institutional-grade frameworks to public data. Feedback and PRs are welcome!*