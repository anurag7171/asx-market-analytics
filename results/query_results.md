# ASX 200 — SQL query results

### Q1. Sector performance leaderboard (1-year total return)

| sector_name            | companies | avg_1y_return_pct | best_pct | worst_pct |
| ---------------------- | --------- | ----------------- | -------- | --------- |
| Information Technology | 7         | 10.41             | 113.17   | -44.67    |
| Utilities              | 7         | 7.71              | 23.68    | -5.17     |
| Industrials            | 23        | 5.9               | 46.68    | -41.2     |
| Energy                 | 11        | 4.63              | 49.55    | -57.63    |
| Consumer Staples       | 7         | 3.47              | 31.69    | -31.26    |
| Financials             | 36        | 3.05              | 50.1     | -72.35    |
| Materials              | 47        | 1.4               | 62.05    | -72.4     |
| Healthcare             | 16        | -7.61             | 61.03    | -55.25    |

### Q2. Top 10 performers over the last year (RANK across the index)

| rank | code | company_name           | sector_name            | one_year_return_pct |
| ---- | ---- | ---------------------- | ---------------------- | ------------------- |
| 1    | CDA  | Codan                  | Information Technology | 113.2               |
| 2    | ALK  | Alkane Resources       | Materials              | 62.0                |
| 3    | RHC  | Ramsay Health Care     | Healthcare             | 61.0                |
| 4    | BSL  | BlueScope              | Materials              | 52.3                |
| 5    | WAF  | West African Resources | Materials              | 51.5                |
| 6    | QBE  | QBE Insurance          | Financials             | 50.1                |
| 7    | STO  | Santos                 | Energy                 | 49.5                |
| 8    | CPU  | Computershare          | Information Technology | 49.4                |

### Q3. Most volatile stocks — annualised volatility from daily returns (LAG + CTE)

| code | trading_days | annual_volatility_pct |
| ---- | ------------ | --------------------- |
| 4DX  | 254          | 105.1                 |
| CTD  | 254          | 100.0                 |
| TUA  | 254          | 93.4                  |
| EOS  | 254          | 91.7                  |
| ZIP  | 254          | 88.9                  |
| DRO  | 254          | 85.0                  |
| NXT  | 254          | 82.2                  |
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
| Materials              | 24                  |
| Industrials            | 19                  |
| Financials             | 17                  |
| Real Estate            | 14                  |
| Healthcare             | 9                   |
| Communication Services | 8                   |
| Consumer Discretionary | 7                   |
| Utilities              | 6                   |

### Q6. 52-week high proximity — how far each stock sits below its yearly peak

| code | company_name           | sector_name            | high_52w | latest_price | pct_below_high |
| ---- | ---------------------- | ---------------------- | -------- | ------------ | -------------- |
| LTR  | Liontown Resources     | Materials              | 2.64     | 0.52         | -80.4          |
| TUA  | Tuas                   | Communication Services | 7.64     | 1.51         | -80.2          |
| GQG  | GQG Partners           | Financials             | 1.75     | 0.43         | -75.2          |
| CIA  | Champion Iron          | Materials              | 6.59     | 1.67         | -74.6          |
| DYL  | Deep Yellow            | Energy                 | 2.91     | 0.75         | -74.2          |
| DRO  | Droneshield            | Industrials            | 4.74     | 1.35         | -71.5          |
| CTD  | Corporate Travel Manag | Consumer Discretionary | 16.07    | 4.91         | -69.4          |
| 4DX  | 4DMedical              | Healthcare             | 6.8      | 2.1          | -69.2          |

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
| Information Technology | 49.96                  |
| Materials              | 49.65                  |
| Financials             | 46.56                  |
| Energy                 | 44.23                  |
| Healthcare             | 36.94                  |
| Consumer Staples       | 33.26                  |
| Communication Services | 28.08                  |
| Consumer Discretionary | 27.52                  |

### Q9. Risk-adjusted return by sector — return per unit of volatility

| sector_name            | avg_return_pct | avg_volatility_pct | return_per_unit_risk |
| ---------------------- | -------------- | ------------------ | -------------------- |
| Utilities              | 7.7            | 28.9               | 0.27                 |
| Information Technology | 10.4           | 56.3               | 0.18                 |
| Industrials            | 5.9            | 36.8               | 0.16                 |
| Consumer Staples       | 3.5            | 29.1               | 0.12                 |
| Energy                 | 4.6            | 43.1               | 0.11                 |
| Financials             | 3.0            | 30.7               | 0.1                  |
| Materials              | 1.4            | 49.8               | 0.03                 |
| Healthcare             | -7.6           | 42.6               | -0.18                |

### Q10. Market-cap leaders and their latest traded price

| code | company_name           | sector_name            | market_cap_b_aud | latest_price |
| ---- | ---------------------- | ---------------------- | ---------------- | ------------ |
| CBA  | Commonwealth Bank      | Financials             | 289.2            | 165.0        |
| BHP  | BHP                    | Materials              | 260.3            | 55.37        |
| WBC  | Westpac                | Financials             | 136.3            | 34.65        |
| ANZ  | Australia & New Zealan | Financials             | 110.4            | 37.97        |
| WES  | Wesfarmers             | Consumer Discretionary | 83.2             | 74.83        |
| MQG  | Macquarie Group        | Financials             | 78.4             | 225.75       |
| NAB  | National Australia Ban | Financials             | 69.8             | 35.82        |
| CSL  | CSL                    | Healthcare             | 67.4             | 193.81       |
