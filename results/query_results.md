# ASX 200 — SQL query results

### Q1. Sector performance leaderboard (1-year total return)

| sector_name            | companies | avg_1y_return_pct | best_pct | worst_pct |
| ---------------------- | --------- | ----------------- | -------- | --------- |
| Utilities              | 7         | 9.7               | 33.55    | -3.88     |
| Industrials            | 23        | 7.91              | 55.26    | -38.15    |
| Information Technology | 7         | 7.63              | 99.5     | -43.44    |
| Energy                 | 11        | 5.22              | 57.22    | -63.41    |
| Financials             | 36        | 4.68              | 56.17    | -71.27    |
| Materials              | 47        | 3.59              | 72.56    | -68.72    |
| Consumer Staples       | 7         | 2.8               | 36.23    | -32.46    |
| Healthcare             | 16        | -7.78             | 56.22    | -55.53    |

### Q2. Top 10 performers over the last year (RANK across the index)

| rank | code | company_name         | sector_name            | one_year_return_pct |
| ---- | ---- | -------------------- | ---------------------- | ------------------- |
| 1    | CDA  | Codan                | Information Technology | 99.5                |
| 2    | ALK  | Alkane Resources     | Materials              | 72.6                |
| 3    | STO  | Santos               | Energy                 | 57.2                |
| 4    | RHC  | Ramsay Health Care   | Healthcare             | 56.2                |
| 5    | QBE  | QBE Insurance        | Financials             | 56.2                |
| 6    | REH  | Reece Group          | Industrials            | 55.3                |
| 7    | BSL  | BlueScope            | Materials              | 54.8                |
| 8    | PDI  | Predictive Discovery | Materials              | 53.0                |

### Q3. Most volatile stocks — annualised volatility from daily returns (LAG + CTE)

| code | trading_days | annual_volatility_pct |
| ---- | ------------ | --------------------- |
| 4DX  | 254          | 105.8                 |
| CTD  | 254          | 99.9                  |
| EOS  | 254          | 95.6                  |
| TUA  | 254          | 93.3                  |
| ZIP  | 254          | 88.5                  |
| DRO  | 254          | 85.4                  |
| NXT  | 254          | 82.1                  |
| OBM  | 254          | 81.6                  |

### Q4. Biggest single-day moves using LAG (adjusted, so splits don't show up)

| code | company_name           | trade_date | day_change_pct |
| ---- | ---------------------- | ---------- | -------------- |
| CTD  | Corporate Travel Manag | 2026-09-03 | -85.6          |
| TUA  | Tuas                   | 2026-05-18 | -62.8          |
| NXT  | NextDC                 | 2026-11-04 | 50.8           |
| NXT  | NextDC                 | 2026-10-20 | -41.7          |
| COH  | Cochlear               | 2026-04-22 | -40.7          |
| GDG  | Generation Development | 2026-07-23 | 37.1           |
| SDF  | Steadfast Group        | 2026-06-10 | 36.2           |
| 4DX  | 4DMedical              | 2026-03-24 | 34.6           |

### Q5. Momentum — count of stocks above their 50-day moving average, by sector

| sector_name            | stocks_above_50d_ma |
| ---------------------- | ------------------- |
| Materials              | 25                  |
| Financials             | 22                  |
| Industrials            | 15                  |
| Real Estate            | 14                  |
| Communication Services | 8                   |
| Healthcare             | 7                   |
| Utilities              | 6                   |
| Energy                 | 6                   |

### Q6. 52-week high proximity — how far each stock sits below its yearly peak

| code | company_name           | sector_name            | high_52w | latest_price | pct_below_high |
| ---- | ---------------------- | ---------------------- | -------- | ------------ | -------------- |
| LTR  | Liontown Resources     | Materials              | 2.64     | 0.51         | -80.6          |
| TUA  | Tuas                   | Communication Services | 7.64     | 1.52         | -80.1          |
| DYL  | Deep Yellow            | Energy                 | 2.91     | 0.68         | -76.8          |
| GQG  | GQG Partners           | Financials             | 1.75     | 0.44         | -74.8          |
| DRO  | Droneshield            | Industrials            | 4.74     | 1.3          | -72.5          |
| CIA  | Champion Iron          | Materials              | 6.59     | 1.9          | -71.2          |
| CTD  | Corporate Travel Manag | Consumer Discretionary | 16.07    | 4.68         | -70.9          |
| 4DX  | 4DMedical              | Healthcare             | 6.8      | 2.15         | -68.4          |

### Q7. Maximum drawdown per stock — running peak (window MAX) then deepest trough

| code | company_name           | max_drawdown_pct |
| ---- | ---------------------- | ---------------- |
| CTD  | Corporate Travel Manag | -87.6            |
| TUA  | Tuas                   | -83.6            |
| LTR  | Liontown Resources     | -80.6            |
| DYL  | Deep Yellow            | -78.7            |
| DRO  | Droneshield            | -78.1            |
| CIA  | Champion Iron          | -75.2            |
| GQG  | GQG Partners           | -74.8            |
| 4DX  | 4DMedical              | -70.1            |

### Q8. Average daily traded value by sector (liquidity, in actual A$) — JOIN + agg

| sector_name            | avg_daily_turnover_m_a |
| ---------------------- | ---------------------- |
| Information Technology | 49.71                  |
| Materials              | 49.61                  |
| Financials             | 46.49                  |
| Energy                 | 44.12                  |
| Healthcare             | 36.91                  |
| Consumer Staples       | 32.93                  |
| Communication Services | 28.07                  |
| Consumer Discretionary | 27.54                  |

### Q9. Risk-adjusted return by sector — return per unit of volatility

| sector_name            | avg_return_pct | avg_volatility_pct | return_per_unit_risk |
| ---------------------- | -------------- | ------------------ | -------------------- |
| Utilities              | 9.7            | 28.6               | 0.34                 |
| Industrials            | 7.9            | 36.9               | 0.21                 |
| Financials             | 4.7            | 30.6               | 0.15                 |
| Information Technology | 7.6            | 56.2               | 0.14                 |
| Energy                 | 5.2            | 43.0               | 0.12                 |
| Consumer Staples       | 2.8            | 28.9               | 0.1                  |
| Materials              | 3.6            | 49.9               | 0.07                 |
| Healthcare             | -7.8           | 42.4               | -0.18                |

### Q10. Market-cap leaders and their latest traded price

| code | company_name           | sector_name            | market_cap_b_aud | latest_price |
| ---- | ---------------------- | ---------------------- | ---------------- | ------------ |
| CBA  | Commonwealth Bank      | Financials             | 289.2            | 170.09       |
| BHP  | BHP                    | Materials              | 260.3            | 56.36        |
| WBC  | Westpac                | Financials             | 136.3            | 36.37        |
| ANZ  | Australia & New Zealan | Financials             | 110.4            | 39.57        |
| WES  | Wesfarmers             | Consumer Discretionary | 83.2             | 74.79        |
| MQG  | Macquarie Group        | Financials             | 78.4             | 233.33       |
| NAB  | National Australia Ban | Financials             | 69.8             | 37.47        |
| CSL  | CSL                    | Healthcare             | 67.4             | 194.04       |
