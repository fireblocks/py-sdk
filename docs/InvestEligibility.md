# InvestEligibility


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Eligibility verdict identifier. | 
**provider_id** | **str** | Provider the verdict is for. | 
**product_id** | **str** | Product the verdict is for. | 
**granularity** | [**InvestEligibilityGranularity**](InvestEligibilityGranularity.md) | WORKSPACE: one verdict for the workspace. VAULT: one verdict per vault account and chain. | 
**vault_account_id** | **str** | Vault account the verdict is for. Null for a workspace verdict. | 
**vault_address** | **str** | On-chain address of the vault that was checked. | 
**base_asset_id** | **str** | Fireblocks base asset id of the chain the verdict was checked on. | 
**is_eligible** | **bool** | True when the vault or workspace can hold the product. | 
**source** | [**InvestEligibilitySource**](InvestEligibilitySource.md) | Where the verdict came from. | 
**reason** | **str** | Why the verdict is what it is, when there is a reason to give. | 
**last_checked_at** | **datetime** | When the verdict was last checked (ISO 8601). | 
**onboarding_requested_at** | **datetime** | When onboarding was first requested while not yet eligible (ISO 8601). | 

## Example

```python
from fireblocks.models.invest_eligibility import InvestEligibility

# TODO update the JSON string below
json = "{}"
# create an instance of InvestEligibility from a JSON string
invest_eligibility_instance = InvestEligibility.from_json(json)
# print the JSON string representation of the object
print(InvestEligibility.to_json())

# convert the object into a dict
invest_eligibility_dict = invest_eligibility_instance.to_dict()
# create an instance of InvestEligibility from a dict
invest_eligibility_from_dict = InvestEligibility.from_dict(invest_eligibility_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


