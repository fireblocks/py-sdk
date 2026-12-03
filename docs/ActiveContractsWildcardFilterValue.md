# ActiveContractsWildcardFilterValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**include_created_event_blob** | **bool** | Return &#x60;createdEventBlob&#x60; on each contract. | [optional] [default to False]

## Example

```python
from fireblocks.models.active_contracts_wildcard_filter_value import ActiveContractsWildcardFilterValue

# TODO update the JSON string below
json = "{}"
# create an instance of ActiveContractsWildcardFilterValue from a JSON string
active_contracts_wildcard_filter_value_instance = ActiveContractsWildcardFilterValue.from_json(json)
# print the JSON string representation of the object
print(ActiveContractsWildcardFilterValue.to_json())

# convert the object into a dict
active_contracts_wildcard_filter_value_dict = active_contracts_wildcard_filter_value_instance.to_dict()
# create an instance of ActiveContractsWildcardFilterValue from a dict
active_contracts_wildcard_filter_value_from_dict = ActiveContractsWildcardFilterValue.from_dict(active_contracts_wildcard_filter_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


