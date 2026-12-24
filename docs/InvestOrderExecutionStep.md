# InvestOrderExecutionStep

One leg of an order.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | The asset the leg moves, never the direction. PAYMENT is the cash leg, DELIVERY the security leg, ATOMIC a swap that moves both, TRANSFER a payment sent as a Fireblocks transfer, and RETURN a leg the provider sent back unprocessed. | 
**status** | **str** | Status of the leg. WAITING means the leg was not observed yet. | 
**fee** | [**InvestFee**](InvestFee.md) | Fee charged on the leg. | [optional] 
**tx_id** | **str** | Fireblocks transaction id of the leg. | [optional] 
**tx_hash** | **str** | Blockchain transaction hash of the leg. | [optional] 
**error** | **str** | Bucketed reason the leg failed. The specific reason is on the order. | [optional] 
**signer_address** | **str** | Address of the account that signed the leg, the investor&#39;s vault address. | [optional] 
**block_number** | **int** | Block the leg landed in. | [optional] 
**completed_at** | **datetime** | When the leg reached its final state (ISO 8601). | [optional] 

## Example

```python
from fireblocks.models.invest_order_execution_step import InvestOrderExecutionStep

# TODO update the JSON string below
json = "{}"
# create an instance of InvestOrderExecutionStep from a JSON string
invest_order_execution_step_instance = InvestOrderExecutionStep.from_json(json)
# print the JSON string representation of the object
print(InvestOrderExecutionStep.to_json())

# convert the object into a dict
invest_order_execution_step_dict = invest_order_execution_step_instance.to_dict()
# create an instance of InvestOrderExecutionStep from a dict
invest_order_execution_step_from_dict = InvestOrderExecutionStep.from_dict(invest_order_execution_step_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


