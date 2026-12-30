# ASX 200 — SQL query results

### Q1. Sector performance leaderboard (1-year total return)

| sector_name            | companies | avg_1y_return_pct | best_pct | worst_pct |
| ---------------------- | --------- | ----------------- | -------- | --------- |
| Information Technology | 7         | 22.73             | 153.56   | -40.09    |
| Utilities              | 7         | 10.03             | 18.71    | -0.15     |
| Energy                 | 11        | 8.09              | 66.71    | -59.89    |
| Consumer Staples       | 7         | 7.45              | 31.09    | -31.74    |
| Financials             | 36        | 4.82              | 57.43    | -70.18    |
| Industrials            | 23        | 4.59              | 51.25    | -47.28    |
| Materials              | 47        | -0.52             | 62.93    | -72.74    |
| Healthcare             | 16        | -3.3              | 71.83    | -51.28    |

### Q2. Top 10 performers over the last year (RANK across the index)

| rank | code | company_name          | sector_name            | one_year_return_pct |
| ---- | ---- | --------------------- | ---------------------- | ------------------- |
| 1    | CDA  | Codan                 | Information Technology | 153.6               |
| 2    | RHC  | Ramsay Health Care    | Healthcare             | 71.8                |
| 3    | STO  | Santos                | Energy                 | 66.7                |
| 4    | BSL  | BlueScope             | Materials              | 62.9                |
| 5    | QBE  | QBE Insurance         | Financials             | 57.4                |
| 6    | CPU  | Computershare         | Information Technology | 56.2                |
| 7    | WDS  | Woodside Energy Group | Energy                 | 53.1                |
| 8    | NHC  | New Hope              | Energy                 | 52.9                |

### Q3. Most volatile stocks — annualised volatility from daily returns (LAG + CTE)

| code | trading_days | annual_volatility_pct |
| ---- | ------------ | --------------------- |
| 4DX  | 254          | 100.6                 |
| CTD  | 254          | 100.5                 |
| TUA  | 254          | 93.8                  |
| EOS  | 254          | 91.2                  |
| ZIP  | 254          | 89.1                  |
| NXT  | 254          | 81.9                  |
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
| Materials              | 31                  |
| Industrials            | 21                  |
| Financials             | 20                  |
| Real Estate            | 14                  |
| Healthcare             | 11                  |
| Communication Services | 9                   |
| Energy                 | 7                   |
| Consumer Discretionary | 7                   |

### Q6. 52-week high proximity — how far each stock sits below its yearly peak

| code | company_name           | sector_name            | high_52w | latest_price | pct_below_high |
| ---- | ---------------------- | ---------------------- | -------- | ------------ | -------------- |
| LTR  | Liontown Resources     | Materials              | 2.64     | 0.59         | -77.7          |
| TUA  | Tuas                   | Communication Services | 7.64     | 1.7          | -77.7          |
| DYL  | Deep Yellow            | Energy                 | 2.91     | 0.73         | -74.9          |
| CIA  | Champion Iron          | Materials              | 6.59     | 1.66         | -74.8          |
| GQG  | GQG Partners           | Financials             | 1.75     | 0.46         | -73.7          |
| CTD  | Corporate Travel Manag | Consumer Discretionary | 16.07    | 4.33         | -73.1          |
| 4DX  | 4DMedical              | Healthcare             | 6.8      | 2.1          | -69.1          |
| DRO  | Droneshield            | Industrials            | 4.74     | 1.65         | -65.3          |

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
| Information Technology | 50.34                  |
| Materials              | 49.74                  |
| Financials             | 46.99                  |
| Energy                 | 44.78                  |
| Healthcare             | 37.35                  |
| Consumer Staples       | 33.9                   |
| Communication Services | 28.18                  |
| Consumer Discretionary | 27.25                  |

### Q9. Risk-adjusted return by sector — return per unit of volatility

| sector_name            | avg_return_pct | avg_volatility_pct | return_per_unit_risk |
| ---------------------- | -------------- | ------------------ | -------------------- |
| Information Technology | 22.7           | 56.2               | 0.4                  |
| Utilities              | 10.0           | 29.5               | 0.34                 |
| Consumer Staples       | 7.5            | 29.0               | 0.26                 |
| Energy                 | 8.1            | 43.1               | 0.19                 |
| Financials             | 4.8            | 30.8               | 0.16                 |
| Industrials            | 4.6            | 36.6               | 0.13                 |
| Materials              | -0.5           | 49.6               | -0.01                |
| Healthcare             | -3.3           | 42.4               | -0.08                |

### Q10. Market-cap leaders and their latest traded price

| code | company_name           | sector_name            | market_cap_b_aud | latest_price |
| ---- | ---------------------- | ---------------------- | ---------------- | ------------ |
| CBA  | Commonwealth Bank      | Financials             | 289.2            | 163.12       |
| BHP  | BHP                    | Materials              | 260.3            | 58.33        |
| WBC  | Westpac                | Financials             | 136.3            | 34.13        |
| ANZ  | Australia & New Zealan | Financials             | 110.4            | 38.34        |
| WES  | Wesfarmers             | Consumer Discretionary | 83.2             | 76.5         |
| MQG  | Macquarie Group        | Financials             | 78.4             | 236.18       |
| NAB  | National Australia Ban | Financials             | 69.8             | 36.16        |
| CSL  | CSL                    | Healthcare             | 67.4             | 203.51       |
