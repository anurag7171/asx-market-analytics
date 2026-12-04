# ASX 200 — SQL query results

### Q1. Sector performance leaderboard (1-year total return)

| sector_name            | companies | avg_1y_return_pct | best_pct | worst_pct |
| ---------------------- | --------- | ----------------- | -------- | --------- |
| Industrials            | 23        | 10.8              | 72.11    | -30.42    |
| Financials             | 36        | 6.88              | 60.68    | -64.95    |
| Utilities              | 7         | 6.6               | 31.0     | -9.29     |
| Consumer Staples       | 7         | 6.59              | 46.56    | -33.84    |
| Energy                 | 11        | 6.15              | 50.4     | -57.66    |
| Information Technology | 7         | 4.95              | 101.62   | -45.47    |
| Materials              | 47        | 4.67              | 71.65    | -69.08    |
| Healthcare             | 16        | -6.75             | 50.98    | -57.78    |

### Q2. Top 10 performers over the last year (RANK across the index)

| rank | code | company_name           | sector_name            | one_year_return_pct |
| ---- | ---- | ---------------------- | ---------------------- | ------------------- |
| 1    | CDA  | Codan                  | Information Technology | 101.6               |
| 2    | EOS  | Electro Optic Systems  | Industrials            | 72.1                |
| 3    | ALK  | Alkane Resources       | Materials              | 71.6                |
| 4    | REH  | Reece Group            | Industrials            | 61.6                |
| 5    | QBE  | QBE Insurance          | Financials             | 60.7                |
| 6    | BSL  | BlueScope              | Materials              | 55.8                |
| 7    | RHC  | Ramsay Health Care     | Healthcare             | 51.0                |
| 8    | NHC  | New Hope               | Energy                 | 50.4                |

### Q3. Most volatile stocks — annualised volatility from daily returns (LAG + CTE)

| code | trading_days | annual_volatility_pct |
| ---- | ------------ | --------------------- |
| 4DX  | 254          | 105.8                 |
| CTD  | 254          | 99.6                  |
| EOS  | 254          | 95.4                  |
| TUA  | 254          | 93.1                  |
| ZIP  | 254          | 88.6                  |
| DRO  | 254          | 86.0                  |
| OBM  | 254          | 81.6                  |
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
| Healthcare             | 11                  |
| Consumer Discretionary | 8                   |
| Information Technology | 7                   |
| Communication Services | 7                   |

### Q6. 52-week high proximity — how far each stock sits below its yearly peak

| code | company_name           | sector_name            | high_52w | latest_price | pct_below_high |
| ---- | ---------------------- | ---------------------- | -------- | ------------ | -------------- |
| TUA  | Tuas                   | Communication Services | 7.64     | 1.49         | -80.5          |
| LTR  | Liontown Resources     | Materials              | 2.64     | 0.57         | -78.4          |
| DYL  | Deep Yellow            | Energy                 | 2.91     | 0.7          | -75.8          |
| CTD  | Corporate Travel Manag | Consumer Discretionary | 16.07    | 3.97         | -75.3          |
| CIA  | Champion Iron          | Materials              | 6.59     | 1.83         | -72.2          |
| DRO  | Droneshield            | Industrials            | 4.74     | 1.46         | -69.3          |
| GQG  | GQG Partners           | Financials             | 1.75     | 0.55         | -68.6          |
| LLC  | Lendlease              | Real Estate            | 5.03     | 1.68         | -66.6          |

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
| Materials              | 49.62                  |
| Information Technology | 47.96                  |
| Financials             | 46.42                  |
| Energy                 | 43.87                  |
| Healthcare             | 36.87                  |
| Consumer Staples       | 32.54                  |
| Communication Services | 28.06                  |
| Consumer Discretionary | 27.58                  |

### Q9. Risk-adjusted return by sector — return per unit of volatility

| sector_name            | avg_return_pct | avg_volatility_pct | return_per_unit_risk |
| ---------------------- | -------------- | ------------------ | -------------------- |
| Industrials            | 10.8           | 37.0               | 0.29                 |
| Utilities              | 6.6            | 28.4               | 0.23                 |
| Financials             | 6.9            | 30.5               | 0.23                 |
| Consumer Staples       | 6.6            | 28.5               | 0.23                 |
| Energy                 | 6.1            | 42.9               | 0.14                 |
| Materials              | 4.7            | 49.8               | 0.09                 |
| Information Technology | 4.9            | 55.8               | 0.09                 |
| Healthcare             | -6.8           | 42.4               | -0.16                |

### Q10. Market-cap leaders and their latest traded price

| code | company_name           | sector_name            | market_cap_b_aud | latest_price |
| ---- | ---------------------- | ---------------------- | ---------------- | ------------ |
| CBA  | Commonwealth Bank      | Financials             | 289.2            | 176.74       |
| BHP  | BHP                    | Materials              | 260.3            | 57.09        |
| WBC  | Westpac                | Financials             | 136.3            | 37.72        |
| ANZ  | Australia & New Zealan | Financials             | 110.4            | 41.09        |
| WES  | Wesfarmers             | Consumer Discretionary | 83.2             | 79.23        |
| MQG  | Macquarie Group        | Financials             | 78.4             | 244.13       |
| NAB  | National Australia Ban | Financials             | 69.8             | 38.57        |
| CSL  | CSL                    | Healthcare             | 67.4             | 196.0        |
