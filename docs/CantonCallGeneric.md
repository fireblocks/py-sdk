# CantonCallGeneric

A generic Canton call. `payload.commands` is a Canton JSON Ledger API `JsCommands` object that Fireblocks signs and submits from the vault account's Canton party. Fireblocks does not interpret the template arguments, so any template and choice can be used. Top-level fields other than the four listed here are accepted (the schema does not forbid them) and dropped.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Which call to make. &#x60;GENERIC_CANTON_CALL&#x60; takes a Canton &#x60;JsCommands&#x60; object in &#x60;payload.commands&#x60;. | 
**vault_account_id** | **str** | The vault account whose Canton wallet makes this call. | 
**blockchain_id** | **str** | The blockchain the vault account&#39;s Canton party is connected to — &#x60;CANTON&#x60; or &#x60;CANTON_TEST&#x60;. | 
**payload** | [**CantonCallGenericPayload**](CantonCallGenericPayload.md) |  | 

## Example

```python
from fireblocks.models.canton_call_generic import CantonCallGeneric

# TODO update the JSON string below
json = "{}"
# create an instance of CantonCallGeneric from a JSON string
canton_call_generic_instance = CantonCallGeneric.from_json(json)
# print the JSON string representation of the object
print(CantonCallGeneric.to_json())

# convert the object into a dict
canton_call_generic_dict = canton_call_generic_instance.to_dict()
# create an instance of CantonCallGeneric from a dict
canton_call_generic_from_dict = CantonCallGeneric.from_dict(canton_call_generic_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


