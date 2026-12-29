# UpdateTransferRequestRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bulk_transfer_id** | **UUID** | The ID of the bulk transfer that owns the transfer request. Optional; when sent, it must match. | [optional] 
**expected_version** | **int** | The transfer request&#39;s current version. The update fails if it has changed. | 
**destination_type** | **str** | The new destination type. | [optional] 
**destination** | **str** | The new destination, interpreted according to &#x60;destinationType&#x60;. | [optional] 
**asset_id** | **str** | The new asset ID. | [optional] 
**amount** | **str** | The new amount, a positive decimal in asset units with no sign or exponent. | [optional] 

## Example

```python
from fireblocks.models.update_transfer_request_request import UpdateTransferRequestRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateTransferRequestRequest from a JSON string
update_transfer_request_request_instance = UpdateTransferRequestRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateTransferRequestRequest.to_json())

# convert the object into a dict
update_transfer_request_request_dict = update_transfer_request_request_instance.to_dict()
# create an instance of UpdateTransferRequestRequest from a dict
update_transfer_request_request_from_dict = UpdateTransferRequestRequest.from_dict(update_transfer_request_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


