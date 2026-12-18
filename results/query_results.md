# ASX 200 — SQL query results

### Q1. Sector performance leaderboard (1-year total return)

| sector_name            | companies | avg_1y_return_pct | best_pct | worst_pct |
| ---------------------- | --------- | ----------------- | -------- | --------- |
| Information Technology | 7         | 20.55             | 148.56   | -39.62    |
| Energy                 | 11        | 8.06              | 57.93    | -51.96    |
| Utilities              | 7         | 6.37              | 16.85    | -2.12     |
| Industrials            | 23        | 5.55              | 52.38    | -43.57    |
| Consumer Staples       | 7         | 4.94              | 35.15    | -28.75    |
| Financials             | 36        | 2.63              | 48.09    | -70.99    |
| Materials              | 47        | 1.49              | 58.98    | -71.65    |
| Healthcare             | 16        | -4.29             | 68.85    | -54.04    |

### Q2. Top 10 performers over the last year (RANK across the index)

| rank | code | company_name       | sector_name            | one_year_return_pct |
| ---- | ---- | ------------------ | ---------------------- | ------------------- |
| 1    | CDA  | Codan              | Information Technology | 148.6               |
| 2    | RHC  | Ramsay Health Care | Healthcare             | 68.8                |
| 3    | BSL  | BlueScope          | Materials              | 59.0                |
| 4    | STO  | Santos             | Energy                 | 57.9                |
| 5    | ALK  | Alkane Resources   | Materials              | 55.5                |
| 6    | NHC  | New Hope           | Energy                 | 54.9                |
| 7    | NWH  | NRW Holdings       | Industrials            | 52.4                |
| 8    | CPU  | Computershare      | Information Technology | 51.8                |

### Q3. Most volatile stocks — annualised volatility from daily returns (LAG + CTE)

| code | trading_days | annual_volatility_pct |
| ---- | ------------ | --------------------- |
| 4DX  | 254          | 102.6                 |
| CTD  | 254          | 100.4                 |
| TUA  | 254          | 93.8                  |
| EOS  | 254          | 90.6                  |
| ZIP  | 254          | 88.9                  |
| NXT  | 254          | 82.1                  |
| DRO  | 254          | 81.6                  |
| OBM  | 254          | 80.9                  |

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
| Materials              | 29                  |
| Financials             | 18                  |
| Industrials            | 17                  |
| Real Estate            | 12                  |
| Healthcare             | 8                   |
| Energy                 | 8                   |
| Communication Services | 7                   |
| Information Technology | 6                   |

### Q6. 52-week high proximity — how far each stock sits below its yearly peak

| code | company_name           | sector_name            | high_52w | latest_price | pct_below_high |
| ---- | ---------------------- | ---------------------- | -------- | ------------ | -------------- |
| LTR  | Liontown Resources     | Materials              | 2.64     | 0.56         | -78.8          |
| TUA  | Tuas                   | Communication Services | 7.64     | 1.7          | -77.8          |
| GQG  | GQG Partners           | Financials             | 1.75     | 0.45         | -74.6          |
| CIA  | Champion Iron          | Materials              | 6.59     | 1.7          | -74.3          |
| DYL  | Deep Yellow            | Energy                 | 2.91     | 0.8          | -72.7          |
| CTD  | Corporate Travel Manag | Consumer Discretionary | 16.07    | 4.4          | -72.6          |
| DRO  | Droneshield            | Industrials            | 4.74     | 1.41         | -70.4          |
| 4DX  | 4DMedical              | Healthcare             | 6.8      | 2.09         | -69.3          |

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
| Information Technology | 50.61                  |
| Materials              | 50.28                  |
| Financials             | 47.17                  |
| Energy                 | 44.93                  |
| Healthcare             | 37.3                   |
| Consumer Staples       | 33.94                  |
| Communication Services | 28.28                  |
| Consumer Discretionary | 27.7                   |

### Q9. Risk-adjusted return by sector — return per unit of volatility

| sector_name            | avg_return_pct | avg_volatility_pct | return_per_unit_risk |
| ---------------------- | -------------- | ------------------ | -------------------- |
| Information Technology | 20.6           | 56.3               | 0.37                 |
| Utilities              | 6.4            | 29.1               | 0.22                 |
| Energy                 | 8.1            | 43.3               | 0.19                 |
| Consumer Staples       | 4.9            | 29.1               | 0.17                 |
| Industrials            | 5.6            | 36.5               | 0.15                 |
| Financials             | 2.6            | 30.8               | 0.09                 |
| Materials              | 1.5            | 49.7               | 0.03                 |
| Healthcare             | -4.3           | 42.4               | -0.1                 |

### Q10. Market-cap leaders and their latest traded price

| code | company_name           | sector_name            | market_cap_b_aud | latest_price |
| ---- | ---------------------- | ---------------------- | ---------------- | ------------ |
| CBA  | Commonwealth Bank      | Financials             | 289.2            | 156.58       |
| BHP  | BHP                    | Materials              | 260.3            | 57.37        |
| WBC  | Westpac                | Financials             | 136.3            | 32.8         |
| ANZ  | Australia & New Zealan | Financials             | 110.4            | 36.71        |
| WES  | Wesfarmers             | Consumer Discretionary | 83.2             | 73.34        |
| MQG  | Macquarie Group        | Financials             | 78.4             | 226.61       |
| NAB  | National Australia Ban | Financials             | 69.8             | 34.55        |
| CSL  | CSL                    | Healthcare             | 67.4             | 196.94       |
