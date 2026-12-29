# UpdateBulkTransferRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_type** | **str** | The type of the new source. | 
**source_id** | **str** | The ID of the new source. A vault account ID, or a wallet pool ID (UUID). | 

## Example

```python
from fireblocks.models.update_bulk_transfer_request import UpdateBulkTransferRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateBulkTransferRequest from a JSON string
update_bulk_transfer_request_instance = UpdateBulkTransferRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateBulkTransferRequest.to_json())

# convert the object into a dict
update_bulk_transfer_request_dict = update_bulk_transfer_request_instance.to_dict()
# create an instance of UpdateBulkTransferRequest from a dict
update_bulk_transfer_request_from_dict = UpdateBulkTransferRequest.from_dict(update_bulk_transfer_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


