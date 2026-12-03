# CantonGenericCallDetails

Written for `GENERIC_CANTON_CALL` transactions. `callData` is the call input as submitted.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **int** | The shape of this block, stamped at creation. | 
**command_type** | **str** | The kind of the single command in the call, &#x60;CreateCommand&#x60; or &#x60;ExerciseCommand&#x60;. | 
**template_id** | **str** | The template the command targets. | 
**contract_id** | **str** | The contract exercised. Set for &#x60;ExerciseCommand&#x60;. | [optional] 
**choice** | **str** | The choice exercised. Set for &#x60;ExerciseCommand&#x60;. | [optional] 
**command_id** | **str** | The Canton command id of the submission. Present when you sent a &#x60;commandId&#x60; in &#x60;payload.commands&#x60;. Optional. | [optional] 
**update_id** | **str** | The Canton update id of the ledger transaction that carried the call, for matching the call to ledger events. Optional: present once the call has completed and Fireblocks has recorded it. | [optional] 
**call_data** | **Dict[str, object]** | The call input, the &#x60;JsCommands&#x60; the customer sent in &#x60;payload.commands&#x60;, as submitted. Free-form. | 

## Example

```python
from fireblocks.models.canton_generic_call_details import CantonGenericCallDetails

# TODO update the JSON string below
json = "{}"
# create an instance of CantonGenericCallDetails from a JSON string
canton_generic_call_details_instance = CantonGenericCallDetails.from_json(json)
# print the JSON string representation of the object
print(CantonGenericCallDetails.to_json())

# convert the object into a dict
canton_generic_call_details_dict = canton_generic_call_details_instance.to_dict()
# create an instance of CantonGenericCallDetails from a dict
canton_generic_call_details_from_dict = CantonGenericCallDetails.from_dict(canton_generic_call_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


