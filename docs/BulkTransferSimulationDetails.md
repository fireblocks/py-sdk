# BulkTransferSimulationDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**balance** | [**FundsAssessment**](FundsAssessment.md) |  | [optional] 

## Example

```python
from fireblocks.models.bulk_transfer_simulation_details import BulkTransferSimulationDetails

# TODO update the JSON string below
json = "{}"
# create an instance of BulkTransferSimulationDetails from a JSON string
bulk_transfer_simulation_details_instance = BulkTransferSimulationDetails.from_json(json)
# print the JSON string representation of the object
print(BulkTransferSimulationDetails.to_json())

# convert the object into a dict
bulk_transfer_simulation_details_dict = bulk_transfer_simulation_details_instance.to_dict()
# create an instance of BulkTransferSimulationDetails from a dict
bulk_transfer_simulation_details_from_dict = BulkTransferSimulationDetails.from_dict(bulk_transfer_simulation_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


