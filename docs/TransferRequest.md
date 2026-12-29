# TransferRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | The ID of the transfer request. | 
**bulk_transfer_id** | **UUID** | The ID of the bulk transfer that owns the transfer request. | 
**source_row_number** | **int** | For a JSON create request, the 1-based index in &#x60;rows&#x60;. | 
**source_type** | **str** | The type of the source the transfer is funded from. | 
**source_id** | **str** | The ID of the source the transfer is funded from. | 
**destination_type** | [**DestinationType**](DestinationType.md) |  | 
**destination** | **str** | The destination, interpreted according to &#x60;destinationType&#x60;. | 
**asset_id** | **str** | The Fireblocks asset ID. | 
**amount** | **str** | Canonical decimal amount in asset units, as submitted or edited. | 
**executed_amount** | **str** | The amount sent to execution. | 
**customer_reference** | **str** | Free-text reference for the transfer request; empty when none was set. | 
**state** | [**TransferRequestState**](TransferRequestState.md) |  | 
**batch_id** | **UUID** | The ID of the batch the transfer request belongs to; absent until batched. | [optional] 
**child_transaction_id** | **UUID** | The Fireblocks transaction ID that carries the transfer request; absent until dispatched. | [optional] 
**transaction_hash** | **str** | The blockchain transaction hash; absent until known. | [optional] 
**reason_code** | **str** | The reason the transfer request did not settle; absent unless a terminal result set it. | [optional] 
**state_changed_at** | **datetime** | When the transfer request reached a terminal result; null until then. | [optional] 
**transaction_status** | **str** | Latest status of the carrying transaction; empty until the batch was accepted. | 
**transaction_sub_status** | **str** | Latest sub-status of the carrying transaction; empty when none. | 
**version** | **int** | The transfer request&#39;s version. Send it as &#x60;expectedVersion&#x60; on the next update. | 
**amount_usd** | **str** | Amount in USD at the simulation-time rate. Absent when the bulk transfer was not priced or the asset has no rate. | [optional] 

## Example

```python
from fireblocks.models.transfer_request import TransferRequest

# TODO update the JSON string below
json = "{}"
# create an instance of TransferRequest from a JSON string
transfer_request_instance = TransferRequest.from_json(json)
# print the JSON string representation of the object
print(TransferRequest.to_json())

# convert the object into a dict
transfer_request_dict = transfer_request_instance.to_dict()
# create an instance of TransferRequest from a dict
transfer_request_from_dict = TransferRequest.from_dict(transfer_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


