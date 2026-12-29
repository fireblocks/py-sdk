# TransferRequestStatusSummary


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**processing** | **int** | Number of items still processing. | 
**completed** | **int** | Number of items completed. | 
**failed** | **int** | Number of items that failed. | 

## Example

```python
from fireblocks.models.transfer_request_status_summary import TransferRequestStatusSummary

# TODO update the JSON string below
json = "{}"
# create an instance of TransferRequestStatusSummary from a JSON string
transfer_request_status_summary_instance = TransferRequestStatusSummary.from_json(json)
# print the JSON string representation of the object
print(TransferRequestStatusSummary.to_json())

# convert the object into a dict
transfer_request_status_summary_dict = transfer_request_status_summary_instance.to_dict()
# create an instance of TransferRequestStatusSummary from a dict
transfer_request_status_summary_from_dict = TransferRequestStatusSummary.from_dict(transfer_request_status_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


