# BulkTransfersPagedResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[BulkTransferListItem]**](BulkTransferListItem.md) | The page of bulk transfers. | 
**next** | **str** | Cursor to the next page; absent on the last page. Replay it with the same filters and sort it was issued with. | [optional] 
**total** | **int** | The number of bulk transfers matching the filters. Computed once on the first page and carried in the cursor so subsequent pages return the same total without recounting. | 

## Example

```python
from fireblocks.models.bulk_transfers_paged_response import BulkTransfersPagedResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BulkTransfersPagedResponse from a JSON string
bulk_transfers_paged_response_instance = BulkTransfersPagedResponse.from_json(json)
# print the JSON string representation of the object
print(BulkTransfersPagedResponse.to_json())

# convert the object into a dict
bulk_transfers_paged_response_dict = bulk_transfers_paged_response_instance.to_dict()
# create an instance of BulkTransfersPagedResponse from a dict
bulk_transfers_paged_response_from_dict = BulkTransfersPagedResponse.from_dict(bulk_transfers_paged_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


