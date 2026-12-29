# InvalidTransferRequestsPagedResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[InvalidTransferRequest]**](InvalidTransferRequest.md) | Rows of the bulk transfer that failed validation, in the requested order. | 
**next** | **str** | Cursor for the next page; absent on the last page. | [optional] 

## Example

```python
from fireblocks.models.invalid_transfer_requests_paged_response import InvalidTransferRequestsPagedResponse

# TODO update the JSON string below
json = "{}"
# create an instance of InvalidTransferRequestsPagedResponse from a JSON string
invalid_transfer_requests_paged_response_instance = InvalidTransferRequestsPagedResponse.from_json(json)
# print the JSON string representation of the object
print(InvalidTransferRequestsPagedResponse.to_json())

# convert the object into a dict
invalid_transfer_requests_paged_response_dict = invalid_transfer_requests_paged_response_instance.to_dict()
# create an instance of InvalidTransferRequestsPagedResponse from a dict
invalid_transfer_requests_paged_response_from_dict = InvalidTransferRequestsPagedResponse.from_dict(invalid_transfer_requests_paged_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


