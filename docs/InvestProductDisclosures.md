# InvestProductDisclosures

Regulatory disclosures for a product, each a complete markdown document for one screen.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_detail** | **str** | Disclosure for the product detail screen, as markdown. | 
**order_ticket** | [**InvestOrderTicketDisclosures**](InvestOrderTicketDisclosures.md) | Disclosures for the subscribe and redeem order tickets. | 
**order_review** | **str** | Disclosure for the order review screen, as markdown. | 
**position_detail** | **str** | Disclosure for the position detail screen, as markdown. | 

## Example

```python
from fireblocks.models.invest_product_disclosures import InvestProductDisclosures

# TODO update the JSON string below
json = "{}"
# create an instance of InvestProductDisclosures from a JSON string
invest_product_disclosures_instance = InvestProductDisclosures.from_json(json)
# print the JSON string representation of the object
print(InvestProductDisclosures.to_json())

# convert the object into a dict
invest_product_disclosures_dict = invest_product_disclosures_instance.to_dict()
# create an instance of InvestProductDisclosures from a dict
invest_product_disclosures_from_dict = InvestProductDisclosures.from_dict(invest_product_disclosures_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


