# ASX 200 — SQL query results

### Q1. Sector performance leaderboard (1-year total return)

| sector_name            | companies | avg_1y_return_pct | best_pct | worst_pct |
| ---------------------- | --------- | ----------------- | -------- | --------- |
| Information Technology | 7         | 20.1              | 147.83   | -37.57    |
| Utilities              | 7         | 7.1               | 15.63    | -3.62     |
| Energy                 | 11        | 6.56              | 63.74    | -58.93    |
| Consumer Staples       | 7         | 5.2               | 28.11    | -31.91    |
| Financials             | 36        | 3.45              | 54.43    | -69.96    |
| Industrials            | 23        | 3.43              | 50.26    | -53.34    |
| Materials              | 47        | -0.4              | 62.39    | -70.16    |
| Healthcare             | 16        | -4.81             | 65.3     | -51.84    |

### Q2. Top 10 performers over the last year (RANK across the index)

| rank | code | company_name          | sector_name            | one_year_return_pct |
| ---- | ---- | --------------------- | ---------------------- | ------------------- |
| 1    | CDA  | Codan                 | Information Technology | 147.8               |
| 2    | RHC  | Ramsay Health Care    | Healthcare             | 65.3                |
| 3    | STO  | Santos                | Energy                 | 63.7                |
| 4    | BSL  | BlueScope             | Materials              | 62.4                |
| 5    | QBE  | QBE Insurance         | Financials             | 54.4                |
| 6    | CPU  | Computershare         | Information Technology | 53.6                |
| 7    | NHC  | New Hope              | Energy                 | 52.6                |
| 8    | WDS  | Woodside Energy Group | Energy                 | 50.5                |

### Q3. Most volatile stocks — annualised volatility from daily returns (LAG + CTE)

| code | trading_days | annual_volatility_pct |
| ---- | ------------ | --------------------- |
| 4DX  | 254          | 100.6                 |
| CTD  | 254          | 100.5                 |
| TUA  | 254          | 93.8                  |
| EOS  | 254          | 91.1                  |
| ZIP  | 254          | 89.0                  |
| NXT  | 254          | 81.8                  |
| OBM  | 254          | 81.0                  |
| DRO  | 254          | 80.5                  |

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
| Materials              | 36                  |
| Industrials            | 20                  |
| Financials             | 18                  |
| Real Estate            | 14                  |
| Healthcare             | 10                  |
| Energy                 | 8                   |
| Communication Services | 8                   |
| Information Technology | 7                   |

### Q6. 52-week high proximity — how far each stock sits below its yearly peak

| code | company_name           | sector_name            | high_52w | latest_price | pct_below_high |
| ---- | ---------------------- | ---------------------- | -------- | ------------ | -------------- |
| TUA  | Tuas                   | Communication Services | 7.64     | 1.74         | -77.3          |
| LTR  | Liontown Resources     | Materials              | 2.64     | 0.62         | -76.5          |
| DYL  | Deep Yellow            | Energy                 | 2.91     | 0.77         | -73.5          |
| GQG  | GQG Partners           | Financials             | 1.75     | 0.47         | -73.2          |
| CTD  | Corporate Travel Manag | Consumer Discretionary | 16.07    | 4.37         | -72.8          |
| CIA  | Champion Iron          | Materials              | 6.59     | 1.82         | -72.4          |
| 4DX  | 4DMedical              | Healthcare             | 6.8      | 2.14         | -68.5          |
| DRO  | Droneshield            | Industrials            | 4.74     | 1.53         | -67.6          |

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
| Information Technology | 50.24                  |
| Materials              | 49.71                  |
| Financials             | 46.91                  |
| Energy                 | 44.71                  |
| Healthcare             | 37.32                  |
| Consumer Staples       | 33.87                  |
| Communication Services | 28.14                  |
| Consumer Discretionary | 27.22                  |

### Q9. Risk-adjusted return by sector — return per unit of volatility

| sector_name            | avg_return_pct | avg_volatility_pct | return_per_unit_risk |
| ---------------------- | -------------- | ------------------ | -------------------- |
| Information Technology | 20.1           | 56.2               | 0.36                 |
| Utilities              | 7.1            | 29.4               | 0.24                 |
| Consumer Staples       | 5.2            | 29.1               | 0.18                 |
| Energy                 | 6.6            | 43.1               | 0.15                 |
| Financials             | 3.5            | 30.8               | 0.11                 |
| Industrials            | 3.4            | 36.4               | 0.09                 |
| Materials              | -0.4           | 49.6               | -0.01                |
| Healthcare             | -4.8           | 42.4               | -0.11                |

### Q10. Market-cap leaders and their latest traded price

| code | company_name           | sector_name            | market_cap_b_aud | latest_price |
| ---- | ---------------------- | ---------------------- | ---------------- | ------------ |
| CBA  | Commonwealth Bank      | Financials             | 289.2            | 161.1        |
| BHP  | BHP                    | Materials              | 260.3            | 58.66        |
| WBC  | Westpac                | Financials             | 136.3            | 33.9         |
| ANZ  | Australia & New Zealan | Financials             | 110.4            | 38.07        |
| WES  | Wesfarmers             | Consumer Discretionary | 83.2             | 75.38        |
| MQG  | Macquarie Group        | Financials             | 78.4             | 233.87       |
| NAB  | National Australia Ban | Financials             | 69.8             | 35.87        |
| CSL  | CSL                    | Healthcare             | 67.4             | 199.85       |
