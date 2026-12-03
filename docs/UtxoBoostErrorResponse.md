# UtxoBoostErrorResponse

A refused boost (boostStatus says why, with the figures needed to retry) or a malformed request (a message, with no boostStatus).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**boost_status** | **str** | UTXO_BOOST_STATUS_SUCCESS when the child transaction was created; any other value is a refusal. UTXO_BOOST_STATUS_FEE_EXCEEDS_MAX_FEE: the fee would be above the maxFee you sent. UTXO_BOOST_STATUS_FEE_RATE_EXCEEDS_CAP: the child&#39;s own fee rate would be above the limit the network node accepts. UTXO_BOOST_STATUS_FEE_EXCEEDS_SYSTEM_CAP: the total fee would be above the maximum Fireblocks allows for one boost, whatever maxFee says. UTXO_BOOST_STATUS_FAILED: any other refusal, including the child transfer itself being refused (balance, policy, address, with the reason in transferStatus) and internal problems that give you nothing to act on. UTXO_BOOST_STATUS_CHAIN_TOO_LONG can be retried, with a new Idempotency-Key, once some of the chain confirms. | 
**transfer_status** | **str** | The transfer status of the child transaction, with the same values POST /transactions uses, e.g. SUCCESS. | [optional] 
**tx_id** | **str** | The ID of the new child transaction that carries the fee when one was created; otherwise the transaction that was asked about. | 
**tx_status** | **str** | The status of the child transaction when one was created. | [optional] 
**actual_boosted_tx_id** | **str** | The transaction the child was actually attached to. A child can only attach at the end of a chain, so if the target already had unconfirmed descendants this is the last of them, and the boost pays for all of them. | [optional] 
**error_description** | **str** | Why the boost was refused. | [optional] 
**required_fee** | **str** | The fee the boost would have needed, in satoshi. Set when maxFee was too low, so the request can be repeated with that value. Also set when the maximum we allow, or the vault&#39;s funds, were the limit; raising maxFee does not help then. | [optional] 
**current_fee_rate** | **str** | What the unconfirmed chain already pays, in satoshi per vbyte. Set when the requested rate did not exceed it. | [optional] 
**message** | **str** | What is wrong with the request. | 
**status_code** | **float** | The HTTP status, 400. | [optional] 

## Example

```python
from fireblocks.models.utxo_boost_error_response import UtxoBoostErrorResponse

# TODO update the JSON string below
json = "{}"
# create an instance of UtxoBoostErrorResponse from a JSON string
utxo_boost_error_response_instance = UtxoBoostErrorResponse.from_json(json)
# print the JSON string representation of the object
print(UtxoBoostErrorResponse.to_json())

# convert the object into a dict
utxo_boost_error_response_dict = utxo_boost_error_response_instance.to_dict()
# create an instance of UtxoBoostErrorResponse from a dict
utxo_boost_error_response_from_dict = UtxoBoostErrorResponse.from_dict(utxo_boost_error_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


