# ActiveContractsWildcardFilter

Match every contract the party can see. The key is the Canton filter name.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**wildcard_filter** | [**ActiveContractsWildcardFilterBody**](ActiveContractsWildcardFilterBody.md) |  | 

## Example

```python
from fireblocks.models.active_contracts_wildcard_filter import ActiveContractsWildcardFilter

# TODO update the JSON string below
json = "{}"
# create an instance of ActiveContractsWildcardFilter from a JSON string
active_contracts_wildcard_filter_instance = ActiveContractsWildcardFilter.from_json(json)
# print the JSON string representation of the object
print(ActiveContractsWildcardFilter.to_json())

# convert the object into a dict
active_contracts_wildcard_filter_dict = active_contracts_wildcard_filter_instance.to_dict()
# create an instance of ActiveContractsWildcardFilter from a dict
active_contracts_wildcard_filter_from_dict = ActiveContractsWildcardFilter.from_dict(active_contracts_wildcard_filter_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


