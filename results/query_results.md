# ASX 200 — SQL query results

### Q1. Sector performance leaderboard (1-year total return)

| sector_name            | companies | avg_1y_return_pct | best_pct | worst_pct |
| ---------------------- | --------- | ----------------- | -------- | --------- |
| Information Technology | 7         | 11.61             | 114.1    | -44.36    |
| Utilities              | 7         | 7.31              | 19.16    | -3.84     |
| Energy                 | 11        | 4.4               | 52.39    | -55.06    |
| Industrials            | 23        | 4.09              | 45.93    | -51.25    |
| Materials              | 47        | 3.73              | 62.59    | -71.11    |
| Consumer Staples       | 7         | 2.77              | 29.9     | -29.58    |
| Financials             | 36        | 1.32              | 48.48    | -71.48    |
| Healthcare             | 16        | -7.97             | 62.61    | -55.43    |

### Q2. Top 10 performers over the last year (RANK across the index)

| rank | code | company_name           | sector_name            | one_year_return_pct |
| ---- | ---- | ---------------------- | ---------------------- | ------------------- |
| 1    | CDA  | Codan                  | Information Technology | 114.1               |
| 2    | RHC  | Ramsay Health Care     | Healthcare             | 62.6                |
| 3    | ALK  | Alkane Resources       | Materials              | 62.6                |
| 4    | WAF  | West African Resources | Materials              | 57.4                |
| 5    | BSL  | BlueScope              | Materials              | 54.3                |
| 6    | STO  | Santos                 | Energy                 | 52.4                |
| 7    | NHC  | New Hope               | Energy                 | 52.0                |
| 8    | CPU  | Computershare          | Information Technology | 48.8                |

### Q3. Most volatile stocks — annualised volatility from daily returns (LAG + CTE)

| code | trading_days | annual_volatility_pct |
| ---- | ------------ | --------------------- |
| 4DX  | 254          | 102.8                 |
| CTD  | 254          | 100.3                 |
| TUA  | 254          | 93.4                  |
| EOS  | 254          | 90.6                  |
| ZIP  | 254          | 88.9                  |
| NXT  | 254          | 82.1                  |
| DRO  | 254          | 82.1                  |
| OBM  | 254          | 81.5                  |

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
| Materials              | 28                  |
| Industrials            | 15                  |
| Financials             | 15                  |
| Real Estate            | 13                  |
| Healthcare             | 8                   |
| Communication Services | 8                   |
| Energy                 | 6                   |
| Utilities              | 5                   |

### Q6. 52-week high proximity — how far each stock sits below its yearly peak

| code | company_name           | sector_name            | high_52w | latest_price | pct_below_high |
| ---- | ---------------------- | ---------------------- | -------- | ------------ | -------------- |
| TUA  | Tuas                   | Communication Services | 7.64     | 1.52         | -80.0          |
| LTR  | Liontown Resources     | Materials              | 2.64     | 0.56         | -78.6          |
| GQG  | GQG Partners           | Financials             | 1.75     | 0.43         | -75.2          |
| DYL  | Deep Yellow            | Energy                 | 2.91     | 0.76         | -74.1          |
| CIA  | Champion Iron          | Materials              | 6.59     | 1.71         | -74.0          |
| CTD  | Corporate Travel Manag | Consumer Discretionary | 16.07    | 4.43         | -72.4          |
| DRO  | Droneshield            | Industrials            | 4.74     | 1.37         | -71.1          |
| 4DX  | 4DMedical              | Healthcare             | 6.8      | 2.12         | -68.8          |

### Q7. Maximum drawdown per stock — running peak (window MAX) then deepest trough

| code | company_name           | max_drawdown_pct |
| ---- | ---------------------- | ---------------- |
| CTD  | Corporate Travel Manag | -87.6            |
| TUA  | Tuas                   | -83.6            |
| LTR  | Liontown Resources     | -80.5            |
| DYL  | Deep Yellow            | -78.7            |
| DRO  | Droneshield            | -78.1            |
| GQG  | GQG Partners           | -75.5            |
| CIA  | Champion Iron          | -75.2            |
| 4DX  | 4DMedical              | -70.1            |

### Q8. Average daily traded value by sector (liquidity, in actual A$) — JOIN + agg

| sector_name            | avg_daily_turnover_m_a |
| ---------------------- | ---------------------- |
| Information Technology | 50.29                  |
| Materials              | 49.8                   |
| Financials             | 46.83                  |
| Energy                 | 44.46                  |
| Healthcare             | 37.09                  |
| Consumer Staples       | 33.59                  |
| Communication Services | 28.19                  |
| Consumer Discretionary | 27.65                  |

### Q9. Risk-adjusted return by sector — return per unit of volatility

| sector_name            | avg_return_pct | avg_volatility_pct | return_per_unit_risk |
| ---------------------- | -------------- | ------------------ | -------------------- |
| Utilities              | 7.3            | 29.0               | 0.25                 |
| Information Technology | 11.6           | 56.3               | 0.21                 |
| Industrials            | 4.1            | 36.6               | 0.11                 |
| Energy                 | 4.4            | 43.3               | 0.1                  |
| Consumer Staples       | 2.8            | 29.2               | 0.09                 |
| Materials              | 3.7            | 49.8               | 0.07                 |
| Financials             | 1.3            | 30.8               | 0.04                 |
| Healthcare             | -8.0           | 42.4               | -0.19                |

### Q10. Market-cap leaders and their latest traded price

| code | company_name           | sector_name            | market_cap_b_aud | latest_price |
| ---- | ---------------------- | ---------------------- | ---------------- | ------------ |
| CBA  | Commonwealth Bank      | Financials             | 289.2            | 157.35       |
| BHP  | BHP                    | Materials              | 260.3            | 55.43        |
| WBC  | Westpac                | Financials             | 136.3            | 32.86        |
| ANZ  | Australia & New Zealan | Financials             | 110.4            | 36.81        |
| WES  | Wesfarmers             | Consumer Discretionary | 83.2             | 71.98        |
| MQG  | Macquarie Group        | Financials             | 78.4             | 223.15       |
| NAB  | National Australia Ban | Financials             | 69.8             | 34.91        |
| CSL  | CSL                    | Healthcare             | 67.4             | 192.46       |
