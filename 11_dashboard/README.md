# Sales dashboard

**AdventureWorks Sales Dashboard**, built on the `sales_metrics` metric view. **Status: published on 14 December 2026** (page *Sales Overview*).

The dashboard link is removed from this copy.

| Chart | Dataset | X axis | Y axis |
|---|---|---|---|
| Revenue by Year (2017 to June) | Yearly | Year | Revenue |
| Revenue by Category | Category | Category | Revenue |
| Return Rate by Category (%) | Category | Category | ReturnRatePct |

SQL warehouse `adventureworks-wh`: serverless, 2X-Small, auto stop 10 minutes, 1 cluster.

![Published dashboard](22_published-dashboard.png)

After the [job run](../12_job/README.md) rebuilt the tables, the dashboard was refreshed and all three charts showed the same values.

## Datasets

Yearly:

```sql
SELECT CAST(Year AS STRING) AS Year,
       MEASURE(Revenue) AS Revenue,
       MEASURE(`Gross Profit`) AS GrossProfit
FROM adventureworks.gold.sales_metrics
GROUP BY ALL
ORDER BY Year;
```

Category:

```sql
SELECT Category,
       MEASURE(Revenue) AS Revenue,
       ROUND(MEASURE(`Return Rate Pct`), 2) AS ReturnRatePct
FROM adventureworks.gold.sales_metrics
GROUP BY ALL;
```

## Screenshots

| Screenshot | What it shows |
|---|---|
| [01_dashboards-page.png](01_dashboards-page.png) | Dashboards page before creating one |
| [02_new-dashboard.png](02_new-dashboard.png) | New dashboard, renamed |
| [03_no-sql-warehouse.png](03_no-sql-warehouse.png) | No SQL warehouse yet |
| [04_create-warehouse.png](04_create-warehouse.png) | Serverless warehouse settings |
| [05_warehouse-permissions.png](05_warehouse-permissions.png) | Warehouse permissions |
| [06_warehouse-running.png](06_warehouse-running.png) | Warehouse running |
| [07_select-warehouse.png](07_select-warehouse.png) | Choosing the warehouse for the dashboard |
| [08_yearly-dataset-query.png](08_yearly-dataset-query.png) | Yearly dataset query |
| [09_category-dataset-query.png](09_category-dataset-query.png) | Category dataset query |
| [10_yearly-dataset-results.png](10_yearly-dataset-results.png) | Yearly results |
| [11_category-dataset-results.png](11_category-dataset-results.png) | Category results |
| [12_add-visualization.png](12_add-visualization.png) | Adding the first chart |
| [13_chart-revenue-by-year.png](13_chart-revenue-by-year.png) | Revenue by year chart |
| [14_chart-revenue-by-category.png](14_chart-revenue-by-category.png) | Revenue by category chart |
| [15_chart-return-rate.png](15_chart-return-rate.png) | Return rate chart |
| [16_titles-and-labels.png](16_titles-and-labels.png) | Titles, labels and page name |
| [17_settings-revenue-by-year.png](17_settings-revenue-by-year.png) | Settings: revenue by year |
| [18_settings-revenue-by-category.png](18_settings-revenue-by-category.png) | Settings: revenue by category |
| [19_settings-return-rate.png](19_settings-return-rate.png) | Settings: return rate |
| [20_publish-options.png](20_publish-options.png) | Publish options |
| [21_published-sharing.png](21_published-sharing.png) | Published, with the sharing box |
| [22_published-dashboard.png](22_published-dashboard.png) | Published dashboard |
| [23_refresh-after-job.png](23_refresh-after-job.png) | Refreshing after the job run |
| [24_refreshing.png](24_refreshing.png) | Charts reloading |
| [25_refreshed-values-unchanged.png](25_refreshed-values-unchanged.png) | Refreshed: values unchanged |

[Back to main README](../README.md)
