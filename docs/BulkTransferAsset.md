# BulkTransferAsset


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**asset_id** | **str** | The asset ID. | 
**amount** | **str** | Sum of the asset&#39;s transfer request amounts, in asset units. | 
**amount_usd** | **str** | USD value at the rates saved by the latest simulation. Absent before a simulation or when the asset has no rate. | [optional] 

## Example

```python
from fireblocks.models.bulk_transfer_asset import BulkTransferAsset

# TODO update the JSON string below
json = "{}"
# create an instance of BulkTransferAsset from a JSON string
bulk_transfer_asset_instance = BulkTransferAsset.from_json(json)
# print the JSON string representation of the object
print(BulkTransferAsset.to_json())

# convert the object into a dict
bulk_transfer_asset_dict = bulk_transfer_asset_instance.to_dict()
# create an instance of BulkTransferAsset from a dict
bulk_transfer_asset_from_dict = BulkTransferAsset.from_dict(bulk_transfer_asset_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


