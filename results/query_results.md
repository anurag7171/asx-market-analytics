# ASX 200 — SQL query results

### Q1. Sector performance leaderboard (1-year total return)

| sector_name            | companies | avg_1y_return_pct | best_pct | worst_pct |
| ---------------------- | --------- | ----------------- | -------- | --------- |
| Industrials            | 23        | 8.7               | 56.79    | -33.86    |
| Utilities              | 7         | 8.02              | 31.7     | -7.21     |
| Materials              | 47        | 7.94              | 89.24    | -67.16    |
| Energy                 | 11        | 7.01              | 56.7     | -57.99    |
| Financials             | 36        | 6.17              | 60.59    | -68.86    |
| Consumer Staples       | 7         | 4.1               | 42.49    | -33.17    |
| Information Technology | 7         | 1.41              | 93.39    | -49.04    |
| Healthcare             | 16        | -7.19             | 57.23    | -57.63    |

### Q2. Top 10 performers over the last year (RANK across the index)

| rank | code | company_name           | sector_name            | one_year_return_pct |
| ---- | ---- | ---------------------- | ---------------------- | ------------------- |
| 1    | CDA  | Codan                  | Information Technology | 93.4                |
| 2    | ALK  | Alkane Resources       | Materials              | 89.2                |
| 3    | QBE  | QBE Insurance          | Financials             | 60.6                |
| 4    | BSL  | BlueScope              | Materials              | 58.6                |
| 5    | RHC  | Ramsay Health Care     | Healthcare             | 57.2                |
| 6    | EOS  | Electro Optic Systems  | Industrials            | 56.8                |
| 7    | STO  | Santos                 | Energy                 | 56.7                |
| 8    | WAF  | West African Resources | Materials              | 56.4                |

### Q3. Most volatile stocks — annualised volatility from daily returns (LAG + CTE)

| code | trading_days | annual_volatility_pct |
| ---- | ------------ | --------------------- |
| 4DX  | 255          | 105.7                 |
| CTD  | 255          | 99.5                  |
| EOS  | 255          | 95.4                  |
| TUA  | 255          | 93.0                  |
| ZIP  | 255          | 88.3                  |
| DRO  | 255          | 86.6                  |
| OBM  | 255          | 81.5                  |
| NXT  | 255          | 79.8                  |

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
| Materials              | 34                  |
| Financials             | 26                  |
| Industrials            | 18                  |
| Real Estate            | 14                  |
| Healthcare             | 10                  |
| Utilities              | 7                   |
| Communication Services | 7                   |
| Energy                 | 6                   |

### Q6. 52-week high proximity — how far each stock sits below its yearly peak

| code | company_name           | sector_name            | high_52w | latest_price | pct_below_high |
| ---- | ---------------------- | ---------------------- | -------- | ------------ | -------------- |
| TUA  | Tuas                   | Communication Services | 7.64     | 1.46         | -80.9          |
| LTR  | Liontown Resources     | Materials              | 2.64     | 0.52         | -80.3          |
| DYL  | Deep Yellow            | Energy                 | 2.91     | 0.71         | -75.6          |
| CTD  | Corporate Travel Manag | Consumer Discretionary | 16.07    | 4.19         | -73.9          |
| DRO  | Droneshield            | Industrials            | 4.74     | 1.25         | -73.6          |
| GQG  | GQG Partners           | Financials             | 1.75     | 0.49         | -72.0          |
| CIA  | Champion Iron          | Materials              | 6.59     | 1.97         | -70.1          |
| LLC  | Lendlease              | Real Estate            | 5.03     | 1.61         | -68.0          |

### Q7. Maximum drawdown per stock — running peak (window MAX) then deepest trough

| code | company_name           | max_drawdown_pct |
| ---- | ---------------------- | ---------------- |
| CTD  | Corporate Travel Manag | -87.6            |
| TUA  | Tuas                   | -83.6            |
| LTR  | Liontown Resources     | -80.3            |
| DYL  | Deep Yellow            | -78.7            |
| DRO  | Droneshield            | -78.1            |
| CIA  | Champion Iron          | -75.2            |
| GQG  | GQG Partners           | -72.0            |
| 4DX  | 4DMedical              | -70.1            |

### Q8. Average daily traded value by sector (liquidity, in actual A$) — JOIN + agg

| sector_name            | avg_daily_turnover_m_a |
| ---------------------- | ---------------------- |
| Information Technology | 49.68                  |
| Materials              | 49.63                  |
| Financials             | 46.49                  |
| Energy                 | 44.1                   |
| Healthcare             | 36.91                  |
| Consumer Staples       | 32.73                  |
| Communication Services | 28.1                   |
| Consumer Discretionary | 27.53                  |

### Q9. Risk-adjusted return by sector — return per unit of volatility

| sector_name            | avg_return_pct | avg_volatility_pct | return_per_unit_risk |
| ---------------------- | -------------- | ------------------ | -------------------- |
| Utilities              | 8.0            | 28.5               | 0.28                 |
| Industrials            | 8.7            | 37.0               | 0.24                 |
| Financials             | 6.2            | 30.5               | 0.2                  |
| Materials              | 7.9            | 49.7               | 0.16                 |
| Energy                 | 7.0            | 42.8               | 0.16                 |
| Consumer Staples       | 4.1            | 28.8               | 0.14                 |
| Information Technology | 1.4            | 55.8               | 0.03                 |
| Healthcare             | -7.2           | 42.3               | -0.17                |

### Q10. Market-cap leaders and their latest traded price

| code | company_name           | sector_name            | market_cap_b_aud | latest_price |
| ---- | ---------------------- | ---------------------- | ---------------- | ------------ |
| CBA  | Commonwealth Bank      | Financials             | 289.2            | 174.42       |
| BHP  | BHP                    | Materials              | 260.3            | 58.1         |
| WBC  | Westpac                | Financials             | 136.3            | 37.15        |
| ANZ  | Australia & New Zealan | Financials             | 110.4            | 40.41        |
| WES  | Wesfarmers             | Consumer Discretionary | 83.2             | 75.75        |
| MQG  | Macquarie Group        | Financials             | 78.4             | 238.93       |
| NAB  | National Australia Ban | Financials             | 69.8             | 38.7         |
| CSL  | CSL                    | Healthcare             | 67.4             | 199.69       |
