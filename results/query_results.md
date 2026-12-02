# ASX 200 — SQL query results

### Q1. Sector performance leaderboard (1-year total return)

| sector_name            | companies | avg_1y_return_pct | best_pct | worst_pct |
| ---------------------- | --------- | ----------------- | -------- | --------- |
| Energy                 | 11        | 9.42              | 61.97    | -54.08    |
| Industrials            | 23        | 8.52              | 68.99    | -30.91    |
| Financials             | 36        | 5.72              | 52.81    | -63.56    |
| Utilities              | 7         | 5.45              | 32.42    | -10.03    |
| Consumer Staples       | 7         | 4.81              | 48.18    | -34.7     |
| Information Technology | 7         | 3.77              | 91.99    | -46.85    |
| Materials              | 47        | 2.36              | 65.78    | -69.65    |
| Healthcare             | 16        | -6.9              | 46.13    | -54.95    |

### Q2. Top 10 performers over the last year (RANK across the index)

| rank | code | company_name           | sector_name            | one_year_return_pct |
| ---- | ---- | ---------------------- | ---------------------- | ------------------- |
| 1    | CDA  | Codan                  | Information Technology | 92.0                |
| 2    | EOS  | Electro Optic Systems  | Industrials            | 69.0                |
| 3    | ALK  | Alkane Resources       | Materials              | 65.8                |
| 4    | REH  | Reece Group            | Industrials            | 63.2                |
| 5    | STO  | Santos                 | Energy                 | 62.0                |
| 6    | BSL  | BlueScope              | Materials              | 58.6                |
| 7    | QBE  | QBE Insurance          | Financials             | 52.8                |
| 8    | WOW  | Woolworths Group       | Consumer Staples       | 48.2                |

### Q3. Most volatile stocks — annualised volatility from daily returns (LAG + CTE)

| code | trading_days | annual_volatility_pct |
| ---- | ------------ | --------------------- |
| 4DX  | 254          | 106.6                 |
| CTD  | 254          | 99.5                  |
| EOS  | 254          | 95.2                  |
| TUA  | 254          | 93.0                  |
| ZIP  | 254          | 87.6                  |
| DRO  | 254          | 85.5                  |
| OBM  | 254          | 81.5                  |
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
| Financials             | 26                  |
| Industrials            | 18                  |
| Materials              | 17                  |
| Real Estate            | 14                  |
| Healthcare             | 10                  |
| Consumer Discretionary | 9                   |
| Communication Services | 8                   |
| Utilities              | 6                   |

### Q6. 52-week high proximity — how far each stock sits below its yearly peak

| code | company_name           | sector_name            | high_52w | latest_price | pct_below_high |
| ---- | ---------------------- | ---------------------- | -------- | ------------ | -------------- |
| TUA  | Tuas                   | Communication Services | 7.64     | 1.59         | -79.2          |
| LTR  | Liontown Resources     | Materials              | 2.64     | 0.57         | -78.2          |
| CTD  | Corporate Travel Manag | Consumer Discretionary | 16.07    | 3.89         | -75.8          |
| DYL  | Deep Yellow            | Energy                 | 2.91     | 0.74         | -74.7          |
| CIA  | Champion Iron          | Materials              | 6.59     | 1.76         | -73.3          |
| DRO  | Droneshield            | Industrials            | 4.74     | 1.3          | -72.5          |
| GQG  | GQG Partners           | Financials             | 1.75     | 0.57         | -67.2          |
| LLC  | Lendlease              | Real Estate            | 5.03     | 1.68         | -66.7          |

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
| Materials              | 49.4                   |
| Information Technology | 47.63                  |
| Financials             | 46.21                  |
| Energy                 | 43.6                   |
| Healthcare             | 36.64                  |
| Consumer Staples       | 32.42                  |
| Communication Services | 27.92                  |
| Consumer Discretionary | 27.51                  |

### Q9. Risk-adjusted return by sector — return per unit of volatility

| sector_name            | avg_return_pct | avg_volatility_pct | return_per_unit_risk |
| ---------------------- | -------------- | ------------------ | -------------------- |
| Industrials            | 8.5            | 36.9               | 0.23                 |
| Energy                 | 9.4            | 42.9               | 0.22                 |
| Utilities              | 5.4            | 28.4               | 0.19                 |
| Financials             | 5.7            | 30.4               | 0.19                 |
| Consumer Staples       | 4.8            | 28.5               | 0.17                 |
| Information Technology | 3.8            | 55.8               | 0.07                 |
| Materials              | 2.4            | 49.8               | 0.05                 |
| Healthcare             | -6.9           | 42.3               | -0.16                |

### Q10. Market-cap leaders and their latest traded price

| code | company_name           | sector_name            | market_cap_b_aud | latest_price |
| ---- | ---------------------- | ---------------------- | ---------------- | ------------ |
| CBA  | Commonwealth Bank      | Financials             | 289.2            | 171.15       |
| BHP  | BHP                    | Materials              | 260.3            | 55.98        |
| WBC  | Westpac                | Financials             | 136.3            | 36.56        |
| ANZ  | Australia & New Zealan | Financials             | 110.4            | 40.01        |
| WES  | Wesfarmers             | Consumer Discretionary | 83.2             | 78.79        |
| MQG  | Macquarie Group        | Financials             | 78.4             | 240.4        |
| NAB  | National Australia Ban | Financials             | 69.8             | 37.52        |
| CSL  | CSL                    | Healthcare             | 67.4             | 207.81       |
