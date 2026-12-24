# InvestGetProvidersResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[InvestProvider]**](InvestProvider.md) | Page of providers. | 
**next** | **str** | Opaque cursor for the next page. Null on the last page. | 

## Example

```python
from fireblocks.models.invest_get_providers_response import InvestGetProvidersResponse

# TODO update the JSON string below
json = "{}"
# create an instance of InvestGetProvidersResponse from a JSON string
invest_get_providers_response_instance = InvestGetProvidersResponse.from_json(json)
# print the JSON string representation of the object
print(InvestGetProvidersResponse.to_json())

# convert the object into a dict
invest_get_providers_response_dict = invest_get_providers_response_instance.to_dict()
# create an instance of InvestGetProvidersResponse from a dict
invest_get_providers_response_from_dict = InvestGetProvidersResponse.from_dict(invest_get_providers_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


