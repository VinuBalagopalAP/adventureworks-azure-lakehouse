# External locations: bronze, silver, gold

URL: `abfss://bronze@adventureworksstoragedec.dfs.core.windows.net/`. See the [file events troubleshooting note](../../TROUBLESHOOTING-file-events.md). `silver` and `gold` use the same settings, changing only the name and the container in the URL. Both passed on the first try, with the four roles already in place.

| Screenshot | What it shows |
|---|---|
| [01_create-bronze.png](01_create-bronze.png) | New external location form |
| [02_file-events-warning.png](02_file-events-warning.png) | First failure (11:52) |
| [03_file-events-still-failing.png](03_file-events-still-failing.png) | Result of the 11:55 check, captured before the new roles |
| [04_file-events-retry-before-new-roles.png](04_file-events-retry-before-new-roles.png) | 12:04 retry, only two of four roles assigned |
| [05_bronze-created.png](05_bronze-created.png) | bronze created, file events enabled |
| [06_bronze-test-connection-passed.png](06_bronze-test-connection-passed.png) | All permissions confirmed |
| [07_create-silver.png](07_create-silver.png) | silver form |
| [08_silver-created.png](08_silver-created.png) | silver created, file events enabled |
| [09_silver-test-connection-passed.png](09_silver-test-connection-passed.png) | silver: all permissions confirmed |
| [10_create-gold.png](10_create-gold.png) | gold form |
| [11_gold-creating.png](11_gold-creating.png) | gold being created |
| [12_gold-created.png](12_gold-created.png) | gold created, file events enabled |
| [13_gold-test-connection-passed.png](13_gold-test-connection-passed.png) | gold: all permissions confirmed |

[Back to main README](../../README.md)
