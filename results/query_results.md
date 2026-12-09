# ASX 200 — SQL query results

### Q1. Sector performance leaderboard (1-year total return)

| sector_name            | companies | avg_1y_return_pct | best_pct | worst_pct |
| ---------------------- | --------- | ----------------- | -------- | --------- |
| Industrials            | 23        | 9.34              | 58.72    | -33.16    |
| Utilities              | 7         | 7.91              | 33.84    | -5.21     |
| Materials              | 47        | 7.58              | 90.55    | -68.02    |
| Energy                 | 11        | 6.79              | 54.84    | -60.17    |
| Financials             | 36        | 6.07              | 57.55    | -69.64    |
| Information Technology | 7         | 5.23              | 102.18   | -46.45    |
| Consumer Staples       | 7         | 3.95              | 37.19    | -32.69    |
| Healthcare             | 16        | -7.28             | 56.57    | -53.44    |

### Q2. Top 10 performers over the last year (RANK across the index)

| rank | code | company_name           | sector_name            | one_year_return_pct |
| ---- | ---- | ---------------------- | ---------------------- | ------------------- |
| 1    | CDA  | Codan                  | Information Technology | 102.2               |
| 2    | ALK  | Alkane Resources       | Materials              | 90.5                |
| 3    | REH  | Reece Group            | Industrials            | 58.7                |
| 4    | QBE  | QBE Insurance          | Financials             | 57.5                |
| 5    | WAF  | West African Resources | Materials              | 57.2                |
| 6    | EOS  | Electro Optic Systems  | Industrials            | 56.7                |
| 7    | RHC  | Ramsay Health Care     | Healthcare             | 56.6                |
| 8    | BSL  | BlueScope              | Materials              | 56.0                |

### Q3. Most volatile stocks — annualised volatility from daily returns (LAG + CTE)

| code | trading_days | annual_volatility_pct |
| ---- | ------------ | --------------------- |
| 4DX  | 255          | 105.6                 |
| CTD  | 255          | 99.5                  |
| EOS  | 255          | 95.4                  |
| TUA  | 255          | 93.1                  |
| ZIP  | 255          | 88.4                  |
| DRO  | 255          | 86.7                  |
| OBM  | 255          | 81.5                  |
| NXT  | 255          | 80.3                  |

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
| Financials             | 27                  |
| Industrials            | 18                  |
| Real Estate            | 15                  |
| Healthcare             | 10                  |
| Communication Services | 9                   |
| Energy                 | 6                   |
| Utilities              | 5                   |

### Q6. 52-week high proximity — how far each stock sits below its yearly peak

| code | company_name           | sector_name            | high_52w | latest_price | pct_below_high |
| ---- | ---------------------- | ---------------------- | -------- | ------------ | -------------- |
| LTR  | Liontown Resources     | Materials              | 2.64     | 0.52         | -80.5          |
| TUA  | Tuas                   | Communication Services | 7.64     | 1.51         | -80.2          |
| DYL  | Deep Yellow            | Energy                 | 2.91     | 0.69         | -76.1          |
| CTD  | Corporate Travel Manag | Consumer Discretionary | 16.07    | 4.32         | -73.1          |
| GQG  | GQG Partners           | Financials             | 1.75     | 0.47         | -72.9          |
| DRO  | Droneshield            | Industrials            | 4.74     | 1.3          | -72.6          |
| CIA  | Champion Iron          | Materials              | 6.59     | 1.92         | -70.9          |
| LLC  | Lendlease              | Real Estate            | 5.03     | 1.58         | -68.6          |

### Q7. Maximum drawdown per stock — running peak (window MAX) then deepest trough

| code | company_name           | max_drawdown_pct |
| ---- | ---------------------- | ---------------- |
| CTD  | Corporate Travel Manag | -87.6            |
| TUA  | Tuas                   | -83.6            |
| LTR  | Liontown Resources     | -80.5            |
| DYL  | Deep Yellow            | -78.7            |
| DRO  | Droneshield            | -78.1            |
| CIA  | Champion Iron          | -75.2            |
| GQG  | GQG Partners           | -72.9            |
| 4DX  | 4DMedical              | -70.1            |

### Q8. Average daily traded value by sector (liquidity, in actual A$) — JOIN + agg

| sector_name            | avg_daily_turnover_m_a |
| ---------------------- | ---------------------- |
| Materials              | 49.7                   |
| Information Technology | 49.31                  |
| Financials             | 46.57                  |
| Energy                 | 44.16                  |
| Healthcare             | 36.98                  |
| Consumer Staples       | 33.03                  |
| Communication Services | 28.15                  |
| Consumer Discretionary | 27.56                  |

### Q9. Risk-adjusted return by sector — return per unit of volatility

| sector_name            | avg_return_pct | avg_volatility_pct | return_per_unit_risk |
| ---------------------- | -------------- | ------------------ | -------------------- |
| Utilities              | 7.9            | 28.5               | 0.28                 |
| Industrials            | 9.3            | 36.9               | 0.25                 |
| Financials             | 6.1            | 30.5               | 0.2                  |
| Energy                 | 6.8            | 42.9               | 0.16                 |
| Materials              | 7.6            | 49.7               | 0.15                 |
| Consumer Staples       | 3.9            | 28.9               | 0.14                 |
| Information Technology | 5.2            | 55.9               | 0.09                 |
| Healthcare             | -7.3           | 42.4               | -0.17                |

### Q10. Market-cap leaders and their latest traded price

| code | company_name           | sector_name            | market_cap_b_aud | latest_price |
| ---- | ---------------------- | ---------------------- | ---------------- | ------------ |
| CBA  | Commonwealth Bank      | Financials             | 289.2            | 172.74       |
| BHP  | BHP                    | Materials              | 260.3            | 57.8         |
| WBC  | Westpac                | Financials             | 136.3            | 36.97        |
| ANZ  | Australia & New Zealan | Financials             | 110.4            | 40.2         |
| WES  | Wesfarmers             | Consumer Discretionary | 83.2             | 75.33        |
| MQG  | Macquarie Group        | Financials             | 78.4             | 237.97       |
| NAB  | National Australia Ban | Financials             | 69.8             | 38.3         |
| CSL  | CSL                    | Healthcare             | 67.4             | 199.0        |
