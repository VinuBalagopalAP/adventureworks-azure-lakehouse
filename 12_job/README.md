# Databricks job

Job `adventureworks-medallion` runs the pipeline in order on serverless compute. **Status: run succeeded on 14 December 2026 (bronze 3m 41s, silver 2m 9s, gold 1m 36s; 7m 28s in total).**

| Task | Notebook | Depends on |
|---|---|---|
| bronze | `01_bronze_ingest_by_table` | |
| silver | `02_silver_transform_by_table` | bronze |
| gold | `03_gold_build` | silver |

The job has no schedule, because the source files do not change. The metric view needs no task, since it reads the gold tables directly.

| Screenshot | What it shows |
|---|---|
| [01_jobs-page.png](01_jobs-page.png) | Jobs & Pipelines before creating the job |
| [02_create-menu.png](02_create-menu.png) | Create menu |
| [03_new-job.png](03_new-job.png) | Empty job adventureworks-medallion |
| [04_select-bronze-notebook.png](04_select-bronze-notebook.png) | Choosing the bronze notebook |
| [05_bronze-task.png](05_bronze-task.png) | bronze task settings |
| [06_select-silver-notebook.png](06_select-silver-notebook.png) | Choosing the silver notebook |
| [07_silver-task.png](07_silver-task.png) | silver task, depends on bronze |
| [08_silver-task-saved.png](08_silver-task-saved.png) | silver task saved |
| [09_select-gold-notebook.png](09_select-gold-notebook.png) | Choosing the gold notebook |
| [10_gold-task.png](10_gold-task.png) | gold task, depends on silver |
| [11_gold-task-saved.png](11_gold-task-saved.png) | All three tasks saved |
| [12_run-triggered.png](12_run-triggered.png) | Run started |
| [13_run-queued.png](13_run-queued.png) | Run queued |
| [14_runs-list.png](14_runs-list.png) | Runs list: first run cancelled, second queued |
| [15_run-bronze-running.png](15_run-bronze-running.png) | bronze task running |
| [16_run-silver-running.png](16_run-silver-running.png) | bronze succeeded, silver running |
| [17_run-gold-running.png](17_run-gold-running.png) | bronze and silver succeeded, gold running |
| [18_run-succeeded.png](18_run-succeeded.png) | All three tasks succeeded (7m 28s) |

[Back to main README](../README.md)
