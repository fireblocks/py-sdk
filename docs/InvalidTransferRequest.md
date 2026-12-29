# InvalidTransferRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | The ID of the invalid transfer request. | 
**bulk_transfer_id** | **UUID** | The ID of the bulk transfer. | 
**source_row_number** | **int** | For a JSON create request, the 1-based index in &#x60;rows&#x60;. | 
**destination_type** | **str** | Destination type as submitted; empty when the cell was empty, too long, or the row had the wrong column count. | 
**destination** | **str** | Destination as submitted; empty when the cell was empty, too long, or the row had the wrong column count. | 
**asset_id** | **str** | Asset ID as submitted; empty when the cell was empty, too long, or the row had the wrong column count. | 
**amount** | **str** | Amount as submitted, not normalized; empty when the cell was empty, too long, or the row had the wrong column count. | 
**customer_reference** | **str** | Customer reference as submitted; empty when the cell was empty, too long, contained disallowed characters, or the row had the wrong column count. | 
**validation_error** | **str** | Message of the first validation issue recorded for this row; absent when no issue was kept for the row. | [optional] 
**version** | **int** | Optimistic-lock version of the row, incremented on each edit. Send it as &#x60;expectedVersion&#x60; on the next update or delete. | 

## Example

```python
from fireblocks.models.invalid_transfer_request import InvalidTransferRequest

# TODO update the JSON string below
json = "{}"
# create an instance of InvalidTransferRequest from a JSON string
invalid_transfer_request_instance = InvalidTransferRequest.from_json(json)
# print the JSON string representation of the object
print(InvalidTransferRequest.to_json())

# convert the object into a dict
invalid_transfer_request_dict = invalid_transfer_request_instance.to_dict()
# create an instance of InvalidTransferRequest from a dict
invalid_transfer_request_from_dict = InvalidTransferRequest.from_dict(invalid_transfer_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


