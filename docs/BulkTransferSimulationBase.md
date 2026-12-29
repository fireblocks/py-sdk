# BulkTransferSimulationBase


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**simulation_id** | **str** | The ID of the simulation. | 
**state** | **str** | The state of the simulation. | 
**started_at** | **datetime** | When the simulation started. | [optional] 
**deadline_at** | **datetime** | Deadline by which the simulation must complete. | [optional] 
**completed_at** | **datetime** | When the simulation completed; null while it is running. | [optional] 
**error** | **str** | The error code when the simulation did not complete successfully; absent otherwise. | [optional] 

## Example

```python
from fireblocks.models.bulk_transfer_simulation_base import BulkTransferSimulationBase

# TODO update the JSON string below
json = "{}"
# create an instance of BulkTransferSimulationBase from a JSON string
bulk_transfer_simulation_base_instance = BulkTransferSimulationBase.from_json(json)
# print the JSON string representation of the object
print(BulkTransferSimulationBase.to_json())

# convert the object into a dict
bulk_transfer_simulation_base_dict = bulk_transfer_simulation_base_instance.to_dict()
# create an instance of BulkTransferSimulationBase from a dict
bulk_transfer_simulation_base_from_dict = BulkTransferSimulationBase.from_dict(bulk_transfer_simulation_base_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


