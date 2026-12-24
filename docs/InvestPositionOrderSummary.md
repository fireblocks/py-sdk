# InvestPositionOrderSummary


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Order identifier. | 
**side** | [**InvestOrderSide**](InvestOrderSide.md) | BUY subscribes, SELL redeems. | 
**status** | **str** | Order status as reported by the provider. The values differ by provider, so they are not a fixed set. Use &#x60;securitiesStatus&#x60; for the normalized lifecycle status. | 
**securities_status** | [**InvestSecuritiesStatus**](InvestSecuritiesStatus.md) | Order lifecycle status across providers. | 
**payment_token_amount** | **str** | Payment asset amount, as a decimal string. | 
**security_token_amount** | **str** | Security token amount, as a decimal string. | 
**created_at** | **datetime** | When the order was created (ISO 8601). | 
**failure_reason** | **str** | Why the order failed. Set only while the order is failed. | 
**failure_message** | **str** | Human-readable detail behind &#x60;failureReason&#x60;. | 
**execution_steps** | [**List[InvestOrderExecutionStep]**](InvestOrderExecutionStep.md) | The payment and delivery legs of the order, in chronological order. | 

## Example

```python
from fireblocks.models.invest_position_order_summary import InvestPositionOrderSummary

# TODO update the JSON string below
json = "{}"
# create an instance of InvestPositionOrderSummary from a JSON string
invest_position_order_summary_instance = InvestPositionOrderSummary.from_json(json)
# print the JSON string representation of the object
print(InvestPositionOrderSummary.to_json())

# convert the object into a dict
invest_position_order_summary_dict = invest_position_order_summary_instance.to_dict()
# create an instance of InvestPositionOrderSummary from a dict
invest_position_order_summary_from_dict = InvestPositionOrderSummary.from_dict(invest_position_order_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


