# ActiveContractsRequestPayload

The Canton read request. Only `eventFormat` is supported.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_format** | [**ActiveContractsEventFormat**](ActiveContractsEventFormat.md) |  | 

## Example

```python
from fireblocks.models.active_contracts_request_payload import ActiveContractsRequestPayload

# TODO update the JSON string below
json = "{}"
# create an instance of ActiveContractsRequestPayload from a JSON string
active_contracts_request_payload_instance = ActiveContractsRequestPayload.from_json(json)
# print the JSON string representation of the object
print(ActiveContractsRequestPayload.to_json())

# convert the object into a dict
active_contracts_request_payload_dict = active_contracts_request_payload_instance.to_dict()
# create an instance of ActiveContractsRequestPayload from a dict
active_contracts_request_payload_from_dict = ActiveContractsRequestPayload.from_dict(active_contracts_request_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


