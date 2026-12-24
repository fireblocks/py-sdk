# InvestOrderTicketDisclosures


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**buy** | **str** | Disclosure shown on the subscription order ticket, as markdown. | 
**sell** | **str** | Disclosure shown on the redemption order ticket, as markdown. | 

## Example

```python
from fireblocks.models.invest_order_ticket_disclosures import InvestOrderTicketDisclosures

# TODO update the JSON string below
json = "{}"
# create an instance of InvestOrderTicketDisclosures from a JSON string
invest_order_ticket_disclosures_instance = InvestOrderTicketDisclosures.from_json(json)
# print the JSON string representation of the object
print(InvestOrderTicketDisclosures.to_json())

# convert the object into a dict
invest_order_ticket_disclosures_dict = invest_order_ticket_disclosures_instance.to_dict()
# create an instance of InvestOrderTicketDisclosures from a dict
invest_order_ticket_disclosures_from_dict = InvestOrderTicketDisclosures.from_dict(invest_order_ticket_disclosures_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


