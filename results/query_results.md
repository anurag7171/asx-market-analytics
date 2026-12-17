# ASX 200 — SQL query results

### Q1. Sector performance leaderboard (1-year total return)

| sector_name            | companies | avg_1y_return_pct | best_pct | worst_pct |
| ---------------------- | --------- | ----------------- | -------- | --------- |
| Information Technology | 7         | 14.63             | 122.45   | -43.25    |
| Utilities              | 7         | 7.13              | 17.28    | -3.91     |
| Energy                 | 11        | 5.38              | 58.64    | -59.05    |
| Consumer Staples       | 7         | 5.34              | 33.73    | -29.58    |
| Industrials            | 23        | 4.71              | 48.55    | -46.56    |
| Financials             | 36        | 1.63              | 47.56    | -71.48    |
| Materials              | 47        | 1.1               | 54.95    | -71.16    |
| Healthcare             | 16        | -5.64             | 66.31    | -55.57    |

### Q2. Top 10 performers over the last year (RANK across the index)

| rank | code | company_name           | sector_name            | one_year_return_pct |
| ---- | ---- | ---------------------- | ---------------------- | ------------------- |
| 1    | CDA  | Codan                  | Information Technology | 122.4               |
| 2    | RHC  | Ramsay Health Care     | Healthcare             | 66.3                |
| 3    | STO  | Santos                 | Energy                 | 58.6                |
| 4    | BSL  | BlueScope              | Materials              | 55.0                |
| 5    | NHC  | New Hope               | Energy                 | 52.8                |
| 6    | WAF  | West African Resources | Materials              | 52.3                |
| 7    | ALK  | Alkane Resources       | Materials              | 51.2                |
| 8    | CPU  | Computershare          | Information Technology | 50.9                |

### Q3. Most volatile stocks — annualised volatility from daily returns (LAG + CTE)

| code | trading_days | annual_volatility_pct |
| ---- | ------------ | --------------------- |
| 4DX  | 254          | 102.6                 |
| CTD  | 254          | 100.4                 |
| TUA  | 254          | 93.7                  |
| EOS  | 254          | 90.7                  |
| ZIP  | 254          | 88.9                  |
| NXT  | 254          | 82.1                  |
| DRO  | 254          | 81.3                  |
| OBM  | 254          | 81.1                  |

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
| Materials              | 27                  |
| Industrials            | 16                  |
| Financials             | 16                  |
| Real Estate            | 13                  |
| Healthcare             | 8                   |
| Communication Services | 7                   |
| Energy                 | 6                   |
| Utilities              | 5                   |

### Q6. 52-week high proximity — how far each stock sits below its yearly peak

| code | company_name           | sector_name            | high_52w | latest_price | pct_below_high |
| ---- | ---------------------- | ---------------------- | -------- | ------------ | -------------- |
| LTR  | Liontown Resources     | Materials              | 2.64     | 0.56         | -79.0          |
| TUA  | Tuas                   | Communication Services | 7.64     | 1.65         | -78.5          |
| GQG  | GQG Partners           | Financials             | 1.75     | 0.44         | -74.9          |
| DYL  | Deep Yellow            | Energy                 | 2.91     | 0.73         | -74.7          |
| CIA  | Champion Iron          | Materials              | 6.59     | 1.73         | -73.7          |
| CTD  | Corporate Travel Manag | Consumer Discretionary | 16.07    | 4.33         | -73.1          |
| DRO  | Droneshield            | Industrials            | 4.74     | 1.32         | -72.2          |
| 4DX  | 4DMedical              | Healthcare             | 6.8      | 2.1          | -69.1          |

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
| Information Technology | 50.36                  |
| Materials              | 49.83                  |
| Financials             | 46.97                  |
| Energy                 | 44.59                  |
| Healthcare             | 37.11                  |
| Consumer Staples       | 33.81                  |
| Communication Services | 28.21                  |
| Consumer Discretionary | 27.63                  |

### Q9. Risk-adjusted return by sector — return per unit of volatility

| sector_name            | avg_return_pct | avg_volatility_pct | return_per_unit_risk |
| ---------------------- | -------------- | ------------------ | -------------------- |
| Information Technology | 14.6           | 56.3               | 0.26                 |
| Utilities              | 7.1            | 29.0               | 0.25                 |
| Consumer Staples       | 5.3            | 29.1               | 0.18                 |
| Industrials            | 4.7            | 36.5               | 0.13                 |
| Energy                 | 5.4            | 43.3               | 0.12                 |
| Financials             | 1.6            | 30.8               | 0.05                 |
| Materials              | 1.1            | 49.7               | 0.02                 |
| Healthcare             | -5.6           | 42.3               | -0.13                |

### Q10. Market-cap leaders and their latest traded price

| code | company_name           | sector_name            | market_cap_b_aud | latest_price |
| ---- | ---------------------- | ---------------------- | ---------------- | ------------ |
| CBA  | Commonwealth Bank      | Financials             | 289.2            | 154.43       |
| BHP  | BHP                    | Materials              | 260.3            | 56.33        |
| WBC  | Westpac                | Financials             | 136.3            | 32.44        |
| ANZ  | Australia & New Zealan | Financials             | 110.4            | 36.69        |
| WES  | Wesfarmers             | Consumer Discretionary | 83.2             | 72.64        |
| MQG  | Macquarie Group        | Financials             | 78.4             | 224.29       |
| NAB  | National Australia Ban | Financials             | 69.8             | 34.39        |
| CSL  | CSL                    | Healthcare             | 67.4             | 195.95       |
