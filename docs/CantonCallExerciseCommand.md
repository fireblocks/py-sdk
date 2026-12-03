# CantonCallExerciseCommand

Exercise a choice on an existing contract.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**template_id** | **str** | The template or interface of the contract. | 
**contract_id** | **str** | The contract to exercise on. | 
**choice** | **str** | The choice name. | 
**choice_argument** | **object** | The choice argument, forwarded to the ledger as sent. Any JSON value. | 

## Example

```python
from fireblocks.models.canton_call_exercise_command import CantonCallExerciseCommand

# TODO update the JSON string below
json = "{}"
# create an instance of CantonCallExerciseCommand from a JSON string
canton_call_exercise_command_instance = CantonCallExerciseCommand.from_json(json)
# print the JSON string representation of the object
print(CantonCallExerciseCommand.to_json())

# convert the object into a dict
canton_call_exercise_command_dict = canton_call_exercise_command_instance.to_dict()
# create an instance of CantonCallExerciseCommand from a dict
canton_call_exercise_command_from_dict = CantonCallExerciseCommand.from_dict(canton_call_exercise_command_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


