# OnchainEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | Unique identifier for the event | 
**transaction_hash** | **str** | Hash of the transaction that emitted this event | 
**contract_address** | **str** | Address of the contract that emitted the event | 
**chain_id** | **int** | Chain ID of the blockchain | 
**base_asset_id** | **str** | The blockchain base asset identifier | 
**block_number** | **int** | Block number containing this event | 
**log_index** | **int** | Index of the log within the transaction | 
**data** | **str** | Raw (non-indexed) event data | 
**topics0** | **str** | First topic of the event log (typically the event signature hash) | 
**topics1** | **str** | Second topic of the event log | 
**topics2** | **str** | Third topic of the event log | 
**topics3** | **str** | Fourth topic of the event log | 
**event_name** | **str** | Decoded name of the event (e.g. \&quot;Transfer\&quot;, \&quot;Approval\&quot;), if recognized | 
**decoded_log** | [**DecodedLog**](DecodedLog.md) |  | 
**block_timestamp** | **datetime** | Timestamp when the block was mined | 
**created_at** | **datetime** | Timestamp when this record was created | 

## Example

```python
from fireblocks.models.onchain_event import OnchainEvent

# TODO update the JSON string below
json = "{}"
# create an instance of OnchainEvent from a JSON string
onchain_event_instance = OnchainEvent.from_json(json)
# print the JSON string representation of the object
print(OnchainEvent.to_json())

# convert the object into a dict
onchain_event_dict = onchain_event_instance.to_dict()
# create an instance of OnchainEvent from a dict
onchain_event_from_dict = OnchainEvent.from_dict(onchain_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


