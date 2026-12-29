# FundsBalance


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_id** | **str** | The ID of the source the balance belongs to. | 
**asset_id** | **str** | The ID of the asset. | 
**available** | **str** | Available balance. All monetary strings use decimal asset units. Absent fee/total means unknown, not zero. | 
**required_amount** | **str** | Amount required by the transfer requests, excluding fees. | 
**required_fee** | **str** | Fee required by the transfer requests; absent when unknown. | [optional] 
**missing_amount** | **str** | Shortfall of the transfer amount relative to the available balance. | 
**missing_total** | **str** | Total shortfall including fees; absent when unknown. | [optional] 

## Example

```python
from fireblocks.models.funds_balance import FundsBalance

# TODO update the JSON string below
json = "{}"
# create an instance of FundsBalance from a JSON string
funds_balance_instance = FundsBalance.from_json(json)
# print the JSON string representation of the object
print(FundsBalance.to_json())

# convert the object into a dict
funds_balance_dict = funds_balance_instance.to_dict()
# create an instance of FundsBalance from a dict
funds_balance_from_dict = FundsBalance.from_dict(funds_balance_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


