# UpdateTransferRequestResponse

The edited row. Exactly one of `transferRequest` or `invalidTransferRequest` is present.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transfer_request** | [**TransferRequest**](TransferRequest.md) |  | [optional] 
**invalid_transfer_request** | [**InvalidTransferRequest**](InvalidTransferRequest.md) |  | [optional] 

## Example

```python
from fireblocks.models.update_transfer_request_response import UpdateTransferRequestResponse

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateTransferRequestResponse from a JSON string
update_transfer_request_response_instance = UpdateTransferRequestResponse.from_json(json)
# print the JSON string representation of the object
print(UpdateTransferRequestResponse.to_json())

# convert the object into a dict
update_transfer_request_response_dict = update_transfer_request_response_instance.to_dict()
# create an instance of UpdateTransferRequestResponse from a dict
update_transfer_request_response_from_dict = UpdateTransferRequestResponse.from_dict(update_transfer_request_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


