# InvestGetEligibilityResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[InvestEligibility]**](InvestEligibility.md) | Cached eligibility verdicts. | 
**next** | **str** | Opaque cursor for the next page. Null on the last page. | 
**prev** | **str** | Opaque cursor for the previous page. Null on the first page. | 

## Example

```python
from fireblocks.models.invest_get_eligibility_response import InvestGetEligibilityResponse

# TODO update the JSON string below
json = "{}"
# create an instance of InvestGetEligibilityResponse from a JSON string
invest_get_eligibility_response_instance = InvestGetEligibilityResponse.from_json(json)
# print the JSON string representation of the object
print(InvestGetEligibilityResponse.to_json())

# convert the object into a dict
invest_get_eligibility_response_dict = invest_get_eligibility_response_instance.to_dict()
# create an instance of InvestGetEligibilityResponse from a dict
invest_get_eligibility_response_from_dict = InvestGetEligibilityResponse.from_dict(invest_get_eligibility_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


