# Gold layer

Arrange the silver data as a star schema in `adventureworks.gold`: 4 dimensions and 2 facts. **Status: built and checked on 14 December 2026.** Row counts matched silver, there were no unmatched or duplicate keys, and yearly revenue and profit matched the values below.

| Table | One row is | Rows |
|---|---|---|
| gold_dim_date | a calendar day | 912 |
| gold_dim_customer | a customer | 18,148 |
| gold_dim_product | a product, with subcategory and category | 293 |
| gold_dim_territory | a sales territory | 10 |
| gold_fact_sales | an order line | 56,046 |
| gold_fact_returns | a return record | 1,809 |

## Results

Calculated from the source CSVs and matched by the first business query.

| Year | Revenue | Gross profit |
|---|---|---|
| 2015 | 6,404,933.58 | 2,601,602.33 |
| 2016 | 9,324,203.79 | 3,967,084.13 |
| 2017 (to 30 June) | 9,185,449.45 | 3,889,028.97 |

## Changes from the guide

- Table names use the `silver_` prefix.
- `StockDate` stays a date, since its values (2001 to 2004) are outside the calendar.
- Top customers are grouped by `CustomerKey`, because 77 names belong to more than one customer.
- Checks also cover return keys.

| File | What it is |
|---|---|
| [03_gold_build.ipynb](03_gold_build.ipynb) | Notebook exported from Databricks, with its run results |
| [gold-layer-guide.pdf](gold-layer-guide.pdf) | Step-by-step guide |

[Back to main README](../README.md)
