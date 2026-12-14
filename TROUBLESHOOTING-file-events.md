# File events warning on the `bronze` external location

## Symptom

Creating the external location showed **File Events Permissions Not Verified**.

- Passed: Read, List, Write, Delete, Path Exists, Hierarchical Namespace Enabled
- Failed: File Events Resource Provision, File Events Resource Teardown
- Error: `403 AuthorizationFailure` during the `queue.create` operation

![Warning](05_unity-catalog/02_external-location/02_file-events-warning.png)

## Why it happened

File events let Databricks learn about new files from notifications instead of listing the whole folder. To set that up, the access connector has to create a storage queue and an Event Grid subscription.

At that point the connector had only **Storage Blob Data Contributor**. That is enough to read and write files, which is why those checks passed, but not to create the queue and event subscription.

## Fix

Assign these roles to the managed identity `adventureworksaccessconnector`:

| Role | Scope | Purpose |
|---|---|---|
| Storage Blob Data Contributor | Storage account | Read and write files (already assigned) |
| EventGrid EventSubscription Contributor | Resource group | Create the event subscription |
| Storage Queue Data Contributor | Storage account | Create and read the queue |
| Storage Account Contributor | Storage account | Configure the storage account for events |

Path in the portal: resource → Access control (IAM) → Add role assignment → Managed identity → Access Connector for Azure Databricks.

![All four roles](04_iam-role-assignment/15_all-four-roles-assigned.png)

## Timeline (local time)

| Time | What happened |
|---|---|
| 11:52 | First failure |
| 11:55 | Checked again, still failing |
| 12:03 | EventGrid role added on the resource group |
| 12:04 | Retried, still failing (other two roles not yet added) |
| 12:05 to 12:07 | Queue Data Contributor and Account Contributor added |
| 12:07 | `bronze` created with file events **Enabled** |
| 12:08 | Test connection: **All Permissions Confirmed** (File Events Read shown as Skipped) |

![Test passed](05_unity-catalog/02_external-location/06_bronze-test-connection-passed.png)

## Next time

- Assign all four roles **before** creating the external location.
- New roles can take several minutes to take effect, so wait before retrying.
- **Force create** skips file events. Reading and writing still work, but ingestion falls back to directory listing, which is slower and can cost more.
