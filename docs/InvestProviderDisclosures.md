# InvestProviderDisclosures


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_list** | **str** | Disclosure for the product list screen, as markdown. | 

## Example

```python
from fireblocks.models.invest_provider_disclosures import InvestProviderDisclosures

# TODO update the JSON string below
json = "{}"
# create an instance of InvestProviderDisclosures from a JSON string
invest_provider_disclosures_instance = InvestProviderDisclosures.from_json(json)
# print the JSON string representation of the object
print(InvestProviderDisclosures.to_json())

# convert the object into a dict
invest_provider_disclosures_dict = invest_provider_disclosures_instance.to_dict()
# create an instance of InvestProviderDisclosures from a dict
invest_provider_disclosures_from_dict = InvestProviderDisclosures.from_dict(invest_provider_disclosures_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


