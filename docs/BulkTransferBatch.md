# BulkTransferBatch


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**batch_id** | **UUID** | The ID of the batch. | 
**child_transaction_id** | **UUID** | The Fireblocks transaction ID of the batch; absent until the transaction is created. | [optional] 
**asset_id** | **str** | The Fireblocks asset ID. | 
**amount** | **str** | Sum of the batch&#39;s transfer request amounts, in asset units. | 
**transfer_request_count** | **int** | Number of transfer requests in the batch. | 
**state** | [**TransferRequestState**](TransferRequestState.md) |  | 

## Example

```python
from fireblocks.models.bulk_transfer_batch import BulkTransferBatch

# TODO update the JSON string below
json = "{}"
# create an instance of BulkTransferBatch from a JSON string
bulk_transfer_batch_instance = BulkTransferBatch.from_json(json)
# print the JSON string representation of the object
print(BulkTransferBatch.to_json())

# convert the object into a dict
bulk_transfer_batch_dict = bulk_transfer_batch_instance.to_dict()
# create an instance of BulkTransferBatch from a dict
bulk_transfer_batch_from_dict = BulkTransferBatch.from_dict(bulk_transfer_batch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


