# InvestProductPerformance

Latest net asset value and performance snapshot for a product.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**nav** | **str** | Net asset value per share, as a canonical decimal string. | 
**total_nav** | **str** | Total net asset value, shares outstanding multiplied by &#x60;nav&#x60;, as a canonical decimal string. | 
**shares_outstanding** | **str** | Circulating shares outstanding, as a canonical decimal string. | 
**current_yield** | **float** | Annualized current yield, as a percentage. Read it with &#x60;yieldBasis&#x60;. | 
**yield_basis** | **str** | How &#x60;currentYield&#x60; was measured. Null when &#x60;currentYield&#x60; is null. | 
**yield_as_of** | **datetime** | Date &#x60;currentYield&#x60; was measured on (ISO 8601), when the source reports one. | 
**expense_ratio** | [**InvestExpenseRatio**](InvestExpenseRatio.md) | Annual expense ratios. Null when neither is known. | 
**average_annual_total_returns** | [**InvestAverageAnnualTotalReturns**](InvestAverageAnnualTotalReturns.md) | Standardized returns. Null when the provider publishes none. | 
**inception_date** | **date** | Date the fund launched, as YYYY-MM-DD. | 
**as_of** | **datetime** | Time the snapshot is as of (ISO 8601). | 

## Example

```python
from fireblocks.models.invest_product_performance import InvestProductPerformance

# TODO update the JSON string below
json = "{}"
# create an instance of InvestProductPerformance from a JSON string
invest_product_performance_instance = InvestProductPerformance.from_json(json)
# print the JSON string representation of the object
print(InvestProductPerformance.to_json())

# convert the object into a dict
invest_product_performance_dict = invest_product_performance_instance.to_dict()
# create an instance of InvestProductPerformance from a dict
invest_product_performance_from_dict = InvestProductPerformance.from_dict(invest_product_performance_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


