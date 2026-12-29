# BulkTransferBatchesPagedResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[BulkTransferBatch]**](BulkTransferBatch.md) | The batches on this page. | 
**next** | **str** | Cursor for the next page; absent on the last page. | [optional] 

## Example

```python
from fireblocks.models.bulk_transfer_batches_paged_response import BulkTransferBatchesPagedResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BulkTransferBatchesPagedResponse from a JSON string
bulk_transfer_batches_paged_response_instance = BulkTransferBatchesPagedResponse.from_json(json)
# print the JSON string representation of the object
print(BulkTransferBatchesPagedResponse.to_json())

# convert the object into a dict
bulk_transfer_batches_paged_response_dict = bulk_transfer_batches_paged_response_instance.to_dict()
# create an instance of BulkTransferBatchesPagedResponse from a dict
bulk_transfer_batches_paged_response_from_dict = BulkTransferBatchesPagedResponse.from_dict(bulk_transfer_batches_paged_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


