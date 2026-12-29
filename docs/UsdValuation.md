# UsdValuation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rates_read_at** | **datetime** | When the exchange rates used for the valuation were read. | [optional] 
**total_usd** | **str** | Total USD value of the bulk transfer. | 
**partial** | **bool** | Whether the valuation is partial because some assets could not be priced. | 
**unpriced_asset_ids** | **List[str]** | IDs of assets that could not be priced. | 

## Example

```python
from fireblocks.models.usd_valuation import UsdValuation

# TODO update the JSON string below
json = "{}"
# create an instance of UsdValuation from a JSON string
usd_valuation_instance = UsdValuation.from_json(json)
# print the JSON string representation of the object
print(UsdValuation.to_json())

# convert the object into a dict
usd_valuation_dict = usd_valuation_instance.to_dict()
# create an instance of UsdValuation from a dict
usd_valuation_from_dict = UsdValuation.from_dict(usd_valuation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


