# BulkTransferListSimulationDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**balance** | [**FundsAssessmentSummary**](FundsAssessmentSummary.md) |  | [optional] 

## Example

```python
from fireblocks.models.bulk_transfer_list_simulation_details import BulkTransferListSimulationDetails

# TODO update the JSON string below
json = "{}"
# create an instance of BulkTransferListSimulationDetails from a JSON string
bulk_transfer_list_simulation_details_instance = BulkTransferListSimulationDetails.from_json(json)
# print the JSON string representation of the object
print(BulkTransferListSimulationDetails.to_json())

# convert the object into a dict
bulk_transfer_list_simulation_details_dict = bulk_transfer_list_simulation_details_instance.to_dict()
# create an instance of BulkTransferListSimulationDetails from a dict
bulk_transfer_list_simulation_details_from_dict = BulkTransferListSimulationDetails.from_dict(bulk_transfer_list_simulation_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


