# BulkTransferSimulation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**simulation_id** | **str** | The ID of the simulation. | 
**state** | **str** | The state of the simulation. | 
**started_at** | **datetime** | When the simulation started. | [optional] 
**deadline_at** | **datetime** | Deadline by which the simulation must complete. | [optional] 
**completed_at** | **datetime** | When the simulation completed; null while it is running. | [optional] 
**error** | **str** | The error code when the simulation did not complete successfully; absent otherwise. | [optional] 
**balance** | [**FundsAssessment**](FundsAssessment.md) |  | [optional] 

## Example

```python
from fireblocks.models.bulk_transfer_simulation import BulkTransferSimulation

# TODO update the JSON string below
json = "{}"
# create an instance of BulkTransferSimulation from a JSON string
bulk_transfer_simulation_instance = BulkTransferSimulation.from_json(json)
# print the JSON string representation of the object
print(BulkTransferSimulation.to_json())

# convert the object into a dict
bulk_transfer_simulation_dict = bulk_transfer_simulation_instance.to_dict()
# create an instance of BulkTransferSimulation from a dict
bulk_transfer_simulation_from_dict = BulkTransferSimulation.from_dict(bulk_transfer_simulation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


