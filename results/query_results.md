# ASX 200 — SQL query results

### Q1. Sector performance leaderboard (1-year total return)

| sector_name            | companies | avg_1y_return_pct | best_pct | worst_pct |
| ---------------------- | --------- | ----------------- | -------- | --------- |
| Industrials            | 23        | 10.02             | 76.01    | -31.58    |
| Energy                 | 11        | 7.56              | 52.96    | -55.65    |
| Financials             | 36        | 6.56              | 56.74    | -64.83    |
| Consumer Staples       | 7         | 4.57              | 46.41    | -34.62    |
| Information Technology | 7         | 4.42              | 96.11    | -43.42    |
| Materials              | 47        | 3.49              | 63.0     | -68.38    |
| Utilities              | 7         | 3.27              | 29.65    | -12.91    |
| Healthcare             | 16        | -7.57             | 45.51    | -57.69    |

### Q2. Top 10 performers over the last year (RANK across the index)

| rank | code | company_name           | sector_name            | one_year_return_pct |
| ---- | ---- | ---------------------- | ---------------------- | ------------------- |
| 1    | CDA  | Codan                  | Information Technology | 96.1                |
| 2    | EOS  | Electro Optic Systems  | Industrials            | 76.0                |
| 3    | ALK  | Alkane Resources       | Materials              | 63.0                |
| 4    | REH  | Reece Group            | Industrials            | 62.5                |
| 5    | QBE  | QBE Insurance          | Financials             | 56.7                |
| 6    | BSL  | BlueScope              | Materials              | 55.6                |
| 7    | STO  | Santos                 | Energy                 | 53.0                |
| 8    | NHC  | New Hope               | Energy                 | 50.8                |

### Q3. Most volatile stocks — annualised volatility from daily returns (LAG + CTE)

| code | trading_days | annual_volatility_pct |
| ---- | ------------ | --------------------- |
| 4DX  | 254          | 105.7                 |
| CTD  | 254          | 99.6                  |
| EOS  | 254          | 95.3                  |
| TUA  | 254          | 93.0                  |
| ZIP  | 254          | 88.2                  |
| DRO  | 254          | 86.0                  |
| OBM  | 254          | 81.5                  |
| NXT  | 254          | 80.1                  |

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
| Financials             | 27                  |
| Materials              | 26                  |
| Industrials            | 19                  |
| Real Estate            | 14                  |
| Healthcare             | 9                   |
| Consumer Discretionary | 9                   |
| Communication Services | 8                   |
| Information Technology | 6                   |

### Q6. 52-week high proximity — how far each stock sits below its yearly peak

| code | company_name           | sector_name            | high_52w | latest_price | pct_below_high |
| ---- | ---------------------- | ---------------------- | -------- | ------------ | -------------- |
| TUA  | Tuas                   | Communication Services | 7.64     | 1.58         | -79.3          |
| LTR  | Liontown Resources     | Materials              | 2.64     | 0.61         | -76.9          |
| CTD  | Corporate Travel Manag | Consumer Discretionary | 16.07    | 3.95         | -75.4          |
| DYL  | Deep Yellow            | Energy                 | 2.91     | 0.74         | -74.4          |
| CIA  | Champion Iron          | Materials              | 6.59     | 1.84         | -72.1          |
| DRO  | Droneshield            | Industrials            | 4.74     | 1.45         | -69.4          |
| GQG  | GQG Partners           | Financials             | 1.75     | 0.56         | -68.3          |
| LLC  | Lendlease              | Real Estate            | 5.03     | 1.65         | -67.3          |

### Q7. Maximum drawdown per stock — running peak (window MAX) then deepest trough

| code | company_name           | max_drawdown_pct |
| ---- | ---------------------- | ---------------- |
| CTD  | Corporate Travel Manag | -87.6            |
| TUA  | Tuas                   | -83.6            |
| LTR  | Liontown Resources     | -79.9            |
| DYL  | Deep Yellow            | -78.7            |
| DRO  | Droneshield            | -78.1            |
| CIA  | Champion Iron          | -75.2            |
| GQG  | GQG Partners           | -70.6            |
| 4DX  | 4DMedical              | -70.1            |

### Q8. Average daily traded value by sector (liquidity, in actual A$) — JOIN + agg

| sector_name            | avg_daily_turnover_m_a |
| ---------------------- | ---------------------- |
| Materials              | 49.56                  |
| Information Technology | 47.88                  |
| Financials             | 46.38                  |
| Energy                 | 43.82                  |
| Healthcare             | 36.85                  |
| Consumer Staples       | 32.51                  |
| Communication Services | 28.02                  |
| Consumer Discretionary | 27.59                  |

### Q9. Risk-adjusted return by sector — return per unit of volatility

| sector_name            | avg_return_pct | avg_volatility_pct | return_per_unit_risk |
| ---------------------- | -------------- | ------------------ | -------------------- |
| Industrials            | 10.0           | 37.0               | 0.27                 |
| Financials             | 6.6            | 30.5               | 0.22                 |
| Energy                 | 7.6            | 42.9               | 0.18                 |
| Consumer Staples       | 4.6            | 28.5               | 0.16                 |
| Utilities              | 3.3            | 28.3               | 0.12                 |
| Information Technology | 4.4            | 55.8               | 0.08                 |
| Materials              | 3.5            | 49.8               | 0.07                 |
| Healthcare             | -7.6           | 42.4               | -0.18                |

### Q10. Market-cap leaders and their latest traded price

| code | company_name           | sector_name            | market_cap_b_aud | latest_price |
| ---- | ---------------------- | ---------------------- | ---------------- | ------------ |
| CBA  | Commonwealth Bank      | Financials             | 289.2            | 174.92       |
| BHP  | BHP                    | Materials              | 260.3            | 57.41        |
| WBC  | Westpac                | Financials             | 136.3            | 37.51        |
| ANZ  | Australia & New Zealan | Financials             | 110.4            | 40.75        |
| WES  | Wesfarmers             | Consumer Discretionary | 83.2             | 78.29        |
| MQG  | Macquarie Group        | Financials             | 78.4             | 244.75       |
| NAB  | National Australia Ban | Financials             | 69.8             | 38.76        |
| CSL  | CSL                    | Healthcare             | 67.4             | 190.2        |
