# ValidateBulkTransferRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_request_id** | **str** | Idempotency key for this validation start. Reusing it with different content returns 409. | 
**expected_simulation_id** | **UUID** | The current &#x60;simulation.simulationId&#x60; of the bulk transfer. Omit when the bulk transfer was never validated; required to validate again. | [optional] 

## Example

```python
from fireblocks.models.validate_bulk_transfer_request import ValidateBulkTransferRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ValidateBulkTransferRequest from a JSON string
validate_bulk_transfer_request_instance = ValidateBulkTransferRequest.from_json(json)
# print the JSON string representation of the object
print(ValidateBulkTransferRequest.to_json())

# convert the object into a dict
validate_bulk_transfer_request_dict = validate_bulk_transfer_request_instance.to_dict()
# create an instance of ValidateBulkTransferRequest from a dict
validate_bulk_transfer_request_from_dict = ValidateBulkTransferRequest.from_dict(validate_bulk_transfer_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


