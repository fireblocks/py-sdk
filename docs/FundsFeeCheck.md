# FundsFeeCheck


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_id** | **str** | The ID of the source the fee check applies to. | 
**asset_id** | **str** | The ID of the asset. | 
**status** | **str** | Result of the fee check. | 
**reason** | **str** | Explanation for the fee check status. | 

## Example

```python
from fireblocks.models.funds_fee_check import FundsFeeCheck

# TODO update the JSON string below
json = "{}"
# create an instance of FundsFeeCheck from a JSON string
funds_fee_check_instance = FundsFeeCheck.from_json(json)
# print the JSON string representation of the object
print(FundsFeeCheck.to_json())

# convert the object into a dict
funds_fee_check_dict = funds_fee_check_instance.to_dict()
# create an instance of FundsFeeCheck from a dict
funds_fee_check_from_dict = FundsFeeCheck.from_dict(funds_fee_check_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


