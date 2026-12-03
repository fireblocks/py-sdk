# JsActiveContract


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created_event** | [**ActiveContractCreatedEvent**](ActiveContractCreatedEvent.md) |  | 
**synchronizer_id** | **str** | The synchronizer the contract is assigned to. | 

## Example

```python
from fireblocks.models.js_active_contract import JsActiveContract

# TODO update the JSON string below
json = "{}"
# create an instance of JsActiveContract from a JSON string
js_active_contract_instance = JsActiveContract.from_json(json)
# print the JSON string representation of the object
print(JsActiveContract.to_json())

# convert the object into a dict
js_active_contract_dict = js_active_contract_instance.to_dict()
# create an instance of JsActiveContract from a dict
js_active_contract_from_dict = JsActiveContract.from_dict(js_active_contract_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


