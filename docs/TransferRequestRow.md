# TransferRequestRow


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**destination_type** | **str** | &#x60;VAULT_ACCOUNT&#x60; (destination is a vault account ID), &#x60;ONE_TIME_ADDRESS&#x60; (destination is a blockchain address) or &#x60;UNMANAGED_WALLET&#x60; (destination is an external wallet ID). | 
**destination** | **str** | The destination, interpreted according to &#x60;destinationType&#x60;. | 
**asset_id** | **str** | The ID of the asset to transfer. | 
**amount** | **str** | Positive decimal amount in asset units, with no sign or exponent. | 
**customer_reference** | **str** | Free-text reference for the transfer request. | [optional] 

## Example

```python
from fireblocks.models.transfer_request_row import TransferRequestRow

# TODO update the JSON string below
json = "{}"
# create an instance of TransferRequestRow from a JSON string
transfer_request_row_instance = TransferRequestRow.from_json(json)
# print the JSON string representation of the object
print(TransferRequestRow.to_json())

# convert the object into a dict
transfer_request_row_dict = transfer_request_row_instance.to_dict()
# create an instance of TransferRequestRow from a dict
transfer_request_row_from_dict = TransferRequestRow.from_dict(transfer_request_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


