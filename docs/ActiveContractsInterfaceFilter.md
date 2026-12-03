# ActiveContractsInterfaceFilter

Match one interface. The key is the Canton filter name.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**interface_filter** | [**ActiveContractsInterfaceFilterBody**](ActiveContractsInterfaceFilterBody.md) |  | 

## Example

```python
from fireblocks.models.active_contracts_interface_filter import ActiveContractsInterfaceFilter

# TODO update the JSON string below
json = "{}"
# create an instance of ActiveContractsInterfaceFilter from a JSON string
active_contracts_interface_filter_instance = ActiveContractsInterfaceFilter.from_json(json)
# print the JSON string representation of the object
print(ActiveContractsInterfaceFilter.to_json())

# convert the object into a dict
active_contracts_interface_filter_dict = active_contracts_interface_filter_instance.to_dict()
# create an instance of ActiveContractsInterfaceFilter from a dict
active_contracts_interface_filter_from_dict = ActiveContractsInterfaceFilter.from_dict(active_contracts_interface_filter_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


