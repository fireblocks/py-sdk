# InvestMinimumAmountRange

A minimum amount that can vary by chain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**min** | **str** | Low end, in whole USD, as a canonical decimal string. | 
**max** | **str** | High end, as a canonical decimal string. Equal to &#x60;min&#x60; when the minimum is not a range. | 
**currency** | **str** | Currency of the amounts. Always USD today. | 
**is_range** | **bool** | True only when &#x60;min&#x60; and &#x60;max&#x60; differ, meaning the minimum varies by chain. | 

## Example

```python
from fireblocks.models.invest_minimum_amount_range import InvestMinimumAmountRange

# TODO update the JSON string below
json = "{}"
# create an instance of InvestMinimumAmountRange from a JSON string
invest_minimum_amount_range_instance = InvestMinimumAmountRange.from_json(json)
# print the JSON string representation of the object
print(InvestMinimumAmountRange.to_json())

# convert the object into a dict
invest_minimum_amount_range_dict = invest_minimum_amount_range_instance.to_dict()
# create an instance of InvestMinimumAmountRange from a dict
invest_minimum_amount_range_from_dict = InvestMinimumAmountRange.from_dict(invest_minimum_amount_range_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


