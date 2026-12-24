# InvestBpsFee


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount_type** | **str** | An amount in basis points. | 
**amount** | **float** | The fee in basis points. | 

## Example

```python
from fireblocks.models.invest_bps_fee import InvestBpsFee

# TODO update the JSON string below
json = "{}"
# create an instance of InvestBpsFee from a JSON string
invest_bps_fee_instance = InvestBpsFee.from_json(json)
# print the JSON string representation of the object
print(InvestBpsFee.to_json())

# convert the object into a dict
invest_bps_fee_dict = invest_bps_fee_instance.to_dict()
# create an instance of InvestBpsFee from a dict
invest_bps_fee_from_dict = InvestBpsFee.from_dict(invest_bps_fee_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


