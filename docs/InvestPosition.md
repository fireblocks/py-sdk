# InvestPosition


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Position identifier. | 
**product_id** | **str** | Product the position holds. | 
**provider_id** | **str** | Provider that issues the product. | 
**product_name** | **str** | Product name. | 
**ticker** | **str** | Product ticker. | 
**vault_account_id** | **str** | Vault account that holds the position. | 
**vault_account_name** | **str** | Name of the vault account when the position was created. | 
**blockchain** | **str** | Blockchain the position is held on. | 
**token_balance** | **str** | Balance attributed to this position from its recorded orders and transfers, as a canonical decimal string. It can be less than the on-chain balance. | 
**unreconciled_qty** | **str** | Signed units observed on chain and not yet attributed. They are not in &#x60;tokenBalance&#x60;. A canonical decimal string. | 
**unreconciled_count** | **int** | Number of observed transfers behind &#x60;unreconciledQty&#x60;. | 
**observed_balance** | **str** | On-chain balance read by the last holdings scan, as a canonical decimal string. Null until the first scan. | 
**observed_at_block** | **int** | Block number at which the balance was read. Null until the first scan. | 
**observed_at** | **datetime** | When the balance was read (ISO 8601). Null until the first scan. | 
**current_value** | **str** | &#x60;tokenBalance&#x60; multiplied by the latest net asset value per share, as a canonical decimal string. Null when no snapshot values the product. | 
**total_cost_basis** | **str** | Cost basis of the units currently held, as a canonical decimal string. | 
**cost_basis_method** | [**InvestCostBasisMethod**](InvestCostBasisMethod.md) | Method that produced the cost basis, realized profit and total return. Indicative, not tax advice. | 
**unmatched_disposal_qty** | **str** | Units disposed of that no acquisition could be matched to, as a canonical decimal string. | 
**realized_pnl** | **str** | Profit or loss from settled sales, as a canonical decimal string. Excludes yield. | 
**yield_earned** | **str** | Cumulative value of yield distributions received, at the net asset value on arrival, as a canonical decimal string. | 
**total_return** | **float** | &#x60;realizedPnl&#x60; plus &#x60;yieldEarned&#x60; plus the unrealised gain. Null when &#x60;currentValue&#x60; is null. | 
**acquisition_date** | **date** | Calendar date of the earliest fund-token inflow. If none, the position creation date or, for a historical read, the requested date if earlier. | 
**last_yield_date** | **date** | Calendar date of the last yield distribution. If none, the position creation date or, for a historical read, the requested date if earlier. | 
**last_activity_at** | **datetime** | Latest order or yield distribution of the position (ISO 8601). | 
**status** | [**InvestPositionStatus**](InvestPositionStatus.md) | Status of the position. | 
**orders** | [**List[InvestPositionOrderSummary]**](InvestPositionOrderSummary.md) | Orders of the position, oldest first. Use &#x60;latestOrder&#x60; for the most recent order. | 
**latest_order** | [**InvestPositionLatestOrder**](InvestPositionLatestOrder.md) | The newest order for this position, or null when the position has no orders. | 
**pending_security_token_amount** | **str** | Fund tokens still to arrive from BUY orders in flight, as a canonical decimal string. | 
**pending_payment_token_amount** | **str** | Cash still to arrive from SELL orders in flight, as a canonical decimal string. | 

## Example

```python
from fireblocks.models.invest_position import InvestPosition

# TODO update the JSON string below
json = "{}"
# create an instance of InvestPosition from a JSON string
invest_position_instance = InvestPosition.from_json(json)
# print the JSON string representation of the object
print(InvestPosition.to_json())

# convert the object into a dict
invest_position_dict = invest_position_instance.to_dict()
# create an instance of InvestPosition from a dict
invest_position_from_dict = InvestPosition.from_dict(invest_position_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


