# InvestProduct


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Product identifier. | 
**issuing_provider_id** | **str** | Provider that issues the token. | 
**name** | **str** | Product name. | 
**ticker** | **str** | Product ticker. | 
**asset_class** | [**InvestAssetClass**](InvestAssetClass.md) | Asset class of the product. | 
**description** | **str** | Product description. | 
**issuer_name** | **str** | Name of the issuer. | 
**token_standard** | **str** | Token standard of the security token. | 
**eligibility_requirements** | **str** | Who may invest in the product. | 
**eligible_jurisdictions** | **List[str]** | ISO 3166-1 alpha-2 codes of the countries of incorporation that may see and trade the product. | 
**minimum_investment** | **str** | Minimum investment, in whole USD, as a canonical decimal string. The low end where the minimum varies by chain. | 
**minimum_investment_max** | **str** | High end of the minimum investment, as a canonical decimal string. Null when the product has a single minimum. | 
**minimum_investment_range** | [**InvestMinimumAmountRange**](InvestMinimumAmountRange.md) | Minimum investment as a range. Null when the product publishes no minimum. | 
**minimum_redemption** | **str** | Minimum redemption, in whole USD, as a canonical decimal string. The low end where the minimum varies by chain. | 
**minimum_redemption_max** | **str** | High end of the minimum redemption, as a canonical decimal string. Null when the product has a single minimum. | 
**minimum_redemption_range** | [**InvestMinimumAmountRange**](InvestMinimumAmountRange.md) | Minimum redemption as a range. Null when the product publishes no minimum. | 
**fee_structure** | **str** | Description of the fees. | 
**subscription_settlement** | **str** | Subscription settlement, in the form &#x60;&lt;time&gt;: &lt;detail&gt;&#x60;. | 
**redemption_settlement** | **str** | Redemption settlement, in the form &#x60;&lt;time&gt;: &lt;detail&gt;&#x60;. | 
**redemption_liquidity_notes** | **str** | Notes on redemption liquidity. | 
**offering_documents_url** | **str** | Link to the offering documents. | 
**performance_page_url** | **str** | Link to the issuer&#39;s performance page. Null when the issuer publishes none. | 
**current_yield** | **float** | Catalogue yield, as an annualised percentage net of fees. Read it with &#x60;yieldBasis&#x60;. &#x60;performance.currentYield&#x60; is live and wins where both are present. | 
**yield_basis** | **str** | How &#x60;currentYield&#x60; was measured. Null when the product publishes no yield. | 
**yield_as_of** | **datetime** | When &#x60;currentYield&#x60; was observed (ISO 8601). | 
**total_aum** | **str** | Total assets under management, in USD, as a canonical decimal string. | 
**performance** | [**InvestProductPerformance**](InvestProductPerformance.md) | Latest performance snapshot. Null until the first snapshot, and always null for a product whose provider publishes none. | 
**customer_eligible** | **bool** | True when &#x60;eligibilityState&#x60; is ELIGIBLE. | 
**trading_pairs** | [**List[InvestTradingPair]**](InvestTradingPair.md) | Routing combinations for the product, enabled and disabled. | 
**disclosures** | [**InvestProductDisclosures**](InvestProductDisclosures.md) | Regulatory disclosures. Null in the list response and for a product whose provider publishes none. | 
**eligibility_state** | [**InvestEligibilityState**](InvestEligibilityState.md) | Whether the workspace can hold the product. | 

## Example

```python
from fireblocks.models.invest_product import InvestProduct

# TODO update the JSON string below
json = "{}"
# create an instance of InvestProduct from a JSON string
invest_product_instance = InvestProduct.from_json(json)
# print the JSON string representation of the object
print(InvestProduct.to_json())

# convert the object into a dict
invest_product_dict = invest_product_instance.to_dict()
# create an instance of InvestProduct from a dict
invest_product_from_dict = InvestProduct.from_dict(invest_product_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


