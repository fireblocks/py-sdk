# CreateBulkTransferRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_request_id** | **str** | Idempotency key for the bulk transfer, scoped to the workspace. | 
**display_name** | **str** | Human-readable name of the bulk transfer. | 
**schema_version** | **str** | Version of the row format. Only &#x60;1&#x60; is supported. | 
**source_type** | **str** | The type of the source the transfers are sent from. | 
**source_id** | **str** | The ID of the vault account or wallet pool the transfers are sent from. | 
**recovery_of_bulk_transfer_id** | **UUID** | The ID of the bulk transfer this one recovers. | [optional] 
**rows** | [**List[TransferRequestRow]**](TransferRequestRow.md) | The transfer requests, one per row. The row number is the index plus one. | 

## Example

```python
from fireblocks.models.create_bulk_transfer_request import CreateBulkTransferRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateBulkTransferRequest from a JSON string
create_bulk_transfer_request_instance = CreateBulkTransferRequest.from_json(json)
# print the JSON string representation of the object
print(CreateBulkTransferRequest.to_json())

# convert the object into a dict
create_bulk_transfer_request_dict = create_bulk_transfer_request_instance.to_dict()
# create an instance of CreateBulkTransferRequest from a dict
create_bulk_transfer_request_from_dict = CreateBulkTransferRequest.from_dict(create_bulk_transfer_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


