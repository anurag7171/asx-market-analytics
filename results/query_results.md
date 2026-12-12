# ASX 200 — SQL query results

### Q1. Sector performance leaderboard (1-year total return)

| sector_name            | companies | avg_1y_return_pct | best_pct | worst_pct |
| ---------------------- | --------- | ----------------- | -------- | --------- |
| Utilities              | 7         | 8.99              | 34.14    | -2.96     |
| Information Technology | 7         | 7.33              | 103.61   | -45.73    |
| Industrials            | 23        | 7.28              | 49.35    | -39.34    |
| Energy                 | 11        | 5.12              | 56.47    | -63.96    |
| Financials             | 36        | 3.95              | 55.62    | -72.05    |
| Materials              | 47        | 3.51              | 72.09    | -70.54    |
| Consumer Staples       | 7         | 3.27              | 36.69    | -32.58    |
| Healthcare             | 16        | -8.65             | 55.79    | -55.53    |

### Q2. Top 10 performers over the last year (RANK across the index)

| rank | code | company_name           | sector_name            | one_year_return_pct |
| ---- | ---- | ---------------------- | ---------------------- | ------------------- |
| 1    | CDA  | Codan                  | Information Technology | 103.6               |
| 2    | ALK  | Alkane Resources       | Materials              | 72.1                |
| 3    | STO  | Santos                 | Energy                 | 56.5                |
| 4    | RHC  | Ramsay Health Care     | Healthcare             | 55.8                |
| 5    | QBE  | QBE Insurance          | Financials             | 55.6                |
| 6    | WAF  | West African Resources | Materials              | 53.7                |
| 7    | PDI  | Predictive Discovery   | Materials              | 53.3                |
| 8    | BSL  | BlueScope              | Materials              | 53.2                |

### Q3. Most volatile stocks — annualised volatility from daily returns (LAG + CTE)

| code | trading_days | annual_volatility_pct |
| ---- | ------------ | --------------------- |
| 4DX  | 255          | 105.6                 |
| CTD  | 255          | 99.8                  |
| EOS  | 255          | 95.9                  |
| TUA  | 255          | 93.2                  |
| ZIP  | 255          | 88.5                  |
| DRO  | 255          | 85.4                  |
| NXT  | 255          | 81.9                  |
| OBM  | 255          | 81.3                  |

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
| Materials              | 26                  |
| Financials             | 18                  |
| Industrials            | 17                  |
| Real Estate            | 11                  |
| Healthcare             | 7                   |
| Communication Services | 7                   |
| Utilities              | 6                   |
| Energy                 | 6                   |

### Q6. 52-week high proximity — how far each stock sits below its yearly peak

| code | company_name           | sector_name            | high_52w | latest_price | pct_below_high |
| ---- | ---------------------- | ---------------------- | -------- | ------------ | -------------- |
| TUA  | Tuas                   | Communication Services | 7.64     | 1.49         | -80.5          |
| LTR  | Liontown Resources     | Materials              | 2.64     | 0.52         | -80.3          |
| DYL  | Deep Yellow            | Energy                 | 2.91     | 0.67         | -77.1          |
| GQG  | GQG Partners           | Financials             | 1.75     | 0.43         | -75.5          |
| DRO  | Droneshield            | Industrials            | 4.74     | 1.28         | -73.0          |
| CIA  | Champion Iron          | Materials              | 6.59     | 1.78         | -72.9          |
| CTD  | Corporate Travel Manag | Consumer Discretionary | 16.07    | 4.75         | -70.4          |
| 4DX  | 4DMedical              | Healthcare             | 6.8      | 2.13         | -68.7          |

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
| Information Technology | 50.18                  |
| Materials              | 49.73                  |
| Financials             | 46.63                  |
| Energy                 | 44.19                  |
| Healthcare             | 36.97                  |
| Consumer Staples       | 33.07                  |
| Communication Services | 28.12                  |
| Consumer Discretionary | 27.72                  |

### Q9. Risk-adjusted return by sector — return per unit of volatility

| sector_name            | avg_return_pct | avg_volatility_pct | return_per_unit_risk |
| ---------------------- | -------------- | ------------------ | -------------------- |
| Utilities              | 9.0            | 28.5               | 0.32                 |
| Industrials            | 7.3            | 36.9               | 0.2                  |
| Information Technology | 7.3            | 56.2               | 0.13                 |
| Financials             | 3.9            | 30.6               | 0.13                 |
| Energy                 | 5.1            | 42.9               | 0.12                 |
| Consumer Staples       | 3.3            | 28.9               | 0.11                 |
| Materials              | 3.5            | 49.8               | 0.07                 |
| Healthcare             | -8.7           | 42.4               | -0.2                 |

### Q10. Market-cap leaders and their latest traded price

| code | company_name           | sector_name            | market_cap_b_aud | latest_price |
| ---- | ---------------------- | ---------------------- | ---------------- | ------------ |
| CBA  | Commonwealth Bank      | Financials             | 289.2            | 167.19       |
| BHP  | BHP                    | Materials              | 260.3            | 56.1         |
| WBC  | Westpac                | Financials             | 136.3            | 35.59        |
| ANZ  | Australia & New Zealan | Financials             | 110.4            | 38.72        |
| WES  | Wesfarmers             | Consumer Discretionary | 83.2             | 73.33        |
| MQG  | Macquarie Group        | Financials             | 78.4             | 230.55       |
| NAB  | National Australia Ban | Financials             | 69.8             | 36.72        |
| CSL  | CSL                    | Healthcare             | 67.4             | 193.9        |
