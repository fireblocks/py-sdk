# ActiveContractsInterfaceFilterBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | [**ActiveContractsInterfaceFilterValue**](ActiveContractsInterfaceFilterValue.md) |  | 

## Example

```python
from fireblocks.models.active_contracts_interface_filter_body import ActiveContractsInterfaceFilterBody

# TODO update the JSON string below
json = "{}"
# create an instance of ActiveContractsInterfaceFilterBody from a JSON string
active_contracts_interface_filter_body_instance = ActiveContractsInterfaceFilterBody.from_json(json)
# print the JSON string representation of the object
print(ActiveContractsInterfaceFilterBody.to_json())

# convert the object into a dict
active_contracts_interface_filter_body_dict = active_contracts_interface_filter_body_instance.to_dict()
# create an instance of ActiveContractsInterfaceFilterBody from a dict
active_contracts_interface_filter_body_from_dict = ActiveContractsInterfaceFilterBody.from_dict(active_contracts_interface_filter_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


