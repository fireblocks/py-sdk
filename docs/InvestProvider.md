# InvestProvider


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Provider identifier. | 
**name** | **str** | Provider name. | 
**description** | **str** | Provider description. | 
**type** | [**InvestProviderType**](InvestProviderType.md) | Whether the provider is a primary or secondary market. | 
**logo_url** | **str** | Link to the provider logo. | 
**icon_url** | **str** | Link to the square icon for the provider. | 
**website_url** | **str** | Provider website. | 
**onboarding_url** | **str** | Where the investor starts onboarding with the provider. | 
**onboarding_instructions** | **str** | How to onboard with the provider. | 
**support_contact** | **str** | Provider support contact. | 
**legal_name** | **str** | Registered name of the broker-dealer that executes the trade. | 
**legal_address** | **str** | Registered address of that firm. | 
**legal_crd_number** | **str** | Central Registration Depository number of that firm. | 
**legal_sec_number** | **str** | SEC file number of that firm. | 
**legal_broker_check_url** | **str** | FINRA BrokerCheck page of that firm. | 
**required_documentation** | **List[str]** | Documents the investor must supply. | 
**eligible_investor_types** | **List[str]** | Investor types the provider accepts. | 
**eligible_jurisdictions** | **List[str]** | Jurisdictions the provider serves, as descriptive text. | 
**restricted_jurisdictions** | **List[str]** | Jurisdictions the provider does not serve, as descriptive text. | 
**customer_status** | **str** | Provider onboarding state of the workspace. Currently returns &#x60;NOT_STARTED&#x60;. | 
**product_count** | **int** | Number of products the provider issues. | 
**disclosures** | [**InvestProviderDisclosures**](InvestProviderDisclosures.md) | Regulatory disclosures for the provider. | 

## Example

```python
from fireblocks.models.invest_provider import InvestProvider

# TODO update the JSON string below
json = "{}"
# create an instance of InvestProvider from a JSON string
invest_provider_instance = InvestProvider.from_json(json)
# print the JSON string representation of the object
print(InvestProvider.to_json())

# convert the object into a dict
invest_provider_dict = invest_provider_instance.to_dict()
# create an instance of InvestProvider from a dict
invest_provider_from_dict = InvestProvider.from_dict(invest_provider_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


