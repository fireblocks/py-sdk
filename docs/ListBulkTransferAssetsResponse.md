# ListBulkTransferAssetsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[BulkTransferAsset]**](BulkTransferAsset.md) | The bulk transfer&#39;s assets, ordered by USD value descending, then by asset ID. Assets without a USD value come last. | 
**next** | **str** | Cursor of the next page. Absent on the last page. | [optional] 
**total** | **int** | Number of assets in the bulk transfer, across all pages. | 

## Example

```python
from fireblocks.models.list_bulk_transfer_assets_response import ListBulkTransferAssetsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ListBulkTransferAssetsResponse from a JSON string
list_bulk_transfer_assets_response_instance = ListBulkTransferAssetsResponse.from_json(json)
# print the JSON string representation of the object
print(ListBulkTransferAssetsResponse.to_json())

# convert the object into a dict
list_bulk_transfer_assets_response_dict = list_bulk_transfer_assets_response_instance.to_dict()
# create an instance of ListBulkTransferAssetsResponse from a dict
list_bulk_transfer_assets_response_from_dict = ListBulkTransferAssetsResponse.from_dict(list_bulk_transfer_assets_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


