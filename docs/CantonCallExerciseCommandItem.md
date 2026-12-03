# CantonCallExerciseCommandItem

A command that exercises a choice. The key is the Canton command name.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**exercise_command** | [**CantonCallExerciseCommand**](CantonCallExerciseCommand.md) |  | 

## Example

```python
from fireblocks.models.canton_call_exercise_command_item import CantonCallExerciseCommandItem

# TODO update the JSON string below
json = "{}"
# create an instance of CantonCallExerciseCommandItem from a JSON string
canton_call_exercise_command_item_instance = CantonCallExerciseCommandItem.from_json(json)
# print the JSON string representation of the object
print(CantonCallExerciseCommandItem.to_json())

# convert the object into a dict
canton_call_exercise_command_item_dict = canton_call_exercise_command_item_instance.to_dict()
# create an instance of CantonCallExerciseCommandItem from a dict
canton_call_exercise_command_item_from_dict = CantonCallExerciseCommandItem.from_dict(canton_call_exercise_command_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


