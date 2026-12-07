# ASX 200 — SQL query results

### Q1. Sector performance leaderboard (1-year total return)

| sector_name            | companies | avg_1y_return_pct | best_pct | worst_pct |
| ---------------------- | --------- | ----------------- | -------- | --------- |
| Industrials            | 23        | 9.44              | 61.31    | -31.75    |
| Energy                 | 11        | 7.55              | 61.83    | -57.99    |
| Materials              | 47        | 7.52              | 84.29    | -68.49    |
| Utilities              | 7         | 7.5               | 32.27    | -5.3      |
| Financials             | 36        | 5.55              | 59.87    | -67.59    |
| Consumer Staples       | 7         | 4.39              | 46.13    | -33.05    |
| Information Technology | 7         | 4.02              | 98.51    | -47.87    |
| Healthcare             | 16        | -7.47             | 57.97    | -57.63    |

### Q2. Top 10 performers over the last year (RANK across the index)

| rank | code | company_name           | sector_name            | one_year_return_pct |
| ---- | ---- | ---------------------- | ---------------------- | ------------------- |
| 1    | CDA  | Codan                  | Information Technology | 98.5                |
| 2    | ALK  | Alkane Resources       | Materials              | 84.3                |
| 3    | STO  | Santos                 | Energy                 | 61.8                |
| 4    | EOS  | Electro Optic Systems  | Industrials            | 61.3                |
| 5    | BSL  | BlueScope              | Materials              | 60.0                |
| 6    | QBE  | QBE Insurance          | Financials             | 59.9                |
| 7    | RHC  | Ramsay Health Care     | Healthcare             | 58.0                |
| 8    | REH  | Reece Group            | Industrials            | 56.2                |

### Q3. Most volatile stocks — annualised volatility from daily returns (LAG + CTE)

| code | trading_days | annual_volatility_pct |
| ---- | ------------ | --------------------- |
| 4DX  | 254          | 105.9                 |
| CTD  | 254          | 99.6                  |
| EOS  | 254          | 95.6                  |
| TUA  | 254          | 93.2                  |
| ZIP  | 254          | 88.4                  |
| DRO  | 254          | 86.7                  |
| OBM  | 254          | 81.6                  |
| NXT  | 254          | 80.0                  |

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
| Materials              | 30                  |
| Financials             | 22                  |
| Industrials            | 19                  |
| Real Estate            | 14                  |
| Healthcare             | 10                  |
| Utilities              | 6                   |
| Information Technology | 6                   |
| Energy                 | 6                   |

### Q6. 52-week high proximity — how far each stock sits below its yearly peak

| code | company_name           | sector_name            | high_52w | latest_price | pct_below_high |
| ---- | ---------------------- | ---------------------- | -------- | ------------ | -------------- |
| TUA  | Tuas                   | Communication Services | 7.64     | 1.44         | -81.2          |
| LTR  | Liontown Resources     | Materials              | 2.64     | 0.55         | -79.2          |
| DYL  | Deep Yellow            | Energy                 | 2.91     | 0.71         | -75.6          |
| CTD  | Corporate Travel Manag | Consumer Discretionary | 16.07    | 4.0          | -75.1          |
| DRO  | Droneshield            | Industrials            | 4.74     | 1.29         | -72.8          |
| CIA  | Champion Iron          | Materials              | 6.59     | 1.89         | -71.3          |
| GQG  | GQG Partners           | Financials             | 1.75     | 0.51         | -70.9          |
| LLC  | Lendlease              | Real Estate            | 5.03     | 1.59         | -68.4          |

### Q7. Maximum drawdown per stock — running peak (window MAX) then deepest trough

| code | company_name           | max_drawdown_pct |
| ---- | ---------------------- | ---------------- |
| CTD  | Corporate Travel Manag | -87.6            |
| TUA  | Tuas                   | -83.6            |
| LTR  | Liontown Resources     | -79.9            |
| DYL  | Deep Yellow            | -78.7            |
| DRO  | Droneshield            | -78.1            |
| CIA  | Champion Iron          | -75.2            |
| GQG  | GQG Partners           | -70.9            |
| 4DX  | 4DMedical              | -70.1            |

### Q8. Average daily traded value by sector (liquidity, in actual A$) — JOIN + agg

| sector_name            | avg_daily_turnover_m_a |
| ---------------------- | ---------------------- |
| Materials              | 49.61                  |
| Information Technology | 48.15                  |
| Financials             | 46.46                  |
| Energy                 | 44.14                  |
| Healthcare             | 36.91                  |
| Consumer Staples       | 32.64                  |
| Communication Services | 28.08                  |
| Consumer Discretionary | 27.51                  |

### Q9. Risk-adjusted return by sector — return per unit of volatility

| sector_name            | avg_return_pct | avg_volatility_pct | return_per_unit_risk |
| ---------------------- | -------------- | ------------------ | -------------------- |
| Utilities              | 7.5            | 28.5               | 0.26                 |
| Industrials            | 9.4            | 37.0               | 0.26                 |
| Financials             | 5.5            | 30.5               | 0.18                 |
| Energy                 | 7.5            | 42.9               | 0.18                 |
| Materials              | 7.5            | 49.8               | 0.15                 |
| Consumer Staples       | 4.4            | 28.8               | 0.15                 |
| Information Technology | 4.0            | 55.8               | 0.07                 |
| Healthcare             | -7.5           | 42.4               | -0.18                |

### Q10. Market-cap leaders and their latest traded price

| code | company_name           | sector_name            | market_cap_b_aud | latest_price |
| ---- | ---------------------- | ---------------------- | ---------------- | ------------ |
| CBA  | Commonwealth Bank      | Financials             | 289.2            | 173.5        |
| BHP  | BHP                    | Materials              | 260.3            | 57.85        |
| WBC  | Westpac                | Financials             | 136.3            | 36.8         |
| ANZ  | Australia & New Zealan | Financials             | 110.4            | 40.19        |
| WES  | Wesfarmers             | Consumer Discretionary | 83.2             | 76.6         |
| MQG  | Macquarie Group        | Financials             | 78.4             | 239.46       |
| NAB  | National Australia Ban | Financials             | 69.8             | 38.21        |
| CSL  | CSL                    | Healthcare             | 67.4             | 201.31       |
