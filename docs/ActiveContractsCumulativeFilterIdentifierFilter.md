# ActiveContractsCumulativeFilterIdentifierFilter

Exactly one of a template, an interface or a wildcard filter.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**template_filter** | [**ActiveContractsTemplateFilterBody**](ActiveContractsTemplateFilterBody.md) |  | 
**interface_filter** | [**ActiveContractsInterfaceFilterBody**](ActiveContractsInterfaceFilterBody.md) |  | 
**wildcard_filter** | [**ActiveContractsWildcardFilterBody**](ActiveContractsWildcardFilterBody.md) |  | 

## Example

```python
from fireblocks.models.active_contracts_cumulative_filter_identifier_filter import ActiveContractsCumulativeFilterIdentifierFilter

# TODO update the JSON string below
json = "{}"
# create an instance of ActiveContractsCumulativeFilterIdentifierFilter from a JSON string
active_contracts_cumulative_filter_identifier_filter_instance = ActiveContractsCumulativeFilterIdentifierFilter.from_json(json)
# print the JSON string representation of the object
print(ActiveContractsCumulativeFilterIdentifierFilter.to_json())

# convert the object into a dict
active_contracts_cumulative_filter_identifier_filter_dict = active_contracts_cumulative_filter_identifier_filter_instance.to_dict()
# create an instance of ActiveContractsCumulativeFilterIdentifierFilter from a dict
active_contracts_cumulative_filter_identifier_filter_from_dict = ActiveContractsCumulativeFilterIdentifierFilter.from_dict(active_contracts_cumulative_filter_identifier_filter_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


