# InvestTradingPair

A routing combination under which a product can be bought or sold.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | Trading pair identifier. | 
**provider_id** | **str** | Provider that routes the pair. It can differ from the issuing provider. | 
**base_asset_id** | **str** | Fireblocks base asset id of the chain the pair settles on. | 
**purchase_type** | [**InvestPurchaseType**](InvestPurchaseType.md) | Primary issuance or a secondary venue. | 
**direction** | [**InvestOrderSide**](InvestOrderSide.md) | BUY subscribes, SELL redeems. | 
**payment_asset_id** | **str** | Fireblocks asset id of the payment asset. | 
**token_contract_address** | **str** | On-chain address of the security token on &#x60;baseAssetId&#x60;. | 
**token_asset_id** | **str** | Fireblocks asset id of the token in this environment. Null when it cannot be resolved. | 
**settlement** | **str** | Settlement time and detail, in the form &#x60;&lt;time&gt;: &lt;detail&gt;&#x60;. | 
**fee_transaction** | **float** | Transaction fee, in basis points. | 
**fee_annual** | **float** | Annual fee, in basis points. | 
**enabled** | **bool** | False when the pair is shown but cannot take new orders. | 

## Example

```python
from fireblocks.models.invest_trading_pair import InvestTradingPair

# TODO update the JSON string below
json = "{}"
# create an instance of InvestTradingPair from a JSON string
invest_trading_pair_instance = InvestTradingPair.from_json(json)
# print the JSON string representation of the object
print(InvestTradingPair.to_json())

# convert the object into a dict
invest_trading_pair_dict = invest_trading_pair_instance.to_dict()
# create an instance of InvestTradingPair from a dict
invest_trading_pair_from_dict = InvestTradingPair.from_dict(invest_trading_pair_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


