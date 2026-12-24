# InvestFixedFee


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount_type** | **str** | A fixed amount in the fee asset. | 
**amount** | **str** | The fee as a decimal string in the fee asset. | 

## Example

```python
from fireblocks.models.invest_fixed_fee import InvestFixedFee

# TODO update the JSON string below
json = "{}"
# create an instance of InvestFixedFee from a JSON string
invest_fixed_fee_instance = InvestFixedFee.from_json(json)
# print the JSON string representation of the object
print(InvestFixedFee.to_json())

# convert the object into a dict
invest_fixed_fee_dict = invest_fixed_fee_instance.to_dict()
# create an instance of InvestFixedFee from a dict
invest_fixed_fee_from_dict = InvestFixedFee.from_dict(invest_fixed_fee_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


