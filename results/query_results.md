# ASX 200 — SQL query results

### Q1. Sector performance leaderboard (1-year total return)

| sector_name            | companies | avg_1y_return_pct | best_pct | worst_pct |
| ---------------------- | --------- | ----------------- | -------- | --------- |
| Information Technology | 7         | 19.07             | 140.55   | -37.8     |
| Utilities              | 7         | 8.15              | 15.97    | -4.92     |
| Energy                 | 11        | 5.86              | 61.72    | -60.0     |
| Consumer Staples       | 7         | 5.19              | 35.35    | -31.46    |
| Industrials            | 23        | 3.86              | 50.13    | -47.67    |
| Financials             | 36        | 3.25              | 51.79    | -70.99    |
| Materials              | 47        | -1.87             | 60.27    | -71.26    |
| Healthcare             | 16        | -4.43             | 68.53    | -48.9     |

### Q2. Top 10 performers over the last year (RANK across the index)

| rank | code | company_name       | sector_name            | one_year_return_pct |
| ---- | ---- | ------------------ | ---------------------- | ------------------- |
| 1    | CDA  | Codan              | Information Technology | 140.5               |
| 2    | RHC  | Ramsay Health Care | Healthcare             | 68.5                |
| 3    | STO  | Santos             | Energy                 | 61.7                |
| 4    | BSL  | BlueScope          | Materials              | 60.3                |
| 5    | NHC  | New Hope           | Energy                 | 53.2                |
| 6    | QBE  | QBE Insurance      | Financials             | 51.8                |
| 7    | CPU  | Computershare      | Information Technology | 51.6                |
| 8    | NWH  | NRW Holdings       | Industrials            | 50.1                |

### Q3. Most volatile stocks — annualised volatility from daily returns (LAG + CTE)

| code | trading_days | annual_volatility_pct |
| ---- | ------------ | --------------------- |
| 4DX  | 254          | 100.7                 |
| CTD  | 254          | 100.5                 |
| TUA  | 254          | 93.8                  |
| EOS  | 254          | 91.3                  |
| ZIP  | 254          | 89.1                  |
| NXT  | 254          | 81.8                  |
| DRO  | 254          | 81.0                  |
| OBM  | 254          | 80.8                  |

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
| Materials              | 31                  |
| Financials             | 20                  |
| Industrials            | 19                  |
| Real Estate            | 14                  |
| Healthcare             | 11                  |
| Energy                 | 8                   |
| Communication Services | 8                   |
| Information Technology | 7                   |

### Q6. 52-week high proximity — how far each stock sits below its yearly peak

| code | company_name           | sector_name            | high_52w | latest_price | pct_below_high |
| ---- | ---------------------- | ---------------------- | -------- | ------------ | -------------- |
| LTR  | Liontown Resources     | Materials              | 2.64     | 0.59         | -77.5          |
| TUA  | Tuas                   | Communication Services | 7.64     | 1.75         | -77.0          |
| GQG  | GQG Partners           | Financials             | 1.75     | 0.45         | -74.3          |
| DYL  | Deep Yellow            | Energy                 | 2.91     | 0.75         | -74.2          |
| CIA  | Champion Iron          | Materials              | 6.59     | 1.75         | -73.4          |
| CTD  | Corporate Travel Manag | Consumer Discretionary | 16.07    | 4.35         | -72.9          |
| 4DX  | 4DMedical              | Healthcare             | 6.8      | 2.15         | -68.4          |
| DRO  | Droneshield            | Industrials            | 4.74     | 1.57         | -66.9          |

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
| Information Technology | 50.38                  |
| Materials              | 49.77                  |
| Financials             | 46.92                  |
| Energy                 | 44.71                  |
| Healthcare             | 37.3                   |
| Consumer Staples       | 33.78                  |
| Communication Services | 28.15                  |
| Consumer Discretionary | 27.25                  |

### Q9. Risk-adjusted return by sector — return per unit of volatility

| sector_name            | avg_return_pct | avg_volatility_pct | return_per_unit_risk |
| ---------------------- | -------------- | ------------------ | -------------------- |
| Information Technology | 19.1           | 56.2               | 0.34                 |
| Utilities              | 8.2            | 29.3               | 0.28                 |
| Consumer Staples       | 5.2            | 29.1               | 0.18                 |
| Energy                 | 5.9            | 43.1               | 0.14                 |
| Industrials            | 3.9            | 36.5               | 0.11                 |
| Financials             | 3.2            | 30.8               | 0.11                 |
| Materials              | -1.9           | 49.6               | -0.04                |
| Healthcare             | -4.4           | 42.4               | -0.1                 |

### Q10. Market-cap leaders and their latest traded price

| code | company_name           | sector_name            | market_cap_b_aud | latest_price |
| ---- | ---------------------- | ---------------------- | ---------------- | ------------ |
| CBA  | Commonwealth Bank      | Financials             | 289.2            | 158.74       |
| BHP  | BHP                    | Materials              | 260.3            | 57.55        |
| WBC  | Westpac                | Financials             | 136.3            | 33.54        |
| ANZ  | Australia & New Zealan | Financials             | 110.4            | 37.5         |
| WES  | Wesfarmers             | Consumer Discretionary | 83.2             | 74.26        |
| MQG  | Macquarie Group        | Financials             | 78.4             | 230.65       |
| NAB  | National Australia Ban | Financials             | 69.8             | 35.4         |
| CSL  | CSL                    | Healthcare             | 67.4             | 196.36       |
