# CantonCallCreateCommandItem

A command that creates a contract. The key is the Canton command name.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**create_command** | [**CantonCallCreateCommand**](CantonCallCreateCommand.md) |  | 

## Example

```python
from fireblocks.models.canton_call_create_command_item import CantonCallCreateCommandItem

# TODO update the JSON string below
json = "{}"
# create an instance of CantonCallCreateCommandItem from a JSON string
canton_call_create_command_item_instance = CantonCallCreateCommandItem.from_json(json)
# print the JSON string representation of the object
print(CantonCallCreateCommandItem.to_json())

# convert the object into a dict
canton_call_create_command_item_dict = canton_call_create_command_item_instance.to_dict()
# create an instance of CantonCallCreateCommandItem from a dict
canton_call_create_command_item_from_dict = CantonCallCreateCommandItem.from_dict(canton_call_create_command_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


