# ActiveContractsRequest

Which vault account and blockchain to read, and the Canton filter to apply.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**vault_account_id** | **str** | The vault account whose Canton wallet is read. | 
**blockchain_id** | **str** | The blockchain the vault account&#39;s Canton party is connected to. | 
**payload** | [**ActiveContractsRequestPayload**](ActiveContractsRequestPayload.md) |  | 

## Example

```python
from fireblocks.models.active_contracts_request import ActiveContractsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ActiveContractsRequest from a JSON string
active_contracts_request_instance = ActiveContractsRequest.from_json(json)
# print the JSON string representation of the object
print(ActiveContractsRequest.to_json())

# convert the object into a dict
active_contracts_request_dict = active_contracts_request_instance.to_dict()
# create an instance of ActiveContractsRequest from a dict
active_contracts_request_from_dict = ActiveContractsRequest.from_dict(active_contracts_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


