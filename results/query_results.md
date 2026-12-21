# ASX 200 — SQL query results

### Q1. Sector performance leaderboard (1-year total return)

| sector_name            | companies | avg_1y_return_pct | best_pct | worst_pct |
| ---------------------- | --------- | ----------------- | -------- | --------- |
| Information Technology | 7         | 18.76             | 135.6    | -38.23    |
| Energy                 | 11        | 6.07              | 61.04    | -58.67    |
| Utilities              | 7         | 5.99              | 15.97    | -6.3      |
| Consumer Staples       | 7         | 4.37              | 34.55    | -31.69    |
| Industrials            | 23        | 3.76              | 51.74    | -48.5     |
| Financials             | 36        | 2.94              | 49.6     | -70.35    |
| Materials              | 47        | -1.5              | 58.52    | -71.26    |
| Healthcare             | 16        | -4.63             | 68.29    | -52.0     |

### Q2. Top 10 performers over the last year (RANK across the index)

| rank | code | company_name       | sector_name            | one_year_return_pct |
| ---- | ---- | ------------------ | ---------------------- | ------------------- |
| 1    | CDA  | Codan              | Information Technology | 135.6               |
| 2    | RHC  | Ramsay Health Care | Healthcare             | 68.3                |
| 3    | STO  | Santos             | Energy                 | 61.0                |
| 4    | BSL  | BlueScope          | Materials              | 58.5                |
| 5    | NHC  | New Hope           | Energy                 | 53.5                |
| 6    | NWH  | NRW Holdings       | Industrials            | 51.7                |
| 7    | CPU  | Computershare      | Information Technology | 51.5                |
| 8    | QBE  | QBE Insurance      | Financials             | 49.6                |

### Q3. Most volatile stocks — annualised volatility from daily returns (LAG + CTE)

| code | trading_days | annual_volatility_pct |
| ---- | ------------ | --------------------- |
| 4DX  | 253          | 100.8                 |
| CTD  | 253          | 100.6                 |
| TUA  | 253          | 94.0                  |
| EOS  | 253          | 91.5                  |
| ZIP  | 253          | 89.3                  |
| NXT  | 253          | 82.0                  |
| DRO  | 253          | 81.1                  |
| OBM  | 253          | 81.0                  |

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
| Materials              | 33                  |
| Financials             | 21                  |
| Industrials            | 18                  |
| Real Estate            | 12                  |
| Healthcare             | 10                  |
| Energy                 | 9                   |
| Communication Services | 8                   |
| Information Technology | 6                   |

### Q6. 52-week high proximity — how far each stock sits below its yearly peak

| code | company_name           | sector_name            | high_52w | latest_price | pct_below_high |
| ---- | ---------------------- | ---------------------- | -------- | ------------ | -------------- |
| LTR  | Liontown Resources     | Materials              | 2.64     | 0.59         | -77.7          |
| TUA  | Tuas                   | Communication Services | 7.64     | 1.75         | -77.1          |
| GQG  | GQG Partners           | Financials             | 1.75     | 0.46         | -73.7          |
| CTD  | Corporate Travel Manag | Consumer Discretionary | 16.07    | 4.25         | -73.6          |
| CIA  | Champion Iron          | Materials              | 6.59     | 1.75         | -73.4          |
| DYL  | Deep Yellow            | Energy                 | 2.91     | 0.78         | -73.4          |
| DRO  | Droneshield            | Industrials            | 4.74     | 1.54         | -67.4          |
| 4DX  | 4DMedical              | Healthcare             | 6.8      | 2.24         | -67.1          |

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
| Information Technology | 50.39                  |
| Materials              | 49.84                  |
| Financials             | 46.94                  |
| Energy                 | 44.79                  |
| Healthcare             | 37.23                  |
| Consumer Staples       | 33.81                  |
| Communication Services | 28.16                  |
| Consumer Discretionary | 27.28                  |

### Q9. Risk-adjusted return by sector — return per unit of volatility

| sector_name            | avg_return_pct | avg_volatility_pct | return_per_unit_risk |
| ---------------------- | -------------- | ------------------ | -------------------- |
| Information Technology | 18.8           | 56.3               | 0.33                 |
| Utilities              | 6.0            | 29.2               | 0.21                 |
| Consumer Staples       | 4.4            | 29.1               | 0.15                 |
| Energy                 | 6.1            | 43.1               | 0.14                 |
| Industrials            | 3.8            | 36.5               | 0.1                  |
| Financials             | 2.9            | 30.9               | 0.1                  |
| Materials              | -1.5           | 49.7               | -0.03                |
| Healthcare             | -4.6           | 42.4               | -0.11                |

### Q10. Market-cap leaders and their latest traded price

| code | company_name           | sector_name            | market_cap_b_aud | latest_price |
| ---- | ---------------------- | ---------------------- | ---------------- | ------------ |
| CBA  | Commonwealth Bank      | Financials             | 289.2            | 159.39       |
| BHP  | BHP                    | Materials              | 260.3            | 57.73        |
| WBC  | Westpac                | Financials             | 136.3            | 33.46        |
| ANZ  | Australia & New Zealan | Financials             | 110.4            | 37.21        |
| WES  | Wesfarmers             | Consumer Discretionary | 83.2             | 73.82        |
| MQG  | Macquarie Group        | Financials             | 78.4             | 229.68       |
| NAB  | National Australia Ban | Financials             | 69.8             | 35.14        |
| CSL  | CSL                    | Healthcare             | 67.4             | 194.65       |
