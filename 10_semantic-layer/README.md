# Semantic layer

Metric view `adventureworks.gold.sales_metrics` defines each business number once. **Status: built and checked on 14 December 2026.**

| Dimensions | Measures |
|---|---|
| Year, Category, Country | Revenue, Gross Profit, Units Sold, Return Rate Pct |

It combines `gold_fact_sales` and `gold_fact_returns`. When grouped by year, returns count in the year they were returned.

Query it with `MEASURE()`:

```sql
SELECT Year, MEASURE(Revenue) FROM adventureworks.gold.sales_metrics GROUP BY Year;
```

## Check results

| Year | Revenue | Gross profit | Units sold |
|---|---|---|---|
| 2015 | 6,404,933.58 | 2,601,602.33 | 2,630 |
| 2016 | 9,324,203.79 | 3,967,084.13 | 36,230 |
| 2017 (to 30 June) | 9,185,449.45 | 3,889,028.97 | 45,314 |

| Category | Revenue | Return rate |
|---|---|---|
| Accessories | 906,673.11 | 1.95% |
| Bikes | 23,642,495.10 | 3.08% |
| Clothing | 365,418.62 | 2.16% |

Revenue, profit and return rates match the gold layer queries.

Code: [04_semantic_layer.ipynb](04_semantic_layer.ipynb)

[Back to main README](../README.md)
