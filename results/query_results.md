# ASX 200 — SQL query results

### Q1. Sector performance leaderboard (1-year total return)

| sector_name            | companies | avg_1y_return_pct | best_pct | worst_pct |
| ---------------------- | --------- | ----------------- | -------- | --------- |
| Information Technology | 7         | 11.31             | 112.73   | -44.39    |
| Utilities              | 7         | 7.54              | 21.08    | -4.1      |
| Energy                 | 11        | 3.81              | 51.11    | -55.54    |
| Industrials            | 23        | 3.61              | 42.48    | -52.49    |
| Consumer Staples       | 7         | 3.06              | 29.53    | -28.31    |
| Materials              | 47        | 2.54              | 61.25    | -71.67    |
| Financials             | 36        | 1.07              | 48.53    | -72.66    |
| Healthcare             | 16        | -8.07             | 61.42    | -55.43    |

### Q2. Top 10 performers over the last year (RANK across the index)

| rank | code | company_name           | sector_name            | one_year_return_pct |
| ---- | ---- | ---------------------- | ---------------------- | ------------------- |
| 1    | CDA  | Codan                  | Information Technology | 112.7               |
| 2    | RHC  | Ramsay Health Care     | Healthcare             | 61.4                |
| 3    | ALK  | Alkane Resources       | Materials              | 61.2                |
| 4    | WAF  | West African Resources | Materials              | 57.2                |
| 5    | BSL  | BlueScope              | Materials              | 52.4                |
| 6    | STO  | Santos                 | Energy                 | 51.1                |
| 7    | NHC  | New Hope               | Energy                 | 50.6                |
| 8    | QBE  | QBE Insurance          | Financials             | 48.5                |

### Q3. Most volatile stocks — annualised volatility from daily returns (LAG + CTE)

| code | trading_days | annual_volatility_pct |
| ---- | ------------ | --------------------- |
| 4DX  | 254          | 102.8                 |
| CTD  | 254          | 100.3                 |
| TUA  | 254          | 93.4                  |
| EOS  | 254          | 90.2                  |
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
| Materials              | 25                  |
| Industrials            | 16                  |
| Financials             | 15                  |
| Real Estate            | 12                  |
| Healthcare             | 8                   |
| Communication Services | 7                   |
| Utilities              | 6                   |
| Information Technology | 5                   |

### Q6. 52-week high proximity — how far each stock sits below its yearly peak

| code | company_name           | sector_name            | high_52w | latest_price | pct_below_high |
| ---- | ---------------------- | ---------------------- | -------- | ------------ | -------------- |
| TUA  | Tuas                   | Communication Services | 7.64     | 1.51         | -80.3          |
| LTR  | Liontown Resources     | Materials              | 2.64     | 0.55         | -79.4          |
| GQG  | GQG Partners           | Financials             | 1.75     | 0.42         | -76.2          |
| CIA  | Champion Iron          | Materials              | 6.59     | 1.68         | -74.5          |
| DYL  | Deep Yellow            | Energy                 | 2.91     | 0.75         | -74.3          |
| CTD  | Corporate Travel Manag | Consumer Discretionary | 16.07    | 4.46         | -72.2          |
| DRO  | Droneshield            | Industrials            | 4.74     | 1.33         | -71.8          |
| 4DX  | 4DMedical              | Healthcare             | 6.8      | 2.05         | -69.9          |

### Q7. Maximum drawdown per stock — running peak (window MAX) then deepest trough

| code | company_name           | max_drawdown_pct |
| ---- | ---------------------- | ---------------- |
| CTD  | Corporate Travel Manag | -87.6            |
| TUA  | Tuas                   | -83.6            |
| LTR  | Liontown Resources     | -80.5            |
| DYL  | Deep Yellow            | -78.7            |
| DRO  | Droneshield            | -78.1            |
| GQG  | GQG Partners           | -76.2            |
| CIA  | Champion Iron          | -75.2            |
| 4DX  | 4DMedical              | -70.1            |

### Q8. Average daily traded value by sector (liquidity, in actual A$) — JOIN + agg

| sector_name            | avg_daily_turnover_m_a |
| ---------------------- | ---------------------- |
| Information Technology | 50.14                  |
| Materials              | 49.68                  |
| Financials             | 46.67                  |
| Energy                 | 44.34                  |
| Healthcare             | 37.0                   |
| Consumer Staples       | 33.43                  |
| Communication Services | 28.12                  |
| Consumer Discretionary | 27.56                  |

### Q9. Risk-adjusted return by sector — return per unit of volatility

| sector_name            | avg_return_pct | avg_volatility_pct | return_per_unit_risk |
| ---------------------- | -------------- | ------------------ | -------------------- |
| Utilities              | 7.5            | 29.0               | 0.26                 |
| Information Technology | 11.3           | 56.3               | 0.2                  |
| Industrials            | 3.6            | 36.6               | 0.1                  |
| Consumer Staples       | 3.1            | 29.2               | 0.1                  |
| Energy                 | 3.8            | 43.3               | 0.09                 |
| Materials              | 2.5            | 49.8               | 0.05                 |
| Financials             | 1.1            | 30.8               | 0.03                 |
| Healthcare             | -8.1           | 42.4               | -0.19                |

### Q10. Market-cap leaders and their latest traded price

| code | company_name           | sector_name            | market_cap_b_aud | latest_price |
| ---- | ---------------------- | ---------------------- | ---------------- | ------------ |
| CBA  | Commonwealth Bank      | Financials             | 289.2            | 157.79       |
| BHP  | BHP                    | Materials              | 260.3            | 54.88        |
| WBC  | Westpac                | Financials             | 136.3            | 32.95        |
| ANZ  | Australia & New Zealan | Financials             | 110.4            | 36.91        |
| WES  | Wesfarmers             | Consumer Discretionary | 83.2             | 71.84        |
| MQG  | Macquarie Group        | Financials             | 78.4             | 221.28       |
| NAB  | National Australia Ban | Financials             | 69.8             | 34.8         |
| CSL  | CSL                    | Healthcare             | 67.4             | 191.89       |
