# VaultAccountsFilters

Filter options for the `VAULT_ACCOUNTS` report type. All filters are optional and combine with AND; an omitted filter leaves the report unfiltered on that dimension.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**vault_account_ids** | **List[str]** | Restrict to the listed vault account IDs. Max 1000 items. Pass a single ID as a one-element array. | [optional] 
**assets** | **List[str]** | Restrict to the listed asset IDs (exact match). Max 1000 items. Pass a single ID as a one-element array. | [optional] 
**account_name_prefix** | **str** | Restrict to vault accounts whose name starts with this value (case-insensitive). Leading whitespace is ignored. | [optional] 
**account_name_suffix** | **str** | Restrict to vault accounts whose name ends with this value (case-insensitive). Trailing whitespace is ignored. | [optional] 
**total_balance_gte** | **str** | Minimum total balance, inclusive. A non-negative decimal string with up to 20 integer and 18 fractional digits. Rows with no balance are excluded when either balance bound is set. | [optional] 
**total_balance_lte** | **str** | Maximum total balance, inclusive. A non-negative decimal string with up to 20 integer and 18 fractional digits. Rows with no balance are excluded when either balance bound is set. | [optional] 
**last_updated_after** | **datetime** | Include rows whose balance was last updated at or after this instant (inclusive). ISO-8601 &#x60;YYYY-MM-DDTHH:mm:ss[.SSS]&#x60; with &#x60;Z&#x60; or a &#x60;±hh:mm&#x60; offset. Up to 9 fractional digits are accepted and truncated to milliseconds. Rows with no balance are excluded when either date bound is set. | [optional] 
**last_updated_before** | **datetime** | Include rows whose balance was last updated strictly before this instant (exclusive). ISO-8601 &#x60;YYYY-MM-DDTHH:mm:ss[.SSS]&#x60; with &#x60;Z&#x60; or a &#x60;±hh:mm&#x60; offset. Up to 9 fractional digits are accepted and truncated to milliseconds. Rows with no balance are excluded when either date bound is set. | [optional] 

## Example

```python
from fireblocks.models.vault_accounts_filters import VaultAccountsFilters

# TODO update the JSON string below
json = "{}"
# create an instance of VaultAccountsFilters from a JSON string
vault_accounts_filters_instance = VaultAccountsFilters.from_json(json)
# print the JSON string representation of the object
print(VaultAccountsFilters.to_json())

# convert the object into a dict
vault_accounts_filters_dict = vault_accounts_filters_instance.to_dict()
# create an instance of VaultAccountsFilters from a dict
vault_accounts_filters_from_dict = VaultAccountsFilters.from_dict(vault_accounts_filters_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


