# CantonCallCreateCommand

Create a contract from a template.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**template_id** | **str** | The template to create, as &#x60;#package-name:Module:Entity&#x60; or &#x60;package-id:Module:Entity&#x60;. | 
**create_arguments** | **object** | The template&#39;s create arguments, forwarded to the ledger as sent. Any JSON value. | 

## Example

```python
from fireblocks.models.canton_call_create_command import CantonCallCreateCommand

# TODO update the JSON string below
json = "{}"
# create an instance of CantonCallCreateCommand from a JSON string
canton_call_create_command_instance = CantonCallCreateCommand.from_json(json)
# print the JSON string representation of the object
print(CantonCallCreateCommand.to_json())

# convert the object into a dict
canton_call_create_command_dict = canton_call_create_command_instance.to_dict()
# create an instance of CantonCallCreateCommand from a dict
canton_call_create_command_from_dict = CantonCallCreateCommand.from_dict(canton_call_create_command_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


