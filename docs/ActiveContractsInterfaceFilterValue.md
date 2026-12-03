# ActiveContractsInterfaceFilterValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**interface_id** | **str** | The interface, as &#x60;#package-name:Module:Entity&#x60;. | 
**include_interface_view** | **bool** | Return &#x60;interfaceViews&#x60; on each contract. | [optional] [default to False]
**include_created_event_blob** | **bool** | Return &#x60;createdEventBlob&#x60; on each contract. | [optional] [default to False]

## Example

```python
from fireblocks.models.active_contracts_interface_filter_value import ActiveContractsInterfaceFilterValue

# TODO update the JSON string below
json = "{}"
# create an instance of ActiveContractsInterfaceFilterValue from a JSON string
active_contracts_interface_filter_value_instance = ActiveContractsInterfaceFilterValue.from_json(json)
# print the JSON string representation of the object
print(ActiveContractsInterfaceFilterValue.to_json())

# convert the object into a dict
active_contracts_interface_filter_value_dict = active_contracts_interface_filter_value_instance.to_dict()
# create an instance of ActiveContractsInterfaceFilterValue from a dict
active_contracts_interface_filter_value_from_dict = ActiveContractsInterfaceFilterValue.from_dict(active_contracts_interface_filter_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


