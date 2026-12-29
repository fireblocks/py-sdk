# SubmitBulkTransferRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_request_id** | **str** | Idempotency key for the submission. | 
**expected_simulation_id** | **UUID** | The &#x60;simulationId&#x60; of the bulk transfer&#39;s latest completed validation run. | 

## Example

```python
from fireblocks.models.submit_bulk_transfer_request import SubmitBulkTransferRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SubmitBulkTransferRequest from a JSON string
submit_bulk_transfer_request_instance = SubmitBulkTransferRequest.from_json(json)
# print the JSON string representation of the object
print(SubmitBulkTransferRequest.to_json())

# convert the object into a dict
submit_bulk_transfer_request_dict = submit_bulk_transfer_request_instance.to_dict()
# create an instance of SubmitBulkTransferRequest from a dict
submit_bulk_transfer_request_from_dict = SubmitBulkTransferRequest.from_dict(submit_bulk_transfer_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


