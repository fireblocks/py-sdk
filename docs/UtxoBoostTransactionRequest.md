# UtxoBoostTransactionRequest

Exactly one of feeLevel or feePerByte is required.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fee_level** | **str** | The fee level to target for the accelerated chain. | [optional] 
**fee_per_byte** | **str** | The target fee rate in satoshi per vbyte, for the whole unconfirmed chain rather than for the child alone. The child&#39;s own rate is derived from this and will be considerably higher. | [optional] 
**max_fee** | **str** | Ceiling on the total boost fee, in satoshi (a positive whole number). A boost pays for the target transaction and every unconfirmed transaction it depends on, which is not visible to the caller, so this bounds the cost. Recommended. A refused boost returns the fee it would have needed in &#x60;requiredFee&#x60;, also in satoshi, so the request can be repeated with that value. | [optional] 

## Example

```python
from fireblocks.models.utxo_boost_transaction_request import UtxoBoostTransactionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UtxoBoostTransactionRequest from a JSON string
utxo_boost_transaction_request_instance = UtxoBoostTransactionRequest.from_json(json)
# print the JSON string representation of the object
print(UtxoBoostTransactionRequest.to_json())

# convert the object into a dict
utxo_boost_transaction_request_dict = utxo_boost_transaction_request_instance.to_dict()
# create an instance of UtxoBoostTransactionRequest from a dict
utxo_boost_transaction_request_from_dict = UtxoBoostTransactionRequest.from_dict(utxo_boost_transaction_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


