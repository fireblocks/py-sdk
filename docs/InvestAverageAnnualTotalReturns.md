# InvestAverageAnnualTotalReturns

Standardized returns at net asset value. A null horizon means the fund is younger than that period, not a zero return.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**as_of** | **datetime** | The calendar quarter end the returns are measured to (ISO 8601). | 
**one_year** | **float** | 1-year average annual total return, as a percentage. Can be negative. | 
**three_year** | **float** | 3-year average annual total return, as a percentage. Null when the fund is younger. | 
**five_year** | **float** | 5-year average annual total return, as a percentage. Null when the fund is younger. | 
**ten_year** | **float** | 10-year average annual total return, as a percentage. Null when the fund is younger. | 
**since_inception** | **float** | Average annual total return since the inception date, as a percentage. | 

## Example

```python
from fireblocks.models.invest_average_annual_total_returns import InvestAverageAnnualTotalReturns

# TODO update the JSON string below
json = "{}"
# create an instance of InvestAverageAnnualTotalReturns from a JSON string
invest_average_annual_total_returns_instance = InvestAverageAnnualTotalReturns.from_json(json)
# print the JSON string representation of the object
print(InvestAverageAnnualTotalReturns.to_json())

# convert the object into a dict
invest_average_annual_total_returns_dict = invest_average_annual_total_returns_instance.to_dict()
# create an instance of InvestAverageAnnualTotalReturns from a dict
invest_average_annual_total_returns_from_dict = InvestAverageAnnualTotalReturns.from_dict(invest_average_annual_total_returns_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


