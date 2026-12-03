# CreateVaultAccountsReportRequest

Request body for creating a new VAULT_ACCOUNTS report job. The report lists one row per vault account and asset, with the asset's total balance and when that balance was last updated.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**report_type** | **str** | The type of report to generate. | 
**output_format** | [**ReportOutputFormat**](ReportOutputFormat.md) |  | 
**compress** | **bool** | Gzip the output file. Defaults to false. | [optional] [default to False]
**filters** | [**VaultAccountsFilters**](VaultAccountsFilters.md) |  | [optional] 

## Example

```python
from fireblocks.models.create_vault_accounts_report_request import CreateVaultAccountsReportRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateVaultAccountsReportRequest from a JSON string
create_vault_accounts_report_request_instance = CreateVaultAccountsReportRequest.from_json(json)
# print the JSON string representation of the object
print(CreateVaultAccountsReportRequest.to_json())

# convert the object into a dict
create_vault_accounts_report_request_dict = create_vault_accounts_report_request_instance.to_dict()
# create an instance of CreateVaultAccountsReportRequest from a dict
create_vault_accounts_report_request_from_dict = CreateVaultAccountsReportRequest.from_dict(create_vault_accounts_report_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


