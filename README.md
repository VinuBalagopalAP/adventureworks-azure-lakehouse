# AdventureWorks: Azure lakehouse setup

Screenshots and notes from setting up the AdventureWorks data platform on Azure (14 December 2026).

## Resources

| Resource | Name | Region |
|---|---|---|
| Resource group | `AdventureWorks` | |
| Storage account (ADLS Gen2, Standard LRS, Hot) | `adventureworksstoragedec` | India South Central |
| Containers | `bronze`, `silver`, `gold` | |
| Databricks workspace (Premium, Hybrid) | `adventureworksdatabricks` | East US |
| Access connector | `adventureworksaccessconnector` | East US |
| Storage credential | `adventureworksaccessconnectorcred` | |
| External locations | `bronze`, `silver`, `gold` | |
| SQL warehouse (serverless, 2X-Small) | `adventureworks-wh` | |

## Source data and guide

- [Source CSV files](data/README.md)
- [Project guide](docs/project-guide.pdf): the overall plan from bronze to dashboard

## Steps, in folder order

1. [Storage account](01_storage-account/README.md): create it, add containers, upload CSVs
2. [Databricks workspace](02_databricks-workspace/README.md): create the workspace
3. [Access connector](03_access-connector/README.md): create the identity Databricks uses
4. [IAM role assignment](04_iam-role-assignment/README.md): give that identity four roles
5. [Unity Catalog](05_unity-catalog/README.md): storage credential and external location
6. [Notebooks](06_notebooks/README.md): create the catalog and schemas, read the first file
7. [Bronze ingestion](07_bronze-ingestion/README.md): raw CSVs to Delta tables
8. [Silver transformation](08_silver-transformation/README.md): typed, combined tables
9. [Gold layer](09_gold-layer/README.md): star schema (built and checked)
10. [Semantic layer](10_semantic-layer/README.md): one metric view for the business numbers
11. [Sales dashboard](11_dashboard/README.md): three charts, published
12. [Databricks job](12_job/README.md): run bronze, silver and gold in order

Problems hit along the way: [the file events warning and its fix](TROUBLESHOOTING-file-events.md), and [the catalog storage root error](TROUBLESHOOTING-catalog-storage-root.md).

The folders are grouped by topic, so times overlap: some roles in step 4 were added during step 5.

## How it connects

Databricks (Unity Catalog) → storage credential → access connector (managed identity) → IAM roles → storage account containers

## Status and open items

- [x] `bronze` external location created and tested
- [x] `silver` and `gold` external locations created and tested
- [x] `adventureworks` catalog and schemas created; bronze CSV read successfully
- [x] Bronze tables ingested (10) and silver tables built (8)
- [x] Gold star schema built (6 tables), checks passed and yearly revenue and profit matched
- [x] Semantic layer (`sales_metrics` metric view) built and matched to gold
- [x] Sales dashboard built and published
- [x] Bronze → silver → gold run as one Databricks job

**Note:** storage (India South Central) and Databricks (East US) are in different regions, which can add latency and data transfer cost

Personal details (emails, names, subscription, object and workspace IDs) are covered in the screenshots of this copy.
