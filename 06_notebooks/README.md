# Notebooks: catalog setup and first read

Workspace folder `Adventure Works`, notebook `00_setup_catalog`: create the `adventureworks` catalog with `bronze`, `silver` and `gold` schemas, then check that the raw files can be read.

```sql
CREATE CATALOG IF NOT EXISTS adventureworks
  MANAGED LOCATION 'abfss://bronze@adventureworksstoragedec.dfs.core.windows.net/managed/catalog';
CREATE SCHEMA IF NOT EXISTS adventureworks.bronze
  MANAGED LOCATION 'abfss://bronze@adventureworksstoragedec.dfs.core.windows.net/managed/bronze';
CREATE SCHEMA IF NOT EXISTS adventureworks.silver
  MANAGED LOCATION 'abfss://silver@adventureworksstoragedec.dfs.core.windows.net/managed';
CREATE SCHEMA IF NOT EXISTS adventureworks.gold
  MANAGED LOCATION 'abfss://gold@adventureworksstoragedec.dfs.core.windows.net/managed';
```

```sql
SHOW SCHEMAS IN adventureworks;   -- bronze, default, gold, information_schema, silver
```

```python
df = spark.read.csv(
    "abfss://bronze@adventureworksstoragedec.dfs.core.windows.net/AdventureWorks_Calendar.csv",
    header=True, inferSchema=True)
display(df)   # 912 rows
```

Code: [00_setup_catalog.ipynb](00_setup_catalog.ipynb)

| Screenshot | What it shows |
|---|---|
| [01_create-workspace-folder.png](01_create-workspace-folder.png) | New workspace folder |
| [02_setup-catalog-notebook-created.png](02_setup-catalog-notebook-created.png) | Notebook 00_setup_catalog |
| [03_setup-catalog-first-script.png](03_setup-catalog-first-script.png) | First version of the script |
| [04_setup-catalog-running.png](04_setup-catalog-running.png) | Script running |
| [05_setup-catalog-storage-root-error.png](05_setup-catalog-storage-root-error.png) | Metastore storage root error |
| [06_setup-catalog-succeeded.png](06_setup-catalog-succeeded.png) | Fixed script succeeded |
| [07_show-schemas.png](07_show-schemas.png) | SHOW SCHEMAS lists bronze, silver and gold |
| [08_read-bronze-calendar-csv.png](08_read-bronze-calendar-csv.png) | Reading AdventureWorks_Calendar.csv from bronze (912 rows) |

[Back to main README](../README.md)
