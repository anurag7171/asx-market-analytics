# ASX 200 — SQL query results

### Q1. Sector performance leaderboard (1-year total return)

| sector_name            | companies | avg_1y_return_pct | best_pct | worst_pct |
| ---------------------- | --------- | ----------------- | -------- | --------- |
| Information Technology | 7         | 19.79             | 147.5    | -38.22    |
| Utilities              | 7         | 6.75              | 17.14    | -2.91     |
| Energy                 | 11        | 6.54              | 64.08    | -60.42    |
| Consumer Staples       | 7         | 6.16              | 34.73    | -30.96    |
| Industrials            | 23        | 3.17              | 48.85    | -51.99    |
| Financials             | 36        | 3.08              | 51.15    | -71.08    |
| Materials              | 47        | -1.65             | 61.02    | -70.82    |
| Healthcare             | 16        | -5.12             | 64.84    | -49.25    |

### Q2. Top 10 performers over the last year (RANK across the index)

| rank | code | company_name          | sector_name            | one_year_return_pct |
| ---- | ---- | --------------------- | ---------------------- | ------------------- |
| 1    | CDA  | Codan                 | Information Technology | 147.5               |
| 2    | RHC  | Ramsay Health Care    | Healthcare             | 64.8                |
| 3    | STO  | Santos                | Energy                 | 64.1                |
| 4    | BSL  | BlueScope             | Materials              | 61.0                |
| 5    | NHC  | New Hope              | Energy                 | 54.6                |
| 6    | CPU  | Computershare         | Information Technology | 52.6                |
| 7    | QBE  | QBE Insurance         | Financials             | 51.1                |
| 8    | WDS  | Woodside Energy Group | Energy                 | 50.7                |

### Q3. Most volatile stocks — annualised volatility from daily returns (LAG + CTE)

| code | trading_days | annual_volatility_pct |
| ---- | ------------ | --------------------- |
| 4DX  | 254          | 100.7                 |
| CTD  | 254          | 100.5                 |
| TUA  | 254          | 93.9                  |
| EOS  | 254          | 91.0                  |
| ZIP  | 254          | 89.1                  |
| NXT  | 254          | 81.8                  |
| OBM  | 254          | 80.8                  |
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
| Industrials            | 20                  |
| Financials             | 19                  |
| Real Estate            | 14                  |
| Healthcare             | 11                  |
| Communication Services | 9                   |
| Information Technology | 7                   |
| Energy                 | 7                   |

### Q6. 52-week high proximity — how far each stock sits below its yearly peak

| code | company_name           | sector_name            | high_52w | latest_price | pct_below_high |
| ---- | ---------------------- | ---------------------- | -------- | ------------ | -------------- |
| TUA  | Tuas                   | Communication Services | 7.64     | 1.72         | -77.5          |
| LTR  | Liontown Resources     | Materials              | 2.64     | 0.6          | -77.1          |
| DYL  | Deep Yellow            | Energy                 | 2.91     | 0.75         | -74.2          |
| GQG  | GQG Partners           | Financials             | 1.75     | 0.46         | -74.0          |
| CIA  | Champion Iron          | Materials              | 6.59     | 1.76         | -73.2          |
| CTD  | Corporate Travel Manag | Consumer Discretionary | 16.07    | 4.43         | -72.4          |
| 4DX  | 4DMedical              | Healthcare             | 6.8      | 2.16         | -68.2          |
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
| Information Technology | 50.29                  |
| Materials              | 49.76                  |
| Financials             | 46.96                  |
| Energy                 | 44.72                  |
| Healthcare             | 37.33                  |
| Consumer Staples       | 33.87                  |
| Communication Services | 28.16                  |
| Consumer Discretionary | 27.26                  |

### Q9. Risk-adjusted return by sector — return per unit of volatility

| sector_name            | avg_return_pct | avg_volatility_pct | return_per_unit_risk |
| ---------------------- | -------------- | ------------------ | -------------------- |
| Information Technology | 19.8           | 56.2               | 0.35                 |
| Utilities              | 6.7            | 29.4               | 0.23                 |
| Consumer Staples       | 6.2            | 29.2               | 0.21                 |
| Energy                 | 6.5            | 43.1               | 0.15                 |
| Financials             | 3.1            | 30.8               | 0.1                  |
| Industrials            | 3.2            | 36.4               | 0.09                 |
| Materials              | -1.7           | 49.6               | -0.03                |
| Healthcare             | -5.1           | 42.4               | -0.12                |

### Q10. Market-cap leaders and their latest traded price

| code | company_name           | sector_name            | market_cap_b_aud | latest_price |
| ---- | ---------------------- | ---------------------- | ---------------- | ------------ |
| CBA  | Commonwealth Bank      | Financials             | 289.2            | 160.47       |
| BHP  | BHP                    | Materials              | 260.3            | 57.81        |
| WBC  | Westpac                | Financials             | 136.3            | 33.72        |
| ANZ  | Australia & New Zealan | Financials             | 110.4            | 37.65        |
| WES  | Wesfarmers             | Consumer Discretionary | 83.2             | 75.12        |
| MQG  | Macquarie Group        | Financials             | 78.4             | 232.8        |
| NAB  | National Australia Ban | Financials             | 69.8             | 35.5         |
| CSL  | CSL                    | Healthcare             | 67.4             | 199.09       |
