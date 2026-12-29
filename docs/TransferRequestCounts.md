# TransferRequestCounts

Always satisfies: total = nonTerminal + settled + terminalUnsettled

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **int** | Total number of transfer requests. | 
**non_terminal** | **int** | Number of transfer requests that have not reached a terminal state. | 
**settled** | **int** | Number of transfer requests that settled. | 
**terminal_unsettled** | **int** | Number of transfer requests that reached a terminal state without settling. | 

## Example

```python
from fireblocks.models.transfer_request_counts import TransferRequestCounts

# TODO update the JSON string below
json = "{}"
# create an instance of TransferRequestCounts from a JSON string
transfer_request_counts_instance = TransferRequestCounts.from_json(json)
# print the JSON string representation of the object
print(TransferRequestCounts.to_json())

# convert the object into a dict
transfer_request_counts_dict = transfer_request_counts_instance.to_dict()
# create an instance of TransferRequestCounts from a dict
transfer_request_counts_from_dict = TransferRequestCounts.from_dict(transfer_request_counts_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


