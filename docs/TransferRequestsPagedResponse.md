# TransferRequestsPagedResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[TransferRequest]**](TransferRequest.md) | The transfer requests on this page. | 
**next** | **str** | Cursor for the next page; absent on the last page. | [optional] 

## Example

```python
from fireblocks.models.transfer_requests_paged_response import TransferRequestsPagedResponse

# TODO update the JSON string below
json = "{}"
# create an instance of TransferRequestsPagedResponse from a JSON string
transfer_requests_paged_response_instance = TransferRequestsPagedResponse.from_json(json)
# print the JSON string representation of the object
print(TransferRequestsPagedResponse.to_json())

# convert the object into a dict
transfer_requests_paged_response_dict = transfer_requests_paged_response_instance.to_dict()
# create an instance of TransferRequestsPagedResponse from a dict
transfer_requests_paged_response_from_dict = TransferRequestsPagedResponse.from_dict(transfer_requests_paged_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


