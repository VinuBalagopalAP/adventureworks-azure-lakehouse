# Silver transformation

Notebook `02_silver_transform`: turn the bronze tables into 8 typed tables in `adventureworks.silver`. The three yearly sales tables become one `silver_sales` table (56,046 rows read, the total of 2015 to 2017).

## Data fixes (2026-12-14)

Found by comparing the script with the source CSVs, then fixed and confirmed by query.

| Column | Problem | Fix |
|---|---|---|
| products.ProductStyle | `U` was turned into `N/A` | `U` is now kept |
| products.ProductColor | 50 rows kept the text `NA` | Mapped to `N/A` |
| customers.Gender | 130 rows kept `NA` | Mapped to `U` |
| products.ProductDescription | Outer quotes and doubled `""` | `.option("escape", '"')` added in bronze |

Code: [02_silver_transform.ipynb](02_silver_transform.ipynb)

Step-by-step version, one cell per table: [02_silver_transform_by_table.ipynb](02_silver_transform_by_table.ipynb)

| Screenshot | What it shows |
|---|---|
| [01_notebook-created.png](01_notebook-created.png) | New notebook |
| [02_transform-run-results.png](02_transform-run-results.png) | Run results and dataframes |
| [03_silver-tables.png](03_silver-tables.png) | The 8 silver tables |

[Back to main README](../README.md)
