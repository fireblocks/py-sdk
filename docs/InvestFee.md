# InvestFee

A fee charged on an order leg.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fee_type** | [**InvestFeeType**](InvestFeeType.md) |  | 
**asset_id** | **str** | Fireblocks asset id the fee is charged in. | 
**amount_type** | **str** | An amount in basis points. | 
**amount** | **float** | The fee in basis points. | 

## Example

```python
from fireblocks.models.invest_fee import InvestFee

# TODO update the JSON string below
json = "{}"
# create an instance of InvestFee from a JSON string
invest_fee_instance = InvestFee.from_json(json)
# print the JSON string representation of the object
print(InvestFee.to_json())

# convert the object into a dict
invest_fee_dict = invest_fee_instance.to_dict()
# create an instance of InvestFee from a dict
invest_fee_from_dict = InvestFee.from_dict(invest_fee_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


