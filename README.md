# Macro Event Impact on Financial Markets

An event study of how markets reacted to US macro releases (FOMC, CPI, NFP) from 2018 to 2024, with a small ML layer to flag unusually large reactions.

## Question
Why do the same macro events sometimes barely move markets and sometimes move them a lot? I tested whether investor attention (Google search interest), surprise size and recent volatility help explain it.

## Key results
- 219 releases across 5 assets (S&P 500, US 10Y yield, EUR/USD, Gold, VIX), 1,095 event-asset rows.
- Attention is linked to outsized CPI reactions (Spearman r = 0.34, p = 0.002, n = 83 releases). FOMC and NFP show no significant link.
- Random Forest, validated on unseen 2023-24 data: F1 0.33 vs 0.0 for a majority-class baseline, matching 5-fold CV (0.34).
- Feature ablation: event type and volatility carry the signal. Attention adds no out-of-sample lift, so it is an association, not a predictor.
- Backtest on the held-out period: max drawdown -5.3% vs -8.6% for buy-and-hold, but a lower Sharpe (0.42 vs 1.30). Useful as a risk-avoidance signal, not as alpha.

![SHAP importance](images/shap_importance.png)
![Event vs asset reaction](images/event_asset_heatmap.png)

## Data
FOMC decisions (Federal Reserve, compiled manually), CPI and NFP (FRED), market prices (Yahoo Finance), Google Trends (manual CSV export, US, monthly).

## Method
1. `01_data_collection`: gather the four sources
2. `02_feature_engineering`: surprise proxy, event-day returns, trailing volatility, outsized/muted label, attention merge
3. `03_eda_analysis`: attention tests, event-by-asset reaction heatmap, COVID robustness check
4. `04_modeling_shap`: baseline, cross-validation, time-based split, SHAP, ablation, backtest

## Limitations
- No consensus forecasts (proprietary), so "surprise" is a prior-value naive forecast.
- CPI and NFP release dates are approximated from reference months.
- About 219 independent events, so the sample is small.
- Attention is monthly while reactions are daily.
- The backtest is simplified: no transaction costs or position sizing.

## How to run
pip install -r requirements.txt, then run the notebooks in order (01 to 04).

## Future work
ECB and RBI events, true consensus data, intraday data, weekly attention.