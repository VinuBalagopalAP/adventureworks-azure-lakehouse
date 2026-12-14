# Bronze ingestion

Notebook `01_bronze_ingest`: load the 10 raw CSV files into Delta tables in `adventureworks.bronze`. Each table gets three tracking columns: `_ingestion_date`, `_source_file` and `_batch_id`. Each run overwrites the tables.

| Table | Rows read |
|---|---|
| bronze_calendar | 912 |
| bronze_customers | 18,148 |
| bronze_product_categories | 4 |
| bronze_product_subcategories | 37 |
| bronze_products | 293 |
| bronze_returns | 1,809 |
| bronze_sales_2015 | 2,630 |
| bronze_sales_2016 | 23,935 |
| bronze_sales_2017 | 29,481 |
| bronze_territories | 10 |

Code: [01_bronze_ingest.ipynb](01_bronze_ingest.ipynb)

Step-by-step version, one cell per table: [01_bronze_ingest_by_table.ipynb](01_bronze_ingest_by_table.ipynb)

| Screenshot | What it shows |
|---|---|
| [01_notebook-created.png](01_notebook-created.png) | New notebook |
| [02_ingest-script.png](02_ingest-script.png) | Ingestion script (start) |
| [03_ingest-run-results.png](03_ingest-run-results.png) | Write step and run results |
| [04_bronze-tables.png](04_bronze-tables.png) | The 10 bronze tables |

[Back to main README](../README.md)
