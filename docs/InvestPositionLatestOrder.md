# InvestPositionLatestOrder

The most recent order for the position.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Order identifier. | 
**side** | [**InvestOrderSide**](InvestOrderSide.md) | BUY subscribes, SELL redeems. | 
**securities_status** | [**InvestSecuritiesStatus**](InvestSecuritiesStatus.md) | Order lifecycle status across providers. | 
**created_at** | **datetime** | When the order was created (ISO 8601). | 

## Example

```python
from fireblocks.models.invest_position_latest_order import InvestPositionLatestOrder

# TODO update the JSON string below
json = "{}"
# create an instance of InvestPositionLatestOrder from a JSON string
invest_position_latest_order_instance = InvestPositionLatestOrder.from_json(json)
# print the JSON string representation of the object
print(InvestPositionLatestOrder.to_json())

# convert the object into a dict
invest_position_latest_order_dict = invest_position_latest_order_instance.to_dict()
# create an instance of InvestPositionLatestOrder from a dict
invest_position_latest_order_from_dict = InvestPositionLatestOrder.from_dict(invest_position_latest_order_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


