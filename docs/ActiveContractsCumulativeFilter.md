# ActiveContractsCumulativeFilter

One filter entry.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**identifier_filter** | [**ActiveContractsCumulativeFilterIdentifierFilter**](ActiveContractsCumulativeFilterIdentifierFilter.md) |  | 

## Example

```python
from fireblocks.models.active_contracts_cumulative_filter import ActiveContractsCumulativeFilter

# TODO update the JSON string below
json = "{}"
# create an instance of ActiveContractsCumulativeFilter from a JSON string
active_contracts_cumulative_filter_instance = ActiveContractsCumulativeFilter.from_json(json)
# print the JSON string representation of the object
print(ActiveContractsCumulativeFilter.to_json())

# convert the object into a dict
active_contracts_cumulative_filter_dict = active_contracts_cumulative_filter_instance.to_dict()
# create an instance of ActiveContractsCumulativeFilter from a dict
active_contracts_cumulative_filter_from_dict = ActiveContractsCumulativeFilter.from_dict(active_contracts_cumulative_filter_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


