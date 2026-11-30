# ASX 200 — SQL query results

### Q1. Sector performance leaderboard (1-year total return)

| sector_name            | companies | avg_1y_return_pct | best_pct | worst_pct |
| ---------------------- | --------- | ----------------- | -------- | --------- |
| Industrials            | 23        | 6.7               | 71.87    | -38.68    |
| Utilities              | 7         | 4.98              | 28.91    | -11.3     |
| Financials             | 36        | 4.8               | 50.75    | -65.28    |
| Energy                 | 11        | 4.04              | 44.1     | -58.07    |
| Consumer Staples       | 7         | 3.85              | 46.58    | -32.76    |
| Materials              | 47        | 1.51              | 70.72    | -69.43    |
| Information Technology | 7         | 0.51              | 86.11    | -50.72    |
| Healthcare             | 16        | -8.83             | 40.53    | -54.74    |

### Q2. Top 10 performers over the last year (RANK across the index)

| rank | code | company_name           | sector_name            | one_year_return_pct |
| ---- | ---- | ---------------------- | ---------------------- | ------------------- |
| 1    | CDA  | Codan                  | Information Technology | 86.1                |
| 2    | EOS  | Electro Optic Systems  | Industrials            | 71.9                |
| 3    | ALK  | Alkane Resources       | Materials              | 70.7                |
| 4    | REH  | Reece Group            | Industrials            | 57.0                |
| 5    | QBE  | QBE Insurance          | Financials             | 50.7                |
| 6    | BSL  | BlueScope              | Materials              | 48.1                |
| 7    | WOW  | Woolworths Group       | Consumer Staples       | 46.6                |
| 8    | JHX  | James Hardie           | Materials              | 45.9                |

### Q3. Most volatile stocks — annualised volatility from daily returns (LAG + CTE)

| code | trading_days | annual_volatility_pct |
| ---- | ------------ | --------------------- |
| 4DX  | 254          | 106.7                 |
| CTD  | 254          | 98.6                  |
| EOS  | 254          | 95.2                  |
| TUA  | 254          | 93.0                  |
| ZIP  | 253          | 88.4                  |
| DRO  | 254          | 85.4                  |
| OBM  | 254          | 81.4                  |
| NXT  | 254          | 79.9                  |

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
| Financials             | 24                  |
| Materials              | 19                  |
| Industrials            | 16                  |
| Real Estate            | 14                  |
| Healthcare             | 10                  |
| Consumer Discretionary | 8                   |
| Communication Services | 7                   |
| Utilities              | 6                   |

### Q6. 52-week high proximity — how far each stock sits below its yearly peak

| code | company_name           | sector_name            | high_52w | latest_price | pct_below_high |
| ---- | ---------------------- | ---------------------- | -------- | ------------ | -------------- |
| TUA  | Tuas                   | Communication Services | 7.64     | 1.55         | -79.7          |
| LTR  | Liontown Resources     | Materials              | 2.64     | 0.54         | -79.5          |
| CTD  | Corporate Travel Manag | Consumer Discretionary | 16.07    | 3.54         | -78.0          |
| DYL  | Deep Yellow            | Energy                 | 2.91     | 0.68         | -76.8          |
| DRO  | Droneshield            | Industrials            | 4.74     | 1.21         | -74.6          |
| CIA  | Champion Iron          | Materials              | 6.59     | 1.77         | -73.1          |
| LLC  | Lendlease              | Real Estate            | 5.03     | 1.55         | -69.1          |
| GQG  | GQG Partners           | Financials             | 1.75     | 0.56         | -68.0          |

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
| Materials              | 49.66                  |
| Information Technology | 48.3                   |
| Financials             | 46.4                   |
| Energy                 | 42.58                  |
| Healthcare             | 36.83                  |
| Consumer Staples       | 32.6                   |
| Communication Services | 27.99                  |
| Consumer Discretionary | 27.61                  |

### Q9. Risk-adjusted return by sector — return per unit of volatility

| sector_name            | avg_return_pct | avg_volatility_pct | return_per_unit_risk |
| ---------------------- | -------------- | ------------------ | -------------------- |
| Utilities              | 5.0            | 28.1               | 0.18                 |
| Industrials            | 6.7            | 36.9               | 0.18                 |
| Financials             | 4.8            | 30.4               | 0.16                 |
| Consumer Staples       | 3.8            | 28.5               | 0.14                 |
| Energy                 | 4.0            | 42.5               | 0.1                  |
| Materials              | 1.5            | 49.8               | 0.03                 |
| Information Technology | 0.5            | 55.7               | 0.01                 |
| Healthcare             | -8.8           | 42.2               | -0.21                |

### Q10. Market-cap leaders and their latest traded price

| code | company_name           | sector_name            | market_cap_b_aud | latest_price |
| ---- | ---------------------- | ---------------------- | ---------------- | ------------ |
| CBA  | Commonwealth Bank      | Financials             | 289.2            | 170.2        |
| BHP  | BHP                    | Materials              | 260.3            | 55.68        |
| WBC  | Westpac                | Financials             | 136.3            | 36.11        |
| ANZ  | Australia & New Zealan | Financials             | 110.4            | 39.4         |
| WES  | Wesfarmers             | Consumer Discretionary | 83.2             | 78.65        |
| MQG  | Macquarie Group        | Financials             | 78.4             | 238.78       |
| NAB  | National Australia Ban | Financials             | 69.8             | 36.93        |
| CSL  | CSL                    | Healthcare             | 67.4             | 207.74       |
