# ASX 200 — SQL query results

### Q1. Sector performance leaderboard (1-year total return)

| sector_name            | companies | avg_1y_return_pct | best_pct | worst_pct |
| ---------------------- | --------- | ----------------- | -------- | --------- |
| Information Technology | 7         | 22.3              | 153.82   | -39.7     |
| Utilities              | 7         | 9.55              | 20.96    | -0.04     |
| Energy                 | 11        | 6.62              | 63.23    | -60.6     |
| Consumer Staples       | 7         | 5.58              | 29.01    | -32.88    |
| Financials             | 36        | 3.57              | 54.33    | -70.75    |
| Industrials            | 23        | 3.19              | 48.45    | -46.43    |
| Materials              | 47        | -0.57             | 61.39    | -72.76    |
| Healthcare             | 16        | -3.54             | 70.24    | -49.73    |

### Q2. Top 10 performers over the last year (RANK across the index)

| rank | code | company_name          | sector_name            | one_year_return_pct |
| ---- | ---- | --------------------- | ---------------------- | ------------------- |
| 1    | CDA  | Codan                 | Information Technology | 153.8               |
| 2    | RHC  | Ramsay Health Care    | Healthcare             | 70.2                |
| 3    | STO  | Santos                | Energy                 | 63.2                |
| 4    | BSL  | BlueScope             | Materials              | 61.4                |
| 5    | CPU  | Computershare         | Information Technology | 55.9                |
| 6    | QBE  | QBE Insurance         | Financials             | 54.3                |
| 7    | WDS  | Woodside Energy Group | Energy                 | 50.4                |
| 8    | NHC  | New Hope              | Energy                 | 49.3                |

### Q3. Most volatile stocks — annualised volatility from daily returns (LAG + CTE)

| code | trading_days | annual_volatility_pct |
| ---- | ------------ | --------------------- |
| 4DX  | 254          | 100.6                 |
| CTD  | 254          | 100.5                 |
| TUA  | 254          | 93.8                  |
| EOS  | 254          | 91.2                  |
| ZIP  | 254          | 89.1                  |
| NXT  | 254          | 82.0                  |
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
| Industrials            | 18                  |
| Financials             | 17                  |
| Healthcare             | 11                  |
| Real Estate            | 10                  |
| Communication Services | 7                   |
| Utilities              | 6                   |
| Information Technology | 6                   |

### Q6. 52-week high proximity — how far each stock sits below its yearly peak

| code | company_name           | sector_name            | high_52w | latest_price | pct_below_high |
| ---- | ---------------------- | ---------------------- | -------- | ------------ | -------------- |
| TUA  | Tuas                   | Communication Services | 7.64     | 1.71         | -77.7          |
| LTR  | Liontown Resources     | Materials              | 2.64     | 0.6          | -77.1          |
| DYL  | Deep Yellow            | Energy                 | 2.91     | 0.72         | -75.1          |
| CIA  | Champion Iron          | Materials              | 6.59     | 1.65         | -75.0          |
| GQG  | GQG Partners           | Financials             | 1.75     | 0.45         | -74.3          |
| CTD  | Corporate Travel Manag | Consumer Discretionary | 16.07    | 4.37         | -72.8          |
| 4DX  | 4DMedical              | Healthcare             | 6.8      | 2.08         | -69.4          |
| LLC  | Lendlease              | Real Estate            | 4.95     | 1.71         | -65.4          |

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
| Materials              | 49.76                  |
| Financials             | 47.02                  |
| Energy                 | 44.79                  |
| Healthcare             | 37.36                  |
| Consumer Staples       | 33.93                  |
| Communication Services | 28.19                  |
| Consumer Discretionary | 27.26                  |

### Q9. Risk-adjusted return by sector — return per unit of volatility

| sector_name            | avg_return_pct | avg_volatility_pct | return_per_unit_risk |
| ---------------------- | -------------- | ------------------ | -------------------- |
| Information Technology | 22.3           | 56.2               | 0.4                  |
| Utilities              | 9.5            | 29.5               | 0.32                 |
| Consumer Staples       | 5.6            | 29.1               | 0.19                 |
| Energy                 | 6.6            | 43.2               | 0.15                 |
| Financials             | 3.6            | 30.9               | 0.12                 |
| Industrials            | 3.2            | 36.7               | 0.09                 |
| Materials              | -0.6           | 49.6               | -0.01                |
| Healthcare             | -3.5           | 42.4               | -0.08                |

### Q10. Market-cap leaders and their latest traded price

| code | company_name           | sector_name            | market_cap_b_aud | latest_price |
| ---- | ---------------------- | ---------------------- | ---------------- | ------------ |
| CBA  | Commonwealth Bank      | Financials             | 289.2            | 160.59       |
| BHP  | BHP                    | Materials              | 260.3            | 58.93        |
| WBC  | Westpac                | Financials             | 136.3            | 33.62        |
| ANZ  | Australia & New Zealan | Financials             | 110.4            | 37.75        |
| WES  | Wesfarmers             | Consumer Discretionary | 83.2             | 75.6         |
| MQG  | Macquarie Group        | Financials             | 78.4             | 234.7        |
| NAB  | National Australia Ban | Financials             | 69.8             | 35.61        |
| CSL  | CSL                    | Healthcare             | 67.4             | 202.58       |
