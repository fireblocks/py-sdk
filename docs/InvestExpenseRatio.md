# InvestExpenseRatio


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**gross** | **float** | Gross annual expense ratio, as a percentage, before waivers. | 
**net** | **float** | Net annual expense ratio, as a percentage, after waivers. | 

## Example

```python
from fireblocks.models.invest_expense_ratio import InvestExpenseRatio

# TODO update the JSON string below
json = "{}"
# create an instance of InvestExpenseRatio from a JSON string
invest_expense_ratio_instance = InvestExpenseRatio.from_json(json)
# print the JSON string representation of the object
print(InvestExpenseRatio.to_json())

# convert the object into a dict
invest_expense_ratio_dict = invest_expense_ratio_instance.to_dict()
# create an instance of InvestExpenseRatio from a dict
invest_expense_ratio_from_dict = InvestExpenseRatio.from_dict(invest_expense_ratio_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


