# Storage account

Create `adventureworksstoragedec` in resource group `AdventureWorks`. **Hierarchical namespace** must be enabled (this makes it Data Lake Storage Gen2). Then create the `bronze`, `silver` and `gold` containers and upload the source data to `bronze`.

| Screenshot | What it shows |
|---|---|
| [01_create-basics.png](01_create-basics.png) | Name, region, performance and redundancy |
| [02_create-advanced.png](02_create-advanced.png) | Hierarchical namespace enabled, Hot access tier |
| [03_create-review.png](03_create-review.png) | Settings before creation |
| [04_containers-bronze-silver-gold.png](04_containers-bronze-silver-gold.png) | The three containers |
| [05_bronze-csv-upload.png](05_bronze-csv-upload.png) | 10 AdventureWorks CSV files uploaded to bronze |

[Back to main README](../README.md)
