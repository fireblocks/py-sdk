# CantonCallGenericPayload

The payload of a `GENERIC_CANTON_CALL`. Fields other than `commands` are accepted and ignored.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**commands** | [**CantonCallJsCommands**](CantonCallJsCommands.md) |  | 

## Example

```python
from fireblocks.models.canton_call_generic_payload import CantonCallGenericPayload

# TODO update the JSON string below
json = "{}"
# create an instance of CantonCallGenericPayload from a JSON string
canton_call_generic_payload_instance = CantonCallGenericPayload.from_json(json)
# print the JSON string representation of the object
print(CantonCallGenericPayload.to_json())

# convert the object into a dict
canton_call_generic_payload_dict = canton_call_generic_payload_instance.to_dict()
# create an instance of CantonCallGenericPayload from a dict
canton_call_generic_payload_from_dict = CantonCallGenericPayload.from_dict(canton_call_generic_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


