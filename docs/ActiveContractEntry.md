# ActiveContractEntry

One entry of the Canton active contract set.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workflow_id** | **str** | The workflow id of the transaction that created the contract, when set. | [optional] 
**contract_entry** | [**ActiveContractEntryBody**](ActiveContractEntryBody.md) |  | 

## Example

```python
from fireblocks.models.active_contract_entry import ActiveContractEntry

# TODO update the JSON string below
json = "{}"
# create an instance of ActiveContractEntry from a JSON string
active_contract_entry_instance = ActiveContractEntry.from_json(json)
# print the JSON string representation of the object
print(ActiveContractEntry.to_json())

# convert the object into a dict
active_contract_entry_dict = active_contract_entry_instance.to_dict()
# create an instance of ActiveContractEntry from a dict
active_contract_entry_from_dict = ActiveContractEntry.from_dict(active_contract_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


