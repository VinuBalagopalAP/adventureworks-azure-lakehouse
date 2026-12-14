# IAM role assignment

Give `adventureworksaccessconnector` four roles. The first was added at the start; the other three fixed the [file events warning](../TROUBLESHOOTING-file-events.md).

| Screenshot | What it shows |
|---|---|
| [01_access-control.png](01_access-control.png) | Access Control (IAM) on the storage account |
| [02_select-role.png](02_select-role.png) | Storage Blob Data Contributor selected |
| [03_select-members.png](03_select-members.png) | Access connector chosen as the member |
| [04_review-assign.png](04_review-assign.png) | Blob role on the storage account, before assigning |
| [05_role-assignments-list.png](05_role-assignments-list.png) | Blob role assigned |
| [06_rg-eventgrid-select-role.png](06_rg-eventgrid-select-role.png) | EventGrid EventSubscription Contributor, on the resource group |
| [07_rg-eventgrid-select-identity.png](07_rg-eventgrid-select-identity.png) | Access connector chosen |
| [08_rg-eventgrid-review-assign.png](08_rg-eventgrid-review-assign.png) | Review at resource group scope |
| [09_rg-role-assignments-list.png](09_rg-role-assignments-list.png) | EventGrid role assigned |
| [10_queue-contributor-select-role.png](10_queue-contributor-select-role.png) | Storage Queue Data Contributor selected |
| [11_queue-contributor-select-identity.png](11_queue-contributor-select-identity.png) | Access connector chosen |
| [12_queue-contributor-review-assign.png](12_queue-contributor-review-assign.png) | Review at storage account scope |
| [13_account-contributor-select-identity.png](13_account-contributor-select-identity.png) | Storage Account Contributor, access connector chosen |
| [14_account-contributor-review-assign.png](14_account-contributor-review-assign.png) | Review at storage account scope |
| [15_all-four-roles-assigned.png](15_all-four-roles-assigned.png) | Final list with all four roles |

[Back to main README](../README.md)
