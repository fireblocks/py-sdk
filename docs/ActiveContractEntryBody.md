# ActiveContractEntryBody

The contract entry. The key is the Canton entry kind.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**js_active_contract** | [**JsActiveContract**](JsActiveContract.md) |  | 

## Example

```python
from fireblocks.models.active_contract_entry_body import ActiveContractEntryBody

# TODO update the JSON string below
json = "{}"
# create an instance of ActiveContractEntryBody from a JSON string
active_contract_entry_body_instance = ActiveContractEntryBody.from_json(json)
# print the JSON string representation of the object
print(ActiveContractEntryBody.to_json())

# convert the object into a dict
active_contract_entry_body_dict = active_contract_entry_body_instance.to_dict()
# create an instance of ActiveContractEntryBody from a dict
active_contract_entry_body_from_dict = ActiveContractEntryBody.from_dict(active_contract_entry_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


