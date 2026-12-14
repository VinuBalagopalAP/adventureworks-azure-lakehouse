# Error creating the `adventureworks` catalog

## Symptom

`INVALID_STATE.UC_METASTORE_STORAGE_ROOT_URL_NOT_FOUND_WITH_DEFAULT_STORAGE`: Metastore storage root URL does not exist.

![Error](06_notebooks/05_setup-catalog-storage-root-error.png)

## Why it happened

The metastore has no default storage location, and `CREATE CATALOG` did not say where to store the catalog's data. The schemas had locations; the catalog did not.

## Fix

Add `MANAGED LOCATION` to `CREATE CATALOG`. The schema locations were also moved into a `managed` subfolder instead of the container root, so that the raw CSV files at the root of `bronze` stay readable by path. The full script is in the [notebooks README](06_notebooks/README.md).

![Succeeded](06_notebooks/06_setup-catalog-succeeded.png)
