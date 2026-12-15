# OmnibusAssetBalance


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The ID of the asset | 
**total** | **str** | The total balance, as a decimal string | 
**pending** | **str** | The balance of incoming and outgoing transactions in progress, as a decimal string | 
**frozen** | **str** | The frozen balance, as a decimal string | 
**available** | **str** | The balance that can be swept (total minus pending and frozen), as a decimal string | 

## Example

```python
from fireblocks.models.omnibus_asset_balance import OmnibusAssetBalance

# TODO update the JSON string below
json = "{}"
# create an instance of OmnibusAssetBalance from a JSON string
omnibus_asset_balance_instance = OmnibusAssetBalance.from_json(json)
# print the JSON string representation of the object
print(OmnibusAssetBalance.to_json())

# convert the object into a dict
omnibus_asset_balance_dict = omnibus_asset_balance_instance.to_dict()
# create an instance of OmnibusAssetBalance from a dict
omnibus_asset_balance_from_dict = OmnibusAssetBalance.from_dict(omnibus_asset_balance_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


