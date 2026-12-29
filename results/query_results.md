# ASX 200 — SQL query results

### Q1. Sector performance leaderboard (1-year total return)

| sector_name            | companies | avg_1y_return_pct | best_pct | worst_pct |
| ---------------------- | --------- | ----------------- | -------- | --------- |
| Information Technology | 7         | 23.21             | 153.92   | -37.73    |
| Utilities              | 7         | 8.78              | 17.91    | -2.79     |
| Energy                 | 11        | 8.16              | 67.57    | -59.57    |
| Consumer Staples       | 7         | 6.61              | 30.14    | -30.96    |
| Financials             | 36        | 5.08              | 58.12    | -69.62    |
| Industrials            | 23        | 5.0               | 53.75    | -48.88    |
| Materials              | 47        | -0.98             | 63.61    | -70.26    |
| Healthcare             | 16        | -2.91             | 70.67    | -49.85    |

### Q2. Top 10 performers over the last year (RANK across the index)

| rank | code | company_name       | sector_name            | one_year_return_pct |
| ---- | ---- | ------------------ | ---------------------- | ------------------- |
| 1    | CDA  | Codan              | Information Technology | 153.9               |
| 2    | RHC  | Ramsay Health Care | Healthcare             | 70.7                |
| 3    | STO  | Santos             | Energy                 | 67.6                |
| 4    | BSL  | BlueScope          | Materials              | 63.6                |
| 5    | QBE  | QBE Insurance      | Financials             | 58.1                |
| 6    | CPU  | Computershare      | Information Technology | 55.2                |
| 7    | NWH  | NRW Holdings       | Industrials            | 53.8                |
| 8    | NHC  | New Hope           | Energy                 | 53.2                |

### Q3. Most volatile stocks — annualised volatility from daily returns (LAG + CTE)

| code | trading_days | annual_volatility_pct |
| ---- | ------------ | --------------------- |
| 4DX  | 254          | 100.7                 |
| CTD  | 254          | 100.5                 |
| TUA  | 254          | 93.8                  |
| EOS  | 254          | 91.2                  |
| ZIP  | 254          | 89.1                  |
| NXT  | 254          | 81.8                  |
| OBM  | 254          | 81.1                  |
| DRO  | 254          | 80.4                  |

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
| Materials              | 32                  |
| Financials             | 22                  |
| Industrials            | 21                  |
| Real Estate            | 14                  |
| Healthcare             | 11                  |
| Communication Services | 9                   |
| Energy                 | 8                   |
| Information Technology | 7                   |

### Q6. 52-week high proximity — how far each stock sits below its yearly peak

| code | company_name           | sector_name            | high_52w | latest_price | pct_below_high |
| ---- | ---------------------- | ---------------------- | -------- | ------------ | -------------- |
| LTR  | Liontown Resources     | Materials              | 2.64     | 0.58         | -78.0          |
| TUA  | Tuas                   | Communication Services | 7.64     | 1.74         | -77.3          |
| DYL  | Deep Yellow            | Energy                 | 2.91     | 0.76         | -73.9          |
| GQG  | GQG Partners           | Financials             | 1.75     | 0.47         | -73.2          |
| CTD  | Corporate Travel Manag | Consumer Discretionary | 16.07    | 4.36         | -72.9          |
| CIA  | Champion Iron          | Materials              | 6.59     | 1.79         | -72.8          |
| 4DX  | 4DMedical              | Healthcare             | 6.8      | 2.26         | -66.8          |
| DRO  | Droneshield            | Industrials            | 4.74     | 1.6          | -66.2          |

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
| Materials              | 49.75                  |
| Financials             | 46.97                  |
| Energy                 | 44.76                  |
| Healthcare             | 37.34                  |
| Consumer Staples       | 33.89                  |
| Communication Services | 28.16                  |
| Consumer Discretionary | 27.25                  |

### Q9. Risk-adjusted return by sector — return per unit of volatility

| sector_name            | avg_return_pct | avg_volatility_pct | return_per_unit_risk |
| ---------------------- | -------------- | ------------------ | -------------------- |
| Information Technology | 23.2           | 56.2               | 0.41                 |
| Utilities              | 8.8            | 29.5               | 0.3                  |
| Consumer Staples       | 6.6            | 29.0               | 0.23                 |
| Energy                 | 8.2            | 43.1               | 0.19                 |
| Financials             | 5.1            | 30.8               | 0.16                 |
| Industrials            | 5.0            | 36.6               | 0.14                 |
| Materials              | -1.0           | 49.6               | -0.02                |
| Healthcare             | -2.9           | 42.4               | -0.07                |

### Q10. Market-cap leaders and their latest traded price

| code | company_name           | sector_name            | market_cap_b_aud | latest_price |
| ---- | ---------------------- | ---------------------- | ---------------- | ------------ |
| CBA  | Commonwealth Bank      | Financials             | 289.2            | 163.02       |
| BHP  | BHP                    | Materials              | 260.3            | 58.42        |
| WBC  | Westpac                | Financials             | 136.3            | 34.22        |
| ANZ  | Australia & New Zealan | Financials             | 110.4            | 38.15        |
| WES  | Wesfarmers             | Consumer Discretionary | 83.2             | 76.35        |
| MQG  | Macquarie Group        | Financials             | 78.4             | 236.36       |
| NAB  | National Australia Ban | Financials             | 69.8             | 36.1         |
| CSL  | CSL                    | Healthcare             | 67.4             | 201.93       |
