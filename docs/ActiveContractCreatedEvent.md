# ActiveContractCreatedEvent

The event that created the contract.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**contract_id** | **str** | The Canton contract id. | 
**template_id** | **str** | The template of the contract, in package-id form as the ledger reports it. | 
**package_name** | **str** | The package name of the template. | 
**create_argument** | **Dict[str, object]** | Free-form contract create arguments. The shape depends on the template. | 
**signatories** | **List[str]** | The signatory parties of the contract. | 
**observers** | **List[str]** | The observer parties of the contract. | 
**witness_parties** | **List[str]** | The parties that see the contract. | 
**created_at** | **str** | When the contract was created. | 
**created_event_blob** | **str** | Base64 blob for disclosing the contract. Only present when &#x60;includeCreatedEventBlob&#x60; is true on the matching filter. | [optional] 
**interface_views** | **List[Dict[str, object]]** | Interface views. Only present for an &#x60;InterfaceFilter&#x60; with &#x60;includeInterfaceView&#x60;. | [optional] 

## Example

```python
from fireblocks.models.active_contract_created_event import ActiveContractCreatedEvent

# TODO update the JSON string below
json = "{}"
# create an instance of ActiveContractCreatedEvent from a JSON string
active_contract_created_event_instance = ActiveContractCreatedEvent.from_json(json)
# print the JSON string representation of the object
print(ActiveContractCreatedEvent.to_json())

# convert the object into a dict
active_contract_created_event_dict = active_contract_created_event_instance.to_dict()
# create an instance of ActiveContractCreatedEvent from a dict
active_contract_created_event_from_dict = ActiveContractCreatedEvent.from_dict(active_contract_created_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


